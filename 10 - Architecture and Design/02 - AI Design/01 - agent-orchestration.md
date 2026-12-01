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

### What I will add next in this file

- Part 6: memory — what the agent remembers between runs, what
  it must forget, and why a memory the agent cannot inspect is
  a liability, not a feature.
