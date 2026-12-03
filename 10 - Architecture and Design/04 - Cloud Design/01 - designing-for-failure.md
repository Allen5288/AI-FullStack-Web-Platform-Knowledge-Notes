# 01 - Designing for failure: regions, availability zones and blast radius

## 2026-11-25 — Part 1: what breaks, who notices, and what it costs

Every cloud design is a bet about what will break. The principal
engineer's job is to make that bet explicit: name the failure, say
who notices, and price the protection before buying it.

### Start with RTO and RPO, not with services

- **RTO (recovery time objective):** how long can this be down?
  5 minutes and 4 hours are different systems, not different
  settings.
- **RPO (recovery point objective):** how much data can we afford
  to lose? Zero means synchronous replication; 15 minutes means
  async replication plus a documented gap.
- Ask the business, not the team: "the registration API is down
  for an hour on launch day" has a price. So does the multi-region
  setup that prevents it. The design is the trade between the two.

### Availability zones vs regions

- An **availability zone** is an isolated failure domain inside
  one region: separate power, cooling and network. An AZ outage is
  a building-scale event.
- A **region** is a whole geography. A region outage is rare and
  total for everything pinned to it.
- Multi-AZ protects against AZ loss and costs little — most managed
  services (DynamoDB, SQS, SNS, API Gateway) are multi-AZ by
  default, and you should check that yours are rather than assume.
- Only multi-region protects against region loss, and it costs a
  lot: replicated data, cross-region failover, and a conflict rule
  for writes that land in two places at once.

### Blast radius: make failures small

A failure should take a slice of the system, not the whole thing:

- **Bulkheads:** separate queues, connection pools and thread
  pools per workload, so a slow downstream cannot starve the rest.
  One SQS queue per job type, not one queue for everything.
- **Cells:** partition users or tenants into independent cells, so
  a bad deploy or a poison message hits one cell. The cost is
  operational complexity; the payoff is that "everything is down"
  becomes "one cell is down".
- **No single shared anything critical:** a single database, a
  single queue or a single third-party call on every request path
  is a single point of failure wearing a managed-service badge.

### Replication: sync vs async is a consistency decision

- **Synchronous replication** (write confirmed in two places):
  RPO zero, but every write pays cross-AZ latency and a slow
  replica slows the write path.
- **Asynchronous replication** (write confirmed locally, copied
  after): fast writes, but a failure loses the replication lag —
  typically seconds, sometimes minutes. DynamoDB global tables and
  S3 cross-region replication are async.
- There is no free choice here: CAP says you pick two of
  consistency, availability and partition tolerance, and in
  practice a partition is the one failure you cannot opt out of.
  Name which one you gave up, in the design doc.

### Failover patterns

- **Active-passive:** one region serves, one waits. Failover is a
  DNS or load-balancer flip plus a health check. The trap is data
  lag: the passive region is minutes behind, and the flip itself
  is the least-tested code path in the system. Rehearse it.
- **Active-active:** both regions serve. Reads are easy; writes
  need a rule — partition writes by tenant or region, or accept
  last-write-wins and its data loss. Most teams that think they
  need active-active actually need fast active-passive.
- **Health checks must mean something.** A load balancer that only
  checks TCP will keep routing to an app that answers TCP and
  fails every request. Check a real dependency (database read,
  queue depth) and fail the check when it is sick.

### The cost of resilience

Each extra nine costs roughly 10x the previous one:

| Target | What it usually takes |
|---|---|
| 99% (~7 h downtime/month) | Single AZ, backups, manual recovery |
| 99.9% (~43 min/month) | Multi-AZ managed services, alarms, runbooks |
| 99.99% (~4 min/month) | Multi-region, automated failover, rehearsed game days |
| 99.999% (~26 s/month) | Active-active, cell architecture, dedicated on-call |

Do not buy 99.99% for a system whose business RTO is 4 hours.
The money is better spent on the eval, the tests and the runbook
that make the 99.9% system recover in minutes instead of hours.

### Worked mapping

- **Async User Register API:** API Gateway, SNS, SQS and DynamoDB
  are multi-AZ by default, so one AZ dying does not stop
  registrations. The DLQ (2026-11-21) is the bulkhead: a poison
  message cannot block the queue. What is *not* covered: the whole
  stack is single-region, so a region outage still stops the API.
  Multi-region would need global tables plus a second API Gateway
  and a failover decision — a deliberate "not yet", not an oversight.
- **Medical AI Assistant:** the vector index (Pinecone / Azure AI
  Search) is pinned to one region, so a region outage takes search
  with it. The generation provider is swappable (provider
  abstraction, `05 - AI/03`), which is a different kind of
  resilience: if Groq is down, Azure answers. Same idea, cheaper
  than a second region.

### Decision record: staying single-region, for now

Record it, do not just assume it: "We stay single-region because
RTO is 4 hours, RPO is 15 minutes, and the cost of multi-region
exceeds the cost of a rare region outage for this workload.
Revisit when monthly active users pass 10,000 or a customer
contract demands it." A decision with a revisit trigger is a
design; a decision without one is drift.

## 2026-11-27 — Part 2: data partitioning and cell-based architecture — making failures small

Part 1 said a failure should take a slice of the system, not the
whole thing, and named bulkheads and cells. Today those two ideas
get their design: how to split the data so one tenant, one key or
one deploy cannot hurt everyone else.

### Partitioning: choose the key by the query, not by the entity

A partition key decides which physical slice of the store a record
lives on. Cosmos DB and DynamoDB both route by it, and both punish
the wrong choice the same way: queries that do not include the key
become cross-partition scans — slow, expensive, and throttled first.

- **Pick the key from the read pattern.** The Register API reads a
  user by `user_id` and lists nothing by email, so `user_id` is the
  partition key. If the app read users by email ten times a day,
  email would be a second index, not the partition key — the key
  serves the hot path.
- **The key must spread writes.** A key with one huge value — one
  tenant with 90% of the traffic, one "system" record everyone
  writes — is a hot partition: one physical slice takes all the
  writes while the others sit idle, and the store throttles the hot
  one. The fix is write sharding: append a synthetic suffix
  (`tenant#1 … tenant#10`) and spread that tenant's writes across
  ten keys, then fan out the read. Ugly, and cheaper than a hot
  partition at scale.
- **Time is a partition key too.** Logs, events and bookings split
  naturally by month: old partitions go cold (cheaper storage),
  retention is "drop the partition", and a bad day's data is one
  slice, not the whole table. The BookingApi's `data/bookings.json`
  is a single file today — the day it becomes a database, the
  partition is the date.

### Bulkheads first, cells when bulkheads are not enough

A bulkhead is a wall inside one system; a cell is a whole copy of
the system. They are the same idea at different scales:

| | Bulkhead | Cell |
|---|---|---|
| What it is | Separate queue / pool / table per workload | A full stack copy (API + queue + DB slice) serving a subset of tenants |
| What it stops | One slow downstream starving the rest | One bad deploy, one poison tenant, one region fault taking everyone down |
| Cost | Small — a config change | Large — N copies of everything to deploy, monitor and patch |

Start with bulkheads — one SQS queue per job type, one connection
pool per workload, the DLQ from 2026-11-21. Add cells when a single
tenant's failure can hurt the others: a tenant whose data is
corrupt, a tenant under attack, or a deploy that must not reach
everyone at once. A routing layer maps tenant → cell (usually a
small lookup table, itself replicated), and the cell is invisible
to the tenant: same API, same URLs, different backend.

### The costs of cells, stated plainly

Cells are not free, and the costs are operational, not code:

- **N of everything.** N dashboards, N alarms, N deploys, N
  database backups. A deploy that took one pipeline now takes a
  rollout across cells — which is the point (a bad deploy hits one
  cell), but the pipeline has to be built for it.
- **Cross-cell work gets hard.** A report across all tenants now
  reads N cells. If the business needs cross-tenant analytics,
  that is a separate pipeline that aggregates out of the cells —
  do not let reporting queries reach into every cell's live store.
- **Cell assignment is a decision with a migration.** Moving a
  tenant between cells means copying their data and flipping the
  router. Keep tenants small enough per cell that a move is a
  background copy, not a weekend migration.

The rule: do not build cells until one tenant can plausibly hurt
another. For a small system, bulkheads plus a single region plus a
documented "not yet" (Part 1's decision record) is the right call.

### Data residency: cells per region, for a legal reason

Some tenants' data must stay in a country. That is not a
performance decision — it is a cell decision: the tenant's cell
lives in the region the law requires, and the router never sends
their data elsewhere. Replication across regions for that tenant is
off the table by design, and the RPO/RTO from Part 1 is set per
cell, not per system.

### Worked mapping

- **Async User Register API:** users partition by `user_id` in
  Cosmos DB / DynamoDB — the read pattern is "one user by id", so
  the key is already right. The welcome topic is the bulkhead:
  a flood of welcome sends cannot block registrations, because
  they are different queues. Cells would come later: one cell per
  client if the API ever serves more than one business.
- **Medical AI Assistant:** the vector index is already partitioned
  by tenant — `tenant_id` is a filter on every search, which is a
  logical partition. The physical version is one index per tenant,
  which is a cell for the search layer: one tenant's bad documents
  cannot pollute another's retrieval. Same rule as the token design
  (Part 2 of the Security notes): the partition key comes from the
  token claim, never the request body.

### Decision record: staying un-celled, for now

"We stay on one cell because we have one tenant and one region,
and the cost of N deploys exceeds the cost of a rare whole-system
outage for this workload. Bulkheads (separate queues, DLQ, per-job
pools) carry the isolation for now. Revisit when a second tenant
arrives, or when one tenant's traffic passes 50% of the total."
A decision with a revisit trigger is a design; a decision without
one is drift — same rule as Part 1.

## 2026-11-29 — Part 3: game days — how to rehearse failure without causing one

Parts 1 and 2 designed for failure on paper: RTO and RPO, zones
and regions, bulkheads and cells, and a decision record that says
"we stay single-region, for now" with a revisit trigger. A design
on paper is a hypothesis. A game day is the experiment that tests
it — a planned, time-boxed failure, run against the real system,
with real people, so that the first time the database goes down is
not the first time anyone has seen it go down. The point is not to
prove the system is resilient. The point is to find out where it
is not, while you can still fix it calmly.

### What a game day is — and what it is not

A game day is a scheduled exercise with a written scenario, a
named facilitator, a start and end time, and a written outcome.
It is not chaos engineering as a background daemon, and it is not
an unplanned outage with a post-mortem afterwards.

| | Game day | Chaos experiment | Real incident |
|---|---|---|---|
| Planned | Yes — date, scenario, people | Yes — automated, small | No |
| Blast radius | Limited by design | One fault, one service | Whatever breaks |
| People watching | The whole team, together | An on-call engineer | Whoever is awake |
| Outcome | A list of fixes | A metric | A post-mortem |

The difference that matters is the people. A chaos experiment
tests the system; a game day tests the system *and the team* —
who notices, who decides, who knows the runbook exists, and how
long the decision takes when the dashboard is red and the
customer is waiting.

### Pick the failure to rehearse: start with the ones you already fear

Do not rehearse an exotic failure first. Rehearse the failure
that keeps you up at night, and the one your design already
claims to handle — because a design that claims to handle it and
has never been tested is the most dangerous kind of confidence.

For the systems in this collection, the honest list is short:

1. **The database is unreachable.** The primary goes down, or
   the network to it does. Expected: reads fail over or degrade,
   writes queue, the API returns a clear error — not a 30-second
   hang while the driver retries.
2. **The provider is down.** The LLM provider returns 500s, or
   the fallback provider is also slow. Expected: Part 2 of the
   Provider notes says retry then fall back once — does the
   fallback actually work when the primary is down, or has it
   never been called in production?
3. **The queue backs up.** The welcome-email consumer stops, or
   messages arrive faster than they are processed. Expected: the
   DLQ fills, an alarm fires, registrations keep working — the
   bulkhead from Part 2 holds.
4. **A bad deploy.** The new version crashes on startup, or
   passes health checks and then fails on real traffic. Expected:
   rollback is one action, not a redeploy of the old version
   from memory.

Run them in that order. Each one teaches the team something
before the next one starts, and each one is cheap enough that a
failure of the exercise itself is a lesson, not an incident.

### Running it: the shape of a game day

- **Write the scenario down, one page.** What breaks, how it is
  broken (stop the service, block the network, revoke the key),
  what "good" looks like, and what "stop" looks like — the
  condition under which the exercise is aborted and the system
  restored. The abort condition is written before the exercise,
  not invented during it.
- **Announce it.** The team knows the day and the window; the
  customers do not notice, because the blast radius is limited
  (a staging environment first, a single cell or a single tenant
  in production later). A surprise game day in production is not
  a game day — it is an incident you caused.
- **One facilitator, one scribe.** The facilitator injects the
  fault and keeps time; the scribe writes down what happened and
  when — who noticed first, how (alarm, user report, luck), what
  the first action was, and how long each step took. Memory after
  the fact is unreliable; the scribe's notes are the raw material
  for the fixes.
- **Run the real runbook.** If the runbook says "fail over the
  database", someone actually fails it over — not "we would fail
  it over". A runbook that has never been executed is a document,
  not a procedure. If the runbook is wrong, the exercise found
  that out cheaply.
- **Time-box it.** Two hours, including the debrief. A game day
  that runs all day stops being an exercise and starts being
  someone's lost day.

### The debrief: the exercise is only as good as its fixes

The debrief happens the same day, while the notes are fresh, and
it produces a list — not a feeling. Three questions, in order:

1. **What did we expect, and what actually happened?** The gap
   is the finding. "We expected the fallback provider to take
   over; it took 40 seconds because the retry policy retried the
   dead provider three times first" is a finding. "It went fine"
   is not — it means the scenario was too easy.
2. **What was slow, and why?** The slowest step is usually a
   human one: nobody knew who could approve the failover, the
   runbook was in a wiki nobody opened, the alarm went to a
   channel nobody watches. Human slowness is fixed with
   ownership and runbooks, not with more dashboards.
3. **What changes before the next game day?** Each finding
   becomes a ticket with an owner and a date. A game day whose
   findings are not fixed is worse than no game day: the team
   now knows the system is broken and has written proof that
   nobody acted on it.

### What not to do

- **Do not rehearse in production first.** Staging, then a
  single cell, then production with a limited blast radius. The
  discipline that makes game days safe is the same discipline
  that makes cells safe (Part 2): the failure must be small by
  construction.
- **Do not grade people.** A game day that ends with blame ends
  the game days. The person who took the wrong action found a
  runbook gap; thank them for finding it in an exercise instead
  of an incident.
- **Do not automate the learning away.** A chaos daemon that
  kills a pod every hour teaches the system to survive pod
  death. It does not teach the team what to do when the
  database is gone. Automate the fault injection once the manual
  game day has taught you what to look for — not before.
- **Do not run one and stop.** One game day is a story; a
  quarterly game day is a practice. The systems change, the
  team changes, the runbook rots. The cadence is the control:
  every quarter, one scenario, two hours, one list of fixes.

### Worked mapping

- **Async User Register API:** the first game day is the queue
  backing up. Stop the welcome-email consumer, send a burst of
  registrations, and watch: do registrations still succeed, does
  the DLQ fill, does the alarm fire, and does anyone notice
  before a user asks where their welcome email is? The second
  is the database unreachable: does the API fail fast with a
  clear error, or hang while the driver retries?
- **Medical AI Assistant:** the first game day is the provider
  down. Block the primary provider and watch the fallback: how
  long before the first successful answer, and does the trace
  (Provider notes, Part 6) show the retries and the fallback, or
  does the cost of the failed attempts disappear? The second is
  a bad deploy of the retrieval index: does the version rule
  from Part 5 stop stale cached answers from being served?

### Decision record: game days quarterly, staging first

"We run one game day per quarter, starting in staging, one
scenario, two hours including the debrief. Production game days
only after two clean staging runs, and only against a single
cell or tenant. Every finding becomes a ticket with an owner
before the next game day. Revisit the cadence when the system
gains a second region or a second tenant — the failure modes
will have changed, and so must the scenarios."


## 2026-12-01 — Part 4: graceful degradation and load shedding

Parts 1–3 were about surviving failure: design for it, partition
around it, rehearse it. This part is about the moment failure
arrives and the system is still up — but cannot do everything it
normally does. Graceful degradation is the plan for that moment,
written before it happens: what the system stops doing first, in
what order, and who decided. Load shedding is the mechanism: the
system refuses some work on purpose so the work that matters still
finishes. Both are decided in advance, because a system under load
is the worst place to design a priority order.

### The rule

**Degradation is a set of levels, each with a trigger, a behaviour,
and an owner — decided before the overload, not during it.** A
system with one mode (full service) and one failure (down) has no
degradation; it has a cliff. A system with levels — full, reduced,
core-only, read-only — falls down the stairs one step at a time,
and each step keeps the promise that matters most at that level.

### The levels, for a typical API + worker system

| Level | Trigger (example) | What stops | What still works |
|---|---|---|---|
| Full | p95 latency under budget, queue near empty | Nothing | Everything |
| Reduced | p95 over budget for 5 minutes, or queue depth over 1,000 | Background work: thumbnails, welcome emails, analytics writes | Reads, writes, the register/booking path |
| Core-only | Error rate over 5%, or a dependency down | Recommendations, search suggestions, the LLM answer path (template answers instead) | Register, book, pay, read your own data |
| Read-only / maintenance | Database unreachable, or the queue backed up past the DLQ | All writes | Reads of already-stored data, with a staleness label |

Two things to notice. First, the order is by value, not by
arrival: the welcome email is shed before the registration, even
though the registration arrived first — because a lost welcome
email is a delayed hello, and a lost registration is a lost
customer. Second, every level keeps the promise of the level
below it: core-only still reads your own data, because a system
that cannot show you what it already knows has not degraded, it
has failed.

### The mechanisms

- **Circuit breaker.** When a dependency fails repeatedly, stop
  calling it for a while (open), probe it occasionally
  (half-open), and resume only when the probe succeeds. A breaker
  on the LLM provider is what turns "provider down" into "template
  answers" instead of "every request waits 30 seconds and times
  out". The failure mode of a breaker is a probe that succeeds on
  a dependency that is still half-dead — so the half-open probe is
  one request, not a flood.
- **Timeouts and budgets.** Every outbound call gets a timeout,
  and the timeouts add up to less than the caller's timeout — a
  handler with a 5-second budget cannot call three services with
  5-second timeouts each. The budget is the design; the timeouts
  are the arithmetic.
- **Backpressure, honestly.** When the queue is full, the API
  answers 429 with a `Retry-After`, not silence. A queue that
  grows without bound is not absorbing load, it is hiding it —
  and the user finds out an hour later, when their registration
  is still "pending". The 429 is kinder than the lie.
- **Cached and stale answers, labelled.** Serving last week's
  answer is acceptable when the alternative is no answer — but
  only labelled as stale ("prices as of yesterday"). An unlabelled
  stale answer is a wrong answer with confidence.
- **Bulkheads.** Separate pools for separate work (Part 2's
  bulkheads): the welcome-email consumer cannot eat the threads
  the register handler needs. Shedding is per-pool, so one
  overloaded feature cannot take the rest down with it.

### What not to do

- **Do not shed by arrival order.** First-come-first-served under
  overload sheds the most valuable work last only by luck. Shed
  by value, in the order the levels table says.
- **Do not degrade silently.** A user who gets a template answer
  with no explanation thinks the product got worse. A user who
  gets "answers are simplified right now while we restore the
  full service" understands, and waits. The label is part of the
  degradation.
- **Do not automate the decision to degrade and then forget it.**
  The trigger fires, the level changes, and someone is paged —
  because a system that has been in "reduced" for three weeks has
  not degraded, it has shrunk, and nobody noticed. Every
  degradation is an incident with an owner and a return-to-full
  plan.
- **Do not test degradation for the first time in production.**
  The game day from Part 3 is where the levels are rehearsed: stop
  the welcome consumer, watch the queue, confirm the register path
  still answers 202, and confirm the 429 appears when the queue
  fills. A level that has never been entered is a hope, not a plan.

### Worked mapping

- **Medical AI Assistant:** provider down is level core-only —
  the template composer answers from the retrieved conditions
  (the Physio `/ask` runs this way today, by design), and the
  answer says it is a template answer. Retriever down is
  read-only: "we cannot answer from the clinic's documents right
  now — leave your details and the clinic will call you back."
  The fallback is never a generated guess.
- **Async User Register API:** queue backing up is level reduced —
  registrations still succeed (202), welcome emails wait, and the
  DLQ alarm fires before the queue fills. The shed order is:
  welcome retries first, then the latency metrics (Part 6's
  Embedded Metric Format writes are background work too), then
  nothing else — the register path is never shed while the API is
  up.
- **Thumbnail pipeline:** the upload endpoint still accepts
  photos while the thumbnail function is down — the upload is the
  promise, the thumbnails are the background work. A photo that
  uploads and thumbnails an hour later is a delay; a photo that
  cannot upload is a lost customer upload.

### Decision record: degradation levels for the two systems

"Medical AI: full → template answers (provider down) → callback
offer (retriever down). Async Register: full → welcome delayed
(queue depth over 1,000) → 429 with Retry-After (queue full). Each
level has a trigger, a behaviour, and an owner, rehearsed in the
quarterly game day (Part 3). A degradation that lasts more than
one business day is an incident, not a mode of operation. Revisit
when a second region exists — the levels change when the system can
fail over instead of degrading."

## 2026-12-03 — Part 5: cost-aware architecture — spending on purpose

Part 1 priced the nines — each extra nine costs roughly 10x the
previous one — and Part 4 priced degradation levels, which are
also cost levels: shedding the expensive LLM path first is a cost
decision as well as a resilience one. This part makes cost a
design constraint from the start, not a bill that arrives
afterwards. A system designed without a cost budget will have its
cost decided by its traffic, and traffic is the least reliable
architect.

### Cost as a design constraint, not a bill afterwards

Every design decision has a cost line, and the design doc should
carry it: expected monthly cost at current volume, and at 10x
volume. The architecture review asks two questions — "what does
this cost?" and "what does it cost at 10x?" — because a design
that is cheap at 1,000 requests a month and ruinous at 100,000
is a design with a cliff in it, and cliffs are found in the
review or in the invoice. The numbers do not have to be exact;
they have to be written down, with the assumptions beside them,
so that the month the bill doubles, someone can say which
assumption changed.

### Per-request cost budgets

Unit economics turns a monthly bill into a design signal. For
each request type, add up the priced parts — compute
milliseconds, database reads, vector search, model tokens — and
set a budget:

| Request | Priced parts | Budget | Why |
|---|---|---|---|
| Register a user | API Gateway + Lambda + DynamoDB write + queue message | $0.001 | High volume, low value per request |
| Answer a clinic question | Retrieval + model tokens + trace write | $0.02 | The answer is the product; the budget is the margin |
| Generate a thumbnail | Function + storage write | $0.005 | Background work; cheap or it is not worth doing |

A request that exceeds its budget is a design failure, not a
billing surprise: the fix is in the design — cache the repeated
question, shrink the retrieval, batch the thumbnail — not in the
billing console. And the budget is measured, not assumed: the
trace from the Provider notes (Part 6) already records tokens,
cost and latency per call, which is the raw material for the
per-request number.

### Scaling cost curves — scale-to-zero vs always-on

Cost does not scale smoothly; it scales in the shape of the
compute you chose:

| Shape | Cost at zero traffic | Cost at peak | When it wins |
|---|---|---|---|
| Serverless, scale-to-zero | ~$0 | Per-request, linear | Bursty or spiky traffic; the register API at 3 am costs nothing |
| Containers, always-on | The whole fleet, 24/7 | Flat until the next instance | Steady traffic; the fleet is never idle |
| Provisioned / reserved | Paid upfront, idle or not | Cheapest per unit | Predictable baseline; the 80% that is always there |
| On-demand | $0 | Most expensive per unit | The spike above the baseline |

The trap is mixing the shapes without noticing: an always-on
fleet in front of a scale-to-zero function pays for idle twice,
and a scale-to-zero function behind a spiky workload pays cold
starts that break the latency budget (Provider notes, Part 3).
The usual answer is a blend — reserved capacity for the steady
baseline, on-demand or serverless for the spike — and the blend
is written in the design doc with the numbers, not discovered
from the bill.

### Trading availability for cost, deliberately

Part 1's table says each nine costs roughly 10x. The cost-aware
version of that table asks what the nine is worth:

| Trade | What you save | What you give up | When it is right |
|---|---|---|---|
| Single region, not multi-region | The whole second region | Surviving a region outage | RTO is 4 hours and no contract demands more (Part 1's decision record) |
| Async replication, not sync | Write latency and cross-region cost | RPO zero — you can lose the replication lag | 15 minutes of data loss is priced and accepted |
| Cached answers, labelled stale | Model calls on repeated questions | Freshness — the answer is yesterday's | Prices and hours, not medical advice |
| Degraded mode instead of full service | The expensive path (Part 4) | The full answer, for a while | The template answer keeps the promise |

The trade is deliberate when it is written down with its price
on both sides — the money saved and the outage or staleness
accepted. It is drift when the system quietly runs cheaper than
the design promised and nobody can say what was given up.

### FinOps guardrails — the controls that make the budget real

A budget without a control is a hope. Five controls, in order of
value:

- **Tagging.** Every resource carries `service`, `owner` and
  `environment`. Untagged spend is unowned spend, and unowned
  spend is never questioned — tag enforcement at deploy time, not
  a monthly cleanup.
- **Budgets and alerts.** A monthly budget per service, an alert
  at 80% (a warning to the owner), an alert at 100% (a page), and
  a forecast alert — the bill that *will* exceed the budget is
  more useful than the one that already has.
- **Anomaly detection.** A 3x spike in a day is an incident, not
  a bill: a leaked provider key (Security notes, Part 4) spends
  money the same way a bug does, and the cost alert is often the
  first signal.
- **A spend cap that degrades, not one that cuts off.** A hard
  cap that stops the service is an outage you scheduled — the
  cost-aware version is Part 4's degradation: shed the expensive
  path first, keep the register path running, and page the owner.
- **Showback per tenant and per service.** The clinic sees what
  the assistant costs per booking, the way Part 1 priced cost per
  correct answer. A cost nobody sees is a cost nobody manages.

And the review: 15 minutes a week, the owner present, the bill
on the screen. A cost review without the owner is a report
nobody reads.

### Worked mapping

- **Async User Register API.** Serverless scale-to-zero fits
  bursty registrations: the API costs nearly nothing at 3 am and
  scales linearly at launch. Provisioned capacity would idle
  through the night. The per-request budget is $0.001; the
  welcome-email path is the first thing shed under load (Part 4),
  which is also the first cost shed.
- **Medical AI Assistant.** Token cost dominates, so the
  per-answer budget of $0.02 is the control that matters — and the
  cheapest way to meet it is caching repeated questions, labelled
  stale (Part 4), because a question the clinic answered yesterday
  should not cost a model call today. The provider key's spend is
  watched by the anomaly alert, because a leaked key spends
  before anyone notices the leak.
- **Thumbnail pipeline.** Batch processing off-peak, on
  scale-to-zero functions: the work is delay-tolerant, so it runs
  when compute is cheapest, and the upload — the promise — never
  waits for it (Part 4).

### Checklist before the next deploy

- [ ] Expected monthly cost written in the design doc, at current
      volume and at 10x
- [ ] Per-request cost budget set per request type, and measured
      from the trace
- [ ] Every resource tagged with service, owner and environment;
      untagged spend alerts
- [ ] Budget alerts at 80% and 100%, plus a forecast alert, with
      a named owner
- [ ] Cost review in the calendar, weekly, 15 minutes, owner
      present

### Decision record: cost budgets for the two systems

"We budget $0.001 per registration and $0.02 per clinic answer,
measured from the per-call trace, reviewed weekly. The register
API runs scale-to-zero because its traffic is bursty; the
assistant caches repeated questions because token cost dominates.
We stay single-region because the second region costs more than
the rare region outage it prevents (Part 1). Revisit when monthly
volume passes 10x, or when a tenant asks for a cost report — that
is a showback conversation, not an incident."


## 2026-12-04 — Part 6: observability for failure — SLIs, SLOs and error budgets

Parts 1–5 designed for failure: how long it may last (RTO/RPO),
how small it should be (partitions, cells), how to rehearse it
(game days), how to degrade through it (levels), and what it may
cost (budgets). None of that answers the question that matters at
2 am: how do you know you are failing, before your users tell you?
An alarm on CPU tells you the server is busy; it does not tell
you the customer is failing. Observability for failure is the
discipline of measuring the system the way the user experiences
it, promising a number, and letting the gap between the promise
and the measurement decide what the team works on next.

### SLI — measure what the user feels

A service level indicator is a measurement of the service as the
user experiences it, over a window — usually a rolling 30 days.
The rule for choosing one: it must be measurable from the user's
side of the API. Server-side health is not an SLI; a server can
be healthy while every answer is wrong. Four SLIs cover the
systems in this collection:

| SLI | What it measures | How it is measured |
|---|---|---|
| Availability | Requests that succeeded, over requests made | Successful responses / total requests, per endpoint |
| Latency | Requests inside the budget | Share of requests with p95 total under the Part 3 budget (3 s chat, 5 s in-hours) |
| Correctness | Answers that pass the gates | Share of answers passing Recall, faithfulness and judge agreement (RAG Evaluation, Part 5) — sampled from live traffic, not only the golden set |
| Freshness | Data that is current | Share of reads served from data younger than the stated age; stale-labelled reads (Part 4) count as degraded, not fresh |

Two things to notice. First, correctness is an SLI here, not only
an eval metric: a 200 response with a wrong answer is a failed
request, and the availability SLI that counts it as a success is
lying. The eval gates are the correctness measure, run on a sample
of live traffic — the golden set grades the questions the clinic
imagined; live sampling grades the ones it did not (Provider
notes, Part 2). Second, freshness is an SLI because Part 4's
degraded mode serves stale answers on purpose: a system in
degraded mode is failing its freshness SLI, and the budget is
what says how long that is allowed to last.

### SLO — the promise, set by the business

A service level objective is the target for an SLI: "99.9% of
register requests succeed in a rolling 30 days", "95% of clinic
answers pass the gates", "p95 chat latency under 3 seconds for
95% of requests". The SLO is a business decision, not an
engineering one — the answer to "how bad may this get before it
costs us customers?", set with the business, not in the codebase.
Three rules: set it from the user's tolerance, not from what the
system does today (an SLO written to match current performance is
a description, not a promise — the latency budgets from Part 3
are the model: 3 seconds because the user is waiting at night,
not because the system happens to answer in 3 seconds). One SLO
per SLI, and few of them — four SLIs, four SLOs, for the whole
system. And the SLO is public inside the team — the on-call
engineer, the product owner and the support inbox all know the
number, because it decides the next argument about whether to
ship a feature or fix reliability.

### Error budget — the number that decides what the team does

The error budget is what is left when the SLO is subtracted from
perfection: a 99.9% SLO leaves a 0.1% budget — about 43 minutes of
failure a month. The budget is spent by every failed request, and
it turns "reliability versus features" from an argument into a
decision: budget remaining, ship features; budget nearly spent,
freeze features and ship reliability — fix the flakiest
dependency, the slowest query, the retry storm; budget exhausted,
stop shipping until it recovers. This is not a punishment; it is
the promise working as designed. A team that ships through an
exhausted budget has an SLO that means nothing. The budget is
reviewed weekly, in the same 15 minutes as the cost review
(Part 5) — one meeting, two numbers: what it costs, and whether
it is keeping its promise. And the budget has a policy written
down before it is first spent: "at 50% remaining, features pause;
at 0%, deploys stop except for fixes."

### Alerting on burn rate, not on CPU

An alert should fire when the user is failing, not when a server
metric crosses a line somebody guessed. The measure is the burn
rate: how fast the error budget is being spent, against how fast
it may be spent. Fast burn: the budget is being spent 10x faster
than allowed — at this rate it is gone in hours. A page, now, to
the on-call engineer, with the runbook linked from the alert.
Slow burn: the budget is being spent 2x faster than allowed — at
this rate it is gone in two weeks. A ticket, not a page: the
system is degrading, not down, and the fix belongs in the week's
work, not in the night's. And two windows, not one: a short window
(1 hour) catches the cliff; a long window (6 hours) catches the
slow leak. An alert on one window alone either pages for a blip
or sleeps through a decline. The pair is the alert. And the
negatives, which are rules: do not alert on CPU, memory or queue
depth alone — those are causes, and the SLI is the effect; do not
alert on a single failed request — one failure is noise; do not
alert without a runbook link — an alert that says "the budget is
burning" and nothing else is a message, not a procedure (the game
day from Part 3 is where the runbook is proven to work).

### What to record, per request

Observability is a design decision about what is recorded, made
before the incident, not during it. Every request carries the
same fixed fields, so any incident can be reconstructed from
them: the correlation id — the same id from the API through the
queue to the worker (AWS notes, Part 6), without which the
incident is five separate logs that may or may not be about the
same request; the trace fields — provider, model, tokens, cost,
latency (Provider notes, Part 6), the raw material for the
per-request cost budget (Part 5) and the latency SLI; the outcome,
in user terms — succeeded, failed, degraded (template answer,
stale label), or shed (429 with Retry-After, Part 4). A log that
records "200" for a degraded answer hides the degradation. And
nothing secret, nothing personal: the trace never carries the
provider key, the prompt, or the completion (Security notes,
2026-11-29). Fixed fields, no free text, precisely so a secret
cannot wander in through an error message.

### Worked mapping

- **Async User Register API.** SLIs: availability of the register
  path (202s over requests), latency p95 under 5 seconds, queue
  age (oldest unprocessed registration under 5 minutes). SLO:
  99.9% availability, 99% inside the latency budget. The DLQ
  depth is the saturation signal; the burn-rate alert pages when
  registrations fail 10x faster than the budget allows, and the
  runbook is the failover and rollback from the ship checklist
  (AWS notes, 2026-12-02).
- **Medical AI Assistant.** SLIs: correctness (share of sampled
  live answers passing the gates), latency p95 under 3 seconds
  for chat, freshness of the retrieval index. SLO: 95% of answers
  pass the gates — lower than the register path, because an answer
  is a judgement and a registration is a transaction. The provider
  fallback (Provider notes, Part 2) is the saturation signal's
  answer: when the primary provider's latency rises, the budget is
  spent on the fallback, and the trace shows which provider answered.
- **Thumbnail pipeline.** SLIs: success rate of thumbnail jobs,
  and the age of the oldest unprocessed upload (the freshness SLI
  for a delay-tolerant workload). SLO: 99% of uploads thumbnailed
  within an hour. The poison-blob report (Azure notes, commit 4)
  is the observability for this case: a blob with no thumbnail
  after the grace period is a visible failure, not a silent skip.

### Checklist before the next deploy

- [ ] Four SLIs defined, measured from the user's side, with a
      named owner per SLI
- [ ] One SLO per SLI, set with the business, written in the
      design doc with its window (rolling 30 days)
- [ ] Error-budget policy written down: pause features at 50%,
      stop deploys at 0%
- [ ] Burn-rate alerts on two windows (1 h and 6 h), fast burn
      pages, slow burn tickets, runbook linked from the alert
- [ ] Correlation id on every request, end to end; trace fields
      fixed, no secrets, no free text
- [ ] Weekly review, 15 minutes, owner present: budget remaining
      and cost, together

### Decision record: SLOs for the two systems

"We promise 99.9% availability on the register path and 95% of
clinic answers passing the gates, measured over a rolling 30
days, reviewed weekly with the cost numbers. The error budget
pauses features at 50% remaining and stops deploys at 0% except
for fixes. Alerts fire on burn rate over two windows, and every
alert links to a runbook rehearsed in a game day (Part 3). The
numbers are promises: when they are missed, the team fixes
reliability first. Revisit when a second region exists: the SLOs
will need a per-region reading, and the budget will be split by
cell (Part 2)."

### What I will add next in this folder

- Part 7: incident response and on-call — who gets paged, what
  the runbook says, and how the debrief turns an outage into a
  fix.
