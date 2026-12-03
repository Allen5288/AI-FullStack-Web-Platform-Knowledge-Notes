# Evaluation-Driven Provider Choice — score per dollar

The Provider Abstraction topic (Parts 1–7) ended with a table of
provider quirks and one honest line: the abstraction hides the
call shape, not the provider. This topic is the other half of that
line: once two providers can both answer the same question through
the same interface, how do you choose between them — not by feel,
not by the marketing page, but by measuring what each one costs
for each correct answer.

## Part 1 — Cost per correct answer (2026-12-01)

The wrong metric is cost per question. A provider that answers 100
questions for $0.12 and gets 60 right is more expensive than a
provider that answers 100 for $0.60 and gets 95 right — if a wrong
answer costs the business anything at all. The right metric is
**cost per correct answer**:

```
cost per correct answer = (cost per 100 questions)
                        / (correct answers per 100 questions)
```

"Correct" is not a vibe. It is the three gates from the RAG
Evaluation topic, run on the same golden test set for both
providers: Recall@5 ≥ 0.80, zero faithfulness failures, judge
agreement ≥ 0.85. A question counts as correct only when it passes
all three — a recalled answer that invents a fact is not correct,
and a faithful answer that cites nothing is not correct either.
The eval is the ruler; the providers are measured against the same
one, on the same day, on the same questions.

### The worked numbers — Medical AI Assistant

From Part 4 of the Medical AI case (cost per 100 questions,
2026-11-23), measured on the same 20-question golden set:

| Provider | Cost per 100 questions | Correct per 100 (illustrative*) | Cost per correct answer |
|---|---|---|---|
| Groq LLaMA 3 + Pinecone | ~$0.12 | 85 | ~$0.0014 |
| Azure GPT-4o + AI Search | ~$0.60 + $75/mo fixed | 92 | see below |

\* The 85 and 92 are illustrative — the golden set was scored for
recall and faithfulness per provider, but the combined correct
count was never published as one number. Re-run the eval before
quoting them; the method below is the point, not these two digits.

The Azure row is where the metric earns its keep, because of the
fixed $75/month for AI Search. At 1,000 questions a month:

- Groq: $1.20 total → $1.20 / 850 correct = **$0.0014 per correct**
- Azure: $6.00 + $75.00 = $81.00 → $81.00 / 920 correct = **$0.088 per correct**

Azure is about 60× the cost per correct answer at this volume —
and the quality gap (92 vs 85) does not close it. The fixed cost
dominates at low volume: the search index costs $75 whether it
answers one question or ten thousand. At 100,000 questions a
month the fixed cost vanishes into rounding ($75 vs $600 of
per-question cost) and the comparison becomes $0.0073 vs $0.0014
per correct — Azure is still about 5× more expensive per correct
answer, but now the question is whether the 7 extra correct
answers per 100 are worth about $0.08 each to the business. That is a
business question, not an engineering one, and the metric is what
lets the business answer it.

### The decision rule

Switch providers only when the value of the extra correct answers
beats the extra cost:

```
(value of one correct answer) × (extra correct answers per month)
    > (extra cost per month)
```

For a physio clinic, one correct after-hours answer that becomes a
booking is worth far more than $0.09 — but only if the answer
actually becomes a booking, which is a conversion rate, not a
model property. Measure the conversion before paying for the
quality. For a free FAQ, a correct answer is worth nearly nothing,
and the cheapest provider that clears the quality gates wins.

### How to run the comparison — `eval/cost_per_correct.py`

The script is small on purpose. It takes the eval runs the RAG
Evaluation topic already produces (`eval/run_eval.py` output: one
JSON file per provider, per run) and the cost table from Part 4,
and prints one line per provider:

```python
# eval/cost_per_correct.py (stdlib only)
"""Cost per correct answer, from eval runs + the cost table.

Usage:
    python eval/cost_per_correct.py \
        --runs eval/runs/groq-2026-11-23.json eval/runs/azure-2026-11-23.json \
        --questions-per-month 1000
"""
import argparse
import json

# Cost per 100 questions, from the Medical AI cost table (Part 4).
# Fixed monthly cost is separate: it does not scale with questions.
COSTS = {
    "groq": {"per_100": 0.12, "fixed_per_month": 0.0},
    "azure": {"per_100": 0.60, "fixed_per_month": 75.0},
}


def correct_count(run: dict) -> int:
    """Questions passing all three gates in one eval run."""
    return sum(
        1
        for q in run["questions"]
        if q["recall_at_5"] >= 0.80
        and q["faithfulness_failures"] == 0
        and q["judge_agrees"]
    )


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--runs", nargs="+", required=True)
    parser.add_argument("--questions-per-month", type=int, default=1000)
    args = parser.parse_args()
    for path in args.runs:
        run = json.loads(open(path).read())
        provider = run["provider"]
        asked = len(run["questions"])
        correct = correct_count(run)
        cost = COSTS[provider]
        monthly = (
            cost["per_100"] / 100 * args.questions_per_month
            + cost["fixed_per_month"]
        )
        per_correct = monthly / (correct / asked * args.questions_per_month)
        print(
            f"{provider}: {correct}/{asked} correct, "
            f"${monthly:.2f}/mo at {args.questions_per_month} q/mo, "
            f"${per_correct:.4f} per correct answer"
        )


if __name__ == "__main__":
    main()
```

Three rules for the comparison, all easy to break:

- **Same golden set, same day.** A provider measured on easy
  questions and another on hard ones is not a comparison. One set,
  run twice, back to back.
- **Same gates.** Recall, faithfulness and judge agreement, with
  the same thresholds. A provider that is "better" because the
  judge was lenient that day is a measurement error, not a result.
- **Re-measure on a version change, not on a schedule.** A model
  version bump, a price change, or a new chunking strategy is a
  trigger. A monthly re-run with nothing changed is a ritual that
  produces the same numbers and teaches nothing.

### What this does not decide

Cost per correct answer does not decide latency (a slow correct
answer loses the customer who asked at 11 pm), data residency (a
cheap provider in the wrong region is not an option), or
operational cost (the $75 search index also buys managed backups
and scaling the team does not have to do). Those are separate
columns in the decision, priced separately. What the metric does
is stop the cheapest-per-question provider from winning by default
— and stop the most expensive provider from winning by reputation.

## Part 2 — Running the comparison for real (2026-12-02)

Part 1 built the metric — cost per correct answer — and worked the
numbers from the Medical AI cost table, with the 85 and 92 correct
counts flagged as illustrative. A metric you have never run is a
hypothesis, not a measurement. Today: the procedure for running the
comparison for real, on the Medical AI golden set, both providers,
same day, and the switch-or-stay decision that follows from it.

### The procedure, in order

1. **Freeze the golden set.** One version of the 20-question set
   from the RAG Evaluation topic (Part 2), the same chunking, the
   same retrieval settings. If either provider is measured on a
   different set, the comparison is void — re-run both, do not
   adjust one side.
2. **Run both providers back to back.** Same day, same order of
   questions, same gates: Recall@5 ≥ 0.80, zero faithfulness
   failures, judge agreement ≥ 0.85. A question counts as correct
   only when it passes all three. The `eval/run_eval.py` runner
   from the RAG Evaluation topic already produces one JSON file
   per provider per run; the comparison reads those files, it
   does not re-grade by hand.
3. **Feed both runs to `eval/cost_per_correct.py`** (Part 1) with
   the clinic's real monthly volume — not 100 questions, the
   number the clinic actually asks. Fixed costs only matter at
   real volume: the $75 AI Search index is 60× the story at 1,000
   questions a month and rounding at 100,000.
4. **Write the decision down with the numbers attached.** The
   output is not "Azure is better" — it is a table, a volume,
   and a sentence: "at 1,000 questions a month, Groq costs
   $0.0014 per correct answer and Azure $0.088; we stay on Groq
   because the 7 extra correct answers per 100 are worth less
   than $0.08 each to this clinic." A decision without the volume
   it was made at is a decision that goes stale silently.

### What the script prints, and how to read it

```text
$ python eval/cost_per_correct.py \
      --runs eval/runs/groq-2026-12-02.json eval/runs/azure-2026-12-02.json \
      --questions-per-month 1000
groq: 17/20 correct, $1.20/mo at 1000 q/mo, $0.0014 per correct answer
azure: 18/20 correct, $81.00/mo at 1000 q/mo, $0.0900 per correct answer
```

Read it as a price list for correctness, not a league table. Azure
answers one more question in twenty correctly, and charges $79.80 a
month for that one question. Whether that is a bargain depends
entirely on what a correct answer is worth — the decision rule
from Part 1: value of one correct answer × extra correct answers
per month > extra cost per month. For the physio clinic, one
correct after-hours answer that becomes a booking is worth far
more than $0.09 — but only the answers that become bookings count,
and the booking conversion is measured in the booking capture
(Physio case, commit 3), not in the eval. Until the clinic knows
its conversion rate, the honest decision is to stay on the cheap
provider that clears the quality gates, and to re-run the
comparison when the volume or the conversion rate changes.

### When the numbers disagree with the assumption

Three results, three responses — decide before running, not after:

- **The cheap provider fails a gate.** Recall@5 under 0.80, or a
  faithfulness failure. The comparison stops: the cheap provider
  is not an option at any price, and the fix is retrieval or
  chunking, not a different model. A provider that invents facts
  is not "cheaper", it is broken.
- **The expensive provider is barely better.** One extra correct
  answer in twenty, at 60× the cost per correct. Stay, and write
  down the volume at which the answer changes (solve the Part 1
  inequality for questions per month). That volume is the revisit
  trigger — cheaper than a calendar reminder, and it fires only
  when the facts change.
- **The expensive provider is much better.** Five or more extra
  correct per hundred, and the value of a correct answer is known
  (a booking, a resolved ticket). Switch — and re-run the golden
  set on the new provider the same week, because the number that
  justified the switch is the number that has to survive contact
  with production.

### The traps, again, because they are easy to fall into

- **Grading one provider with a lenient judge.** The judge is the
  same prompt, same model, same rubric for both runs. If the judge
  changes between runs, both runs are re-graded.
- **Measuring at demo volume.** Cost per correct answer at 20
  questions is a rounding exercise. The script takes
  `--questions-per-month` for a reason — run it at the clinic's
  volume, and again at 10× that volume, so the decision shows its
  sensitivity instead of hiding it.
- **Treating the comparison as a one-off.** A model version bump,
  a price change, or a new chunking strategy re-opens it. The
  trigger list from Part 1 stands: re-measure on a change, not on
  a schedule.

### What this does not decide, repeated deliberately

Part 1 listed latency, data residency and operational cost as
separate columns. Part 2 adds one more: **the cost of being wrong
in a way the gates cannot see.** The golden set grades the
questions the clinic imagined; production asks the ones it did
not. A provider can win the comparison and still fail on the
unimagined question — which is why the eval set grows from real
traces (RAG Evaluation, Part 5) and why a switch is followed by a
week of watching real runs, not a celebration.

## Part 3 — Latency and residency: "correct, fast, legal" (2026-12-03)

Parts 1 and 2 priced correctness. Part 1 deliberately left two
columns out of the decision — latency (a slow correct answer loses
the customer who asked at 11 pm) and data residency (a cheap
provider in the wrong region is not an option). Today those two
columns join the table, and the decision becomes "correct, fast,
legal" instead of only "correct, cheap". The method does not
change: same golden set, same day, same gates — the new columns
are measured the same way the cost column was, and a provider
that fails either column is out, whatever its cost per correct
answer.

### The latency column — measure the distribution, not the average

Two numbers per provider, per run, both as distributions:

- **Time to first token (TTFT):** how long before the user sees
  anything. For an interactive chat this is the number the user
  feels — a 2-second TTFT with a fast stream feels instant; a
  10-second TTFT feels broken, even if the total time is the same.
- **Total response time:** first token to last token. This is the
  number the batch job and the timeout budget care about.

Record p50 and p95 for both, never the mean. The mean hides the
tail, and the tail is where the user experience lives: a provider
with a 1-second mean and a 12-second p95 will produce one visibly
broken answer in twenty, and those are the answers the customer
remembers. Measure on the same golden set, back to back, the same
as cost — latency measured on a quiet Tuesday is not the latency
the clinic gets on a busy Monday night. And record the conditions
alongside the numbers: model version, region, time of day,
concurrent load. A latency number without its conditions is a
rumour.

### The latency budget — decided by the user, not the provider

A budget is a threshold the answer must clear, set from what the
user will tolerate:

| Use | Budget (p95 total) | Why |
|---|---|---|
| Interactive chat (after-hours) | 3 seconds | The user is waiting, on a phone, at night |
| Interactive chat (in-hours) | 5 seconds | The user is waiting, but a receptionist is the fallback |
| Batch job (nightly reports) | 30 seconds, or no budget | Nobody is watching; throughput matters, not latency |

The budget turns latency from a preference ("faster is better")
into a gate ("slower than 3 seconds is not an option for this
use"). A provider that is cheap per correct answer and misses
the budget for interactive chat is not the cheap option — it is
not an option at all for that use, and it may still be the right
option for the batch job, where the same latency is irrelevant.
That is the point of the column: the same provider can win one
use and lose another, and the table should show it.

### How latency changes the decision

Extend the Part 1 decision rule with the budget: count only the
correct answers that arrive inside the budget.

```
usable correct answers = correct answers with p95 total inside budget
cost per usable correct answer = monthly cost / usable correct per month
```

For the physio clinic, a correct answer that arrives in 12
seconds at 11 pm is not worth the same as one that arrives in
2 seconds — the patient has already closed the chat. The latency
cost does not appear on the invoice; it appears as abandoned
sessions, unbooked appointments, and a receptionist fielding the
same question the next morning. That is why the metric is "cost
per usable correct answer" for the interactive path, and plain
"cost per correct answer" for the batch path — two uses, two
metrics, one table.

### The residency column — where the data goes

Residency is a legal constraint before it is a technical one.
Australian health information is sensitive information under the
Australian Privacy Principles, and the clinic is accountable for
where it goes — sending a patient's question to a model hosted
overseas is a disclosure, and the clinic has to be able to say
where the data went, how long it stayed there, and whether it
was used to train a model. For each provider, record four facts,
from the provider's own documentation and data-processing
addendum — not from the marketing page:

| Fact | What to check |
|---|---|
| Inference region | Which region actually runs the model call |
| Data stored, and where | Prompts, completions, logs — stored, and in which region |
| Retention | How long stored data is kept, and whether it can be deleted |
| Training use | Whether customer data is used to train models, and how to opt out |

Two rules for reading the answers. First, the region list changes:
a provider with no Australian region today may have one next
quarter, and a provider that stores prompts in-region may move
its logging elsewhere — re-check on a version change, the same
trigger list as Part 1. Second, "region" and "residency" are not
the same promise: a provider can run inference in Australia and
still send logs or support tickets overseas. Read the addendum,
not the region dropdown.

### When no provider with an Australian region clears the gates

This is the real case for a small clinic, and it has four honest
answers, in order of preference:

1. **Split the workload by sensitivity.** Non-personal questions
   (opening hours, services, prices) go to the fast offshore
   provider; anything with personal or health detail stays on
   the Australian provider, even if it is slower or dearer. The
   routing is by data type, not by user — and it is enforced in
   the API, not left to the prompt.
2. **Minimise what is sent.** Redact names, dates of birth and
   clinical detail before the call, so the offshore provider
   never sees personal data at all. The retrieval layer already
   filters by clinic (tenant isolation, Security notes Part 3);
   the same discipline applies to the prompt.
3. **Use the Australian provider for the interactive path only,**
   and the offshore provider for batch work on de-identified
   data, where the residency question is different because the
   data is not personal.
4. **Do not choose the offshore provider for personal data and
   hope nobody asks.** "Nobody asked" is not a compliance
   position, and it is discovered at the worst possible time —
   after a breach, or after a patient asks where their data went.

### Worked example — the clinic's decision table, extended

Illustrative numbers, same method as Part 1 — measure them
before quoting them:

| Provider | Cost per usable correct* | p95 total | Inference region | Verdict |
|---|---|---|---|---|
| Groq LLaMA 3 + Pinecone | ~$0.0014 | 1.8 s | Check current region list | Interactive chat: wins — inside the 3 s budget, cheapest |
| Azure GPT-4o + AI Search | ~$0.088 | 4.2 s | Australia East | Interactive chat: fails the 3 s budget; batch: wins on quality |

\* "Usable" means correct and inside the interactive budget of
3 seconds p95. At 1,000 questions a month the Azure row is still
about 60x the cost per usable correct answer — and now there is a
second reason to stay on Groq for chat, not just price. For the
nightly batch job the budget is 30 seconds, both providers clear
it, and the comparison returns to plain cost per correct answer —
where the 7 extra correct answers per 100 may be worth $0.08
each, because a batch answer is never abandoned mid-sentence.

### The rules, again, for the two new columns

- **Same golden set, same day, same conditions.** Latency
  measured at different loads is not a comparison.
- **Budget first, measurement second.** Decide the latency budget
  from the user before measuring, or the fastest provider wins
  by default and the budget is written to match it afterwards.
- **Residency is checked, not assumed.** Region, storage,
  retention, training use — four facts, from the addendum, dated.
- **Re-measure on a change.** Model version, price, region list,
  or a new data type entering the prompt — any of them re-opens
  the comparison.

### What this does not decide

Operational cost: the human and platform cost of running a
provider — managed backups, on-call, the engineering time a cheap
API consumes. That is the last column, and Part 4 prices it.



## 2026-12-04 — Part 4: operational cost — the price of running a provider

Parts 1–3 priced what the provider charges. They did not price
what the provider costs. The invoice is the smaller half of the
bill for a small team: the larger half is the engineering time
spent integrating, maintaining, watching and fixing the provider.
A provider that is cheap per correct answer (Part 1) and fast
enough (Part 3) can still be the expensive choice, if it costs
the team a day a month to keep alive.

### What counts as operational cost

Four kinds, all real, only one of them on the invoice:

- **Integration and maintenance.** The adapter (Provider notes,
  Part 1), the retry and fallback logic (Part 2), the
  structured-output validation (Part 3). A provider whose API
  changes shape or retires a model version charges the team a
  maintenance day, and the day is not on the invoice.
- **Incident response.** The provider goes down or rate-limits
  below its documented threshold. Somebody notices, diagnoses,
  switches to the fallback and writes the note. On-call time is
  operational cost, priced like feature work — it displaces it.
- **Watching.** The eval re-run on every version change (Part 1's
  trigger list), the residency re-check (Part 3), the latency
  re-measurement, the cost review (Cloud notes, Part 5). Each is
  small; together they are a standing commitment per provider —
  two providers means two of everything.
- **The managed-service premium, honestly.** The $75 AI Search
  index from Part 1 is not $75 of search — it is search plus
  backups, scaling, patching and a support channel the team does
  not have to staff. The comparison is not $75 against $0; it is
  $75 against the hours the team spends doing what the $75 buys.

### The ops ledger — example hours, measure your own

The numbers below are examples to show the method, not
measurements — replace them with the team's real hours:

| Ops task (per month) | Groq + Pinecone (self-managed) | Azure GPT-4o + AI Search (managed) |
|---|---|---|
| Index / retrieval upkeep | 4 h — chunking, re-indexing, relevance checks | 0.5 h — managed index, check the dashboard |
| Version-change re-eval | 2 h per change — re-run the golden set (Part 2) | 2 h per change — same golden set, same gates |
| Incident response | 2 h — no status-page SLA, diagnose from logs | 1 h — status page, support channel, documented limits |
| Residency / compliance re-check | 1 h — re-read the addendum (Part 3) | 1 h — same check, different addendum |
| Total, example | ~9 h/month | ~4.5 h/month |

At an example loaded rate of $100 per engineering hour — an
example, replace it with the real rate — the self-managed path
costs about $900 a month in ops time and the managed path about
$450. At 1,000 questions a month that is $0.90 per question of
ops cost on the Groq path against $0.45 on the Azure path, while
the invoice difference from Part 1 was $0.0014 against $0.088 per
correct answer. The ops cost dwarfs the invoice cost at this
volume, on both sides: at low volume, the decision is about the
team, not the token price.

### Total cost per correct answer — the Part 1 formula, finished

```
total cost per correct answer = (monthly invoice + ops hours x rate)
    / (correct answers per month)
```

Worked with the example numbers, at 1,000 questions a month
(85% and 92% correct — Part 1's illustrative counts):

- Groq: ($1.20 + $900) / 850 = **about $1.06 per correct answer**
- Azure: ($81.00 + $450) / 920 = **about $0.58 per correct answer**

The ranking flips. On invoice alone, Groq was about 60x cheaper
per correct answer; with operational cost included at this volume,
Azure is about half the total cost — because the managed index
buys back more engineering time than its $75 costs. The flip is
not the conclusion; the conclusion is that the ranking depends on
the ops ledger, and a team that does not keep one is deciding on
a third of the cost. And the flip flips back at volume: ops hours
are mostly fixed, so at 100,000 questions a month the $900 and
$450 become $0.009 and $0.0045 per question, and the invoice
dominates again. Fixed ops cost behaves like the $75 fixed invoice
cost in Part 1 — it dominates at low volume and vanishes at high
volume. The volume where the ranking changes is a number to solve
for, not a feeling to argue about.

### The "cheap API, expensive team" failure mode

A provider becomes expensive in the ways that never appear on
the invoice: no status page or support SLA, so the team diagnoses
an outage from its own logs; silent breaking changes, so the
first news of a retired model version is a failed eval; docs that
lag the API, so the documented limit is not the enforced limit;
and a fallback whose rate limit was never tested under load — a
fallback that cannot take the traffic is a second outage, not a
rescue. The test for all four is the game day (Cloud notes,
Part 3): block the primary provider and watch the fallback take
over. A provider whose failure modes have never been rehearsed is
a provider whose operational cost is unknown — and unknown cost
is not zero cost.

### Exit cost — price leaving before you arrive

Switching providers costs money that neither invoice shows:
re-indexing the vector store, re-running the golden set (Part 2),
re-writing the adapter (Provider notes, Part 1), re-checking
residency (Part 3), and a week of watching real runs after the
switch. The provider abstraction makes the switch cheaper — one
interface, two adapters — but it does not make it free. Price the
exit before the entry: a provider that is cheap to join and
expensive to leave is cheap only until the day you need to leave.
Amortise the exit cost over the expected stay — spread over a
year it is small; spread over a month, it decides the switch.

### The decision rule, finished

Extend the Part 1 rule with the two new terms: switch when the
value of the extra correct answers beats the extra invoice cost,
the extra ops cost, and the exit cost over the months of stay.
The four-column decision table is now complete:

| Column | Question | Fails when |
|---|---|---|
| Correctness cost (Part 1) | What does a correct answer cost? | Cost per correct answer is higher than the value of being right |
| Comparison, run for real (Part 2) | Did we measure it, or assume it? | The numbers are illustrative, not from a same-day run |
| Latency + residency (Part 3) | Is it fast enough, and legal? | p95 misses the budget, or the data cannot go there |
| Operational cost (Part 4) | What does running it cost the team? | Ops hours + exit cost exceed the invoice saving |

### Worked mapping — the two systems in this collection

- **Physio Clinic Assistant.** At the clinic's real volume — a
  few hundred questions a month, not 100,000 — the ops ledger
  dominates, and the managed Azure path is likely cheaper in
  total cost per correct answer, despite the $75 index and the
  higher invoice. The honest decision is to measure the ops hours
  for a month (a time log, not a guess) and re-run the Part 2
  comparison with the ledger attached — and re-run it again when
  the clinic grows past the volume where the ranking flips.
- **Async User Register API.** The same shape, different numbers:
  the AWS path's ops cost is the WAF, the DLQ alarm and the
  CloudWatch dashboard (Cloud notes, Part 5) — small, because the
  services are managed. The lesson transfers: the services that
  look expensive on the invoice often cost nothing in ops time,
  and the services that look free are often the ones that page
  the team at 2 am.

### Checklist before the next provider decision

- [ ] Ops ledger kept for a month: hours per task, per provider,
      from a time log — not a guess
- [ ] Loaded engineering rate written down, and dated (it changes)
- [ ] Total cost per correct answer computed with the Part 1
      formula extended — invoice + ops, over correct answers
- [ ] The volume where the ranking flips solved for, and written
      as the revisit trigger
- [ ] Exit cost estimated before joining a new provider,
      amortised over the expected stay
- [ ] Fallback rehearsed in a game day (Cloud notes, Part 3)

### What this topic decided

The decision table is complete: cost per correct answer (Part 1),
run for real on the same day (Part 2), with latency and residency
as priced columns (Part 3), and operational cost as the last
column (Part 4). The provider choice is now a table with four
columns and a volume attached — not a preference, not a
reputation, and not a single invoice line. This topic is finished;
the next knowledge topic starts a new file.
