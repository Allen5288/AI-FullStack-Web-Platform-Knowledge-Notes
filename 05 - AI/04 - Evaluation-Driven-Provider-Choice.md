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

### What I will add next in this file

- Part 3: the other columns — latency budgets and data residency
  as priced constraints, so the decision table has a row for
  "correct, fast, legal" instead of only "correct, cheap".
