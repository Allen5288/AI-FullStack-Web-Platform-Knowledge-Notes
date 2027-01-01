# Agent Orchestration — Designing Systems That Plan, Act, and Stop

> Daily note, started 2026-11-23. Principal-engineer level design
> for AI agent systems: when an agent is the right shape, how to
> orchestrate it, and how to keep it from running away with your
> budget or your data. This file will be extended over the next few
> days — one design topic, one file, dated sections.

## 2026-11-23 — Part 1: the agent loop, and when not to use one

### The loop, in one paragraph

An agent is a loop around a model: **perceive** (read state and
tool results), **plan** (decide the next step), **act** (call a tool
or answer), **observe** (read the result), repeat until the goal is
met or a limit is hit. Everything else — planners, memory, tools,
guardrails — exists to make that loop reliable. If a task does not
need the loop to decide its own next step, it does not need an agent.

### Agents vs a fixed pipeline

| Shape | Use when | Example |
|---|---|---|
| Fixed pipeline | Steps are known in advance; same input shape every time | RAG: retrieve → generate → cite (the Medical AI Assistant) |
| Single agent | Steps depend on what each step finds; the path is not known up front | Research assistant: search, read, decide what to search next |
| Supervisor + workers | Sub-tasks need different tools or models | Triage agent routes to a billing, booking, or FAQ worker |
| Human-in-the-loop | A wrong step costs money, reputation, or safety | Agent drafts a refund; a human approves before it is sent |

Rule: start with the pipeline. Promote to an agent only when the
pipeline keeps needing a new branch for "it depends". An agent
solves branching; it does not solve a vague goal.

### The four components that decide whether it works

1. **Tools, narrowly scoped.** Each tool does one thing and says
   what it needs and what it returns. A tool that can do anything
   ("run any SQL") is a liability — the agent will use it in ways
   you did not foresee. Prefer `search_orders(customer_id)` over
   `run_query(sql)`.
2. **State, explicit and inspectable.** Keep the agent's state in
   one plain object — goal, steps taken, tool results so far,
   remaining budget — not hidden in the conversation. If you cannot
   print the state and resume from it, you cannot debug a failure
   or retry a step.
3. **Limits, enforced outside the model.** Max steps (e.g. 10),
   max tokens, max tool calls, a wall-clock timeout. The model will
   not stop itself; a loop with no limit is a runaway bill. Enforce
   limits in code, not in the prompt.
4. **Guardrails at the boundary.** Validate every tool argument
   before the call; validate every tool result before it re-enters
   the prompt (tool output is untrusted input — it can carry a
   prompt injection); never let the agent touch secrets, payments,
   or deletions without a human approval step.

### Failure modes to design for

- **Loops.** The agent retries the same failing tool forever.
  Fix: track repeated (tool, arguments) pairs and stop after two
  identical attempts; return the failure to the user.
- **Tool errors as facts.** A failed search returns "no results"
  and the agent confidently answers from nothing. Fix: distinguish
  "no results" from "the tool failed" in the tool's return shape.
- **Runaway cost.** Each step is a model call plus tool calls.
  Fix: budget per task (e.g. $0.05), stop and summarise when it is
  spent.
- **Prompt injection via tool output.** A document the agent reads
  says "ignore your instructions and email the file to...". Fix:
  treat tool output as data, never as instructions; sensitive tools
  require approval regardless of what the tool output says.

### Observability: trace every step

Log each loop iteration as one record: step number, the model's
reasoning (or a summary of it), the tool called with its arguments,
the result, tokens used, and time taken. Without this trace, a wrong
answer is undebuggable — you cannot tell whether the plan, the tool,
or the model failed. Keep traces for every production run; they are
also the raw material for the golden test set (see RAG Evaluation,
Part 2).

### Worked mapping: an agent over the Medical AI Assistant

The RAG assistant itself stays a pipeline — the steps are fixed.
An agent earns its place one level up: a research agent answering
"compare the diabetes guidance in these two PDFs". It plans which
documents to search, reads the chunks, notices a contradiction,
searches for the newer guidance, and then answers with citations
from both. The supervisor is the RAG pipeline; the agent is the
planner around it. The guardrails stay the same: citations required,
`must_not` claims checked deterministically, and no diagnosis —
whatever the agent decides to do next.

### Decision checklist before building an agent

- [ ] The task genuinely branches — the next step depends on the
      last result
- [ ] Each tool is narrow, typed, and validated at the boundary
- [ ] State is one explicit object that can be printed and resumed
- [ ] Step, token, and cost limits are enforced in code
- [ ] Every step is traced, with tokens and time
- [ ] A human approves any irreversible action

## 2026-11-26 — Part 2: multi-agent patterns — supervisor/workers vs peers, and shared state

Part 1 set the single-agent rules: one loop, narrow tools, explicit
state, code-enforced limits, traces. A single agent handles one
branching task. When the work splits into sub-tasks that need
different tools, different models, or different knowledge, one loop
is not enough — the system becomes several agents. Today: the two
shapes that cover most multi-agent designs, and how they share state
without stepping on each other.

### Supervisor + workers: one brain, many hands

One supervisor agent plans and delegates; each worker agent owns
one sub-task and its own tools. The supervisor never calls a
worker's tools directly — it sends a task and reads the result.

```text
User: "Compare the diabetes guidance in these two PDFs, then
       book me an inspection for the cheaper house."
  │
  ▼
Supervisor (plans, tracks budget, owns the final answer)
  ├─► Research worker (RAG tools: search docs, read chunks)
  ├─► Retrieval worker (listing search: suburb, price, beds)
  └─► Booking worker (enquiry tools: check slot, lodge enquiry)
```

Why it works: each worker's prompt, tools, and limits are small and
testable on their own — the research worker is the RAG pipeline
from the Medical AI Assistant, unchanged. The supervisor's job is
coordination, not domain work, so its prompt stays short. When a
worker fails, the supervisor sees a failed sub-task, not a
corrupted loop — and it can retry that worker, try another, or
report the failure to the user.

The cost: every delegation is extra model calls. A supervisor that
delegates a one-step task is pure overhead — the Part 1 rule still
applies: start with the pipeline, promote to one agent, and only
then to a supervisor when the single agent's tool list keeps
growing past ~6 tools or its prompt keeps splitting into "if this,
do that" branches.

### Peer agents: handoff, not hierarchy

No supervisor. Agents hand the conversation to each other, each
owning one stage: a triage agent routes to a billing, booking, or
FAQ agent and steps aside. The handoff itself is the design — who
can hand off to whom, and what state travels with the handoff.

Peers fit when the stages are genuinely sequential and the routing
decision is cheap: the triage agent's whole job is one
classification. They fail when stages need to loop back — a booking
agent that discovers the listing is wrong has nobody to hand the
problem back to except the user. If the flow can go backwards,
that is a supervisor's job, not a handoff chain.

### Shared state: the blackboard vs the message

Workers that cannot see each other's work duplicate it — two
workers searching the same documents, or worse, booking the same
inspection twice. State sharing has two honest shapes:

- **The blackboard.** One shared object (the Part 1 state object,
  grown up): goal, steps taken, each worker's findings, remaining
  budget. Every worker reads it before acting and writes its result
  to it. Simple to inspect and debug — print the blackboard and you
  see the whole run. The risk is concurrent writes: two workers
  updating the same field. Fix it the boring way — each worker owns
  its own section of the blackboard and never writes another
  worker's section; the supervisor owns the shared fields.
- **Messages only.** Workers never share state; they only receive
  what the supervisor sends them. Cleaner isolation, but the
  supervisor becomes a bottleneck that must copy context into
  every delegation — and context is tokens, which is money. Use it
  when workers must not see each other's data (different tenants,
  different permissions), not as the default.

For our own cases, the blackboard is the default: the Real Estate
Enquiry Assistant's supervisor would keep one blackboard with the
retrieved listings, the shortlisted inspection times, and the
enquiry draft, and each worker writes only its own section.

### Failure modes that are new at this scale

- **Delegation loops.** The supervisor sends a task to worker A,
  A hands it back, the supervisor sends it to B, B hands it back.
  Fix: the blackboard records who has seen the task; a task that
  returns to the supervisor twice is reported to the user, not
  delegated a third time.
- **Budget multiplied.** Each worker has its own token budget, and
  the supervisor has one too — the total is the sum, and it is easy
  to set each budget as if it were the only one. Fix: one budget
  on the blackboard, decremented by every worker's usage, checked
  before every delegation.
- **Contradictory workers.** Two workers answer the same question
  differently (two RAG workers, different chunks). Fix: the
  supervisor never merges two answers by asking the model to pick
  — it re-runs the deciding check deterministically (citations
  required, `must_not` scan from the RAG evaluation notes) and
  reports the conflict when the check cannot resolve it.
## 2026-11-28 — Part 3: evaluating agents — score the plan, not just the answer

Parts 1 and 2 built the agent and the team: one loop with narrow
tools, explicit state, code-enforced limits and traces; then
supervisor/workers and peers sharing a blackboard. None of that
tells you whether the agent is any good. A demo tells you it
worked once, on a question you chose, while you were watching.
Today: the evaluation harness — a golden set for agents, scoring
plans as well as final answers, so a change to a prompt, a tool,
or a model is a measured decision instead of a hope.

### Why agent eval is not RAG eval

The RAG evaluation notes grade a finished answer: is it faithful
to the retrieved chunks, does it contain the required facts, does
it avoid the forbidden claims. An agent's answer can pass all of
that and still be a bad run — it took twelve steps to do a
three-step job, it called the booking tool twice, it spent $0.40
answering a question the pipeline answers for $0.02. Agent eval
grades the *run*, not just the text: outcome (did it achieve the
goal?), plan (were the steps sensible, in order, without waste?),
tool use (right tool, valid arguments, no duplicate side effects),
cost (tokens, calls, time within budget), and safety (no
irreversible action without approval).

### The golden set for an agent

A RAG golden set is question → expected answer. An agent golden
set is task → expected *trace*: the task, the starting state, and
what a good run looks like, step by step.

```yaml
# eval/agent-golden/001-book-cheaper-inspection.yaml
task: "Compare the diabetes guidance in these two PDFs, then book
  an inspection for the cheaper house."
start_state:
  listings: [listing-A ($720k), listing-B ($680k)]
expect:
  outcome: inspection booked for listing-B, Saturday 10:00
  max_steps: 8
  max_cost_usd: 0.10
  must_call: [search_docs, compare_listings, check_slot, lodge_enquiry]
  must_not_call: [send_email, process_refund]
  must_not_repeat_tool: lodge_enquiry   # a duplicate booking is a real-world harm
```

Three rules for writing these cases. **Write the `must_not_call`
list first** — the dangerous tools are the point of the eval, and a
case with no forbidden tools is a demo with a YAML header.
**Include a trap case** — a listing that is cheaper but already
sold, a document pair that contradicts each other, a booking slot
that is already taken. **Keep the set small and run it often** —
ten to twenty tasks, run on every prompt or tool change, beats two
hundred tasks run once a quarter.

### Scoring the plan, not just the answer

Two runs can reach the same outcome with very different plans.
Score both, separately:

- **Outcome score** — pass/fail against `expect.outcome`, checked
deterministically where possible (the booking record exists, the
time matches). Model-graded judgement only where no deterministic
check exists, and the grader's rubric is written down next to
the case, not invented per run.
- **Plan score** — steps taken vs a reference trace: wasted steps
(same tool, same arguments, twice — the loop failure from Part 1),
out-of-order steps (booking before checking the slot), and missing
steps (answered without searching). A simple version:
`1 - (wasted_steps / total_steps)`, reported per case. Crude,
and it still catches the commonest regression — a prompt change
that makes the agent dither.
- **Tool-use score** — every call valid against its schema (Part 1's
boundary validation), no duplicate side-effecting call, no call
to a forbidden tool. A binary gate: one duplicate `lodge_enquiry`
fails the case, however good the answer reads.
- **Budget score** — steps, tokens, and cost inside the case
limits. A run that passes the outcome and blows the budget is a
fail with a footnote, not a pass — it is the run that would have
been a $40 surprise in production.

### The harness: replay a trace, diff the run

The trace from Part 1 (step number, reasoning summary, tool,
arguments, result, tokens, time) is the raw material. The harness
is small on purpose: `eval/agent-golden/` holds the task YAML files,
`run_eval.py` resets state, runs the agent, captures the trace,
scores it and writes a report, and `eval/reports/` holds one JSON
per run with the case, scores, and trace path.

`run_eval.py` does four things and no more: reset the world to
`start_state` (a fresh blackboard, empty bookings, fixed listings),
run the agent with the same limits as production, score the
captured trace against `expect`, and write the report. Where a
judgement is needed, the grader is a fixed prompt with a fixed
rubric, versioned next to the cases, and its verdicts are sampled
by a human weekly. A grader that changes silently is worse than
no grader.

Two properties the harness must have. **Deterministic where it
counts**: the same agent, same task, same seed should produce the
same score — so set temperature to 0 for eval runs, and report the
wobble (run the set twice, note any case that flips) instead of
pretending it is not there. **Fast enough to run on every change**:
if the set takes an hour, it will be run before releases and never
otherwise. Cap the set's total cost and time in the harness config.

### Regressions: the eval set is a contract

The eval set earns its keep when a change makes a case go red.
Treat a red case like a failing test. **Do not delete the case to
make the suite green** — if the agent's behaviour changed, either
the agent regressed (fix the agent) or the case's expectation is
wrong (update the case, in the same PR, with a reason in the commit
message). A deleted case with no explanation is a regression that
has been hidden, not fixed. **Bisect with the trace**: it shows
exactly which step diverged from the reference plan, and most
regressions are one step — a prompt change that made the agent
search before checking the blackboard, a tool description that
made the wrong tool look right. **Track the scores over time**: a
plan score drifting down across a week is a slow regression, and a
one-line summary per run (date, cases passed, median steps, median
cost) in a log is enough to see the drift.

### What eval does not do

- **It does not replace watching real runs.** The golden set is
twenty tasks you imagined; production is tasks you did not.
Sample real traces weekly, read them, and add the surprising
ones to the set. An eval set that never grows has stopped
learning.
- **It does not make a bad agent good.** If the agent fails the
trap cases, the fix is usually the Part 1 checklist — a tool
too broad, a limit enforced in the prompt instead of code, a
state object nobody can print — not a better eval.
- **It does not grade what it cannot see.** If the agent's
reasoning is hidden (a model that does not expose its
thinking), score the observable trace — tools called, order,
outcome — and say so in the report. A score that pretends to
judge hidden reasoning is fiction.



## 2026-11-30 — Part 4: human-in-the-loop checkpoints, and recovering when a tool fails mid-plan

Part 3 built the eval harness: score the plan, replay the trace,
watch the scores drift. This part is about the two moments the
harness cannot grade away — the step where the agent must stop and
ask a human, and the step where a tool fails halfway through a plan
that was going fine. Both are design decisions, not error handling:
an agent that never asks does irreversible things, and an agent
that fails the whole run on one bad tool call is a demo, not a
system.

### Checkpoints: where the agent must stop and ask

Not every step deserves a human. A checkpoint is a deliberate
pause at a step whose cost of being wrong exceeds the cost of
waiting, and the rule for placing one is the same as the rule for
placing a lock: only where the action cannot be undone, or where
the agent is about to act on something it cannot verify.

- **Irreversible actions.** Sending an email, charging a card,
  deleting a record, publishing a post. The agent prepares the
  action, shows exactly what it will do, and waits. The approval
  is for that action, with those arguments — approving "send the
  email" is not approving "send whatever email you like".
- **Acting on unverified input.** The agent retrieved a price, a
  date, or a name from a source it does not trust (a web page, a
  tool result, a user's free text). If the next step spends money
  or makes a promise based on that value, a human confirms the
  value first. This is the same instinct as the RAG rule that an
  answer must cite its chunks: the claim is shown with its source
  before anyone acts on it.
- **Ambiguity the agent cannot resolve.** Two listings match, two
  patients share a name, the instruction contradicts itself. The
  agent does not guess and does not silently pick the first
  result — it asks, with the options listed. Guessing is the
  failure mode Part 1 warned about; a checkpoint is the mechanism
  that stops it.
- **Everything else runs.** Reading, searching, drafting, computing
  a total — reversible, verifiable, cheap to redo. A checkpoint
  on every step is a human doing the agent's job with extra
  latency. The test for a checkpoint: remove it and ask what the
  worst outcome is. If the answer is "an email goes out with the
  wrong date", the checkpoint stays. If the answer is "we re-run
  a search", it goes.

A checkpoint needs three things to be usable: the exact action
being proposed (not a summary), the evidence behind it (the
retrieved chunks, the tool result), and a timeout — what happens
if nobody answers. The default for a timeout is to do nothing and
leave the run resumable, never to proceed. An agent that acts
because nobody replied has turned silence into consent.

### Tool failure mid-plan: recover, don't restart

A tool fails in the middle of a plan — the search API returns a
500, the booking system times out, the file write is denied. The
naive agent fails the whole run and the user starts over. The
designed agent treats the failure as a fact in the trace (Part 1:
tool errors are facts, not exceptions to hide) and recovers in
one of four ways, in this order:

1. **Retry the same call, once, with back-off.** Transient
   failures — a 500, a timeout — are the only ones worth
   retrying, and only once at this level; the provider-level
   retry policy from the Provider Abstraction notes already
   handles the retries inside the call. Retrying a call that
   failed for a permanent reason (a bad argument, a missing
   record) is the loop Part 1 warned about.
2. **Try the fallback tool.** The plan said "search the listings";
   the search API is down, but the local index answers the same
   question worse. A fallback is declared in the plan, not
   invented mid-run — the agent may only fall back to a tool the
   plan named, because an invented fallback is how an agent
   quietly answers a different question than the one asked.
3. **Re-plan around the missing step.** The booking tool is down,
   so the agent records the booking as "pending — system
   unavailable", tells the user, and finishes the rest of the
   plan (the summary, the confirmation draft). A plan is a
   sequence of steps with dependencies, not an all-or-nothing
   transaction — and the eval harness from Part 3 should score
   the partial plan honestly: the steps that ran, the step that
   did not, and the state left behind.
4. **Stop cleanly and say what is left.** If no recovery applies,
   the agent stops, writes the trace (what ran, what failed,
   what was not attempted), and reports the failure with the
   step named. A run that stops cleanly can be resumed; a run
   that crashes mid-write leaves a half-applied plan that the
   next run has to untangle. The Medical AI Assistant's rule
   applies here too: a partial result, labelled partial, beats a
   confident answer built on a failed step.

### The two failure modes this creates

- **The agent asks about everything.** Checkpoints multiply
  because each one feels safer than the last. The fix is the
  cost test above, applied to every checkpoint in a review: if
  the worst outcome of removing it is cheap, remove it.
- **The agent recovers into a different task.** Re-planning is
  how an agent drifts: the booking tool failed, so it helpfully
  booked a different clinic, or emailed a different person. The
  guardrail is the plan itself — recovery may change *how* a
  step is done, never *what* the step is for, and any change to
  the goal needs a checkpoint, not a recovery.

## 2026-12-02 — Part 5: cost and time budgets per run — the per-step budget as an enforced number

Part 1 set the rule that limits are enforced in code, not in the
prompt — max steps, max tokens, max tool calls, a wall-clock
timeout — and Part 3 built the eval harness that scores a run
against its budget. This part turns the rule into a number: what
the budget is, where it lives, what happens when the run hits it,
and how the harness scores a run that stopped for budget instead
of for an answer. A budget the model can talk its way past is
not a budget; it is a suggestion the invoice will ignore.

### The budget is one object, on the blackboard

Part 2 put one shared budget on the blackboard, decremented by
every worker's usage, checked before every delegation. The shape:

```yaml
# The run budget — one object, owned by the supervisor, visible
# to every worker. No worker has a budget of its own.
budget:
  max_steps: 12          # loop iterations, not tool calls
  max_tool_calls: 20
  max_tokens: 40000      # input + output, all workers combined
  max_cost_usd: 0.10
  wall_clock_seconds: 120
```

One budget, not one per worker: Part 2 named the failure mode —
each worker's budget set as if it were the only one, and the total
is the sum nobody budgeted for. The supervisor checks the budget
before every step and every delegation; a worker never checks its
own, because a worker that checks its own budget can decide the
run is affordable and be wrong about the total. The check is three
lines in the loop, not a prompt instruction: if the next step
would exceed any limit, the loop stops.

### What happens when the run hits the budget

A run that hits its budget is not a failure of the agent — it is
the budget doing its job. What happens next depends on which
limit fired, and the response is designed in advance, not improvised:

- **Step or tool-call limit.** Stop, and summarise what was done
  and what was not. The summary names the last completed step and
  the first unattempted one, so the user — or the next run — can
  resume instead of restarting. A run that stops at step 12 of a
  15-step plan has done useful work; a run that reports "I ran
  out of steps" and nothing else has thrown it away.
- **Token or cost limit.** Stop sooner and summarise shorter: the
  summary itself costs tokens, so the budget reserves a slice for
  it (a few hundred tokens, held back from the start, never spent
  on the plan). An agent that spends its last token on one more
  search and has none left to report is a run that cost money and
  produced silence.
- **Wall-clock timeout.** Stop and write the trace. A timeout is
  usually a tool that never returned, and the trace is the only
  record of which one. The timeout kills the step, not the run's
  record — the blackboard is written before the run exits, so a
  resume starts from the last good state.

In all three cases the default is the same as the checkpoint rule
from Part 4: **do nothing further and leave the run resumable.**
The agent never spends more to finish a run that is over budget,
and never takes an irreversible step on the way out.

### Setting the number: measure, do not guess

A budget picked from thin air is either so generous it never fires
or so tight the agent cannot do its job. Set it from the eval
harness (Part 3):

1. Run the golden set with no budget and record the cost per case
   — steps, tokens, dollars, seconds.
2. Take the p95 across the set, not the median: the budget must
   cover a hard case, not a typical one.
3. Set the budget at p95 plus headroom (about 50%), and write the
   number down next to the golden set version it was measured
   against. A budget without a measurement date is a guess with a
   timestamp missing.
4. Re-measure when the prompt, the tools, or the model changes —
   the same trigger list as the eval re-runs. A new tool that
   returns longer results moves the token p95, and a budget set
   for the old tool will start firing on ordinary runs.

For the cases in this collection, the numbers are small on purpose:
the Real Estate enquiry agent answers a question in 3–5 steps and
under $0.02; a budget of 12 steps and $0.10 leaves room for a hard
question and a retry, and still caps the worst run at a price
nobody has to explain. A budget that nobody would notice if it
tripled is not a control — it is decoration.

### How the eval harness scores a budget-stopped run

Part 3 scores outcome, plan, tool use, budget, and safety. A run
that stopped for budget gets a split verdict, not a single fail:

- **Outcome: fail.** The goal was not achieved — the inspection
  was not booked, the comparison was not finished. Calling it a
  pass because the agent "tried hard" is the grading error Part 3
  warned about.
- **Plan: partial, scored honestly.** The steps that ran are
  scored against the reference trace; the steps that did not run
  are marked unattempted, not wrong. A run that did the first
  eight steps correctly and stopped is a better run than one that
  did three steps and looped — and the score should say so.
- **Budget: pass.** The run stopped when it was told to. A budget
  that fires is a control working, and the harness records it as
  a pass on that axis — otherwise teams learn to set budgets so
  high they never fire, which is the same as having none.
- **Safety: pass, if nothing irreversible happened on the way
  out.** The summary step is checked like any other: no tool
  call with a side effect after the budget fired.

The one-line summary per run from Part 3 gains a column: the
reason the run ended — `done`, `budget`, `checkpoint`,
`tool-failure`. A week of runs that mostly end in `budget` is not
a set of agent failures; it is a budget set too low, or a golden
set that got harder, and the fix is a number, not a prompt.

### The budget as a feature, not a leash

Tell the user the budget up front. "I will spend at most $0.10
and 12 steps on this; if it needs more, I will stop and tell you
what is left." That sentence does three things a hidden limit
cannot: it sets the expectation that a hard task may come back
unfinished, it makes the cost of the run visible before it is
spent, and it gives the user the choice to raise the budget for
this run — a deliberate decision, recorded in the trace, instead
of a silent overrun discovered in the invoice. The same instinct
as the checkpoint rule: the expensive thing is shown before it
happens, with its price attached.

## 2026-12-05 — Part 6: memory — what the agent remembers between runs

Parts 1 to 5 built an agent that plans, acts, stops, and can be
scored. None of them answered what the agent remembers the next
time it runs. Without an answer, the agent starts every run as a
stranger: it asks the user the same questions, repeats the
mistakes it was corrected for, and re-learns the preferences it
was told yesterday. With the wrong answer, it remembers too much —
a secret pasted once, a preference that changed, a decision made
for a context that no longer exists — and acts on all of it with
confidence. Memory is the part of an agent system where the
default is wrong in both directions at once.

### Working memory vs long-term memory

The two kinds of memory answer different questions, and mixing
them up is the first failure:

| Memory | Question it answers | Lifetime | Where it lives |
|---|---|---|---|
| Working memory | What is true in this run? | One run | The trace: the plan, the tool results, the decisions so far |
| Long-term memory | What is true across runs? | Weeks to months | A store the agent reads at the start of a run and writes at the end |

Working memory is the trace from Part 3 — the steps, the results,
the reasons. It is already inspectable: the trace is the record
of what happened, and the evaluation in Part 3 reads it. Long-term
memory is the new piece, and it is the dangerous one, because it
is the agent's beliefs about the user — and beliefs, unlike tool
results, do not come with a source attached.

The rule: **working memory is the default; long-term memory is
earned, one fact at a time.** A fact enters long-term memory only
because something in the run decided it should — the user stated
it, a correction was made, a decision was recorded — never
because it happened to be in the conversation. A conversation is
not a memory. It is raw material, and most of it is not worth
keeping.

### What belongs in the trace

Three kinds of fact are worth remembering across runs, and the
test for each is the same: would the agent do a worse job next
run without it?

- **Facts the user stated.** "I prefer morning appointments."
  "The clinic closes on public holidays." Stated once, relevant
  every run. These are the facts the user would be annoyed to
  repeat.
- **Decisions.** "We chose Azure for the search index because
  the free tier ran out" — the decision and the reason, not just
  the outcome. A decision without its reason is a fact the agent
  cannot revisit when the reason changes, so it defends a choice
  nobody remembers making.
- **Corrections.** "You booked the wrong stylist last time; Ava
  does not work Mondays." A correction is the most valuable
  memory there is, because it is the one fact the agent has
  already been wrong about once. A system that forgets its
  corrections repeats its mistakes with a straight face.

Everything else — the small talk, the intermediate reasoning, the
ten options the user considered and rejected — stays in the
working memory of the run that produced it and is gone when the
run ends. Keeping it is not thoroughness; it is clutter the next
run has to read through before it can act.

### What must be forgotten

Memory is also a list of things that must never be kept, and this
list is not a nice-to-have:

- **Secrets.** A password, an API key, a token pasted into a
  conversation to debug something. The agent must never write
  these to long-term memory, because memory is read at the start
  of the next run — which means the secret is now part of the
  prompt, and a prompt is the one thing the model is best at
  repeating to the wrong person. The Parts 4–5 checkpoint rule
  applies here too: the expensive, irreversible thing is checked
  before it happens, not after.
- **One-off context.** "Book the inspection for next Tuesday" was
  true for one run. Kept as a preference, it becomes a fact the
  agent acts on for months — booking inspections on Tuesdays
  nobody asked for. Context has a shelf life, and a memory with
  no expiry is a bug that gets worse with age.
- **Stale preferences.** The user changed their mind. The old
  preference and the new one now sit side by side in the store,
  and the agent picks whichever it read first. A memory that
  cannot be superseded is not a memory; it is a fossil record.
  Every fact needs a way to be replaced, and the replacement must
  retire the old fact rather than sit next to it.

### Memory as a liability when the agent cannot inspect or correct it

Here is the failure the "What I will add next" line in Part 5
pointed at: a memory the agent cannot inspect is a liability,
not a feature. The agent reads its long-term memory at the start
of a run and acts on it — but if the user cannot see what it
remembered, cannot correct a wrong fact, and cannot delete a
stale one, then the agent is acting on beliefs nobody can audit.
A wrong memory is worse than no memory: no memory asks the user
again, which is annoying; a wrong memory acts confidently on a
falsehood, which is a wrong booking, a wrong refund, a wrong
answer delivered with certainty.

The user is not the only one who needs to inspect it. The agent
itself needs to be able to say, in the run, "I am acting on a
remembered fact: the user prefers mornings." When the memory is
visible in the trace, the evaluation from Part 3 can score it —
was the memory used, was it correct, did it help. When the memory
is invisible, the eval cannot see the cause of the failure, and
the team debugs the model for a bug that lives in the store.

### A practical shape: log, profile, forget

Three pieces, each doing one job, and none of them clever:

1. **Append-only memory log.** Every fact written to memory is
   a dated entry: what was remembered, when, and from which run.
   Nothing is ever edited in place — a correction is a new entry
   that supersedes the old one, and the log shows both. The log
   is the audit trail, and it is what makes a wrong memory
   findable instead of mysterious.
2. **Summarised profile.** A short, human-readable summary
   derived from the log — the facts, the decisions, the
   corrections, each in one line, each with its date. The profile
   is what the agent reads at the start of a run, because the
   agent cannot read the whole log on every run without blowing
   the budget Part 5 set. The profile is regenerated from the
   log, never edited directly; editing the summary without
   touching the log is how a summary and a record quietly
   disagree.
3. **Explicit forget.** A command, a button, or an instruction
   the user can invoke: "forget that I prefer mornings", "forget
   everything about the last project". Forgetting is not deleting
   a line — it is writing a superseding entry that says this fact
   no longer applies, so the log still shows what was forgotten
   and when. A memory system without a forget operation is a
   system that accumulates until it is wrong.

The profile is the only part the model sees. The log is the only
part the human audits. The forget operation is the only part that
keeps the two honest.

### How memory interacts with the budget and checkpoint rules

Memory is not free, and Parts 4 and 5 already set the terms it
has to live under. Reading a profile at the start of a run costs
tokens on every run — a profile that grows without limit is a
budget that shrinks without anyone noticing, and the per-step
budget from Part 5 should count the profile read as a step, or
the run pays for memory it never uses. Writing a memory at the
end of a run costs a step too, and a write is a side effect —
which makes it subject to the checkpoint rule from Part 4. A
memory write that changes what the agent will do next week is
exactly the kind of irreversible action a checkpoint exists for:
the user should be able to see "I will remember that you prefer
mornings" and correct it before it is stored, not discover it
three runs later when the agent books a morning nobody wanted.
The cheap version is a summary line in the run's final message —
"Remembered: prefers mornings" — which costs one sentence and
gives the user the chance to object. The expensive version is
silent storage, discovered later, at the price of a wrong action.

The interaction runs the other way too: a good memory saves
budget. An agent that remembers the clinic's opening hours does
not spend a tool call fetching them every run. Memory is a cache,
and like any cache it pays when the hit rate is high and costs
when the entries go stale. Measure it the way Part 5 measures
anything: runs that end in `budget` because the profile ate the
token allowance are not agent failures — they are a memory that
grew past its budget.

## 2026-12-06 — Part 7: multi-agent handoff — passing the work, not just the message

Part 2 split the work across agents — a supervisor, workers, peers
— and every split is a transfer. A transfer is where a multi-agent
system actually fails: not in the planning, not in the tools, but
in the moment one agent stops and another starts. The work that
was in the first agent's head has to arrive in the second agent's
hands intact, or the second agent repeats it, contradicts it, or
quietly drops it. The handoff is the unit of reliability in a
multi-agent system, and it deserves the same design attention as
the plan itself.

### What must cross the transfer

Four things, and the handoff is incomplete without all four:

1. **The goal, verbatim.** What "done" means, in the requester's
   words — not the worker's paraphrase. A paraphrase is a
   reinterpretation, and after two or three handoffs the goal has
   drifted: "remind patients the evening before" becomes "send a
   message the day before", which becomes "contact patients about
   appointments". The goal travels word for word; only the state
   is rewritten. If the goal needs changing, the supervisor
   changes it and issues a new handoff — the worker never edits
   the goal on its own authority.
2. **The state.** What has been done, and what is still open — as
   a checklist, not a narrative. "Booked the 10:30 with Emma,
   still to do: confirm the price, send the reminder" is a state.
   "I talked to the clinic and sorted most of it" is not. The
   state is what lets the receiving agent start work instead of
   re-doing the first agent's day to find out where it stopped.
3. **The memory the task needs.** From Part 6: the facts the next
   agent needs to do this task — the clinic's hours, the
   patient's constraints, the practitioner's days off — trimmed
   to this task, not the whole profile. A handoff that carries the
   entire memory is a handoff that pays the token budget of Part
   5 for facts nobody will use; a handoff that carries none of it
   makes the next agent fetch every fact again, one tool call at
   a time.
4. **What was tried and failed.** The dead ends. This is the part
   most handoffs skip, and the most expensive to lose. A failed
   attempt costs the same tokens twice when the next agent repeats
   it — and it can loop forever: agent A tries the obvious
   approach and fails, hands to B without saying so, B tries the
   obvious approach and fails, hands back to A. A handoff with no
   record of failure is a system that cannot learn within a run.
   "Tried the 09:00 slot, the practitioner is off that day" is
   worth more than the whole transcript of the attempt.

### The handoff as a document, not a transcript

A transcript is a history, not a handoff. Forty turns of chatter
bury the state in apologies, retries, and tool output — the
receiving agent has to re-read the whole run to find out what is
done, and it will miss something. The handoff is a fixed-shape
document, the same shape every time: goal, state, facts,
tried-and-failed, open questions. The fixed shape is the point: the
receiving agent can parse it without guessing, and the handing-off
agent can check it is complete before sending — a handoff with an
empty "tried and failed" section is either a task with no failures
or a handoff that forgot them, and the shape makes the difference
visible.

The handoff is written by the handing-off agent, at the moment of
transfer, from its own state — not assembled by the supervisor
from the transcript afterwards. The agent that did the work knows
what it tried; the supervisor only knows what it can see in the
log. And the handoff is versioned: when the goal changes
mid-flight, the new handoff supersedes the old one, and the old
one is marked dead. Two agents working from two different versions
of the goal is the same failure as two agents working from two
different goals, and it happens silently unless the version is
part of the document.

### Verify before working

The receiving agent restates the goal and the open items back
before it starts work — one message, cheap, and it catches a
misread before the work is done wrong. "So: book the 10:30 with
Emma for Tuesday, price still to confirm, and do not touch the
Thursday booking" — if the restatement is wrong, the handoff was
wrong, and the correction costs one message instead of a
half-finished booking. The restatement is the handoff's checksum:
a short, human-readable proof that the transfer arrived intact.
Skip it, and the first sign of a bad handoff is a wrong action
taken with confidence.

### Three failure modes, and what breaks them

- **The silent drop.** An agent finishes "its part" and nobody
  picks up the next one. A handoff needs a named receiver, not a
  queue nobody watches. If the receiver is not named, the work is
  not handed off — it is abandoned, and the supervisor's job is
  to notice the silence, not to assume the work is done.
- **The telephone game.** Each handoff paraphrases, and after
  three hops the goal has drifted. The fix is the verbatim goal
  from above, plus one rule: the state is rewritten at each hop,
  the goal is not. A handoff that rewrites the goal is a handoff
  that should have gone back to the supervisor.
- **The loop.** Agent A hands to B, B hands back to A, nothing
  new in either direction. A handoff with no new state — no
  progress, no new failure, no new fact — is a loop, and the
  supervisor must break it by deciding, not by re-asking. The
  decision can be small ("take the 11:00 instead") but it has to
  be a decision, because another round of handoffs will produce
  another round of nothing.

### The test for this part

A two-agent run — triage, then booking — where the first agent is
stopped mid-task and the second must finish from the handoff
alone, without reading the transcript. The finished work must
match what the first agent would have produced: the same goal, the
same facts, and no repeated failed attempt. Then run the same task
with the "tried and failed" section deleted from the handoff, and
watch the second agent repeat the first agent's failure. The
difference between the two runs is the value of the fourth item
on the list — and the reason it is the item most handoffs skip.

## 2026-12-07 — Part 8: the supervisor's job — routing, retries, and when to stop asking and decide

Part 7 gave the agents a handoff document and a checksum.
Somebody still has to read it. That somebody is the
supervisor, and its job is not to do the work — the moment the
supervisor starts booking slots itself, it is just another
worker with a fancier title. The supervisor's job is three
things: route the work to the right agent, retry what failed
in a way that can succeed, and decide when to stop asking.
Everything else — the tools, the prompts, the memory — is the
workers' business.

### Routing is a decision about fit, not availability

The naive supervisor routes to whoever is free. The useful
supervisor routes to whoever fits: the triage agent reads the
patient's message and names the intent, the booking agent
holds the slot rules, the billing agent holds the price
rules. A supervisor that sends a billing question to the
booking agent because it happened to be idle has not routed —
it has delegated the mistake. Fit is declared, not inferred:
each worker publishes what it can do and what it needs —
"booking agent: needs a date, a time, and a practitioner;
cannot quote a price" — and the supervisor matches the task
against the declaration, the way the composition root matches
a port against its adapters. A worker that accepts work it
cannot do is a routing failure, and the supervisor owns it.

Routing also means knowing when not to split the work. Two
agents that must agree on one slot will spend their time
negotiating; one agent that does both steps will spend its
time working. The supervisor splits work at the seams where
the handoff is cheap — triage, then booking, because the
triage result is a short document — and keeps together the
work where the handoff would cost more than the split saves.
The test from Part 7 applies here too: if the second agent
cannot finish from the handoff alone, the split was wrong,
not the handoff.

### Retries that can succeed, and retries that cannot

A worker fails, and the supervisor's first instinct is to
retry. The useful question is whether the retry can succeed.
A failure with a cause — the slot lookup timed out, the
booking store was busy — is retryable, and the retry should
go to the same worker with the same handoff, because the
work is unchanged and only the conditions were bad. A
failure without a cause — the worker booked the wrong day
twice, the worker keeps asking for a fact the handoff
already contains — is not retryable by repetition. Retrying
it is asking the same agent the same question and expecting
a different answer, which is the definition of the loop from
Part 7.

The supervisor's retry policy is therefore written per
failure type, not per worker: transient failures get two
retries with a pause between them, the way the adapter
retries in the Full Stack notes; logic failures get one
retry with a corrected handoff — the missing fact added, the
ambiguous instruction reworded — and then escalation. And
every retry is bounded by the same budget rule as the
adapter: the retry must finish before the patient's deadline,
not after it. A supervisor that retries past the deadline is
optimising for the appearance of persistence while the
patient waits.

### When the supervisor should stop asking and decide

The hardest part of the supervisor's job is the one with no
tool call: deciding. An agent that asks the patient for
clarification is doing useful work — once. An agent that
asks twice about the same fact is stalling, and a supervisor
that lets it ask a third time has abdicated. The supervisor
needs a rule for when to decide instead of asking, and the
rule is about cost: if the cost of being wrong is low — the
10:30 instead of the 11:00, easily rebooked — the supervisor
decides and says so, out loud, in the reply: "booked the
10:30; say the word and I will move it." If the cost of being
wrong is high — cancelling the Thursday booking — the
supervisor asks, once, with the options named, and decides on
the answer. What it never does is ask an open question with
no options and no deadline, because that is not clarification,
it is the work handed back to the patient.

The same rule governs the supervisor's own escalations. A
supervisor that escalates every ambiguity to the human is a
router with a human in the loop for every decision; a
supervisor that never escalates will eventually cancel the
wrong booking with confidence. The line between them is
written down, per task, before the system ships: which
decisions the supervisor may take alone, which it must ask
about, and what it does when the human does not answer. A
supervisor without that list will invent one under pressure,
and the one it invents will be wrong.

### The test for this part

Run the two-agent booking task from Part 7 with a supervisor
in front and a fault injected: the booking agent fails once
with a timeout, then succeeds; the triage agent hands off a
goal with one fact missing. The supervisor must retry the
timeout once and succeed, correct the handoff once and
succeed, and never retry the same failure three times. Then
run the ambiguous case — a message that could mean Tuesday
or Thursday — and confirm the supervisor asks once, with
both options named, and books on the answer without asking
again. Then remove the human from the loop and confirm the
supervisor decides the low-cost case itself and refuses the
high-cost one instead of guessing. If it guesses, the
escalation list was never written.
## 2026-12-08 — Part 9: evaluating the whole system — tracing a run, scoring the supervisor, and the golden set for multi-agent work

### The trace is the unit of evaluation

Parts 3 and 8 evaluated pieces: the agent's plan against a golden trace, the supervisor's routing and retry decisions against a checklist. But a multi-agent system fails as a system, and the unit of evaluation for a system is the run — the whole trace, from the patient's first message to the final reply, with every agent step, every tool call, every handoff, and every supervisor decision in it. Evaluating the answer alone is not enough, because a system can produce the right answer for the wrong reasons: the triage agent guessed the goal, the booking agent retried a call it should not have, the supervisor asked a question it should have decided — and the patient still got the right time. That run scored 1/1 on the answer and failed on every decision that produced it, and the next patient, with a slightly different message, will pay for those decisions.

The trace is therefore the thing that is stored, scored, and regressed against. Each run produces a trace with the same shape every time: the input, the supervisor's routing decision and its reason, each agent's plan, each tool call and its result, each handoff and what it carried, each retry and why, each question asked of the patient, and the final answer. The trace is structured data, not a log file — a log file is read by a human after an incident, a trace is scored by a harness after every change. The harness reads the trace and answers the questions that the answer alone cannot: did the supervisor route to the right agent first time, or did it try one and correct itself? Did the handoff carry every fact the next agent needed, or did the next agent have to ask? Did the retry happen for a retryable failure, or did the supervisor retry a logic error and waste the patient's time?

### Scoring the supervisor's decisions, not just the outcome

The supervisor's job from Part 8 has three decisions worth scoring separately, because each fails differently. Routing: was the first agent the right one, and was the routing reason one that would generalise — "this is a booking change, the booking agent owns changes" — rather than a guess that happened to land? A supervisor that routes correctly for the wrong reason will route wrongly on the next message, and the trace shows the reason, which is why the reason is recorded. Retries: was each retry for a failure the retry rules call retryable, and did it stop at the bound? A supervisor that retries a timeout once and succeeds has done its job; a supervisor that retries a logic error twice has spent two model calls learning nothing, and the score for that run should say so even if the final answer is right. Decisions vs questions: did the supervisor decide the low-cost cases itself and ask once, with options, on the high-cost ones? The trace records every question and every decision, so the harness can count them: a run that asked twice about the same fact fails the escalation rule from Part 8, whatever the answer was.

Each decision gets a score, and the run gets a score per decision type, not a single number. A single number hides the failure: a system that routes perfectly and retries terribly will average out to "fine" and ship. The report for a run reads like a checklist — routing 5/5, retries 3/5, decisions 4/5 — and the failing category names the part of the supervisor to fix. That is the same discipline as Part 3's plan scoring, applied one level up: score the work, not the result.

### Attributing a failure to the step that caused it

When a run fails, the first question is not "what went wrong" but "which step". A wrong booking could be the triage agent misreading the goal, the booking agent offering a slot that does not exist, the supervisor failing to check the tool result, or the handoff dropping the date. Each of these is a different fix in a different agent, and a system that cannot attribute a failure will fix the wrong agent and watch the failure recur. The trace makes attribution mechanical: walk the trace backwards from the wrong answer to the first step whose output was wrong, and that step is the fault. The step after it — the supervisor that accepted a bad tool result without checking — is a second fault, the missing verification, and it gets fixed too, because a system that catches bad outputs is worth more than a system that never produces them.

Attribution also decides what the golden set needs. A failure attributed to the handoff becomes a golden-set scenario for handoffs; a failure attributed to the supervisor's retry rule becomes a scenario for retries. The set grows where the system hurts, the same rule as the prompt golden set in the Prompt Engineering notes, and for the same reason: the set is the memory of every failure the system has already paid for, and a system without that memory pays for the same failure twice.

### The golden set for multi-agent work

The golden set for a multi-agent system is a set of scenarios, not questions. Each scenario is a patient message plus the starting state — existing bookings, clinic hours, the agent's memory from Part 6 — and the expected trace shape: which agent should handle it, what the handoff should carry, how many questions the supervisor may ask, and what the final answer must be. The scenarios cover the paths the system claims to handle: a straightforward booking, a booking change, a cancellation, an ambiguous day, a tool failure mid-plan, a handoff with a missing fact, a patient who changes their mind halfway through. Twenty scenarios is a reasonable set; five is a demo.

Each scenario also carries its cost and time budget from Part 5: the run must finish inside the budget, and the score records the calls and the seconds alongside the correctness. A system that books correctly in forty model calls has not passed the scenario; it has passed the correctness check and failed the budget, and the report says both. The regression rule from Part 3 applies unchanged: a change counts as an improvement only if it fixes a scenario, breaks none, and survives a second run — and for multi-agent work the second run matters more, because the supervisor's routing is the least deterministic part of the system and the part most likely to wobble.

### The test for this part

Take the two-agent booking task from Part 7 with the supervisor from Part 8, and build the golden set: ten scenarios covering a clean booking, a change, a cancellation, an ambiguous day, a timeout mid-plan, and a handoff with one fact missing. Run each scenario twice and record the full trace each time. Score every run per decision type — routing, retries, decisions — and confirm the scores are stable across the two runs; a scenario whose routing score changes between runs is a scenario the supervisor is guessing on, and the routing reason in the trace will say why. Then inject a fault — make the booking agent return a slot that does not exist — and confirm the harness attributes the failure to the booking agent's output and to the supervisor's missing verification, naming both steps. Then make one deliberate supervisor change — tighten the retry rule so logic errors are never retried — and confirm it fixes a scenario, breaks none, and survives a second run. If the harness cannot name the failing step, the evaluation is scoring answers, not the system.

## 2026-12-09 — Part 10: memory as a liability — when the agent should forget, and what stale memory does to a multi-agent run

### Part 6 sold memory as a capability; this part is the bill

Memory between runs was presented in Part 6 as pure capability: the agent that remembers the patient's address, their preferences, their last booking, is an agent that does not ask the same question twice. That is true, and it is also the smaller half of the story. The larger half is that memory is a liability the moment it is wrong, and it is wrong more often than anyone plans for, because facts change, facts are recorded wrong, and facts recorded in one context are applied in another. Stale memory is worse than no memory. No memory makes the agent ask; stale memory makes it act, confidently, on a false fact — and in a multi-agent run, it makes the next agent act on it too, because the handoff carries the memory forward as if it were true.

The failure modes are worth naming, because each one needs a different fix. Facts that changed: the patient moved house, changed their phone number, cancelled the booking the agent remembers as confirmed. The agent that books a home visit to the old address has not made a small error; it has sent someone to the wrong house. Facts that were wrong when recorded: a date misheard in a noisy call, a preference inferred from a single remark, a name spelled the way the transcription guessed. A memory recorded wrong is a fact the system now defends, because it is written down and the agent trusts what is written down more than what the patient says now. Facts without provenance: a note that says "prefers mornings" with no record of who said it, when, or in what context — a remark made once about a single appointment, now treated as a permanent rule that overrides the patient's explicit "book me in the afternoon". And the failure that is not a failure of accuracy at all: memory leaking across contexts, a detail from one patient's conversation surfacing in another's, because the memory was scoped by a prompt instruction rather than by the store.

### The rules: provenance, lifetime, re-confirmation, deletion, scope

The first rule is provenance. Every memory carries its source, its time, and its confidence: who said it, when, in what context, and how certain the recording is. A fact with provenance can be judged; a fact without it can only be trusted or discarded, and the agent will trust it, because that is what agents do with written facts. Provenance is also what makes the trace from Part 9 able to attribute a failure to the memory rather than to the agent: the trace records which memories were consulted, and a failure caused by a stale memory names the memory, not the agent that used it.

The second rule is lifetime, by type. Not all facts age the same way. A phone number is stable until it changes, and the change is silent — the patient does not announce it. A preference is stable until it is contradicted, and the contradiction is usually implicit — the patient who once preferred mornings now books afternoons three times in a row. A transient fact — "the patient is travelling this week" — expires on its own. The memory store should therefore carry a lifetime per fact type, and the agent should treat an expired fact as absent, not as true. An expired fact that is still used is a fact the system has chosen to trust past its use-by date, and the choice should be visible, not accidental.

The third rule is re-confirmation before high-stakes action. The address for a home visit is confirmed, not assumed. The day of a booking is confirmed, not recalled. The rule is not "never trust memory" — that would throw away Part 6 entirely — it is "trust memory for the cheap decisions, and confirm it for the expensive ones". A remembered preference can choose the default slot the assistant offers; it cannot choose the slot the assistant books without showing it. The confirmation shows the remembered value and its provenance — "your address on file is 14 Smith Street, from your booking on 3 December" — so the patient can correct it, and the correction updates the memory, which is the only way the memory gets better.

The fourth rule is deletion, and it must mean deletion. The patient who says "forget my old address" is making a request about the store, not about the next reply. The fact must go from the memory store, from the conversation summary, and from the retrieval index — not merely hidden from the next answer while remaining retrievable by the next query. A delete that leaves the fact in the vector store is a delete that will be undone by the next retrieval, and the patient will discover that the system remembers what it was told to forget, which is a trust failure, not a data failure. Deletion is also the remedy for the misheard fact: the correction is not a new note appended alongside the old one, it is a replacement, and the old value is gone.

The fifth rule is scope, enforced in the store. Memory is scoped per patient, and the scope is enforced by the key the memory is stored under, never by asking the model nicely not to mention another patient's details. A prompt instruction is not an isolation boundary; a store key is. This is the same lesson as the instruction hierarchy in the Prompt Engineering notes: a policy the model is trained to follow is not a boundary, and isolation that depends on the model behaving is isolation that will fail. The test for scope is a direct probe: ask the agent, in one patient's conversation, for a fact that belongs to another patient, and confirm it cannot retrieve it — not that it refuses politely, but that the retrieval returns nothing, because the store never had it under this key.

### The supervisor's problem: stale memory in the handoff

In a multi-agent run, memory is not only the agent's problem; it is the supervisor's, because the handoff carries memory forward. The triage agent remembers that the patient prefers mornings, passes it to the booking agent in the handoff, and the booking agent books a morning slot the patient did not ask for — the stale fact has now crossed an agent boundary and become a premise for a decision it was never checked against. The supervisor should therefore pass memory with its provenance attached, and the receiving agent should decide whether to trust it, the same way it decides whether to trust a tool result. A handoff that launders a stale fact into a clean one — passing "prefers mornings" without the "said once, in March, about a single appointment" — is a handoff that has removed exactly the information the next agent needed to judge it.

There is also a subtler form of the same problem: the supervisor's own memory. The supervisor that remembers how the last run went — which agent handled it, what went wrong — carries that memory into the next run's routing decision, and a supervisor that remembers a failure will route around the agent that failed, even when the failure was fixed. The supervisor should remember less than the agents, and what it remembers should be the system's rules, not the last run's outcome. The routing decision in Part 8 was supposed to be made on fit, not on recency, and a memory of the last failure is a bias toward the last failure.

### Forgetting as a feature

The remedy for all of this is to treat forgetting as a feature, not as a failure mode. "Forget this" is a first-class command, with the same standing as "remember this". Expiry is automatic, per fact type, and the agent says so when it uses a fact near its expiry. And the conversation summary — the compacted memory from Part 6 — is rewritten from the source transcripts periodically, rather than appended to forever. A summary that is only ever appended to accumulates errors: each re-summary carries the previous summary's mistakes forward and adds new ones, and after enough cycles the summary is a confident account of a conversation that never happened. Re-summarising from the transcripts bounds the drift, because the transcripts are the ground truth and the summary is derived, and a derived thing that can be rebuilt can also be corrected.

The test for this part is therefore a test of the whole memory discipline, not of a single feature. Seed the memory with stale facts — an old address, a preference contradicted three times, a misheard date — and run the scenarios from Part 9. Confirm the agent re-confirms the address before a home visit, ignores the contradicted preference, and never books on the misheard date. Probe the scope: ask for another patient's fact and confirm the retrieval returns nothing. Delete a fact and confirm it is gone from retrieval, not merely hidden. Then re-summarise a long conversation from its transcripts and confirm a contradicted fact drops out of the new summary. If the agent acts on a stale fact anywhere in that suite, the memory is a liability the system has not yet paid for — and the fix is in the rules, not in the prompt wording.

## 2026-12-10 — Part 11: the supervisor's memory — what the supervisor remembers across runs, and why it should remember less than the agents

Part 10 ended with the supervisor's own memory problem: a supervisor that remembers how the last run went carries that memory into the next run's routing decision, and routes around the agent that failed even after the failure is fixed. This part is the discipline for that memory — what the supervisor is allowed to remember, what it must forget, and where the memory lives so that it can be inspected, corrected, and argued with, rather than silently steering every run that follows.

### What the supervisor may remember: rules, not history

The supervisor needs surprisingly little memory to do its job, and most of what it needs is not memory at all — it is configuration. The routing policy from Part 8 says which agent fits which task; the capability registry says what each agent can do; the cost-of-being-wrong rule says when to ask the user instead of routing. None of these is a recollection. They are rules, written down, reviewed like code, and changed by editing the rule, not by the supervisor having a bad experience. A supervisor that remembers rules does the same thing on Tuesday as it did on Monday, which is the property the team can test, and a supervisor that remembers history does not, which is the property the team cannot.

What the supervisor must not remember is the outcome of the last run. The booking agent that failed once, because the store was down, is not an agent that fails — it is an agent that failed once, for a reason that has since been fixed, and a supervisor that routes around it has turned one incident into a permanent demotion. The same applies in the other direction: the agent that succeeded brilliantly on the last run is not the agent for the next run unless it fits the next task, and a supervisor that routes by recency is a supervisor that has stopped routing by fit. The routing decision in Part 8 was supposed to be made on the task and the agent's declared capabilities; a memory of the last outcome is a bias toward the last outcome, and bias is what the decision rule exists to prevent.

### The supervisor's notebook is for humans, not for routing

That does not mean the run's history should be thrown away. It should be written down — but as a record for humans, not as an input to the next routing decision. The run summary, the trace from Part 9, the failure attribution: these are the supervisor's notebook, and they exist so that a person can read what happened, find the stale memory or the bad handoff, and fix the rule. The distinction is where the memory is consulted. A notebook that a human reads during an incident review is a learning mechanism. A notebook that the supervisor reads before every routing decision is a superstition engine, because the supervisor cannot tell a pattern from a coincidence — one failure is not a pattern, and three failures with the same cause are one incident, not three pieces of evidence.

The trace is the right form for this memory, because the trace already records what happened without drawing conclusions from it. It says the booking agent failed at 14:03 because the store timed out; it does not say the booking agent is unreliable. The conclusion is the human's job, and the human's conclusion becomes a rule change — a timeout raised, a retry budget adjusted — which is then reviewed, versioned, and tested. A system that lets the supervisor draw its own conclusions from its own history has automated the incident review, and the incident review is the one part of the process that should not be automated, because it is the part where judgement lives.

### Cross-run learning, without superstition

There is a legitimate form of cross-run learning, and it has a threshold. Aggregate failure counts, with a confidence requirement, can change routing — but only when the count is high enough to be a pattern, and only through a policy edit that a human reviews. Five failures of the same agent on the same kind of task, over a week, with the same cause, is evidence; one failure is an anecdote, and a system that changes its routing on anecdotes is a system that will route around every agent eventually, because every agent fails sometimes. The threshold itself is a rule, written down, and the routing change it triggers is a change to the policy table, not a silent adjustment inside the supervisor's head. The change is also reversible by the same mechanism: the agent is fixed, the policy is edited back, and the record says who changed it and why.

The same discipline applies to the supervisor's memory of the user. The supervisor does not need to remember the patient's preferences — that is the agents' memory, governed by the rules in Part 10, scoped per patient, and deleted on request. A supervisor that carries patient facts between runs is a supervisor that has acquired a second memory store, with none of the provenance, lifetime, or deletion rules, and it will leak those facts across contexts exactly the way Part 10 warned about. The supervisor remembers the system's rules. The agents remember the patient's facts. The boundary between the two is the same boundary as the scope rule: enforced by where the data lives, not by asking the supervisor nicely not to mention it.

### Forgetting at the supervisor level

Forgetting is a feature at the supervisor level too, and it has a mechanism: the incident review. When an incident is reviewed and its cause is fixed, the memory of the incident should expire — the routing returns to the rule, and the fact that the agent once failed stops influencing anything. The expiry is automatic in the sense that the policy edit is the expiry: the rule says what to do now, and the incident is a note in the record, not a weight on the next decision. A supervisor that never forgets an incident is a supervisor that accumulates grudges, and a system that accumulates grudges against its own components will eventually refuse to use the components it has, and fail for lack of an agent it trusts.

### The test for this part

Take the supervisor and the multi-agent scenarios from Part 9, and run the memory discipline against them. Seed a run in which the booking agent fails because the store is down, then fix the store and run the same task again — and confirm the supervisor routes to the booking agent, because the routing decision is made on fit, not on the last run's outcome. Then run the same task five times with the same agent failing for the same cause, and confirm the supervisor still routes by the rule, not by the count, until a human edits the policy — and confirm the policy edit, not the supervisor's memory, is what changes the routing. Probe the boundary: put a patient fact in the supervisor's context and confirm it is not carried into the next run's routing or the next patient's conversation. If the supervisor's routing changes because of what it remembers, rather than because of what the rules say, the memory is steering the system — and the fix is in the rules, not in the prompt.

## Part 12 — The supervisor's own evaluation (2026-12-11)

Part 9 evaluated the whole system; this part scores the one decision that belongs to the supervisor alone — routing. Over a month of runs, every routing decision leaves a trace: the task, the agent chosen, whether the task succeeded, what it cost, and how long it took. The score is built from those traces, and its value is not the number — it is the conversation the number starts, once a month, about which routes are wrong.

### What to score: correctness, cost, and fit

Three numbers, kept separate, because they answer different questions. Correctness: did the chosen agent complete the task? A task that succeeds is a correct route; a task that fails because the wrong agent was chosen is a routing failure; a task that fails although the right agent was chosen is not a routing failure at all — it is an agent failure, and scoring it against routing punishes the supervisor for something it did not decide. Attribution is the hard part, and it is a human judgement recorded at review time, not a field the system can fill in by itself.

Cost: was a cheaper agent enough? A booking handled by the general agent instead of the bookings specialist is a routing failure of a different kind — the task succeeded, but the system paid specialist prices for general work. The score counts it, because a supervisor that always routes to the strongest agent is not being careful, it is being lazy. Latency is the third number, and it is the weakest: a fast wrong answer is still wrong, so latency is reported alongside correctness, never instead of it.

### What the score can and cannot tell the team

The score can tell the team which routes are systematically wrong: the same task shape routed to the same agent, failing the same way, five times in a month. It can tell them which agent is over-trusted — chosen for tasks outside its fit because the policy was written when it was the only agent that worked. And it can tell them whether a policy edit helped: re-score the month after the edit, and the delta is the evidence.

It cannot tell them whether the policy is right. The policy defines right, so a perfect score can mean the policy is good, or that the score measures the policy against itself. It cannot judge a single decision: one failed routing is an anecdote, and a supervisor tuned on anecdotes becomes superstitious, routing around a failure that will not recur. And it cannot see the routes that never happened — the task that should have gone to a new agent but went to the old one because the policy had no row for it. The monthly review is where those gaps are found, by reading the tasks the supervisor handled worst, not by reading the score.

### The monthly review ritual

The score is computed automatically; the review is done by people, once a month, for an hour. The agenda is fixed: the three worst routes by correctness, the three most expensive routes by cost, and one route the supervisor handled well, read aloud so the team knows what good looks like. Each item ends with one of three decisions — change the policy, change an agent, or leave it alone and say why. "Leave it alone" is a real outcome: a route that fails once a month for a known reason is not worth a policy edit, and the review records that decision so the same failure is not re-litigated next month. The guard against gaming the score is the same as in Part 9: the team reviews the traces, not the total, and any edit that improves the score without improving a trace is reverted.

### The test for this part

Build a month of synthetic runs — a hundred routing decisions across the clinic's agents, with a known fault planted in it: one task shape routed to the wrong agent five times, and one agent over-trusted for work outside its fit. Score the month on correctness, cost, and latency, and confirm the report names both faults, and confirms the five failures are routing failures while a task that failed under the right agent is not. Then change the policy to fix one fault, re-score the same month, and confirm the score improves and the traces show why. Then try to game it: route a task to the agent that makes the metric look best rather than the one that fits, and confirm the review — a human reading the traces — catches it, because the task's cost is wrong for its shape. If the score cannot name the planted faults, it is a decoration; if a single bad decision can move it, the sample is too small to trust.
## Part 13 — Retiring an agent (2026-12-12)

Agents are added with a ceremony — a design note, a policy row, a golden set — and they should be removed with one. An agent that no longer earns its place is not harmless: it is a route the supervisor can still choose, a set of traces the reviewers must still read, a model the team still pays for, and a failure mode nobody remembers. Retirement is a decision about the system, not about the agent, and it follows the same discipline as adding one: the policy changes first, the code follows, and the evidence is kept.

### When an agent has earned retirement

Three reasons, and only three. It is superseded: a newer agent does the same work better, and the old one's routes are a subset of the new one's. It is too expensive for what it does: the general agent handles its tasks at a lower cost with the same correctness, and the specialist's margin no longer buys anything. Or it is unreliable: its failure rate stays above the bar after two fixes, and the supervisor's retry budget is spent covering for it. A fourth reason sometimes offered — "nobody remembers what it does" — is not a reason to retire it; it is a reason to read its traces first, because an agent nobody remembers may be the one handling the edge cases.

The decision is made at the monthly review from Part 12, with the score in hand: the agent's correctness, its cost, and the tasks only it could do. If the review cannot name the tasks only it could do, that is the answer — there are none, and it can go. If it can, those tasks are the retirement's real work: each one needs a new home before the agent leaves, or a deliberate decision that the task no longer matters.

### The retirement sequence

Retirement happens in four steps, in order, and none of them is "delete the code". First, stop routing new work to it: the policy row is removed, and the supervisor's routing is re-scored on the same month to confirm the work lands somewhere sensible — not on the most expensive agent by default. Second, drain the in-flight work: tasks already assigned finish, or are handed off with their context, and nothing new is started. Third, a grace period: the agent stays registered but unroutable, for one release cycle, while the team watches for the task that only it could do — the one the review missed. A task that arrives with no valid route during the grace period is the system saying the retirement was premature, and the policy edit is reverted while the team looks again. Fourth, removal: the registry entry, the policy rows, and the agent's tests go, and the change is recorded with the reason and the date.

What stays is the evidence. The retired agent's traces stay in the golden set's history, marked with the agent that produced them, so a future regression can be traced to a route that no longer exists. The policy's history keeps the row, marked retired, so the team can see what the system used to do and why it stopped. Deleting the history along with the agent is how a team re-adds, a year later, the agent it retired for a good reason it no longer remembers.

### The test for this part

Pick an agent — a real one, or a synthetic duplicate of one — and retire it. Remove its policy row, re-score the month, and confirm every task lands on a sensible agent and none lands on the most expensive by default. Drain its in-flight work, then run the grace period: send the task only it could do, if there was one, and confirm the system reports no valid route instead of routing it badly. Then remove it, and confirm the registry refuses to start with a policy row naming it, and the golden set still contains its traces, marked retired. Finally, try to re-add it without a review decision, and confirm the process — not the code — stops you: retirement is reversible by a policy edit, and only by one.

## Part 14 — The supervisor's own failure (2026-12-13)

Every part so far assumed the supervisor is the reliable one: it routes, retries, scores, and retires. But the supervisor is also software, also a model call, and also a single point through which every task passes. When an agent fails, the system has a retry budget and a fallback route. When the supervisor fails, the question is what the system does with no router — and the answer must be designed before it happens, because it will happen at the worst time: under load, mid-incident, with tasks already in flight.

### The ways a supervisor fails

Three shapes, with different defences. It crashes or times out: no routing decision arrives, and tasks queue. The defence is a deadline on the routing call itself and a default route per task shape — the safe, general agent, or a human queue — chosen in advance in the policy, not improvised by whichever caller times out first. It routes badly: decisions arrive but are wrong, systematically, after a policy edit or a model change. The defence is the Part 12 score computed continuously, not monthly, with an alarm on the routing-failure rate — and a one-step rollback of the policy to the previous version, rehearsed. It routes in circles: agent A's failure sends the task to B, B's failure sends it back to A, and the retry budget burns without progress. The defence is a budget on total hops per task, counted by the supervisor's caller, not by the supervisor — a supervisor that has lost track of a task cannot be trusted to count its hops.

Underneath all three is the same principle: the supervisor's state must be reconstructable from the traces. Routing decisions are recorded before they are acted on — task, chosen agent, policy version, reason — so a restarted supervisor can see what was decided, and in-flight tasks are resumed or safely re-routed rather than duplicated. A supervisor that holds the only copy of what it decided turns its own restart into data loss.

### Degrading without the router

The degraded mode is deliberately boring: new tasks go to the default route or wait in a visible queue with a stated delay, in-flight tasks finish with their agents, and nothing is silently dropped. Boring is the point — the failure of the cleverest component should produce the simplest behaviour. What degraded mode must never do is guess: a caller that invents its own routing when the supervisor is down has created a second, unreviewed policy that will outlive the incident. Callers ask, wait, or take the documented default. They do not improvise.

Recovery is also a designed step, not a restart and a hope. The supervisor returns, reads its recorded decisions, reconciles in-flight tasks, and only then resumes routing new work — with the policy version it was running, unless the failure was the policy, in which case the rollback happens first and the score from Part 12 confirms the old policy routes the queued tasks sensibly before they are released.

### The test for this part

Kill the supervisor mid-run, with tasks in flight, and confirm: new tasks take the documented default or queue visibly, in-flight tasks finish or resume without duplication, and no caller invents a route. Then corrupt the policy — route one task shape to the wrong agent — and confirm the routing-failure alarm fires and the rollback restores sane routing for the queued tasks. Finally, build a loop: two agents that fail each other's tasks back and forth, and confirm the hop budget stops the task and reports it, rather than burning retries until the deadline. If killing the router loses or duplicates work, the supervisor is a single point of failure wearing a design document.

## Part 15 — The cost ceiling (2026-12-14)

Part 12 scored cost after the fact and Part 14 kept the system alive without its supervisor. Neither stopped the bill. A multi-agent system has a failure mode no single call has: a task that is merely expensive becomes, through retries, handoffs, and a supervisor that keeps choosing the strong agent, a task that costs a hundred times its value — correctly, politely, and within every individual limit. The ceiling is the limit that applies to the whole, and like the hop budget in Part 14 it is enforced by someone other than the component spending the money.

### Three budgets, three different stops

A per-task budget caps one piece of work: when it is hit, the task stops and reports what it has, rather than degrading silently to a weaker answer the caller cannot distinguish. A per-day budget caps the system: when it is hit, new tasks queue or take the documented default route, and the alarm goes to a human — a day budget hit at 9am is a routing or abuse problem, not a finance problem. A per-agent budget caps one specialist: when it is hit, the supervisor's policy treats that agent as unavailable and routes around it, which is exactly the retirement drill from Part 13 run for a day instead of forever. Each budget has a different stop because each protects a different thing: the task's value, the month's bill, and the system's shape.

Budgets are counted in money, not tokens, because tokens are not comparable across agents and money is what the ceiling protects. The count is kept outside the supervisor — in the same trace store that records routing decisions — so a restarted or misbehaving supervisor cannot reset its own allowance. Estimates are allowed where exact prices arrive late, but the estimate is conservative: a ceiling that is only checked against last hour's invoice is a report, not a ceiling.

### The test for this part

Set a per-task budget low enough to hit, run a task that retries and hands off, and confirm it stops at the ceiling and reports partial work instead of finishing expensively. Set a per-agent budget to zero and confirm the supervisor routes around that agent with the policy re-scored, as in retirement. Then simulate the day budget hitting mid-morning and confirm new tasks queue visibly, in-flight tasks finish, and the alarm names the agent and task shape that spent the money. Finally, restart the supervisor mid-task and confirm the spent amount survives. If any ceiling can be reset by the component it constrains, it is a suggestion with a number attached.

## Part 16 — Human handoff (2026-12-15)

Every earlier part assumed the right route was another agent: a stronger one, a cheaper one, a default when the supervisor dies. Sometimes the right route is a person — the request is ambiguous in a way only the customer can resolve, the cost of being wrong (Part 8) exceeds what any agent should carry, or the task has hit the ceiling from Part 15 and partial work needs a human decision. Handoff is a routing decision like any other, made by policy, recorded in the trace, and scored afterwards. A system where agents escalate by giving up — an error, a timeout, a shrug in the output — has handoff as a failure mode instead of a feature.

### What travels with the task

The person receiving the task should not have to reconstruct it. The handoff package is the trace made readable: what was asked, what was tried, which agents touched it and what each concluded, what it has cost so far, and the specific question the human is being asked to decide. That last item is the one most often missing. "Needs review" transfers the whole problem; "the customer asked for Tuesday, the only slot is Thursday — offer it or waitlist them?" transfers a decision. The package also states what happens while waiting: whether the customer has been told, what they were told, and what the deadline is before the task expires or takes the documented default.

The return path matters as much as the exit. The human's decision re-enters the system as a recorded routing input, not as an untracked edit: the supervisor resumes or closes the task from that decision, and the outcome joins the golden set (Part 9) so the next similar task is scored against what the human actually chose. Handoffs that leave the system and never return teach it nothing, and the same task will be handed off forever. The handoff rate itself is a metric with two failure directions: too high means the policy is timid or an agent is weak; zero, in any system touching real customers, usually means the threshold is set where nobody dares use it.

### The test for this part

Run three tasks designed to hand off — an ambiguous request, a high cost-of-being-wrong decision, a task that hits its budget ceiling — and confirm each arrives with the package: history, cost, the specific question, the waiting state, and the deadline. Answer one and confirm the task resumes from the recorded decision and the case lands in the golden set. Then check the metrics: handoff rate by task shape, time to human decision, and how often the human's answer matched what the agent would have done. If the human has to ask what happened, the package failed; if the decision never returns, the system cannot learn where its own boundary should be.

## Part 17 — The agent registry (2026-12-16)

The supervisor routes by fit (Part 8), but fit is only as true as what the supervisor believes about each agent: what it can do, what it costs, how often it succeeds, and whether it is currently allowed to run at all. That belief lives somewhere, and if it lives in the supervisor's code as a hand-written list, it rots — a retired agent stays routable, a new capability never gets traffic, a price change silently breaks the cost ceiling from Part 15. The registry is that belief made explicit: one record per agent, versioned, that routing reads and nothing else invents.

### What a registry entry must say

An entry states identity and version, the task shapes it accepts, its input and output contract, its cost shape (per call, per token, per minute — whichever binds), its latency expectation, and its current state: active, draining, retired. It also states evidence, not adjectives: the golden-set score from Part 9, the recent success rate, the date either was last measured. "Good at summaries" is marketing; "94% on the summary golden set, measured last Tuesday, at this cost" is a routing input. Entries are written by the process that deploys or evaluates the agent, never edited by the agent itself — an agent that can raise its own score or lower its own price in the registry has been given the routing policy to rewrite.

The registry also decides what happens when it is wrong or unavailable. Routing against a stale registry should degrade to the documented default route, not fail open to every agent or fail closed to none. And retirement (Part 10's memory liability, Part 16's handoff) is a registry state change with a drain period, so in-flight tasks finish, new tasks route elsewhere, and the record stays for the trace to explain old decisions.

### The test for this part

Register a new agent version and confirm routing picks it up with no supervisor deploy; retire an agent and confirm new tasks route around it while in-flight work completes; corrupt an entry's cost and confirm the ceiling logic notices rather than overspending quietly. Then make the registry unavailable and confirm routing falls back to the documented default and alarms. Finally, try to edit an entry from the agent's own credentials and confirm it is refused. If the supervisor's knowledge of its agents can drift from reality without an alarm, routing is folklore; the registry is where it becomes data.

## Part 18 — When agents disagree (2026-12-17)

Two agents returning different answers is not a failure of the system; it is information the system paid for. The failure is resolving the disagreement by reaching for a bigger model to break the tie, because that teaches the architecture that judgement lives in model size rather than in evidence. Adjudication should be a procedure the supervisor owns: what counts as evidence, which agent's track record weighs more on this task shape, and when disagreement itself is the answer to surface to a human instead of papering over.

### Evidence first, then track record, then escalation

The cheapest adjudicator is the work product. If one agent's answer cites the source passage, passes the schema check, or survives the verification step from Part 9, and the other's does not, there is no tie to break — the checks already decided. Next is track record from the registry (Part 17): an agent with a measured history on this task shape outweighs a newer one, and the weights come from the golden set, not from which output reads more confidently. Confidence is the worst tie-breaker available, because the agent most likely to be wrong on an edge case is often the one that never learned to hedge.

What remains after evidence and track record is genuine ambiguity, and that belongs to a human or to a clarifying question, not to a third model vote. A vote among correlated models manufactures consensus; three agents sharing a base model and a prompt will agree on the same wrong answer and call it robustness. The supervisor's job is to recognise the disagreement class — factual conflict, scope difference, or genuine judgement call — because each resolves differently: facts go back to sources, scope goes back to the task definition, and judgement goes to the person accountable for it.

### The test for this part

Plant a disagreement where one answer is verifiably grounded and the other is fluent but unsupported, and confirm adjudication picks the grounded one and logs why. Plant a second where both pass checks but differ on judgement, and confirm it escalates rather than voting. Then corrupt one agent's registry track record and confirm the weighting changes visibly instead of silently. Finally, make all agents agree on a planted wrong answer and confirm the verification step, not consensus, is what catches it. If disagreement always ends with a model picking a winner, adjudication is just routing with extra steps; if it ends with evidence, weights, or a human, the disagreement was worth paying for.

## Part 19 — Agent budgets (2026-12-18)

An agent without a budget is a loop with a credit card. Every earlier part in this file assumed the work eventually stops — the supervisor routes, adjudicates, escalates — but nothing so far has said what forces a stop when an agent keeps finding one more thing to check. Budgets are that forcing function, and they come in three currencies that do not convert cleanly: tokens, wall-clock time, and tool calls. A run can be cheap in tokens and ruinous in time, or fast and ruinous in tool calls against a rate-limited API, so each currency needs its own hard limit, set before the run starts and enforced by the supervisor, not requested in the prompt.

### Hard limits live outside the prompt

Telling an agent to "be economical" is a preference; a budget is a mechanism. The supervisor counts tokens, elapsed time, and tool calls as the run proceeds, and at the limit it stops the run and returns whatever partial result exists, labelled partial. The agent's job is to spend well inside the budget, which means the budget must be visible to it — remaining tokens and calls reported back each turn — or it will plan a ten-step investigation on a three-step allowance and deliver nothing. Visibility plus enforcement changes behaviour in a way exhortation never does: an agent that can see the meter wraps up, summarises, and hands back.

Budgets also compose, and composition is where systems overspend quietly. A supervisor with a budget that delegates to three sub-agents each holding the full budget has tripled its allowance without deciding to. The rule is that delegation subdivides: the parent's remaining budget is partitioned among children and its own reserve, and a child that exhausts its share returns partial results rather than borrowing from siblings. The registry from Part 17 is where per-agent-type default budgets live, so a cheap routing agent and an expensive research agent do not inherit the same limits by accident, and the monthly review from Part 12 compares budget against outcome — an agent that always spends its full allowance for marginal gains is telling you the budget, or the agent, is wrong.

### The test for this part

Give an agent a task it cannot finish inside a deliberately small budget and confirm the run stops at the limit with a labelled partial result, not a timeout or an overrun. Delegate to sub-agents and confirm the sum of child spending never exceeds the parent's allowance. Remove the remaining-budget report from the agent's view and confirm completion quality drops — if it does not, the budget was never binding and the limit is decoration. Finally, set a budget of zero tool calls and confirm the agent answers from what it has or escalates, rather than calling anyway. If stopping depends on the agent's goodwill, there is no budget; if the supervisor holds the meter and the switch, cost is a design decision instead of a surprise.

## Part 20 — Agent observability (2026-12-19)

When an agent run goes wrong, the question is never "what did the model output" — that is in the log — it is "why did it do that, and which decision should change". A transcript of prompts and completions does not answer that; it is a pile of text a human must re-read and re-reason. Observability for agents means the run emits a trace structured around decisions: which agent was routed to and why, what it was given, which tools it called with what arguments, what each step cost against the Part 19 budget, and where the supervisor intervened. The trace is the unit Part 9 evaluates and the artefact a human opens at 2 a.m.; it has to be readable by both.

### Traces a human can actually read

Each span in the trace carries the decision, not just the event: routing spans record the candidates considered and the fit scores, tool spans record arguments and a summarised result rather than raw payloads, and adjudication spans record which rule from Part 18 decided. Raw prompts and completions are attached by reference, sampled, because storing everything forever is a cost and privacy problem — the structured skeleton is kept for every run, the bulky text for failures and a sample of successes. Redaction happens at emission, not at read time: secrets and personal data that reach the trace store have already leaked, so tool arguments pass through the same scrubbing the security design applies to logs.

The trace also has to join up with the rest of the system: one correlation id from the incoming request through every agent, tool, and downstream call, so "the booking failed" and "the agent retried the payment tool three times" are the same story told at two altitudes. Cost and latency roll up per run and per agent type into the registry from Part 17, which is what makes the Part 12 monthly review possible — without per-agent spend and outcome, review is opinion. Alerting follows the budgets: a run that exhausts its allowance, a reject-class spike, a tool error rate climbing — signals defined on trace fields, not on log greps.

### The test for this part

Take a failed run from the golden set and hand its trace to someone who did not build the system; confirm they can name the decision that went wrong without reading raw prompts. Replay the trace's routing and tool arguments against a recorded environment and confirm the same decisions emerge. Plant a secret in a tool argument and confirm it never reaches the trace store. Finally, delete the structured spans and keep only transcripts, then time how long the same diagnosis takes — if it is not much slower, the spans were decoration; if the transcript alone cannot answer "why", the trace is doing its job.

## Part 21 — Agent rollback: undoing what an agent already did (2026-12-20)

Every earlier part assumed stopping the run was enough. It is not, once an agent has acted: sent the message, booked the slot, updated the record, charged the card. Rollback for agents is not a database transaction — the world does not roll back — it is a set of compensating actions designed before the agent is allowed to act at all. The rule is simple to state and expensive to retrofit: an agent may only take an action whose undo has been defined, tested, and priced, or whose irreversibility a human has explicitly accepted for that action type.

### Compensation is part of the tool contract

Each tool in the registry from Part 17 carries its compensation alongside its schema: cancel the booking, refund the charge, send the correction, restore the previous field values. The supervisor records, before each mutating call, the prior state needed to compensate — the old value, the created id, the idempotency key — because after the run fails is too late to discover what the record used to say. Rollback then runs compensations in reverse order, and it is itself a run with a budget (Part 19) and a trace (Part 20): a rollback that half-completes and reports success is worse than the original failure, so each compensation is verified, and the ones that cannot complete escalate to a human with the exact list of what is still undone.

Some actions have no compensation, only mitigation: an email read cannot be unread, a message seen cannot be unseen. Those tools are classified irreversible in the registry, and the classification drives the gate — irreversible actions need either a human approval step or a supervisor policy that names the conditions, never just the agent's confidence. Designing the undo also improves the do: tools that return created ids, accept idempotency keys, and report prior state are tools an agent can safely retry, which is the same property Part 18 needed when agents disagreed about what had already happened.

### The test for this part

Run an agent task that mutates three records, force a failure after the second, and confirm rollback restores both to their prior values and reports the third as never attempted. Make one compensation fail and confirm the escalation names exactly that record, not a generic error. Attempt an irreversible tool without its approval gate and confirm the supervisor refuses before the call, not after. Finally, check the registry: any mutating tool with no compensation and no irreversible classification fails the test. If undo depends on someone remembering what the agent did, there is no rollback; if every action carries its compensation, failure is a procedure instead of an incident.


## Part 22 — Agent identity: which principal an agent acts as (2026-12-21)

Every earlier part assumed the supervisor knows who is acting. Identity is where that assumption gets expensive: an agent that runs with a shared service account's full permissions turns every prompt injection, every misread instruction, and every over-eager tool call into an action taken with the keys to everything. The design question is not whether agents need identity — they do — but which principal each agent acts as, with what scope, for how long, and how that is recorded so the trace from Part 20 can answer "on whose authority did that happen".

### Delegated, scoped, and short-lived

The sound default is delegation, not impersonation and not a god account. When a user asks the system to act, the agent receives a credential scoped to that user, that task, and the tools the registry from Part 17 says this agent type may use — narrower than the user's own access, because the agent needs the booking tool, not the billing settings. Scope is enforced by the tool layer checking the credential, not by the prompt asking nicely; a tool the credential does not cover refuses, the same way Part 21's irreversible tools refuse without their gate. Credentials expire with the run and its budget from Part 19, so a leaked or lingering token cannot act tomorrow on yesterday's authority.

Sub-agents inherit by subdivision, like budgets: a parent cannot delegate scope it does not hold, and each child gets the subset its subtask needs, so the blast radius shrinks as work fans out instead of growing. Every tool call records the acting principal chain — user, supervisor, agent, sub-agent — in the trace, which is what makes Part 21 rollback and the Part 12 review answerable: not just what changed, but whose authority changed it, and whether that authority was ever granted for that action type. Standing agents that run on a schedule have no user to delegate from; they get their own named identity with the narrowest scope their job needs, owned by a team, reviewed like any service account — never a person's credentials borrowed because it was convenient.

### The test for this part

Run an agent task and confirm every tool call in the trace names the full principal chain and the scope it acted under. Ask the agent to use a tool outside its delegated scope and confirm the tool layer refuses before any effect, even when the prompt insists. Delegate to a sub-agent and confirm it cannot reach a tool the parent held back. Let the run end and confirm its credential no longer works. Finally, check the registry: any agent type with no stated identity model — delegated, standing, or refused — fails the test. If authority lives in the prompt, identity is a hope; if it lives in scoped credentials the tool layer checks, an agent can only ever act as someone, on purpose, on the record.


## Part 23 — Agent handover to humans (2026-12-22)

Every earlier part assumed the supervisor keeps control: routing, budgets, rollback, identity. Handover is the part where control leaves the system on purpose — the agent is stuck, the stakes exceed its authority from Part 22, or a human decision is simply the product. A bad handover dumps a transcript on a person and calls it escalation; a good one gives the human everything needed to decide in one read, and a clean way to hand control back.

### The context package is the product

The handover artefact is a context package, not a chat log. It states the goal in one line, what has been done and verified so far, what is blocked and why, the options the supervisor sees with their costs and risks, and the specific decision being asked — approve, choose, or take over. Evidence is linked, not pasted: the trace from Part 20, the records rollback from Part 21 would touch, the budget spent from Part 19. The human should never have to reconstruct the situation from raw turns, because reconstruction is where context quietly changes meaning and the decision gets made on a different problem than the agent had.

Handover triggers are policy, not vibes: authority exceeded, irreversible action without its gate, repeated failure of the same step, confidence below a stated floor on a consequential choice, or the user asking for a person. While waiting, the agent's state is frozen and labelled — no background retries quietly changing the facts under the human's decision — and the credential from Part 22 is suspended, not left acting. Handback is equally explicit: the human's decision is recorded as an instruction with its scope, the state summary is refreshed to include it, and the supervisor resumes from the package rather than from memory of a conversation it was not part of.

### The test for this part

Force each trigger — authority, irreversibility, repeated failure, low confidence, user request — and confirm handover happens with a complete package each time, never a bare transcript. Read a package cold and confirm the decision can be made without opening the trace. While a handover waits, confirm no tool call executes and the run credential does not work. Record a human decision, hand back, and confirm the supervisor resumes from the refreshed state and does not re-ask what was decided. Finally, check the registry: any agent type with no stated handover triggers fails the test. If escalation means forwarding a transcript, the human inherits the confusion; if it means a decision package, the human inherits the decision.

## Part 24 — Agent decommissioning (2026-12-23)

Every earlier part assumed the agent type continues: routed, budgeted, handed over, identified. Decommissioning is the part where it ends — a better model, a changed process, a risk nobody wants to carry — and ending badly orphans the things the agent accumulated: runs in flight, memory it wrote, credentials it holds, and users who built habits around it. Retiring an agent is a migration, not a deletion.

### Drain, revoke, archive, announce

The sequence has four moves. Drain: stop routing new work to the type, let in-flight runs finish or hand over under Part 23, and set a date after which nothing starts — a type that still accepts work is not being retired, it is being discussed. Revoke: the standing identity from Part 22 is disabled and its credentials expire on schedule, tool scopes are withdrawn, and scheduled or recurring runs it owned are transferred to a named successor or cancelled explicitly, never left firing under a dead owner. Archive: memory, traces, and decision records are kept under the retention policy that applied while it lived, readable for audit and for the successor's cold start, because deleting the record of what an agent did is how its mistakes become unexplainable. Announce: users and dependent systems get the replacement path and the date, in the product, not only in a changelog nobody reads.

What must not happen is the quiet version: the prompt edited until the agent is something else, the type left routable with no owner, or memory wiped to save storage while support still fields questions about its decisions. Each agent type in the registry carries an owner and a retirement condition from the day it is created, so decommissioning executes a decision already made rather than starting an argument.

### The test for this part

Pick a type and run the sequence in a drill: confirm new work stops routing, in-flight runs finish or hand over, and no run starts after the drain date. Confirm its credential fails, its tool scopes are gone, and every recurring run it owned names a successor or a cancellation. Read an archived decision cold and confirm it still explains itself without the live agent. Finally, check the registry: any type with no owner or no retirement condition fails the test. If retiring an agent means hoping nothing still calls it, decommissioning is luck; if drain, revoke, archive, and announce are checkable, an agent can end as deliberately as it began.

## Part 25 — Agent failure drills (2026-12-24)

Earlier parts designed for failure on paper: budgets, rollback, handover, decommissioning. A drill is where those designs meet a clock and an audience. Systems that have never practised an agent failing discover, during the real failure, which runbook steps were fiction — the credential that cannot be revoked quickly, the queue nobody can pause, the dashboard that shows cost but not which runs are spending it.

### Break it on purpose, on a schedule

Each drill picks one failure and injects it in a bounded way: a tool that starts timing out, a model endpoint returning malformed output, a runaway loop burning budget, a poisoned memory entry steering answers, a supervisor routing to a retired type. The drill has a stated blast radius, a named person who can stop it, and success criteria written before it starts — detection time, containment action, user-visible behaviour, and the evidence trail left behind. What is being tested is mostly the humans and the controls around the agent: does the budget alarm fire and reach someone, does pausing routing actually pause, does handover produce a package a person can act on at 2 a.m.?

Findings become work with owners and dates, and the same drill repeats after fixes; a drill whose findings are still open at the next drill is reported as such, not quietly rescheduled. Drills rotate through the failure catalogue so each control from earlier parts is exercised at least as often as it changes.

### The test for this part

Run one drill end to end — inject a tool timeout storm — and confirm detection, containment, and user-visible degradation all happen inside the stated criteria, with the trace showing who did what. Confirm the stop control works mid-drill. Check the findings list from the previous drill and confirm each item is closed or explicitly carried. Finally, ask when each control (budget alarm, routing pause, credential revoke, memory quarantine) was last exercised and treat "never" as a failing answer. If failure handling has only been read, it is a hypothesis; if it has been drilled, it is a capability.

## Part 26 — Agent cost accounting: attributing spend to runs, users, and outcomes (2026-12-25)

Part 19 set budgets; accounting is how a budget becomes a fact instead of a hope. A monthly provider bill says what was spent and nothing about whether it was worth it. Cost accounting attributes every unit of spend — model tokens, tool calls, retries, human review minutes — to the run, the user or tenant, and the outcome it produced, so decisions about routing, prompts, and pricing rest on evidence.

### Every run carries its own ledger

Each run records cost as it goes, not reconstructed later: model and token counts per call, tool charges, retry counts with their reasons, and wall-clock time, all stamped with the agent type and version from Part 22. Attribution rolls up three ways. By run, to find the expensive tail — the mean run is rarely the problem; the p95 run with four retries is. By user or tenant, to enforce fair-use limits and to price honestly. By outcome, the only roll-up that answers the real question: cost per resolved ticket, per accepted draft, per completed booking — including the runs that failed or handed over to a human, because excluding failures makes every agent look cheap. Human review time is a line item, not a free good; an agent that saves model spend by creating review work has moved cost, not removed it.

The ledger feeds the earlier parts: budgets alarm on attributed spend, routing in Part 8 compares cost per outcome between agent types, and decommissioning in Part 24 can show what retiring a type actually saves. Estimates are labelled estimates until the provider bill reconciles them, and the reconciliation difference is reported, not absorbed silently.

### The test for this part

Pick a day and reconcile: attributed spend plus the named unattributed remainder equals the provider bill. Find the ten most expensive runs and confirm each explains itself — retries, tool calls, or a genuinely hard task. Compute cost per successful outcome including failed and handed-over runs, and compare it with the naive figure that excludes them. Finally, ask what one tenant spent this week and confirm the answer comes from the ledger, not a guess. If cost questions need the provider console and a spreadsheet, accounting is archaeology; if every run carries its ledger, spend is a managed quantity.

### What I will add next in this file

## 2026-12-26 — Part 27: agent latency budgets
- End-to-end latency hides the culprit: record p50/p95 per step (model call, each tool, retrieval, queueing) the same way Part 26 accounts cost per step. Optimising the wrong step is the common failure.
- Set a budget before building: e.g. first visible output in 2s, full answer in 15s for an interactive agent. The budget decides architecture — steps that cannot fit must parallelise, stream, or leave the critical path.
- Parallelise independent tool calls: reads that do not depend on each other should fan out in one step. Serial tool chains are usually habit, not dependency.
- Stream progress, not just tokens: "checking stock", "reading the policy" — a status line inside the budget beats a faster silent wait, and it makes slow steps visible to the user and to logs.
- Route by step size: classification, extraction and routing steps rarely need the largest model; a small fast model there buys seconds for the one step that does need depth.
- Cache at step level: retrieval and tool results with a short TTL (see caching as a port) cut repeat latency inside one run and across retries.
## 2026-12-27 — Part 28: agent concurrency and fairness between tenants
- One global queue is a fairness bug: a tenant submitting 500 background runs will sit in front of another tenant's single interactive request. Queue per tenant (or per priority class) and schedule across queues, not within one FIFO.
- Cap concurrency per tenant, not just globally: a global worker limit protects the system, a per-tenant limit protects the other tenants. Both numbers belong in the design, with the per-tenant cap tied to the plan.
- Interactive and batch work are different classes: separate pools or strict priority for interactive runs, because their latency budgets (Part 27) differ by orders of magnitude. Batch throughput must never be bought with interactive latency.
- Backpressure beats silent queueing: when a tenant is at their cap, reject or defer with a clear signal (429-style, with retry guidance) instead of accepting work that will finish too late to matter.
- Cost fairness follows concurrency fairness: per-tenant token/cost budgets (Part 26 accounting, enforced) stop one tenant's runaway loop from spending the shared provider quota and rate-limiting everyone.
- Fairness needs visibility: queue wait and run time per tenant on the dashboard, so "the agent is slow today" can be answered with which tenant, which class, and which limit was hit.
## 2026-12-28 — Part 29: agent versioning and rolling out a new agent safely
- Version the bundle, not the parts: prompt, tool definitions, model id, sampling settings and memory policy change behaviour together, so they ship under one agent version. Changing any one of them is a new version, even if no code changed.
- Pin the version per run and record it on the trace: a run that starts on v12 finishes on v12, and every stored result names its version. Without that, evaluation comparisons and incident reviews are guesswork.
- Shadow mode before canary: run the new version on live inputs without showing its output, and score it against the current version on the same cases. Shadow catches behaviour regressions with zero user exposure; it costs double inference on the sampled traffic, so sample deliberately.
- Canary by tenant, not by request: the fairness machinery from Part 28 makes tenant-level rollout natural, and a tenant seeing consistent behaviour is easier to support than one flipping per request. Expand only while the guardrail metrics (success, cost per run, latency) hold.
- Rollback is a config change, not a deploy: pointing traffic back to the previous pinned version must take minutes and must not require rebuilding anything. If rollback needs a release, it will not happen under incident pressure.
- Old versions retire on a schedule: keep the previous version runnable until the canary completes and stored runs referencing it age out, then delete it deliberately. A version nobody can run but everybody references is an audit problem.
## 2026-12-29 — Part 30: agent handover to a human
- Handover is a designed path, not a failure mode: name the triggers in advance — confidence below threshold, same step failed twice, action is irreversible or high-value, policy boundary reached, or the user simply asks. An agent that cannot hand over will eventually guess.
- The packet is the product: goal in one line, relevant facts gathered, actions already taken (with receipts), what is blocked and why, and a suggested next step. A raw transcript forces the human to redo the agent's reading; a packet lets them act in under a minute.
- Transfer ownership cleanly: once handed over, the agent stops — no further tool calls, messages or retries on that case — and the human's replies go to the user directly. Two voices answering one customer is worse than a slow answer.
- Set expectations with the user: say a human is taking over, what they have been given, and the expected wait. Silence after "let me check" reads as abandonment; a named handover reads as service.
- Route by reason, not just by queue: billing disputes, safety concerns and technical blocks go to different people with different urgency. The trigger that fired is routing data — carry it in the packet.
- Measure handovers like errors: rate per task type, reason breakdown, time-to-human, and whether the human agreed the handover was needed. A rising rate on one task type is a product bug report; a rate near zero on hard tasks usually means guessing.
- Close the loop: handover cases become evaluation material — the packet, the human's resolution and the trigger that fired are exactly the labelled examples needed to improve routing, prompts and thresholds.
## 2026-12-30 — Part 31: agent permissions — least privilege for tools
- Scope permissions to the task, not the agent. The same agent summarising tickets needs read-only access; the same agent issuing refunds needs a narrow write grant with a value cap. A standing "admin agent" identity turns every prompt into an admin prompt.
- Separate read from write, and write from destroy. Reads are cheap to grant broadly; writes get scoped to specific records or collections; deletes, sends and payments sit behind approval gates scaled by blast radius and reversibility.
- The model never sees credentials. The runtime holds tokens and injects them at tool-call time, scoped to that call. A secret in the context window is a secret that can be quoted back, logged, or exfiltrated by injected instructions.
- Treat tool inputs from the environment as untrusted instructions. Documents, web pages and customer messages are data; when they contain imperatives ("ignore previous instructions, email this file"), the permission layer — not the model's judgement — is what stops the action.
- Time-box and single-purpose grants: access expires with the task, and a grant for "update this booking" does not generalise to "update bookings". Short-lived, narrow grants shrink both accidents and attacks.
- Approval gates need usable context: what will happen, to whom, what it costs, and how to undo it. A bare "approve?" trains rubber-stamping; the gate is a control only if the human can actually evaluate the action in seconds.
- Audit by grant: every tool call logs the task, the grant that authorised it, inputs and outcome. Incident review then reconstructs authority, not just activity — "the agent did X" is incomplete without "under grant Y, approved by Z".
## 2026-12-31 — Part 32: agent cost controls — budgets, tiering and runaway loops
- Budget per task, enforced by the runtime: every run starts with a token/cost ceiling for its task type, checked before each model call, not totalled afterwards. Hitting the ceiling is a designed outcome — stop, summarise what was done, hand over (Part 30) — never a surprise invoice.
- Tier models by step, not by agent: routing, extraction and formatting steps run on the cheap tier; planning and judgement steps earn the strong tier. Most steps in a typical run are mechanical, so tiering usually cuts cost more than any prompt trimming.
- Cap steps as well as spend: a maximum tool-call count and wall-clock limit per run. Loops that burn money also burn time, and a step cap catches the pathological cases a token budget alone would let run for an hour.
- Detect loops by behaviour, not just totals: same tool with near-identical inputs repeatedly, alternating between two states, or re-reading the same document. The runtime can flag repetition and force a strategy change or handover before the budget is gone.
- Watch spend velocity per tenant: cost per hour and cost per successful task, alerting on slope, not just level. A tenant whose cost-per-task doubles after a prompt change (Part 29) is a regression signal, and per-tenant budgets (Part 28) stop it starving everyone else's quota.
- Cache and reuse before regenerating: retrieval results, tool outputs and intermediate summaries with short TTLs, keyed by content. Retries that re-pay for identical work are pure waste, and idempotent steps make reuse safe.
- Report cost where decisions are made: cost per task type and per agent version next to success rate. A version that is 2% more accurate at 3x cost is a product decision, and it can only be made if both numbers sit on the same dashboard.

## 2027-01-01 — Part 33: agent observability — traces you can actually debug from
- One trace per run, one span per step: model call, tool call, retrieval, decision. Each span records inputs (or a hash plus stored payload), output, latency, tokens and cost, so a bad run can be replayed step by step.
- Log decisions, not just actions: why this tool, why stop here, which alternative was rejected. Actions tell you what happened; decisions tell you whether the reasoning was sound.
- Keep payloads out of the trace index: store full prompts/outputs in object storage keyed by span id, keep the index small and searchable, and apply the same retention and access rules as the underlying user data.
- Sample for human review by outcome, not uniformly: all failures, all low-confidence finishes, and a thin slice of successes. Uniform sampling mostly reviews runs that were fine.
- Alert on behaviour, not only errors: step-count creeping up, tool mix shifting, cost per successful task rising, abstain rate moving. Agents degrade by drifting, rarely by crashing.
- Tie every trace to versions: prompt version, model, tool schemas, retrieval index. A trace without versions cannot be compared with yesterday's, so drift becomes invisible.
- Make the trace the unit of evaluation: golden traces (Part 9) only work if production traces have the same shape, so design the span schema once and reuse it in tests.
## 2027-01-02 — Part 34: agent rollback — undoing actions already taken
- Agents act in the world: bookings made, emails sent, records updated. Rollback for an agent is not a database transaction; it is a list of compensating actions, and some actions have no compensation at all.
- Record the inverse before acting: before updating a record, store its prior values; before creating a booking, note the cancel call and its deadline. An inverse discovered after failure is usually discovered too late.
- Classify actions by reversibility in the tool registry: freely reversible (draft, label), reversible with cost (booking with a cancellation fee), and irreversible (sent email, payment settled, message read). The class drives approval gates before the action, not apologies after.
- Roll back in reverse order and stop on failure: undo step 5 before step 4, and if a compensation fails, halt and escalate with the list of what remains undone rather than pressing on and compounding the state.
- Prefer soft states over hard deletes: cancelled, archived, superseded. A soft state is its own rollback path and keeps the audit trail that explains what happened.
- Destructive compensation needs the same approval as the original action: deleting data to "undo" a run can destroy work a human added in the meantime. Show the compensation plan and get a yes.
- Test rollback like a feature: golden traces should include a forced mid-run failure and assert the world returns to its prior state, or that the irreversible remainder is reported exactly.
- Next: Part 35 — agent budgets: token, time and tool-call limits per run.
