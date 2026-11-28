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

### What I will add next in this folder

- Part 4: graceful degradation and load shedding — what the
  system stops doing first when it is overloaded, and how that
  decision is made before the overload arrives.
