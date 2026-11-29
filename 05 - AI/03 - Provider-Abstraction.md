# 03 - Provider Abstraction: one client interface, many LLM providers

## 2026-11-25 — Part 1: the narrow interface that made the Azure swap possible

Swapping the Medical AI Assistant from Groq (LLaMA 3) to Azure OpenAI
(GPT-4o) took three days of work — index, cost, generation — and the
generation swap itself was the easy day. The reason: the generation
code already talked to one small interface instead of calling a
provider SDK directly in every place. This note records that pattern
so the next swap is a one-day job, not a rewrite.

### Why abstract at all

- **Price moves.** Groq was ~$0.12 per 100 questions, Azure ~$0.60
  plus $75/month fixed (see EVALUATION.md, Part 4). The cheapest
  provider this quarter is rarely the cheapest next quarter.
- **Outages and limits happen.** A provider's rate limit or outage
  should be a config change, not a code change.
- **Evaluation must be fair.** Comparing two providers only means
  something if both get the same prompt, the same chunks and the
  same temperature. One interface forces that sameness.
- **Lock-in is a cost.** Every provider-specific call sprinkled
  through the code is a future migration ticket.

### The narrow interface

One function, one result shape, one error type. Everything else is
an adapter detail:

```python
from dataclasses import dataclass

@dataclass
class ChatMessage:
    role: str      # "system" | "user" | "assistant"
    content: str

@dataclass
class GenerateResult:
    text: str
    prompt_tokens: int
    completion_tokens: int

class LLMError(Exception):
    """One error type for every provider. `kind` is one of:
    rate_limited | auth | timeout | blocked | provider_error."""
    def __init__(self, kind: str, message: str):
        super().__init__(message)
        self.kind = kind

class LLMClient:
    def generate(self, messages: list[ChatMessage], *,
                 temperature: float = 0.0,
                 max_tokens: int = 512,
                 json_mode: bool = False) -> GenerateResult:
        raise NotImplementedError
```

Rules for keeping the interface narrow:

- Every method you add is a promise to implement N times, once per
  provider. If only one provider needs it, it does not belong in
  the interface — put it behind a capability flag or keep it out
  of the shared path.
- `temperature`, `max_tokens` and `json_mode` are the only knobs in
  the shared path. Provider-only features (Azure content filters,
  Groq tool-use quirks) stay in the adapter. An abstraction that
  hides real differences lies to its callers.
- The result always carries token usage. You cannot do cost-per-100
  (EVALUATION.md, Part 4) if the client swallows usage.

### Adapters: same shape, different wiring

```python
import os

class GroqClient(LLMClient):
    """Groq: OpenAI-compatible API, model name in the request."""
    def __init__(self):
        from groq import Groq, RateLimitError, AuthenticationError, APIConnectionError
        self._client = Groq(api_key=os.environ["GROQ_API_KEY"])
        self._model = os.environ.get("GROQ_MODEL", "llama-3.3-70b-versatile")
        self._errors = (RateLimitError, AuthenticationError, APIConnectionError)

    def generate(self, messages, *, temperature=0.0, max_tokens=512, json_mode=False):
        try:
            resp = self._client.chat.completions.create(
                model=self._model,
                messages=[{"role": m.role, "content": m.content} for m in messages],
                temperature=temperature,
                max_tokens=max_tokens,
                response_format={"type": "json_object"} if json_mode else None,
            )
        except RateLimitError as exc:
            raise LLMError("rate_limited", str(exc)) from exc
        except AuthenticationError as exc:
            raise LLMError("auth", "bad GROQ_API_KEY") from exc
        except APIConnectionError as exc:
            raise LLMError("timeout", str(exc)) from exc
        usage = resp.usage
        return GenerateResult(
            text=resp.choices[0].message.content or "",
            prompt_tokens=usage.prompt_tokens,
            completion_tokens=usage.completion_tokens,
        )

class AzureOpenAIClient(LLMClient):
    """Azure OpenAI: the model is a *deployment name*, plus api-version.
    generate() is identical in shape; only the create() call differs."""
    def __init__(self):
        from openai import AzureOpenAI
        self._client = AzureOpenAI(
            api_key=os.environ["AZURE_OPENAI_API_KEY"],
            azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
            api_version=os.environ.get("AZURE_OPENAI_API_VERSION", "2024-10-21"),
        )
        self._deployment = os.environ["AZURE_OPENAI_DEPLOYMENT"]
```

Selection is config, not code:

```python
def make_client(provider: str | None = None) -> LLMClient:
    provider = provider or os.environ.get("LLM_PROVIDER", "groq")
    return {"groq": GroqClient, "azure": AzureOpenAIClient}[provider]()
```

The Medical AI Assistant's `generation.py` does exactly this with a
`PROVIDER` env switch — the swap procedure in EVALUATION.md Part 5
is: set the env vars, re-run the golden set, compare, decide.

### Map provider errors to one error type

Providers fail differently but callers should only care about what
to do next:

| Provider signal | `LLMError.kind` | Caller does |
|---|---|---|
| HTTP 429 | `rate_limited` | Back off and retry (Part 2) |
| HTTP 401 / 403 | `auth` | Fail fast — retrying never fixes a bad key |
| Timeout / 5xx | `timeout` / `provider_error` | Retry once, then fail the question, not the run |
| Content filter 400 | `blocked` | Return the "cannot answer" fallback, count it in eval |

Never pass a provider's raw error body to the end user: it can
contain request ids, deployment names and internal wording. Log it
server-side with the correlation id; return the generic shape.

### What this does not solve

- **Quality differences are real.** GPT-4o and LLaMA 3 do not grade
  the same on the golden set — the interface makes the comparison
  fair, it does not make the answers equal. Re-run eval on every swap.
- **Latency differs.** A provider that is 3x slower changes the
  user experience even when the answers match. Measure it; do not
  assume it.
- **Pricing is per-token and per-model.** The interface returns
  usage, but the cost math still lives in `eval/cost.py` — update
  the price table when a provider changes its price.

## 2026-11-26 — Part 2: retries with back-off, and fallback to a second provider

Part 1 mapped every provider error onto one `LLMError.kind`. That
mapping only pays off if the caller knows what to do with each kind.
Today: the retry and fallback policy that sits on top of the client.

### Retry only what retrying can fix

| `LLMError.kind` | Retry? | Why |
|---|---|---|
| `rate_limited` | Yes — after a back-off | The provider is throttling, not refusing; waiting helps |
| `timeout` / `provider_error` | Yes — once or twice | Transient by nature; a second try often succeeds |
| `auth` | No | A bad key is still bad in 30 seconds; retrying is noise |
| `blocked` | No | The content filter will block the same prompt again |

Retrying `auth` or `blocked` does not fix anything — it burns
tokens, fills logs, and can trip abuse limits. The `kind` field
exists so this decision is one `if`, not a string match on provider
error bodies.

### Exponential back-off with jitter

Wait longer after each failure, and add randomness so a fleet of
retries does not hammer the provider in lockstep:

```python
import random

RETRYABLE = {"rate_limited", "timeout", "provider_error"}

def backoff_seconds(attempt: int, base: float = 1.0, cap: float = 30.0) -> float:
    # attempt 0 -> ~1s, 1 -> ~2s, 2 -> ~4s, capped at 30s, plus jitter
    delay = min(cap, base * (2 ** attempt))
    return delay * random.uniform(0.5, 1.5)
```

Rules: cap the delay (30 s is enough for a chat answer; longer and
the user has left), cap the attempts (3 tries total is the default —
after that, fail the question, not the run), and always jitter. A
fixed 2 s / 4 s / 8 s ladder across many concurrent users becomes a
thundering herd at exactly 8 s; jitter spreads it out.

### The retrying wrapper — policy outside the adapters

```python
import time

class RetryingClient(LLMClient):
    """Wraps any LLMClient with retry + fallback. No provider code here."""

    def __init__(self, primary: LLMClient, fallback: LLMClient | None = None,
                 max_attempts: int = 3):
        self._primary = primary
        self._fallback = fallback
        self._max_attempts = max_attempts

    def generate(self, messages, *, temperature=0.0, max_tokens=512, json_mode=False):
        client, attempts = self._primary, 0
        while True:
            try:
                return client.generate(messages, temperature=temperature,
                                       max_tokens=max_tokens, json_mode=json_mode)
            except LLMError as exc:
                attempts += 1
                if exc.kind not in RETRYABLE or attempts >= self._max_attempts:
                    if client is self._primary and self._fallback is not None:
                        # One switch to the fallback, then its own retries.
                        client, attempts = self._fallback, 0
                        continue
                    raise
                time.sleep(backoff_seconds(attempts - 1))
```

Three decisions baked in here:

- **Fallback is a second provider, not a second try.** Groq
  rate-limited at 429 → try Azure when it is its turn. A fallback
  to the same provider is just a fourth retry with extra steps.
- **Fallback happens once.** If Azure also fails, the question
  fails with a clean error. A chain of fallbacks hides which
  provider is actually broken and makes cost unpredictable.
- **The wrapper knows nothing about providers.** It takes two
  `LLMClient`s. Swapping Groq for Azure in either slot is a config
  change in `make_client`, not a code change here.

### What to measure

Log every retry and fallback with the correlation id, the kind, and
the attempt number. Two numbers to watch in eval:

- **Retry rate** — retries per 100 questions. A sudden rise means
  the provider is throttling you (or your traffic grew past the
  tier), not that your code broke.
- **Fallback rate** — how often the second provider answers. If it
  is above ~5%, the primary is the wrong tier or the wrong
  provider; fix the plan, not the retry count. And remember the
  fallback answers cost fallback prices — the cost math in
  `eval/cost.py` needs both providers' prices.

### What this does not solve

- **Retries cannot fix quality.** A model that answers badly on the
  first try answers badly on the third. Re-run the golden set; do
  not retry your way to a good answer.
- **A fallback is not a load balancer.** Sending half your traffic
  to each provider on purpose is a routing decision with its own
  cost and quality trade-offs — that is a design decision of its
  own, not a side effect of error handling.

## 2026-11-27 — Part 3: structured outputs across providers — JSON mode, function calling, or validate it yourself

Part 1 built one client interface with a `json_mode` flag. Part 2
put retries on top. Today: what that flag is actually for — getting
a JSON object back from a model that only promises text — and the
three ways to do it, because they fail differently and cost
differently.

### The problem: downstream code needs an object, the model returns text

The Real Estate assistant (commit 5) will need this for real: turn
"3 bed house in The Ponds under $1.2m" into
`{"suburb": "The Ponds", "min_beds": 3, "max_price": 1200000}` and
hand those filters to the retriever. If the model answers in prose
— "You'd like a 3-bedroom house…" — the retriever cannot use it.
The answer must be parseable, every time, or the feature does not
work. Three approaches, in order of strength.

### Approach 1: JSON mode — valid JSON, not a valid schema

Ask the provider for JSON and it returns JSON. Both providers in
Part 1 support it (`response_format={"type": "json_object"}`), which
is why `json_mode` is already in the shared interface:

```python
result = client.generate(
    [ChatMessage("system", "Extract the search filters as JSON."),
     ChatMessage("user", "3 bed house in The Ponds under $1.2m")],
    json_mode=True,
)
filters = json.loads(result.text)  # parses — but is it the right shape?
```

What JSON mode guarantees: the output parses as JSON. What it does
**not** guarantee: the right keys, the right types, or true values.
`{"suburb": "The Ponds", "min_beds": "three"}` is valid JSON and
useless. JSON mode removes the syntax problem only — you still need
the validation in approach 3. Its other limit: it is a request, not
a contract. A provider without JSON mode (or an older model) ignores
it, so code that depends on the flag alone breaks on the next swap.
Treat JSON mode as a hint that makes approach 3 succeed more often,
never as the validation itself.

### Approach 2: function calling / tool use — the strongest guarantee

Give the model a function schema and it returns structured arguments
instead of text:

```json
{"name": "search_listings",
 "arguments": {"suburb": "The Ponds", "min_beds": 3, "max_price": 1200000}}
```

This is the strongest of the three: the provider validates the
arguments against the schema before returning them, so wrong types
mostly never arrive. The cost is that it does **not** fit the narrow
interface from Part 1 — Groq and Azure express tools differently,
and the response shape (tool calls, not text) is a second return
path. That is why it stays out of `LLMClient`: put it behind a
capability flag (`client.supports_tools`), or in a separate
`ToolClient`, and only use it where the schema is the product — an
agent calling tools, not a chat answer. Do not bend the shared
interface around one provider's tool format; the next swap will
break it.

### Approach 3: ask for JSON and validate it yourself — works everywhere

The portable approach, and the default for this codebase: prompt for
JSON, parse it, validate it against a schema in your own code, and
treat failure as a normal error, not an exception:

```python
import json
from pydantic import BaseModel, Field, ValidationError

class SearchFilters(BaseModel):
    suburb: str | None = None
    min_beds: int | None = Field(default=None, ge=1, le=10)
    max_price: int | None = Field(default=None, gt=0)
    status: str | None = Field(default=None, pattern="^(sale|rent)$")

def parse_structured(text: str) -> SearchFilters:
    """Parse model output into validated filters. Raises ValueError
    with a message the repair retry can use — never returns a
    half-parsed object."""
    try:
        data = json.loads(text)
    except json.JSONDecodeError as exc:
        raise ValueError(f"not valid JSON: {exc}") from exc
    if not isinstance(data, dict):
        raise ValueError("JSON is not an object")
    try:
        return SearchFilters(**data)
    except ValidationError as exc:
        raise ValueError(f"wrong shape: {exc.errors()}") from exc
```

Three failure kinds, three different responses:

| Failure | Example | Response |
|---|---|---|
| Not JSON at all | Prose, or JSON wrapped in markdown fences | Strip fences, retry once with the parse error in the prompt |
| JSON, wrong shape | `min_beds: "three"`, unknown keys | One repair retry, then fail the question |
| JSON, valid shape, wrong values | `min_beds: 99`, `max_price: -5` | No retry — the model understood the shape and still chose a nonsense value; fail the question |

Rules that follow:

- **Validate with a schema, not with `if` chains.** Pydantic
  gives you types, ranges and unknown-field rejection in one place,
  and the error message is good enough to feed back to the model.
  Unknown fields are rejected, not ignored — a model inventing a
  `moat: true` field should be told, not silently accommodated.
- **Defaults live in code, not in the model.** `status` defaults to
  `None` (no filter) in the schema; the model never decides what
  "no filter" means.
- **One repair retry, then stop.** Feed the validation error back
  ("`min_beds` must be an integer 1–10, you gave `\"three\"`") and
  try once. A model that cannot produce the schema in two tries
  will not on the third, and each retry costs tokens and latency.
  Log the raw text on failure — it is eval data (Part 4 of the RAG
  notes: one failure class is "structured output failed").
- **Never fall back to a guessed object.** If parsing fails, the
  answer is "I could not understand the filters — please tell me
  the suburb and budget", not a filter object built from a regex
  over the model's prose. A guessed filter returns the wrong
  listings, which is worse than no listings.

### Which approach, when

| Situation | Use |
|---|---|
| One object out of a chat answer, any provider | Approach 3 (validate yourself) + JSON mode as a hint |
| The schema is the product (agent tools, form filling) | Approach 2 (function calling), behind a capability flag |
| A provider with no JSON mode at all | Approach 3 only — it is the only one that works everywhere |

### What this does not solve

- **JSON mode does not stop hallucinated values.** A model can
  return perfectly valid JSON with a price no listing has. Schema
  validation checks shape; faithfulness (RAG notes, Part 3) checks
  facts. Both are needed — shape without facts is a confident lie
  in brackets.
- **Structured output does not fix a bad prompt.** If the model
  cannot tell a suburb from a street, no format flag will teach
  it. That is a prompt and eval problem, not a parsing problem.

## 2026-11-27 — Part 4: streaming responses and token budgets

Parts 1-3 built a client that returns one finished answer: `generate()` gives back the whole text, token usage and a clean error. That shape is fine for a RAG evaluation run, where nobody is waiting. It is the wrong shape for a user staring at a chat box. Today: streaming — sending the answer token by token as it is generated — and the token budget that decides what fits in the prompt in the first place.

### Why stream at all

- **Time to first token (TTFT) is the user experience.** A 20-second answer that starts in 1 second feels fast; a 20-second answer that starts in 20 seconds feels broken. Streaming does not make the model faster — it makes the wait visible, and a visible wait is tolerable.
- **A long answer can be cancelled.** If the first paragraph is already wrong, the user stops it instead of paying for 800 more tokens. Without streaming, the whole answer is generated, paid for, and then thrown away.
- **It is still the same generation.** Streaming changes delivery, not the model, the prompt or the eval. The golden set still grades the finished text.

### The streaming interface

Add one method to the client from Part 1. It yields events, not one result, and usage usually arrives only at the end — do not trust a token count until the `done` event:

```python
from dataclasses import dataclass
from typing import Iterator

@dataclass
class StreamEvent:
    kind: str          # "delta" | "done" | "usage"
    text: str = ""     # delta text, empty for done/usage
    prompt_tokens: int = 0
    completion_tokens: int = 0

class LLMClient:
    # generate() from Part 1 stays as-is.
    def stream(self, messages: list[ChatMessage], *,
               temperature: float = 0.0,
               max_tokens: int = 512) -> Iterator[StreamEvent]:
        raise NotImplementedError
```

Rules for the caller:

- **Accumulate, then display.** Keep a `full_text` buffer and append every delta to it. The buffer is the answer; the deltas are only the delivery. Eval, logging and citation checks (RAG notes, Part 3) all run on the buffer, never on one delta.
- **Do not parse a partial answer.** A streamed JSON object is invalid JSON until the last `}` arrives. If the answer is structured output (Part 3), buffer it and validate it once, at the end. Show raw text while it streams, or show nothing until it is complete — never show a half-parsed object.
- **Not every provider supports streaming the same way.** Groq and Azure both stream, but the event shape and when usage arrives differ. That is adapter work, exactly like Part 1: the interface above is the shared shape, the adapter translates. If a provider cannot stream, the adapter can fake it by calling `generate()` once and yielding the whole text as one delta — slow, but the caller never knows. Put that behind a capability flag, not a second code path in the caller.

### Token budgets: what fits in the prompt

Every model has a context window — the total tokens for prompt + answer. A budget is how you spend it before you call the model:

```python
@dataclass
class TokenBudget:
    context_window: int      # e.g. 128_000 for the model in use
    reserve_completion: int  # tokens kept aside for the answer, e.g. 1_024
    safety_margin: int = 512 # room for the system prompt growing, and for counting error

    @property
    def prompt_budget(self) -> int:
        return self.context_window - self.reserve_completion - self.safety_margin
```

- **Count tokens, do not guess them.** "Roughly 4 characters per token" is fine for a back-of-envelope estimate and wrong for a budget. Use the provider's tokenizer (for example `tiktoken` for OpenAI-family models) on the exact messages you will send. Count the system prompt, the retrieved chunks, the conversation history and the question — all of it.
- **The answer needs a reserve.** If the prompt eats the whole window, `max_tokens` is silently cut to whatever is left, and the answer is truncated mid-sentence. Reserve the completion tokens first, then budget the prompt against what remains. The reserve is a product decision, not a model one: a one-line filter answer needs 256 tokens; a grounded RAG answer with citations needs 1,024.
- **When the prompt is over budget, cut in a fixed order.** First the oldest conversation turns, then the lowest-scoring retrieved chunks, and never the question or the system prompt. Cutting the question to fit the chunks is how a RAG answer ends up fluent, confident and about the wrong thing. Log what was cut and how many tokens it saved — that is eval data, and it is also the first thing to check when answers get worse after a retrieval change.
- **A budget is per call, not per model.** Two providers with different context windows need two budgets. The budget lives next to the adapter config, not in shared code, for the same reason the model name does (Part 1).

### Cancelling a runaway generation

Streaming is what makes cancelling possible, and cancelling is a cost control, not just a UX nicety:

- **Stop reading the stream and close the connection.** The provider stops generating (or stops sending), and you stop paying for tokens that would have followed. You still pay for the tokens already generated — cancelling is not free, it is cheaper than the full answer.
- **Log the partial answer and the reason.** "User cancelled after 312 tokens" and "cancelled by the 30-second timeout after 0 tokens" are different problems. The first is a quality signal; the second is a provider or prompt problem.
- **A timeout is a budget too.** Cap the total streaming time (30 seconds is a reasonable default for a chat answer) and cancel past it. A generation that has not finished in 30 seconds is unlikely to finish well, and the user has already left.

### Why streaming changes the retry story from Part 2

Part 2 said: retry retryable errors, then fall back once to a second provider. That rule only works before the user has seen anything:

- **Retry only before the first token.** If the stream fails before the first delta, nothing has been shown — retry or fall back exactly as in Part 2, and the user never knows.
- **After the first delta, never silently retry.** The user has already read half an answer. A retry would either show a second, different answer underneath the first, or silently replace text the user has already read. Both are worse than a visible failure. The correct response is to stop, keep the partial text on screen, and say the answer was cut off — with a retry button the user chooses to press.
- **Fallback after streaming started is worse than no fallback.** Two providers would produce two different partial answers. The fallback is for a failed call, not a half-finished one. If the primary fails mid-stream, the question fails visibly; log it, count it, and fix the provider or the prompt.
- **Structured outputs make this sharper.** A half-streamed JSON object cannot be repaired by retrying the same prompt mid-stream. The repair retry from Part 3 happens on the complete buffered text, after the stream ends — never inside the stream.

Practical rule: the streaming caller has two states, "nothing shown yet" and "something shown". Retries and fallbacks belong to the first state only.

### What to measure

- **TTFT** — time to first token. Watch it per provider; a provider that is cheap but slow to start loses the streaming benefit.
- **Tokens per second while streaming** — a stalled stream feels like a hang, even if the total time is fine.
- **Cancelled rate** — cancellations per 100 answers, and tokens generated before cancellation. A rising rate means the first paragraph is going wrong, not that users are impatient.
- **Budget overflow rate** — how often the prompt had to be cut to fit. If it rises after a retrieval change, the retrieval change is the problem.

### What this does not solve

- **Streaming does not fix a bad answer faster.** It shows a bad answer sooner. Eval on the finished text (RAG notes) is still the only quality check.
- **Token budgets do not fix a bad retrieval.** Cutting chunks to fit the window hides the fact that too much was retrieved. If the overflow rate is high, retrieve less, not just cut more.
- **Streaming does not make the answer cheaper.** It makes the same tokens visible earlier, and makes cancelling possible. Total cost per finished answer is unchanged; cost per cancelled answer goes down.


## 2026-11-28 — Part 5: caching and cost-aware routing

Parts 1–4 built a client that is swappable (one interface, adapters
per provider), resilient (retry, then one fallback), honest about
shape (structured outputs validated in our code), and usable by a
human waiting on screen (streaming, token budgets). None of that
makes a single call cheaper. Today: the two things that do — caching
answers instead of regenerating them, and routing each question to
the cheapest model that can answer it well. Together they are the
difference between a RAG assistant that costs $0.60 per 100
questions and one that costs $0.06.

Every generation costs `prompt tokens + completion tokens`, priced
per provider and per model. There are only three ways to pay less:
do not call the model at all (a cache), call a cheaper model
(routing), or send fewer tokens (prompt caching, plus the Part 4
budget — cut chunks, not the question).

### Prompt caching: the same prefix, paid for once

Most providers cache the *prefix* of a prompt — the leading tokens
identical across calls. In our RAG assistant the system prompt, the
instructions, and often the first retrieved chunks are the same for
every question. Cached prefix tokens typically cost ~10% of the
normal input price, and the first token arrives faster because the
model does not re-process the prefix.

- **The cache key is the exact prefix.** One changed word at the
  start of the system prompt invalidates the whole cache. Put the
  stable text first — system prompt, instructions, retrieved
  chunks — and anything that varies per question last. Never put
  a timestamp or per-question text in the middle of the stable block.
- **Lifetime is short and provider-owned.** Typically 5–10 minutes
  of inactivity, then it expires. Prompt caching saves money on
  bursts of questions, not on one question an hour.
- **It is an adapter detail, not a caller decision.** The Part 1
  interface does not change; the adapter marks the stable prefix
  as cacheable (each provider has its own flag) and reports
  `cached_tokens` in the usage, next to `prompt_tokens`.
- **Measure it or do not claim it.** Log `cached_tokens /
  prompt_tokens` per call. Near zero on a steady stream means the
  prefix is not actually stable — the usual leak is conversation
  history sitting above the chunks.

### Semantic cache: answering a repeated question without the model

Prompt caching still calls the model. A semantic cache skips the
call entirely: when a new question is close enough in meaning to a
question already answered, return the stored answer. Embed the
question with the same embedding model used for retrieval (RAG
notes, Part 2) — no new dependency — then search the cache for
stored questions above a similarity threshold. Start at **0.92
cosine similarity** and tune from eval data: too low and "cheapest
house in Parramatta" matches "cheapest house in Penrith"; too high
and the cache never hits. Log every hit and miss — a cache you
cannot measure is a cache you cannot trust.

```python
@dataclass
class CacheEntry:
    question: str
    embedding: list[float]
    answer: str
    created_at: str          # ISO date — invalidation needs it
    source_version: str      # the index build id the answer came from

def lookup_semantic_cache(question: str, *, threshold: float = 0.92) -> str | None:
    best = cache_store.nearest(embed(question))
    if best is None or best.similarity < threshold:
        return None
    if best.entry.source_version != current_index_version():
        return None                          # the world moved on; regenerate
    return best.entry.answer
```

**Invalidation is the whole problem.** An exact cache (same string,
same answer) is easy to invalidate and rarely hits. A semantic cache
hits often and is easy to get wrong:

- **Version the cache with the index.** Every entry records the
  index build it was answered from; when the index is rebuilt, old
  entries stop matching. This one rule prevents most stale answers.
- **Time-box entries.** A TTL of 24 hours for listings, longer for
  stable guidance. Older than its TTL, an entry is a miss.
- **Never cache what must be fresh.** Prices, availability, "is this
  still on the market" are never served from the semantic cache. A
  per-question-type allowlist ("how does X work" yes, "what is the
  price of Y" no) is simpler and safer than a clever rule.
- **A cache hit still gets the faithfulness check.** The RAG
  evaluation notes (Part 3) check an answer's claims against
  retrieved chunks. A cached answer bypasses retrieval, so check it
  against the current index before serving it.

### Cost-aware routing: the cheap model first, the strong model when it earns it

Not every question needs the strong model. "What suburbs are near
Parramatta station?" is a lookup; "compare the diabetes guidance in
these two PDFs and flag the contradiction" is reasoning. Routing
sends each question to the cheapest model that can answer it, and
escalates when the cheap answer is not good enough.

Three mechanisms, in order of how much to trust them:

1. **Rules first.** Question type, chunk count, and whether the
   answer needs comparison are all known *before* the model is
   called, and they are deterministic: single-fact lookups and
   filter extraction go to the cheap model; multi-document
   comparison and summaries of more than 3 chunks go to the
   strong model. Rules route most questions correctly and cost
   nothing. Start here and stay here until the rules demonstrably
   fail.
2. **Confidence-based escalation.** The cheap model answers, and a
   cheap deterministic check decides whether to escalate: no
   citation, structured output failed validation (Part 3), or the
   answer is too thin for the question. Escalation re-runs the
   question on the strong model, so you pay for both calls —
   escalate only when the cheap answer is actually unusable, not
   merely imperfect. If more than ~20% of cheap answers escalate,
   the routing rule is wrong, not the cheap model.
3. **A router model, last and reluctantly.** A small model that
   classifies the question and picks the tier. It is itself a model
   call, it needs its own eval set, and it is wrong in exactly the
   cases where the choice matters. Use it only when rules plus
   escalation leave a large grey middle — and eval it on the
   golden set before it touches production.

Never route by vibes ("this feels hard"). The router's input is
observable facts: chunk count, question type, whether the last
answer failed validation. If you cannot write the rule as a
condition on facts you already have, the question goes to the
strong model. Over-routing wastes money; under-routing wastes
trust, and trust is harder to buy back.

### Cost accounting: every request carries its own bill

Routing and caching are only real if the cost is measured per
request, not estimated per month. Extend the Part 1 result with
`cached_tokens`, `cache_hit` (semantic cache served this answer),
`escalated` (cheap answer rejected, strong model re-ran it), and
`cost_usd` computed from the provider price table in config — then
log one structured line per request. The monthly bill is the sum
of those lines; if the sum does not match the provider invoice,
the price table is out of date.

- **Price tables live in config** — per model, per provider, one
  file, updated when the provider announces a change. Same
  discipline as the model name in Part 1.
- **Escalations are a cost line, not a footnote.** An escalated
  request pays for two generations. If the escalation rate climbs,
  the routing rule is the problem, and the cost log is how you
  prove it.
- **Cache hits are a cost line too.** `cache_hit: true` with
  `cost_usd: 0` is the saving, visible per request. The monthly
  report is one subtraction: what the same requests would have
  cost with no cache and no routing, minus what they cost.

### What to measure

- **Semantic cache hit rate** — hits / total questions, per
  question type. Healthy for a support-style assistant is 20–40%.
- **Prompt cache hit ratio** — `cached_tokens / prompt_tokens`.
  Below ~50% on a steady stream, the prompt prefix is not stable.
- **Escalation rate** — escalated / routed-to-cheap. Above ~20%,
  fix the rule.
- **Cost per answered question** — total `cost_usd` / questions,
  split by route. The number this whole note exists to move.
- **Stale-answer rate** — cache hits later found wrong. Above zero
  is a reason to shorten a TTL or tighten a threshold.

### What this does not solve

- **Caching does not fix a bad answer.** It serves the same bad
  answer faster and cheaper. Eval on the golden set (RAG notes)
  still decides whether the answer is worth caching at all.
- **Routing does not fix a bad cheap model.** If the cheap model
  fails the golden set on the questions routed to it, route fewer
  questions to it, or pick a different cheap model.
- **A semantic cache is not a knowledge base.** It stores answers,
  not facts, and cannot be queried or audited the way the retrieval
  index can. When an answer needs correcting, fix the index and
  let the cache version rule do its job.

## 2026-11-29 — Part 6: observability

Parts 1–5 built a client you can swap, retry, validate, stream,
cache, and route — and Part 5 added one structured log line per
request carrying `cost_usd`. That line is the seed of observability,
not observability itself. A system you cannot see into is a system
you find out about from the invoice or the user, and by then the
money is spent and the trust is gone. Today: what to trace per
call, how the daily numbers roll up into a monthly cost report,
what to alert on, and the line between logging enough and logging
something you should never have written down.

### One structured trace per call

Every generation — and every cache hit that replaced one — emits
one structured event with the same fields, every time. If a field
is missing on some calls, the report cannot be trusted, so the
shape is fixed at the client layer, not left to each caller:

```python
@dataclass
class CallTrace:
    trace_id: str            # one id for the whole user request, shared by retry + escalation
    provider: str            # groq | azure-openai | ...
    model: str               # the model that actually answered, not the one requested
    route: str               # direct | cheap | escalated | semantic-cache | prompt-cache
    prompt_tokens: int
    completion_tokens: int
    cached_tokens: int       # Part 5: prompt-cache prefix hits
    cache_hit: bool          # Part 5: semantic cache served the answer
    escalated: bool          # Part 5: cheap answer rejected, strong model re-ran
    latency_ms: int          # first token for streaming, total for non-streaming
    cost_usd: float          # from the price table in config, never from memory
    status: str              # ok | fallback | error
    error_type: str | None   # the Part 1 mapped error, e.g. rate_limited
```

Two details in that shape do real work. First, `trace_id` is one
id across retries and escalation, so a request that failed twice
on Groq and succeeded on Azure is one line in the user's history
and three lines in the trace — the cost of the failed attempts is
visible, not lost. Second, `model` is the model that *answered*:
after a fallback, the requested model and the answering model
differ, and a report by requested model would charge Azure's bill
to Groq.

The trace is emitted by the client wrapper, not by the caller.
Callers forget; wrappers do not. A cache hit emits the same shape
with `cost_usd: 0` and `cache_hit: true` — the saving is visible
per request, and the monthly report is a subtraction, as Part 5
promised.

### Per-day, per-model rollup — the numbers that answer the questions

Raw traces are for debugging one bad request. The daily rollup is
for answering the questions someone will actually ask:

| Question | Rollup |
|---|---|
| What did we spend yesterday? | `sum(cost_usd)` by day |
| On what? | same sum, grouped by `provider`, then `model` |
| What did we save? | `sum(cost_usd)` for cache hits, counted at the un-cached price |
| Is the router working? | escalation rate and cache hit rate, by day |
| Is anything broken? | error rate by `provider`, by `error_type` |
| Is anything slow? | p50 / p95 `latency_ms`, by `model` |

Compute the rollup from the traces, not from a second logging
path — two sources of truth will disagree, and the argument about
which one is right costs more than the discrepancy. The rollup
itself is a small scheduled job (daily, over yesterday's traces)
writing one row per day per model into a table the monthly report
reads. For the volumes in this collection a few hundred traces a
day, a spreadsheet-shaped table is enough; the shape matters more
than the store.

### The monthly cost report

The monthly report is one page, generated from the daily rollups,
and it answers four questions in order:

1. **Total spend, and against what.** Cost by provider and model,
   plus the previous month's total alongside it. A number with no
   comparison is a number nobody acts on.
2. **What caching and routing saved.** What the same requests
   would have cost with no cache and no routing (re-price every
   trace at the strong model, no cache) minus what they cost.
   This is the return on Parts 5 and 6, stated in dollars.
3. **The top 10 most expensive traces.** Not the most expensive
   models — the most expensive *requests*. Usually one pattern:
   a question type that always escalates, or a prompt that grew
   a new chunk. Each row names the fix.
4. **Anomalies.** Days where spend, error rate, or escalation rate
   left their normal band (see alerting below), with the trace ids.

Reconcile the report against the provider invoice once a month.
If the traces sum to less than the invoice, the price table is out
of date or a call bypasses the client wrapper — both are bugs,
and the report is how you find them. A wrapper nobody can bypass
is worth more than a clever report: route every model call through
the one client, and treat a direct SDK import anywhere else as a
code-review failure.

### Alerting: cost spikes and error rate, per provider

Two alerts, both computed from the daily rollup, both with a
threshold set from observed normal — not guessed:

- **Cost spike.** Today's spend exceeds the trailing 7-day daily
  average by more than 2x, or exceeds a fixed daily budget cap.
  The 2x rule catches a runaway loop (a retry storm, a prompt
  that started including the whole conversation); the fixed cap
  catches a slow leak that stays under 2x. Alert to the channel
  that gets read, with the top traces attached — an alert without
  the traces is a pager going off with no address.
- **Error rate by provider.** Errors / total calls per provider
  over a rolling hour, alerting above 5%. Per provider matters:
  a 5% error rate on Groq with a 0% rate on Azure means the
  fallback is carrying the load and the bill is quietly moving
  providers. A global error rate hides exactly that. Also alert
  when the *fallback rate* rises — a fallback that fires on 30%
  of calls is a primary provider that has failed, wearing the
  shape of a working system.

Do not alert on latency alone at this scale. Latency that matters
shows up as user complaints and as p95 in the daily rollup; a
latency alert on a few hundred calls a day is noise, and noise
trains people to ignore the cost alert too.

### What to log vs never log

The trace above is deliberately narrow. Everything in it is a
number, an id, or a category — nothing a person typed, nothing
that can be replayed into a secret. The rules:

- **Never log the prompt or the completion.** A prompt contains
  the user's question and retrieved chunks — their documents, their
  medical notes, their business. A completion contains the answer,
  which may repeat them. Logging either turns the log store into a
  second copy of the user's data, with weaker access control than
  the database. Log `prompt_tokens`, not the prompt.
- **Never log a key, a token, or a connection string.** This is
  the Security notes' rule ("secrets never travel with the code"),
  applied to logs: the provider key, the JWT, the database
  connection string must never appear in a trace, an error message,
  or a stack trace. Providers sometimes echo part of a key in an
  error; sanitise error text before logging it, and test the
  sanitiser with a fake key in a unit test.
- **Never log PII by accident.** `trace_id` is safe; a user id is
  borderline and belongs in the audit log, not the cost trace.
  Free-text fields — error messages from the provider, the
  question text in a debug log — are where PII leaks in. Keep
  free text out of the trace entirely.
- **Log the identifiers you need to investigate.** `trace_id`,
  `provider`, `model`, `route`, `error_type` — enough to find the
  one bad request, its retries, and its fallback, without reading
  what the user asked.
- **Retention follows the data.** Traces are operational data: 30
  days hot, then the daily rollup is the record. The audit log
  (who asked what, which chunks supported the answer) is a
  different store with its own retention, owned by the Security
  notes, not by this client.

The test for the logging rules is simple and worth running: hand
the trace store to someone who should not see user data, and ask
what they can learn about any individual user. If the answer is
"which model answered, how much it cost, and how long it took" —
and nothing else — the rules hold.

### What to measure

- **Trace coverage** — traces / total model calls. Below 100%,
  a call bypasses the wrapper; find it.
- **Invoice reconciliation gap** — |traces sum − invoice| /
  invoice, monthly. Above ~2%, the price table or the wrapper is
  wrong.
- **Alert signal rate** — alerts that led to a real fix /
  alerts fired. Below ~50%, the threshold is wrong, not the system.
- **Cost per answered question** — the Part 5 metric, now
  computed from traces instead of asserted from estimates.

### What this does not solve

- **Observability does not fix a bad answer.** It tells you
  exactly how much the bad answer cost and how often it happened.
  Eval on the golden set still decides whether the answer is
  worth serving.
- **A trace does not explain *why* the model answered badly.**
  For that you need the prompt and the chunks — which the logging
  rules above forbid storing in the trace. The bridge is the audit
  log, kept separately, accessed separately, and only when
  investigating a specific failure.
- **Alerting does not replace the monthly report.** An alert
  catches a spike; only the report shows a slow drift — the
  escalation rate creeping from 8% to 18% over a month, the cheap
  model quietly getting more expensive per question.



## 2026-11-30 — Part 7: provider quirks — the table to read before the next swap

Parts 1–6 built the abstraction: one interface, two adapters, retries
with a fallback, structured outputs, caching, and observability. This
part records what the abstraction deliberately does **not** hide — the
ways Groq and Azure OpenAI still differ in practice. An abstraction
that hides real differences lies to its callers (Part 1), so the
differences live here, in a table, where the next swap decision can
read them instead of re-discovering them by trial.

The two providers are the ones this collection actually uses: Groq
(LLaMA 3, as used in the Medical AI Assistant and the Real Estate
Enquiry Assistant) and Azure OpenAI (GPT-4o, the swap target in both
cases). Nothing below is about a provider we have not run.

### The table

| Quirk | Groq (LLaMA 3) | Azure OpenAI (GPT-4o) |
|---|---|---|
| Context window | 128k tokens | 128k tokens |
| Structured output | JSON mode + tool use; no strict schema enforcement — the Part 3 validate-it-yourself rule does the real work | Structured outputs with a strict JSON schema are supported — the strongest of the three Part 3 options, when the schema is fixed |
| Rate limits | Free-tier caps per model: requests / tokens per minute and per day. A burst hits a hard wall suddenly, and the wall resets daily | Tokens-per-minute quota per deployment, shared by everything using that deployment. A 429 carries a Retry-After and a quota message; the quota can be raised by request |
| Auth | One API key in a header; rotate it by replacing the key | API key, or Entra ID / managed identity in production — the key never has to exist on the host at all |
| Latency shape | Very fast first token; good for the interactive /ask demo | Slower first token, steadier under sustained load |
| Cost model | Pay per token only, no fixed cost | Pay per token, plus the managed services the swap bought (AI Search carried a ~$75/mo fixed cost in the Medical AI comparison) |
| Error surface | Free-tier 429s are the common failure; they map to `rate_limited` in the one error type | 429s carry quota detail; auth failures are Entra/key problems, not model problems — same `LLMError` kinds, different causes |

Two things in the table deserve a second look. First, the context
windows match — 128k on both sides — which is why the swap never
had to change the prompt or the chunk budget. If a future model
choice breaks that symmetry (a 32k model on one side, a 1M model on
the other), the chunking strategy from the RAG evaluation notes
becomes a provider decision too, and it should be recorded here,
not discovered in production. Second, structured output is the one
place the providers genuinely differ in strength: if the product
ever needs a guaranteed schema — the enquiry form, a structured
triage result — that requirement alone picks Azure, and the
abstraction must not be used to pretend the choice does not matter.

### What the table does not do

Numbers move. Rate limits, token prices and model lists change
monthly, and a table copied into a note goes stale the week after
it is written. So the table records the **shape** of each difference
and where to check it — the Groq console limits page, the Azure
quota blade for the deployment — not a promise that the numbers
will still be true. Before any swap decision, re-read the two
pages and re-run the golden set (Part 6: the observability traces
show whether the new provider's cost per question moved, and the
eval shows whether its answers moved). A swap judged on a stale
table is the same mistake as a swap judged without an eval.

### The rule that follows

The abstraction hides the call shape, not the provider. Any
decision that depends on a quirk — "we need a guaranteed schema,
so Azure", "we need the cheapest burst, so Groq", "we need no key
on the host, so Entra ID" — is written in the decision record with
the quirk named, not assumed from the interface. The interface
stays narrow (Part 1) precisely so that these decisions stay
visible: when the only knobs are temperature, max_tokens and
json_mode, a choice that needs more than those knobs has to be
made out loud.

### Topic finished

Parts 1–7 are the whole arc: the narrow interface, retries and
fallback, structured outputs, streaming and token budgets, caching
and cost-aware routing, observability, and now the quirks table.
The next knowledge topic starts a new file — the RAG Evaluation
file closed the same way on 24 Nov, and this one closes here.
Suggested next topic: evaluation-driven provider choice — picking
a provider by golden-set score per dollar, instead of by price or
by habit.
