# Layered Architecture — the Default Shape of a Full-Stack System

> Architecture & Design note, started 2026-11-22. One design topic,
> one file, dated sections — the same rule as the rest of this repo.
> This folder rotates through four lenses: 01 - Full Stack Design,
> 02 - AI Design, 03 - Security Design, 04 - Cloud Design.
> Today: Full Stack.

## 2026-11-22 — Why layers, and what they cost

Every full-stack system eventually faces the same failure: the HTTP
handler talks to the database, a business rule lives inside a
controller, and changing the database means touching every file.
Layered architecture is the boring fix — split the code into layers
with one rule: **dependencies point inward, and an inner layer never
knows about an outer one.**

### The four layers

| Layer | Job | Knows about |
|---|---|---|
| Presentation | Parse input, return responses (HTTP trigger, controller, React component) | Application only |
| Application | Orchestrate a use case: validate, call the domain, publish events | Domain, infrastructure interfaces |
| Domain | The business rules — what makes a registration valid, what "pending" means | Nothing (pure code, no framework imports) |
| Infrastructure | The outside world: database, queue, email, third-party APIs | Domain interfaces it implements |

### Worked example: the async user registration API

The same registration flow from the Azure-Apps-Collection repo,
mapped onto layers:

| Step | Layer | Code |
|---|---|---|
| Parse JSON, return 400 on bad input | Presentation | `RegisterUser/__init__.py` |
| Validate email/name, build the record, publish the event | Application | the trigger's `main()` orchestration |
| Email format, idempotency-key rule, `pending -> active` | Domain | `shared/models.py` — no Azure imports |
| Cosmos DB write, Service Bus publish | Infrastructure | `CosmosClient`, `ServiceBusClient` calls |

Because the domain has no Azure imports, the same `models.py` is
reused by the queue trigger that processes registrations — and the
whole flow can be tested without a database, by swapping the
infrastructure layer for fakes.

### Trade-offs: layers vs the alternatives

| Shape | Wins when | Costs you |
|---|---|---|
| Layered (this note) | A team needs one shared shape; rules must survive a framework swap | Indirection — a one-line change can touch three files |
| Vertical slices | Features ship independently; each slice owns its UI-to-DB path | Shared rules drift — the same validation gets written twice |
| Microservices | Teams deploy independently; services scale separately | Distributed-system problems: latency, partial failure, versioning |

The rule of thumb: start layered inside one deployable unit. Split
into services only when a team boundary or a scaling boundary forces
it — never because the diagram looks cleaner.

### When layers hurt

- A small CRUD app with no real business rules: the layers are
  ceremony. A single handler plus a repository is enough.
- Over-abstraction: an interface for every class, a factory for every
  object. If a layer exists only to forward calls, delete it.
- Leaking the database upward: returning a Cosmos DB item (with `_etag`,
  `_ts`) from the domain. The domain should return its own types; the
  infrastructure layer translates at the boundary.

### Decision record (ADR) — the template to use for big calls

```text
# ADR-001: <short title>
Date: 2026-11-22
Status: accepted | rejected | superseded by ADR-00N
Context: what problem, what constraints (cost, team, deadline)?
Decision: what we chose, in one paragraph.
Alternatives: what we rejected, and why (one line each).
Consequences: what gets harder because of this choice?
```

Write the ADR when the decision is hard to reverse — a database, a
cloud provider, a public API shape. Skip it for anything a single
refactor can undo.

### Scale and cost, honestly

Layers do not make a system scale. They make it *changeable*: the
database, the queue, and the framework can each be replaced without
rewriting the rules. Scaling happens at the infrastructure layer —
more instances, a bigger Cosmos DB throughput, a partitioned queue —
and the domain never notices. If someone sells you layers as a
scaling strategy, they are selling the wrong thing.

## 2026-11-26 — Vertical slices: when a feature owns its own path

The 22 Nov note made layers the default shape: dependencies point
inward, the domain knows nothing about the outside world. That is
still the default. But layers have a cost the note named honestly —
a one-line change can touch three files — and when a system grows
by adding features, that cost compounds. Vertical slices are the
alternative shape, and the choice between them is a real design
decision, not a style preference.

### What a slice is

One feature, end to end, in one place: the HTTP handler, the
validation, the business rule, the database call, and the response
shape all live together, usually in one folder per feature.

```text
features/
  register-user/
    handler.py      # parse input, return 202
    validate.py     # email / name rules for this feature
    store.py        # Cosmos DB write for this feature
  book-inspection/
    handler.py
    validate.py
    store.py
```

There is no shared application layer to cross and no domain layer
to consult. A new feature is a new folder; deleting a feature is
deleting a folder. That is the whole appeal — and the whole risk.

### When slices beat layers

| Situation | Better shape | Why |
|---|---|---|
| Features ship and change independently | Slices | A change to booking never touches registration code |
| One team, one deployable, fast iteration | Slices | Less indirection; a feature is readable in one sitting |
| Rules must stay identical across features | Layers | One domain layer is one place where the rule lives |
| Many features share one core concept (a user, an order) | Layers | Slices duplicate the core concept until they drift apart |
| A framework or database swap is planned | Layers | The swap touches the infrastructure layer, not every slice |

The pattern in our own work: the BookingApi (NodeJS) and the Real
Estate Enquiry Assistant (AI Apps) are both slice-shaped in
practice — each endpoint owns its validation and its store call —
because each is a small service growing feature by feature. The
Async User Register API is layered, because the same registration
rules are shared by the HTTP trigger and the queue trigger, and the
rule must not exist twice.

### The failure mode: shared rules drift

Slices fail the same way every time. Two features both validate an
email; one day the rule changes (plus-addressing, a new domain
blocklist) and only one slice is updated. Now the same input is
valid in one feature and invalid in another, and the bug report
reads like the system is lying.

The fix is not to abandon slices — it is to be deliberate about
what is shared:

- **Share the rule, not the layer.** A tiny shared module —
  `shared/validation.py`, one function `is_valid_email` — used by
  every slice. The rule lives once; the slices stay independent.
  This is exactly what `shared/models.py` does for the Azure
  Functions register API.
- **Share by extraction, not by anticipation.** Do not build the
  shared module on day one. Build the second slice, notice the
  duplicated rule, extract it then. Premature sharing is how a
  slice design quietly becomes a layered design with worse names.
- **Audit the drift.** A `grep` for the rule's keywords across
  slices once a month catches the copy that never got updated.
  Cheap, unglamorous, and it works.

### The decision rule

Start layered when the system has a core concept that many
features will share (users, orders, listings). Start sliced when
the system is a collection of features that happen to share a
deployable (a salon booking API, a set of admin tools). Either way,
write the choice down — one ADR, one paragraph, naming what would
make you change your mind. The wrong shape is survivable; the
undocumented shape is not, because the next person cannot tell a
deliberate choice from an accident.

## 2026-11-28 — Module boundaries: making "dependencies point inward" enforceable

The 22 Nov note stated the one rule of layered architecture —
dependencies point inward, an inner layer never knows about an
outer one — and the 26 Nov note added the decision rule for when
to slice vertically instead. Both notes describe a rule that lives
in people's heads. A rule that lives in people's heads lasts until
the first deadline. Today: how to make the boundary real, so a
violation fails the build instead of becoming a quiet leak that
someone discovers six months later.

### A boundary is a contract, not a folder

Folders do not enforce anything. `domain/` importing from
`infrastructure/` is one import statement away, and nothing in
Python, TypeScript, or C# stops it by default. A boundary needs
three things: a written rule (which module may import which, in
one place, readable in a minute), a check that runs in CI (the rule
as code, failing the build on violation), and a place for the
exceptions — because there will be some, and an undocumented
exception is just a leak with a story.

| Module may import | Presentation | Application | Domain | Infrastructure |
|---|---|---|---|---|
| Presentation | — | yes | no | no |
| Application | no | — | yes | interfaces only |
| Domain | no | no | — | no |
| Infrastructure | no | no | yes | — |

"Interfaces only" is the row that does the work: the application
layer may depend on a repository *interface* defined in the domain
or application layer, never on the concrete Cosmos DB client. The
concrete class lives in infrastructure and is wired up at the
composition root — the one place that knows about everything, and
the one place allowed to.

### Enforcing it: the cheapest check that works

Pick the lightest tool your stack already has. The mechanism
matters less than the fact that it runs on every pull request.

- **Python — import-linter.** Contracts in `.importlinter`,
  checked in CI: declare the layers in order and `lint-imports`
  fails the PR on a domain module importing `infrastructure`.
  The error names the file and the forbidden import — the fix is
  usually to move the code, not to argue with the tool.
- **TypeScript — eslint import rules.** `no-restricted-imports`,
  or a boundary plugin (`@nx/enforce-module-boundaries` if the
  repo already uses Nx). One rule per layer, same table as above,
  same red PR.
- **C# — project references.** One project per layer, and the
  `.csproj` references *are* the table: `Domain` references
  nothing, `Infrastructure` references `Domain`, `Application`
  references `Domain`. A developer cannot add a forbidden
  dependency without editing a project file — a visible,
  reviewable act. This is the strongest enforcement of the three,
  and the reason the layer-per-project shape survives in .NET shops.

The pattern across all three: **the check lives in CI, not in a
wiki page.** A rule checked only in code review is checked only
when the reviewer remembers — which is to say, not checked.

### What to do with the violations you already have

A new check on an old codebase fails on day one. Do not turn it
off, and do not fix fifty violations in one PR:

- **Grandfather, explicitly.** List existing violations in the
  contract config as ignored, with a date and a ticket each. An
  ignored violation with a ticket is technical debt; one with no
  ticket is permission.
- **Fix the direction, not just the import.** A domain module
  importing an infrastructure helper usually means a concept
  belongs in the wrong layer — the helper is a domain concept
  wearing an infrastructure name. Move the concept, not the
  import line.
- **One violation per PR after that.** New code follows the rule
  from the first commit; old code is fixed as it is touched.

### Boundaries inside a vertical slice

Slices (26 Nov) do not escape this problem — they move it. A slice
that imports another slice's internals has recreated layered
coupling with worse names, and changing the booking slice breaks
the registration slice. The boundary rule for slices is simpler and
stricter: **a slice may import from `shared/`, never from another
slice.** If two slices need the same thing, extract it into
`shared/` on the second use, not the first. Enforce it the same
way: a lint contract with one line, "no slice-to-slice imports",
failing the build.

### When a boundary is wrong

Boundaries are design decisions, and decisions can be wrong:

- **Every feature needs an exception.** The boundary is drawn
  around the wrong concept. Redraw it — one ADR, one paragraph,
  naming what changed.
- **The check is fought, not followed.** Developers route around
  the linter with dynamic imports or `any` casts. That is not
  indiscipline; it is the boundary telling you it costs more than
  it saves. Listen, then redraw or remove it.
- **The boundary exists but nothing crosses it anyway.** Pure
  ceremony on a small codebase. Delete it. A boundary earns its
  place by catching real mistakes; a check that never fires is a
  test with no assertions.

The test for any boundary: remove it for a week in your head and
ask what breaks. If the answer is "nothing, the team already
follows the rule", keep the ADR and drop the linter rule. If the
answer is "the domain would import the database within a month",
the boundary is load-bearing and stays.



## 2026-11-30 — The composition root: wiring the layers without letting them know about each other

The 22 Nov section said dependencies point inward, and the 28 Nov
section made that rule enforceable with a boundary check. This
section answers the question both of those leave open: if the
handler may not import the database, and the domain may not import
the HTTP framework, **who wires them together?** The answer is a
composition root — one place, at the edge of the application, whose
whole job is constructing objects and handing each one the
collaborators it needs. Everything else just receives what it was
given.

### What a composition root is

- **One place that constructs.** `main.py`, `server.js`, the
  function app entry point — wherever the process starts, that file
  builds the real implementations (the DynamoDB store, the HTTP
  client, the queue publisher) and passes them into the handlers.
  No other file calls a constructor for an infrastructure object.
- **Dependencies are received, never fetched.** A handler takes its
  store as a constructor or function argument. It never imports the
  store module, never reads an environment variable to find the
  database, and never calls a global `get_db()`. The difference
  between "receives" and "fetches" is the whole rule: fetching is
  a hidden dependency, and a hidden dependency is a boundary
  violation the linter cannot see.
- **The root knows everything; the layers know only their neighbours.**
  The composition root imports the database driver, the queue SDK,
  the framework — it is allowed to, because it sits outside the
  layers. The handler imports the domain. The domain imports
  nothing. That asymmetry is the point: the file that knows the
  most is the file that is allowed to, and it is also the file
  that is easiest to throw away, because it holds no business logic.

### Worked example: the async user registration API

The registration flow from the AWS case has four pieces: the HTTP
handler (validate the request, return 202), the store (write the
pending user), the publisher (queue the work), and the idempotency
guard (the conditional write). Without a composition root, the
handler builds the store itself — and then the handler cannot be
tested without DynamoDB, and the store's table name is decided in
two places at once.

With a composition root, the shape is:

```text
main / app entry (the composition root)
  ├─ builds DynamoDB client from env (table name, region)
  ├─ builds UserStore(dynamo_client, table)
  ├─ builds QueuePublisher(sqs_client, queue_url)
  ├─ builds RegisterHandler(store, publisher)
  └─ routes POST /register → handler
```

The handler's signature is `RegisterHandler(store, publisher)` —
two arguments, both interfaces, neither one a concrete AWS class.
The test for the handler passes a fake store and a fake publisher
and never touches the network, which is exactly the test the AWS
case's idempotency section wanted and could not have with a
handler that constructed its own store. The same shape fits the
NodeJS BookingApi: `createServer(config)` already receives its
config, and the store is loaded inside it — the next step for that
case is passing the store in, so a test can hand it a temp
directory without the server knowing what a filesystem is.

### What goes wrong without one

- **Wiring leaks into handlers.** The handler reads `process.env`
  for the table name, imports the SDK, and catches SDK errors.
  Three boundary violations in ten lines, none of them visible to
  the dependency check, because the handler is *allowed* to import
  the domain — and the SDK came along for the ride.
- **Two roots.** A second entry point (a test, a script, a second
  function in the same repo) constructs its own store with slightly
  different settings, and the system now has two truths about
  which table is real. The rule is one root per process, and a
  script that needs the store goes through the same root.
- **The root grows logic.** The moment the root starts validating
  requests or deciding business rules, it has become a god object
  with a nicer name. The test for a fat root: delete the root and
  ask what is lost. If the answer is business behaviour, the logic
  belongs in a layer. If the answer is only "which concrete class
  gets used", the root is doing its job.

### Frameworks vs hand-rolled wiring

A dependency-injection framework does this job with decorators and
a container — and for a large codebase it is the right call,
because hand-rolled wiring in a 200-route service is a file nobody
wants to touch. But a framework is not a substitute for the rule:
the container is the composition root, and the same tests apply.
If a handler can reach the container and pull out whatever it
wants, the boundary is gone — the container is just a global with
better marketing. For the services in this collection (one handler
chain, a handful of collaborators), hand-rolled wiring in the
entry point is enough, and it has one advantage a framework does
not: the whole wiring fits on one screen, so a reviewer can see
every dependency the system has by reading one file.

## 2026-12-02 — Testing the layers: what each test is allowed to touch

The 22 Nov section set the rule — dependencies point inward — the
28 Nov section made it enforceable with a boundary check, and the
30 Nov section put one place in charge of wiring (the composition
root). This section answers the question all three leave open: if
the layers are real, **where do the tests live, and what is each
test allowed to touch?** A test that reaches through a layer to
touch the database is not testing the layer — it is testing the
whole system through a keyhole, slowly, and it will break for
reasons that have nothing to do with the code it claims to cover.

### The rule, per layer

| Test level | What it tests | Allowed to touch | Must never touch |
|---|---|---|---|
| Domain tests | The business rules | Pure functions and domain types, nothing else | No database, no network, no clock, no filesystem |
| Application tests | One use case, end to end inside the boundary | The domain, plus fakes for the store / publisher / email sender | No real infrastructure — a fake store is a ten-line class, not a test container |
| Handler tests | Parsing, validation, status codes, the response shape | The handler with a fake application layer behind it | No real store, no real queue — a handler test that needs DynamoDB is an integration test wearing a unit test's name |
| Composition root test | The wiring itself | The real entry point, once, as a smoke test | No business assertions — if the root test checks a business rule, the rule lives in the wrong place |

The shape of the rule is the same as the layer rule: a test may
reach inward, never outward. A domain test reaches nothing. An
application test reaches the domain and its fakes. Only the
composition root test reaches the real infrastructure — and there
is exactly one of those per entry point, marked slow, run on every
push but not on every save.

### Worked example: the async user registration API

The registration flow from the AWS case has four pieces, and each
one has a natural test home:

- **Domain — the email and idempotency rules.** `shared/models.py`
  in the Azure case has no Azure imports, so its tests need no
  fixtures at all: an invalid email is rejected, a duplicate
  idempotency key is refused, `pending -> active` is the only
  transition the state machine allows. These tests run in
  milliseconds and never fail because a network was slow.
- **Application — the register use case.** The handler's
  orchestration (validate, write pending user, publish event,
  return 202) is tested with a fake store and a fake publisher —
  two in-memory classes that record what they were called with.
  The test asserts the store received a pending user and the
  publisher received one event, and that a duplicate key writes
  nothing twice. No DynamoDB, no SQS, no credentials.
- **Handler — the HTTP boundary.** One test per status code: 202
  on a valid body, 400 on a bad email, 409 on a duplicate, 400 on
  invalid JSON. The store behind the handler is the same fake. A
  handler test that fails tells you the boundary is wrong, not
  that the database is down — and that distinction is the whole
  point of the separation.
- **Composition root — one smoke test.** Start the real entry
  point, send one registration, assert a 202 comes back. It
  touches the real table and the real queue, so it runs against a
  local emulator or a throwaway environment, and it is the only
  test allowed to be slow. If it fails, the wiring is wrong — a
  missing environment variable, a wrong table name — and nothing
  else is a suspect.

The same shape fits the NodeJS BookingApi: `validate.js` is domain
and is tested with no server at all; the server is tested with a
fake store passed into `createServer` (the composition root already
receives its config — the next step, from the 30 Nov note, is
passing the store in too, so a test can hand it a temp directory
without the server knowing what a filesystem is); the persistence
itself is tested in `store.js` alone, against a temp file.

### Fakes live in one place, and they are boring on purpose

A fake is a class that records calls and returns canned answers.
It is not a mock framework, and it is not clever:

- **One fake per port, shared by every test.** The fake store is
  used by the application tests and the handler tests. Two fakes
  for the same port will drift apart, and a test will pass
  against one and fail against the other — the same drift the
  26 Nov note warned about for shared rules in vertical slices.
- **A fake never contains a business rule.** If the fake store
  enforces "stock never goes below zero", the rule is tested
  against the fake's copy of it, not the real one. The rule lives
  in the domain or the store; the fake just stores what it is
  given and returns what it was told to return.
- **A fake that needs configuration is a smell.** If the test has
  to teach the fake how to behave for this one case, the boundary
  is wrong — the handler is asking the store a question the store
  should not be asked. Fix the boundary, not the fake.

### The failures this catches, and the ones it does not

Testing per layer catches the wiring mistakes that a single
end-to-end test hides: a handler that builds its own store (the
30 Nov failure mode) cannot be tested without the database, so
the test suite itself reports the violation — the handler test
needs a live database, which is the test telling you the boundary
is broken. A domain rule tested only through the HTTP layer fails
for HTTP reasons (a serialisation bug) and the team debugs the
wrong layer for an hour.

What it does not catch: the layers can each be correct and the
system still wrong, because the contract between two layers was
never written down. The composition root smoke test is the only
test that exercises the real wiring, and one smoke test per entry
point is the minimum, not the ideal — a contract test per port
(the store really does reject a duplicate key, the queue really
does deliver the event) belongs in the integration suite, run
against the emulator before every deploy.

### The speed rule

Domain and application tests run in under a second for the whole
suite, on every save. Handler tests run in seconds, on every
commit. The composition root smoke test runs in tens of seconds,
on every push. If a unit test takes seconds, it is touching
something it should not be — find the network call, the sleep,
or the real filesystem, and move it behind a fake. A slow test
suite is not a minor annoyance; it is the reason developers stop
running the tests, and a test suite nobody runs is documentation
with a green badge.

## 2026-12-05 — Ports and adapters (hexagonal architecture)

The last five sections built one rule: dependencies point inward,
and the domain never knows about the outside world. Ports and
adapters make that rule explicit instead of implied. The shape is
the same layers with the arrow drawn on the diagram — the domain
defines the interfaces it needs (the ports), and infrastructure
provides the implementations (the adapters). Nothing in the domain
changes. What changes is who owns the contract: not the database
driver, not the framework, the domain.

### The port is a domain question, not a database answer

A port is an interface the domain defines, in the domain's own
language. It says what the domain needs, never how the outside
world provides it:

```python
# domain/ports.py — no imports from any framework or database
from typing import Protocol

class BookingStore(Protocol):
    """What the booking domain needs from storage.

    The domain asks: save this booking, find one by id, list the
    bookings for a day. It never asks for a SQL query, a Cosmos
    container, or a partition key — those are adapter concerns.
    """
    def save(self, booking: "Booking") -> None: ...
    def get(self, booking_id: str) -> "Booking | None": ...
    def for_day(self, day: str) -> list["Booking"]: ...
```

Three things to notice. The names are domain names — `save`,
`get`, `for_day` — not `insert_row` or `query_container`. The
types are domain types — a `Booking`, not a database row. And
there is no mention of the storage technology anywhere in the
file. If the interface mentions SQL, a partition key, or a queue
name, it is not a port; it is a database client wearing a domain
costume, and the domain now depends on the database through a
thinner wall.

The rule for writing a port: **describe the need from the
domain's side of the wall.** If you can read the interface
without knowing which database the system uses, it is a port. If
reading it tells you the database, the leak has already happened.

### The adapters: one port, two implementations

The same port, provided twice — once for tests, once for
production. The in-memory adapter is the fake the testing section
(2 Dec) relied on; the Postgres adapter is the real one. Both
implement the same contract, so the domain cannot tell them apart:

```python
# infrastructure/adapters.py
class InMemoryBookingStore:
    """Adapter for tests and local dev. No database, no network."""
    def __init__(self) -> None:
        self._bookings: dict[str, Booking] = {}

    def save(self, booking: Booking) -> None:
        self._bookings[booking.id] = booking

    def get(self, booking_id: str) -> Booking | None:
        return self._bookings.get(booking_id)

    def for_day(self, day: str) -> list[Booking]:
        return [b for b in self._bookings.values() if b.day == day]


class PostgresBookingStore:
    """Adapter for production. Translates domain types to rows."""
    def __init__(self, conn) -> None:
        self._conn = conn

    def save(self, booking: Booking) -> None:
        self._conn.execute(
            "INSERT INTO bookings (id, day, payload) "
            "VALUES (%s, %s, %s) "
            "ON CONFLICT (id) DO UPDATE SET payload = EXCLUDED.payload",
            (booking.id, booking.day, booking.to_json()),
        )

    def get(self, booking_id: str) -> Booking | None:
        row = self._conn.execute(
            "SELECT payload FROM bookings WHERE id = %s",
            (booking_id,),
        ).fetchone()
        return Booking.from_json(row[0]) if row else None

    def for_day(self, day: str) -> list[Booking]:
        rows = self._conn.execute(
            "SELECT payload FROM bookings WHERE day = %s ORDER BY payload->>'time'",
            (day,),
        ).fetchall()
        return [Booking.from_json(r[0]) for r in rows]
```

The Postgres adapter is where the SQL lives — all of it, and only
there. The translation between the domain's `Booking` and the
row's `payload` column happens at the boundary, in the adapter,
never in the domain. That is the same rule as the 22 Nov section
("the domain should return its own types; the infrastructure
layer translates at the boundary"), now with a name and a place
to put the translation. The composition root (30 Nov) chooses
which adapter to wire in — in-memory for the test run, Postgres
for production — and the domain, the application layer, and the
handlers never learn which one they got.

### When the indirection earns its keep

Ports and adapters are not free. Every port is an interface to
maintain, every adapter is a translation to write, and a system
with ten ports has ten seams a new developer must learn. The
shape earns its keep in three situations, and only those three:

| Situation | Why the port pays for itself |
|---|---|
| The store or queue will be swapped | A second adapter is a new file, not a rewrite — Postgres today, Cosmos tomorrow, and the domain never notices |
| The boundary must be tested without the real thing | The in-memory adapter makes the domain tests run in under a second (the 2 Dec speed rule) instead of waiting on a database |
| Two implementations must coexist | Tests use the fake, production uses the real one, and both run against the same port — the contract is the shared truth |

The honest inverse: a system with one adapter, no swap planned,
and a test suite that is happy with a real database does not need
a port. Plain layers — the handler calls the store directly, the
store is one class — are simpler, and simpler is better until
there is a second implementation or a test that cannot wait for
the database. Adding a port in advance of either is
over-abstraction, the failure mode the 22 Nov section warned
about: an interface that exists only to forward calls.

### The failure modes

**Leaky ports.** The port's method takes a database cursor, a
partition key, or a SQL string. The domain now depends on the
database's shape, and swapping the adapter means changing the
domain — the exact failure the port was supposed to prevent.
The test: read the port without knowing the infrastructure. If
it tells you the database, rewrite it.

**Adapter logic creeping into the domain.** A business rule
hides in the adapter because it was convenient there — the
Postgres adapter silently skips bookings older than a year, or
the queue adapter retries a payment three times. The rule is now
untestable without the database, invisible to the domain tests,
and different in the in-memory adapter, so tests pass and
production behaves differently. Rules live in the domain; the
adapter translates and transports, nothing more. If a behaviour
differs between the two adapters, the port has a hole in it —
find the rule, move it inward.

**Over-abstracting a one-adapter system.** A port for the email
sender, a port for the clock, a port for the logger — each with
one implementation, each tested only through the one adapter that
exists. The indirection buys nothing and costs a reader their
afternoon. One adapter, no swap on the horizon, no test that
needs a fake: write the concrete class, and extract the port the
day the second implementation appears. Refactoring toward the
port is cheap; maintaining ten unused ports is not.

### The test for this part

For the booking store above: run the domain's test suite twice —
once wired to the in-memory adapter, once wired to Postgres
against a local database. The domain tests must pass identically
both times, with no test changed between the two runs. If a test
has to change, the port is leaking something the domain depends
on, and the difference between the adapters is a bug, not a
feature. That test is the contract test in miniature; the next
section makes it a first-class part of the suite.

## 2026-12-06 — Testing the adapters: contract tests that prove two adapters honour the same port

The previous section ended with the contract test in miniature:
run the domain's tests twice, once against the in-memory adapter
and once against the real store, and change nothing between the
runs. This section makes that a first-class part of the suite. The
idea is simple enough to state in one sentence — a port is a
contract, and two adapters honouring it must be interchangeable —
and the work is in making the sentence testable.

### One suite, two wirings

A contract test is a test written against the port, not against an
adapter. It knows the port's operations and the promises the port
makes, and nothing about how any adapter keeps them. The suite is
parameterised by a factory that builds an adapter, and the same
suite runs once per adapter:

```typescript
// The contract: every BookingStore must keep these promises.
// The suite takes a factory, not a store — the same tests run
// against the in-memory fake and the Postgres adapter.
function bookingStoreContract(makeStore: () => BookingStore) {
  test("save then load returns the same booking", async () => {
    const store = makeStore();
    await store.save(booking);
    expect(await store.load(booking.id)).toEqual(booking);
  });

  test("a missing id returns null, never throws", async () => {
    const store = makeStore();
    expect(await store.load("no-such-id")).toBeNull();
  });

  test("two bookings never collide on the same slot", async () => {
    const store = makeStore();
    await store.save(first);
    await expect(store.save(conflicting)).rejects.toThrow(SlotTaken);
  });
}

// The wirings. The fake runs on every commit; the real store runs
// in CI, against a local database, at least once a day.
describe("in-memory", () => bookingStoreContract(() => new MemoryStore()));
describe("postgres", () => bookingStoreContract(() => new PostgresStore(testDb)));
```

Three details matter. First, the factory must build a store in
exactly the state the tests assume — an empty store, every time.
If the Postgres wiring reuses a database with yesterday's rows in
it, the tests fail for reasons that have nothing to do with the
adapter, and the team learns to ignore the suite. A fixture that
creates a fresh schema (or truncates the tables) per run is part
of the contract test, not an afterthought. Second, the suite must
not import anything adapter-specific — no SQL, no connection
string, no in-memory helper. The moment a test reaches past the
port, it stops being a contract test and becomes an adapter test
wearing a disguise. Third, the suite runs the same seed data for
both adapters. The same fixture builder, the same bookings, the
same times — if the two runs use different data, a difference in
results proves nothing about the adapters.

### What belongs in the contract suite, and what does not

The suite tests the behaviours the port promises. For the booking
store: saving then loading returns the same booking; a missing id
returns null instead of throwing; a conflicting booking is
rejected with the error the port documents; listing returns
bookings in the order the port documents. That last one is the
trap. If the port does not document an order, the suite must not
assert one — Postgres returns rows in insertion order until it
does not, and the in-memory adapter returns them in id order, and
both are correct against an unspecified port. An assertion about
unspecified behaviour is not a test; it is a landmine that goes
off the first time an adapter is swapped for a legitimate reason.

Adapter-specific behaviour belongs in adapter-specific tests, next
to the adapter. The Postgres adapter's connection pooling, its
retry on a dropped connection, the in-memory adapter's speed —
none of these are promises the port makes, and testing them
through the contract suite only couples the suite to one adapter's
implementation. The split is the same as the layer split from the
first section: the contract suite is the domain's view of the port,
and the adapter tests are the adapter's view of itself.

### When the adapters disagree

A disagreement is never resolved by weakening the test. There are
exactly three causes, and they are fixed in order:

1. **The port is under-specified.** The test asserts something
   the port never promised — the listing order, the exact error
   message, whether a save overwrites or rejects. Fix the port
   first: write the promise down, in the port's own documentation,
   then fix the adapters to keep it. A test that fails because the
   port was vague is the test doing its job.
2. **One adapter is wrong.** The port specifies the behaviour and
   one adapter does something else. Fix the adapter. The
   in-memory fake is the usual suspect here — it was written to
   pass the tests, so it passes them, and the real adapter is the
   one that has to be checked. But the fake can be wrong too, and
   a fake that is wrong is worse than a fake that is missing: the
   domain tests pass against a lie, and the lie ships.
3. **The behaviour is genuinely adapter-specific.** The port
   cannot promise it, and the test should not assert it. Move the
   assertion out of the contract suite and into the adapter's own
   tests, and write down in the port why the behaviour is left
   open — the next reader should not have to rediscover the
   reason.

The order matters because the most common mistake is to start at
step 2: fix the adapter to match the test, when the test was
asserting something the port never said. That produces an adapter
that matches a test suite instead of a contract, and the next
adapter has to match the same accident.

### The fake must not be the only adapter that runs

A contract suite that only ever runs against the fake proves
nothing. The fake was written by the same person who wrote the
tests, against the same understanding of the port — if the
understanding is wrong, the fake and the tests are wrong together,
and they agree with each other all the way to production. The
suite earns its keep only when it runs against the real adapter,
and the real adapter is the slow one, so the cadence is the
decision: run the fake on every commit (fast, in the inner loop),
run the real adapter in CI on every push if it is fast enough, and
at least nightly if it is not — the same nightly cadence as the
vulnerability scan from the DevOps notes. A contract suite that
runs against the real store once a week is still worth more than a
suite that runs against the fake a hundred times a day, because
the fake cannot surprise you and the real store can.

A failing contract test blocks the merge, not the deploy. By the
time a disagreement is found at deploy time, the adapter is
already in production and the fix is a rollback. The suite is a
merge gate: the port's promises are the kind of thing that should
never reach main broken, because everything above the port — the
domain, the use cases, the API — was written against those
promises.

### The test for this part

For the booking store above: run the contract suite against both
adapters, then deliberately break one — make the Postgres adapter
return bookings in insertion order instead of the order the port
documents — and confirm the suite catches it. Then fix the port
instead of the adapter: delete the ordering promise from the port,
remove the assertion from the suite, and confirm the suite passes
against both adapters again. The second half of the test is the
point: a suite that cannot tell a broken adapter from an
under-specified port will be weakened the first time it fails for
the wrong reason, and a weakened suite is a suite nobody trusts.

## 2026-12-07 — When the adapter fails at runtime: timeouts, retries, and circuit breakers at the port boundary

The contract tests from yesterday prove the adapters honour
the port when the store is healthy. Production is the other
case: the store is slow, the store is down, the store answers
half the requests and times out on the rest. The question is
not whether the adapter fails — it will — but where the
failure is handled, and the answer is at the port boundary,
in the adapter, never in the domain. The domain code that
books a slot should never know that Postgres was slow; it
should receive a result or an error in the port's own language,
and the adapter is the layer that translates a network failure
into one of those.

### Timeouts belong to the caller, not the default

Every adapter call needs a timeout set deliberately, and the
default is never the right one: a database driver's default
timeout is usually thirty seconds or none at all, which is a
promise that a slow store can hold a request — and the thread
or worker behind it — for half a minute. A booking request
that waits thirty seconds has already failed for the patient;
the only question is whether the system admits it at three
seconds or at thirty. Set the timeout from the caller's
budget, not the store's patience: if the API promises a
response in two seconds, the adapter timeout is shorter than
that, and the error it produces is a domain error — "the
booking store is unavailable" — not a raw driver exception
leaking through the port.

The timeout is also a property of the operation, not the
adapter. A read that lists available slots can wait a little
longer than a write that confirms a booking, because the
write holds a lock the read does not. One timeout for the
whole adapter is a compromise that is wrong for both
operations; per-operation timeouts, named in the port next to
the operation they protect, are the honest version.

### Retries: only what is safe to repeat, and only with a budget

A retry is a second attempt at an operation, and the only
operations worth retrying are the ones that are safe to
repeat. A read is safe. A booking write is not — retrying a
write that actually succeeded, but whose response was lost,
books the slot twice. The port must say which operations are
idempotent, and the adapter may only retry those. The
idempotency-key pattern from the Python notes is the same idea
at the API boundary: the retry carries the same key, and the
second attempt is recognised as a repeat, not a new booking.

Retries also need a budget, because an adapter that retries
forever is a denial-of-service attack on its own database.
Three attempts with exponential backoff and jitter — 100ms,
then 200ms, then 400ms, each with a random spread so a fleet
of adapters does not retry in lockstep — is a budget, not a
hope. And the budget is shared with the timeout: a retry
that starts after the caller's deadline has passed is work
the caller will never see, so the adapter stops retrying when
the deadline arrives, not when the attempt count runs out.
A retry that ignores the deadline is the adapter optimising
for its own success rate at the caller's expense.

### The circuit breaker: stop asking a store that is down

Retries protect against a failure that is brief. A store that
is down for ten minutes is not brief, and retrying against it
is just load on a system that cannot answer. The circuit
breaker is the adapter's memory: after a threshold of
consecutive failures — five, say, or half the requests in a
minute — the breaker opens, and calls fail immediately
without touching the store. The domain gets its error in
milliseconds instead of after a timeout, the store gets
silence instead of a retry storm, and after a cooling-off
period the breaker lets one probe through. If the probe
succeeds, the breaker closes and traffic resumes; if it
fails, the breaker opens again and the wait restarts.

The breaker state belongs in the adapter, next to the port it
protects, because the breaker is a fact about the store, not
about the domain. And the open state must be visible: a
breaker that opens silently is indistinguishable from a bug,
so the adapter logs the transition and exposes it — a
health endpoint, a metric — the same way the contract suite
exposes whether the port's promises hold. An operator who
cannot see the breaker cannot tell a down store from a slow
one, and will debug the wrong thing.

### Degrade the feature, not the request

The point of all three mechanisms is the same: a slow
database should degrade the feature, not the whole request.
The bookings page can show slots from a cache, or show a
clear "try again in a moment" for the booking action, while
the rest of the page works. That is graceful degradation, and
it is only possible because the failure is handled at the
port boundary: the domain receives a typed error, decides
what the user sees, and the rest of the system carries on.
An adapter that lets a driver exception propagate turns a
store failure into a 500 for every route that touches the
store, including the ones that could have answered from a
cache. The port boundary is where a failure stops being a
database problem and starts being a product decision.

### The test for this part

Take the booking store from yesterday and put a failing
adapter behind the same port: one that sleeps past the
timeout, one that fails twice then succeeds, one that fails
forever. The timeout adapter must return the port's
unavailable error in under the caller's budget. The flaky
adapter must succeed on the retry, and the retry count must
be visible in the log. The dead adapter must trip the breaker
after the threshold, and the next call must fail immediately
— measure it, in milliseconds, not in the timeout. Then run
the contract suite against all three: the suite should pass
against the flaky adapter and fail against the dead one, and
the failure should name the port promise that broke, not the
driver error underneath it.
## 2026-12-08 — The composition root's remaining half: wiring the failure policy per environment

### The policy is configuration, not code

Yesterday's part gave each adapter a timeout, a retry budget, and a circuit breaker. Today's question is who decides the numbers, and the answer is the composition root — the one place that constructs adapters — because the numbers are not properties of the port or the domain, they are properties of the environment the system is running in. A booking store that is ten milliseconds away on the same machine in development is a hundred milliseconds away across a network in production, and a timeout that is right for one is wrong for the other. The root reads the policy from configuration — a table, per adapter, per environment — and passes the numbers into the adapter's constructor. The domain never sees them, the adapter never chooses them, and the port never mentions them. The port promises behaviour; the policy decides how hard the adapter tries to keep that promise.

The policy table is data, and it should look like data: one row per adapter, with a timeout, a maximum retry count, a retry budget in milliseconds, and a breaker threshold. Something like: the booking store gets a 200 ms timeout and two retries in production, a 50 ms timeout and no retries in development, and a 500 ms timeout with three retries in the test environment, where the store is deliberately slow. The exact numbers matter less than the shape: the table is reviewed, versioned, and changed without touching code, because the day the store gets slower is not the day to redeploy the domain. A policy that lives in code is a policy that can only be changed by the person who can deploy; a policy that lives in configuration can be changed by the person who is watching the dashboard.

### What changes per environment, and what must not

Three things change per environment, and they change for different reasons. Timeouts change because distance changes: local development talks to a store on the same machine, staging talks to a store in the same cloud region, production talks to a store that may be across an availability zone. Retry budgets change because the cost of waiting changes: in development, a retry that hides a bug is worse than a failure that exposes it, so development retries nothing and fails fast and loud; in production, a retry that hides a transient blip is the difference between a booked appointment and a patient who gives up. Breaker thresholds change because blast radius changes: a breaker that opens after five failures in production protects the store from a retry storm; in development, the same threshold would trip constantly against a store that is being restarted by hand, and the developer would learn to ignore the breaker, which is worse than not having one.

Two things must not change per environment. The port contract must not change: the same contract suite runs against the development adapter and the production adapter, and a policy that lets an adapter break its promise in one environment has broken the port, not tuned it. And the error the domain receives must not change: the adapter translates a timeout, an exhausted retry budget, and an open breaker into the same typed `unavailable` error in every environment, so the domain's decision — degrade the feature, show "try again in a moment" — is identical everywhere. If the domain behaves differently in production than it does in development, the cause is not the environment, it is a policy that leaked into the domain's decisions.

The sharpest version of this rule is about the test environment. The test adapter is deliberately slow and deliberately flaky, and its policy is deliberately generous — long timeouts, several retries — because the test is exercising the retry logic, not the store. A team that copies the production policy into the test environment will watch its contract suite fail intermittently and conclude the suite is flaky, when the suite is doing its job and the policy is wrong. The policy is part of the test setup, not part of the system under test.

### The root must be testable, and the test is a wiring test

A composition root that reads configuration and constructs adapters is code, and code that is never tested rots. The test for the root is a wiring test: give the root the development configuration and assert that it builds the development adapter with a 50 ms timeout and no retries; give it the production configuration and assert the 200 ms timeout and two retries; give it a configuration with a missing row and assert that it fails at startup, loudly, naming the missing adapter — because a missing policy row that defaults silently to "retry forever" is a production incident written in configuration. The wiring test also asserts the negative: the domain object the root returns must not hold a reference to the configuration, the adapter's concrete type, or the policy table. The root's job is to make the decisions once, at startup, and then disappear; a domain that can ask the root for a different timeout mid-request is a domain that has acquired a second job.

Startup failure is a deliberate choice. A policy that cannot be parsed, a timeout of zero, a retry budget smaller than one timeout — these are caught at startup, before the first request, because a system that starts with a broken policy will fail its first patient at the worst possible moment. Fail-fast at startup is the composition root's version of the contract suite: the same instinct, applied to wiring instead of behaviour. The operator who sees the service refuse to start with "booking store policy: retry budget 100 ms is less than timeout 200 ms" can fix it in a minute; the operator who sees timeouts in production has to guess whether the policy or the store is at fault.

### The policy belongs in the same review as the adapter

A change to the failure policy is a behaviour change, and it deserves the same review as a change to the adapter. Raising the booking store's timeout from 200 ms to 500 ms is not a tuning tweak; it is a decision that every booking request may now wait half a second, which is a decision about the patient's experience, and it should be reviewed by someone who has seen the latency dashboard. The pull request that changes the policy table should carry the reason — "p95 store latency rose to 180 ms after the region migration" — and the number it expects to see afterwards. A policy change without a reason is a guess, and guesses in production configuration are how a system acquires a timeout that nobody remembers setting and nobody dares to change.

That is also why the policy table lives next to the adapter it governs, in the same repository and the same pull request when they change together. The adapter and its policy are a pair: the adapter implements the port's promise, the policy decides how hard it tries. Reviewing one without the other is reviewing half the behaviour.

### The test for this part

Take the booking store adapter from yesterday and write the composition root for it: a root that reads a policy table — timeout, max retries, retry budget, breaker threshold — and constructs the adapter. Write the wiring test: development configuration must produce a 50 ms timeout with no retries; production configuration must produce 200 ms with two retries and a 500 ms budget; a configuration missing the booking store row must fail at startup naming the adapter; a configuration with a retry budget smaller than one timeout must fail at startup naming the inconsistency. Then run the contract suite against the adapters the root builds in each environment and confirm the suite passes identically in both — the policy changes how hard the adapter tries, never what it promises. Then change the production timeout in configuration only, restart nothing but the process, and confirm the new timeout is in effect; if the change required a code edit, the policy is not configuration yet.

## 2026-12-09 — When an adapter cannot be built at all: the missing store, the absent credential, and the half-wired system

### The root has three choices, and the domain gets none of them

Yesterday's part gave the composition root a policy table: timeouts, retries, breakers, per adapter, per environment. That assumed the adapters could be built. Today is the case where one cannot — the booking store's connection string is missing, the credentials file is absent, the configuration names a store the code has never heard of. The root has three choices, and the choice is the root's, made once at startup. The domain gets no say, because the domain's job is to use the port, and a domain that checks whether its store exists before every call has acquired a second job and lost its focus.

The three choices are: fail fast, start degraded, or fall back. Fail fast means the process refuses to start, with a message that names the adapter and the missing piece. Start degraded means the process starts without that adapter, and the feature it served is visibly off. Fall back means the root builds a different adapter for the same port — an in-memory stand-in, a read-only cache, a null object — and the system runs on that instead. Each choice is right for some adapters and wrong for others, and the difference is whether the adapter is essential, whether the fallback keeps the port's promise, and whether the degraded state is visible.

### Fail fast is the default for essential adapters

A booking system without its booking store is not a booking system. If the root starts anyway, the first patient to book discovers the failure, and they discover it as a broken booking, not as a clean error at startup. Fail fast exists to move that discovery from the first patient to the deploy, where it costs a failed start instead of a lost appointment. The startup failure must name the adapter and the missing piece — "booking store: DATABASE_URL is not set" — because the operator who reads it at 2 a.m. needs to know what to fix, and a stack trace three calls deep does not say that. A null pointer in a request handler is the same failure, found later, by the wrong person, with less information.

Fail fast is also the default because the alternatives are worse for essential adapters. A booking store that falls back to an in-memory store is a booking system that loses every booking on restart, and it will do so silently, because nothing in the request path says "this booking is stored in memory and will vanish". The fallback has changed the promise — from durable to ephemeral — and a promise changed silently is a lie the system tells its users. If the fallback is genuinely acceptable, its contract must say so, and the health endpoint must report it, and the team must have decided that in advance, not discovered it after a restart.

### Start degraded, but make the degradation visible

Some adapters are optional, and for those, starting without them is the right choice. The analytics sink can be absent; the system books appointments just fine without it, and refusing to start over a missing analytics credential would be a worse failure than running without analytics. The discipline is that degraded must be explicit and visible. The health endpoint reports the adapter as missing. The startup log says so, once, clearly. The feature the adapter served is off, and anyone looking can see it is off. Silent degradation is the failure mode: a system that runs for a month without analytics, and nobody notices, because nothing said the sink was missing and the dashboards simply have a gap that looks like a quiet month.

Visibility has a second purpose: it makes the degraded state a decision, not an accident. A feature flag that is off because the adapter is missing is a fact the team can see and a fact they can change. A feature that silently does nothing is a fact nobody owns. The root should therefore report the state of every adapter at startup — built, degraded, fallback — in one place, in the log and on the health endpoint, so that the state of the system is a thing that can be read, not a thing that has to be inferred from missing data.

### Partial wiring is the worst state of all

There is a fourth outcome, and it is the one the root must never produce: adapter A builds, adapter B fails, and the system starts with A only. This is the half-wired system, and it is worse than failing fast, because it passes the smoke tests and fails the real patients. The health check that only probes A says healthy. The deploy looks green. And then a patient books an appointment that needs B, and the booking fails in the request path, where the error is a surprise instead of a decision.

The rule is therefore simple: either every essential adapter builds, or the process exits. The root validates the whole configuration before constructing anything — every required credential present, every named adapter known, every policy row sane — so that a missing credential is caught before any adapter is built, not halfway through wiring, with one adapter holding a connection and the process about to exit. Validation first, construction second, and no construction until the validation has passed for every essential adapter. An optional adapter may fail and be reported degraded; an essential adapter may not fail at all, and if it does, nothing else is built.

### The decision, written as a table

The choice can be written down, per adapter, in the same place as the policy table from yesterday, because it is the same kind of decision: configuration about how the system behaves in an environment, reviewed like code. Essential adapters fail fast when they cannot be built. Optional adapters start degraded, visibly. A fallback is used only when its contract keeps the port's promise, or when the promise it changes is written down, reviewed, and reported on the health endpoint. Nothing is silent, nothing is half-wired, and the domain never knows any of it happened — it receives implementations of its ports, or the system does not start.

This is also why the root validates policy alongside availability. A policy row that says the booking store gets a 200 ms timeout is meaningless if the booking store cannot be built; a retry budget smaller than one timeout is a broken policy, and a missing credential is a broken configuration, and both are caught at the same point — startup, before the first request, with a message that names the problem. The operator who sees the service refuse to start with "booking store: DATABASE_URL is not set" can fix it in a minute. The operator who sees booking failures in production has to guess whether the store, the policy, or the wiring is at fault, and guessing is what the root exists to prevent.

### The test for this part

Take the booking store adapter and the composition root from yesterday, and write the wiring tests for the unbuildable case. A configuration with the store's connection string missing must fail at startup, naming the booking store adapter and the missing value — and it must fail before any other adapter is constructed, which the test proves by asserting that no connection was opened. A configuration with an optional adapter missing — the analytics sink — must start, must report the sink as degraded on the health endpoint, and must log the absence once at startup. A configuration that falls back to an in-memory store must pass the contract suite against the fallback, and must report the fallback on the health endpoint with its contract — ephemeral — visible, so that no reviewer can mistake it for the durable store. Then break the configuration in the way that produces partial wiring — a valid store and an invalid second essential adapter — and confirm the process exits without serving a single request. If the system starts with one essential adapter and without another, the root has a hole, and the hole is the test's job to find before a patient does.

## 2026-12-10 — The adapter registry: one root, many environments, and how the same domain runs against a test double, a local store, and the production store without a code change

The root from the last two days now wires one environment well: it validates the configuration, builds every essential adapter or exits, and reports the degraded ones. But a system does not have one environment. It has at least three: the test suite, where the booking store is an in-memory double; the developer's laptop, where it is a local database; and production, where it is the real store. The question is how the root serves all three without becoming three roots, or one root full of if-statements that know too much about where it is running.

### The registry: a table, not a branch

The answer is a registry: a table that maps each port to its named implementations, and an environment name that selects a row of the table. The booking store port has three implementations — the in-memory store, the local Postgres store, the production store — and the registry says which one the environment named "test", "local", or "production" uses. The root does not decide; it looks the implementation up. The domain never sees the registry at all: it receives implementations of its ports, as it always has, and nothing in the domain knows whether the store it is talking to is real.

The point of the table is that the wiring decision is data, reviewed like code, in one place. An if-statement in the root that says "if this is a test, use the fake" is a wiring decision hidden in control flow, and it grows: one branch for tests, one for local, one for the staging environment someone added last month, until the root is a decision tree that nobody can read and every environment has its own accidental wiring. A table can be read in one glance, and a table can be wrong in a way that is visible: a row that maps the production environment to the in-memory store is a mistake anyone reviewing the table can spot, while the same mistake inside a branch is a mistake that ships.

### Registration is explicit, and unknown names fail at startup

A registry only helps if it is closed: every name it contains is a name the team registered, and a name it does not contain is an error, caught at startup, naming the port and the missing implementation. This is the fail-fast rule from yesterday applied to the wiring table itself. A configuration that asks for a store called "postgres-cluster-2" that nobody registered is not a configuration the system should guess at; it is a typo, or a half-finished change, and the system should refuse to start and say so. The same applies to the environment name: an environment called "prod" when the table has "production" is a misspelling that would otherwise wire the system with defaults nobody chose, and the root must treat an unknown environment exactly as it treats a missing credential — as a reason not to start.

The test double earns its place in the registry the same way the real store does: by passing the contract suite for its port. An in-memory store that passes the booking store's contract suite is a legitimate implementation of that port, and the tests that run against it are testing the domain, not the double. A double that does not pass the suite is not a test aid; it is a second system with its own behaviour, and the tests that use it are testing something that will never run in production. The registry makes "test" an environment like any other, not a special case — the same root, the same validation, the same failure rules, with a different row of the table.

### The environment is one value

There is a discipline that makes the registry work, and it is that the environment is a single value, not a pile of per-adapter variables. One name — APP_ENV, or its equivalent — selects the whole wiring table. The alternative is the system where the store is chosen by one variable, the message queue by another, and the analytics sink by a third, and the combination that actually runs in staging is a combination nobody wrote down and nobody tested, because it was assembled from five independent switches. A single environment name means the combinations that exist are the rows of the table, and the combinations that do not exist cannot happen. It also means the policy table from the day before yesterday is per environment in the same way: the timeouts and retry budgets for "test" are the test row, and the production row is a different, reviewed set of numbers.

This is also what keeps local development honest. A developer who runs the system locally gets the "local" row: the local store, the local queue, the analytics sink degraded and reported as such. They do not get a hand-built wiring that differs from production in ways nobody recorded, and they do not get production's wiring on their laptop, which is how a developer's test booking ends up in the real store. The registry is the thing that makes "works on my machine" a statement about the code rather than about the wiring, because the wiring on their machine is a row in the same table as the wiring in production.

### The test for this part

Take the booking store adapter and the composition root, and build the registry with three rows: test, local, and production. Give each row a different store implementation, and confirm the in-memory store passes the same contract suite as the real one. Then run the system under each environment name and confirm the health endpoint reports which implementation is wired, so that the wiring is readable at runtime, not only in the table. Then break it in the ways that must fail: an environment name the table does not contain, a port name the registry does not contain, and a row that maps production to the in-memory store — and confirm each one fails at startup with a message that names the port and the missing or wrong implementation. If any of those starts the system, the registry has a hole, and the hole is the test's job to find before a developer's test booking lands in the production store.

### When the port changes: versioning an interface without breaking every adapter (2026-12-11)

A port is a promise, and promises change. The clinic adds a waitlist, so the booking port gains a method; the payment provider changes its webhook, so the notification port drops one. The question is never whether the port changes — it is whether the change breaks every adapter at once, silently, on a Friday. The rule that prevents that: a port is versioned, and a version is never edited in place.

### Additive first, breaking never in place

Most port changes do not need a new version. A new method is added; an existing method gains an optional parameter with a default; a result gains a field the caller may ignore. These are additive changes: every existing adapter still compiles, still passes the contract suite, and still wires. The discipline is in the review: the change is additive only if an adapter written against the old port still satisfies the new one without being touched. If any existing adapter must change, the change is breaking, whatever the diff looks like.

A breaking change — a method signature that changes, a method that disappears, a result field that changes meaning — gets a new port, not an edited one. `BookingStore` becomes `BookingStoreV2`, the old port is marked deprecated with a removal date, and the two coexist. The removal date is written in the port file on the day the new version lands, and it is a date, not a sentiment: "remove after 2027-03-01" can be checked by a test; "remove soon" cannot.

### The migration adapter

During the overlap, the old port is served by a migration adapter: a thin wrapper that implements the old port by calling the new one. It exists so that the one adapter nobody has time to rewrite — the legacy store, the third-party integration — keeps working while its owner migrates. The migration adapter is the only place allowed to translate between versions, and it is deleted on the removal date along with the old port. Two rules keep it honest: it adds no behaviour of its own, so a bug in it is a translation bug and nothing else; and it is covered by the same contract suite as a real adapter, run against both ports, so a drift between the versions shows up as a failing test instead of a wrong booking.

### The registry enforces the version

The registry from the previous section is where versioning stops being a convention and becomes a check. Every adapter declares the port version it implements, and every row in the registry names the minimum port version the environment requires. Production refuses to wire an adapter whose declared version is below the minimum, and it fails at startup with a message that names the adapter, the port, and the versions — the same fail-fast rule as a missing adapter. A deprecation warning is logged when an adapter implements a deprecated version, so the team sees the countdown in the logs long before the removal date arrives. The version check is a startup check, not a runtime one: a version mismatch discovered mid-booking is a data problem, and a version mismatch discovered at startup is a deployment problem, which is the cheaper kind.

### The test for this part

Take the booking store port and add a method — a waitlist, or a cancellation reason — as an additive change, and confirm every existing adapter still passes the contract suite untouched. Then make a breaking change: change a method's signature, and instead of editing the port, create `BookingStoreV2` with the new shape, mark the old port deprecated with a removal date, and write a migration adapter that serves the old port from the new one. Run the contract suite against both versions and confirm both pass. Then wire the registry with a minimum version of V2 and an adapter that declares V1, and confirm the system refuses to start, naming the adapter and both versions. Finally, delete the old port and the migration adapter on the removal date — in a test, by advancing the date — and confirm the build fails for any adapter still declaring V1, rather than silently wiring nothing. If a breaking change can land without a new port, the versioning is a comment, not a rule — and comments do not stop Friday deploys.
## Splitting a port: when one interface becomes two (2026-12-12)

The previous section versioned a port; this one asks whether the port should exist at all in its current shape. A port grows the way a drawer grows: one method at a time, each reasonable on its own, until the interface serves two masters and neither of them well. The booking store that also manages the waitlist, the notifier that also writes the audit log — each addition made sense in the week it landed, and the sum is an interface whose callers share nothing but the import.

### The signs a port is two ports

The first sign is disjoint callers: one set of methods is used by the booking flow and a different set by the reporting job, and no caller uses both. The second is the adapter that throws "not supported" for half the methods — an adapter written honestly, telling the team the interface asks for something its backend cannot do. The third is the blast radius: a change to one half of the interface breaks the tests of the other half, because the contract suite cannot tell which half a test belongs to. Any one of these is a smell; two together mean the port has two jobs, and a port with two jobs is two ports wearing one name.

The split follows the callers, not the method count. Each new port gets the methods one caller needs, and nothing else. A method used by both callers is the interesting case: it either belongs to a third, smaller port both depend on, or it is two methods that happen to share a name and should be split with it. The test is the same as the additive test from the versioning section — an adapter written against the old port must still satisfy the new ones without being touched — except now the adapter implements two ports instead of one, and the composition root wires both.

### Who decides, and what the decision costs

The port's owner decides — the core, not the adapter authors. An adapter author will always prefer the port that matches their backend; the core is the only place that sees all the callers, and the split is a decision about the core's shape, not about any one backend. The decision is recorded where the port lives: what was split, why, and which callers moved to which port. A split without a recorded reason is a split the next person will reverse, because they cannot see what it was for.

The cost is paid once, at the split, and it is real: the contract suite is divided, the registry gains a row, and every adapter declares which of the new ports it implements. The migration follows the versioning rules — the old port is deprecated with a removal date, a migration adapter serves it from the new ports during the overlap, and both are deleted on the date. What the split buys is the right to change one half without touching the other: the waitlist can grow a new rule without the booking flow's tests noticing, and a backend that cannot do waitlists stops pretending it can.

### The test for this part

Take a port with a method that half its adapters refuse to implement, and split it: the methods one caller needs in one port, the rest in another, with the shared method — if there is one — in a third port or split with it. Confirm every existing adapter still passes the contract suite, implementing the ports it can and declaring the ones it cannot. Then change one of the new ports — add a method, change a result — and confirm the other port's tests do not move. Finally, check the registry: it refuses to wire an adapter that declares a port it does not implement, and the deprecation of the old port carries a removal date. If the split cannot be made without touching an adapter, the methods were not separable, and the port was one job after all.

## Composing ports: the facade that hides them (2026-12-13)

The previous section split one port into two; this one is the mirror move. Sometimes two ports are always used together, in the same order, with the same failure handling — the booking store and the notifier, the payment port and the receipt port — and every caller repeats the same three-line dance. That repetition is a missing abstraction, but the fix is not to merge the ports back together. It is a facade in the core: one small interface that composes the two ports and owns the dance, while the ports underneath stay separate, separately testable, and separately replaceable.

### When composition is real, and when it is convenience

The sign composition is real is that the sequence has rules. Book then notify, and if notify fails the booking still stands but is flagged; charge then receipt, and if the receipt fails the charge is not rolled back. Those rules — ordering, partial failure, what the caller is told — are business logic, and business logic duplicated across callers will diverge. The facade is where the rules live once. The sign it is mere convenience is that callers only want fewer imports: the sequence has no rules, failures are independent, and the facade would be a bag of pass-through methods. A pass-through facade adds a layer every change must cross and buys nothing; the import was cheaper.

The facade is a core service, not a port. It depends on ports; nothing depends on it through an interface unless a caller genuinely needs to substitute it. This keeps the dependency direction clean: adapters implement ports, the facade composes ports, callers use the facade. The contract suites still run against the ports and their adapters, and the facade gets its own tests with fake ports — including the partial-failure cases, which are the whole reason it exists.

### What the facade must not hide

A facade hides sequence, not failure. If notify fails after a booking, the caller learns the booking stands and the notification is pending — the facade returns that state, it does not swallow the error into a success or collapse it into a failure that invites a duplicate booking on retry. Hiding the ports also does not hide their versions: the registry still wires each port's adapter and enforces each version, and the facade is constructed by the composition root from the wired ports, so a missing adapter still fails at startup, naming the port, not inside the facade at first use.

The cost is one more named thing and one more test file. The return is that the dance exists once: when the rule changes — notify before confirm, receipt only above a threshold — it changes in one place, and every caller inherits it. The split from the previous section and the facade here are the same judgement in opposite directions: interfaces follow callers and rules, not method counts.

### The test for this part

Find two ports every caller uses together and write the facade that owns their sequence, with fake-port tests for the partial-failure cases: second step fails, first step stands, caller is told exactly that. Confirm the contract suites for both ports run unchanged, and the composition root still fails at startup when either adapter is missing. Then try the convenience version — a facade whose methods only forward — and delete it, confirming nothing got harder. If removing the facade changes no caller, it was decoration; if the partial-failure rule exists in two callers, the facade is overdue.

## Testing the composition root itself (2026-12-14)

Every previous section tested the parts: contract suites for ports, fake-port tests for facades, registry checks for versions. None of them tested the wiring — the composition root that chooses adapters per environment and hands the core a working system. Wiring failures are startup failures: the missing adapter, the wrong version, the test double wired into production. They are also the failures every other test is blind to, because every other test constructs its own object graph and therefore tests its own wiring, not the real one.

### What a root test asserts

A composition root test builds the system the way production builds it — same registry, same environment selection, same failure policy — with only the outermost adapters replaced by fakes where a real backend would be slow or costly, and asserts three things. First, completeness: every port the core needs is wired, and removing any one adapter fails startup naming that port, as the facade section required. Second, identity: the adapter wired for each port is the one the environment asks for — the production root wires the real store, the test root wires the fake, and a test that passes against the fake while production wires something else is caught here, not in production. Third, policy: the failure behaviour chosen per environment actually engages — the root that is supposed to refuse to start without its notifier refuses, and the one allowed to degrade degrades with the flag set.

The test is deliberately shallow. It does not re-run the contract suites or exercise business rules through the wired graph; one smoke path — book, notify, confirm — proves the graph is connected, and the depth stays in the suites that already exist. A root test that grows business assertions becomes a second, worse integration suite that nobody dares delete.

### The test for this part

Build the production root with fakes at the edges and run one smoke path through it. Then break the wiring four ways — remove an adapter, wire a stale version, wire the test double into the production root, flip a failure policy — and confirm each break fails this test with a message naming the port and the environment. Finally, check the opposite: change a business rule inside the core and confirm the root test does not move. If a wiring break can reach production, the root is untested; if a rule change breaks the root test, it has become the integration suite it was meant not to be.

## Configuration as a port (2026-12-15)

Every previous section kept the core ignorant of its surroundings: ports for storage, notification, time. Configuration is the surrounding that sneaks back in — a core service reading an environment variable directly, a default buried in a constructor, a feature flag checked three layers deep. Each one is a hidden dependency: the core now behaves differently depending on state no test set up and no composition root wired, and the root test from the previous section cannot see it because the wiring it checks is not where the value enters.

### Settings enter at the root, validated once

Treat configuration the way adapters are treated. The composition root reads the raw environment — variables, files, secret store — validates it once against a schema that names every setting, its type, its allowed range, and whether it is required, and hands the core a plain, typed settings object through the same construction path as its ports. The core never reads the environment, never parses a string into a number, and never supplies its own default for a value that matters: a missing required setting fails startup naming the setting, exactly as a missing adapter fails naming the port. Defaults live in one place, in the root, where a reviewer can see what production runs when nobody sets anything.

Not every setting deserves this. A value that changes behaviour a customer can see — a booking window, a reminder lead time, a price — is configuration and goes through the port. A constant of the domain — minutes in an hour, the clinic's opening days as a business rule — is code, and dressing it as configuration only creates a second place to be wrong. Secrets are a third category again: they enter through the root like other settings, but they are never logged, never included in the settings object the core can print, and never given defaults at all. A default secret is a published secret.

### The test for this part

Build the production root with a deliberately broken environment — a required setting missing, a number out of range, a flag misspelled — and confirm startup fails each time naming the setting, before any port is wired. Then change a customer-visible setting through configuration alone and confirm behaviour changes with no code change, and grep the core for environment access and confirm there is none. Finally, print the settings object the way a debug endpoint might and confirm no secret appears. If a setting can be wrong in production without failing startup, configuration is a rumour the core believes; if the core reads the environment itself, the composition root is wiring a system it does not fully describe.

## Time as a port (2026-12-16)

Every rule that mentions a deadline, a window, or "today" depends on a clock, and a core that reads the system clock directly has a hidden dependency exactly like the environment access the previous section removed. Worse, it is a dependency that changes while tests run: the booking that was inside its window at 23:59 is outside it at 00:01, and a test suite that passes all day can fail at midnight for reasons nobody wrote down. Time enters through a port like storage and configuration do — the composition root wires the real clock, tests wire a fixed or stepping one, and the core asks the port what time it is instead of finding out for itself.

### Two clocks, and which one the rule means

There are two different questions hiding in "now". How much time has passed — a timeout, a retry budget, a session age — wants a monotonic clock that never jumps backwards when the machine syncs. What time it is for the customer — opening hours, a reminder 24 hours before, a date on an invoice — wants wall-clock time in a named timezone, stored and compared in UTC and converted only at the edge where a human reads it. Mixing them is the classic bug: a duration computed from wall-clock timestamps across a daylight-saving change is an hour wrong twice a year, in the direction that sends reminders at 3am. The port makes the choice explicit: one method for instants, one for elapsed time, and the core states which rule it is applying.

Scheduling is the same port seen from the other side. "Run this in two hours" and "run this at 8am Sydney time" are different promises, and only the second survives a restart, a deploy, or a timezone change if it is stored as an instant with its timezone named. A timer held in memory is a promise the process makes to itself; a stored due-time checked against the clock port is a promise the system can keep after it dies.

### The test for this part

Wire a stepping clock into the core and walk a booking across its window boundary, a reminder across its lead time, and a date across midnight in the customer's timezone, confirming each rule flips exactly once at the documented instant. Then simulate a daylight-saving transition and a wall-clock jump backwards, and confirm durations computed from the monotonic side do not move. Finally, grep the core for direct clock access and confirm there is none outside the port. If a test can only fail at midnight, time is still a hidden dependency; if the clock is a port, midnight is just another input.

## Randomness and identity as ports (2026-12-17)

Time was the first hidden dependency; randomness and identity generation are the same shape. A core that calls a random generator or mints its own ids inline cannot be tested deterministically, cannot be replayed from a log, and quietly decides questions that belong to the composition root: how much entropy an id needs, whether ids must sort by creation time, whether jitter in a retry is seeded per process or per request. Making both ports — an id generator and a randomness source the core receives rather than reaches for — turns flaky tests into inputs and makes id format a deployment decision instead of an accident of whichever library was imported first.

### Deterministic in tests, unguessable in production

The two environments want opposite things, which is exactly why this is a port. Production ids that appear in URLs must be unguessable, or the id becomes an enumeration oracle for other customers' bookings; test ids must be predictable, or assertions degrade into pattern matching. The adapter split handles both: a cryptographic generator in production, a seeded counter in tests, and the core never knows which it holds. The same split applies to jitter: retry backoff wants real randomness so a fleet does not retry in lockstep, while the test for that backoff wants a fixed seed so the schedule can be asserted exactly. One port, two adapters, and the flaky test that passed locally and failed in CI stops being weather.

Identity has a second edge: who mints the id decides idempotency. If the client mints it, a retried request carries the same id and the server can deduplicate; if the server mints it, a retry is a new booking. That is a product decision wearing a technical costume, and putting id generation behind a port forces it to be made explicitly at the composition root rather than inherited from a default.

### The test for this part

Wire a seeded generator into the core and run the same scenario twice, confirming byte-identical ids and retry schedules. Swap in the production adapter and confirm ids are unguessable and unique under concurrency, with no format change leaking into the core. Then grep the core for direct random or uuid calls and confirm there are none outside the port. Finally, replay a recorded production request against the seeded adapter and confirm the same decisions come out. If a test needs a retry to pass, randomness is still a hidden dependency; if the seed is an input, the flake is just a scenario nobody wrote down yet.

## Background work as a port (2026-12-18)

Every system grows work that should not happen inside the request: the confirmation email, the reminder, the report export, the webhook retry. The usual implementation reaches for whatever queue the platform offers and sprinkles enqueue calls through the core, and within a year the core knows the queue's name, its serialisation format, and its retry semantics — which means the core can no longer be tested without the queue, and changing queues means surgery. Background work is a port like the others in this file: the core declares "this job must happen" as a value, and an adapter decides how it travels, when it runs, and what happens when it fails.

### The job is a value, the retry is a policy

The port's contract is a job description, not a function call: a type name, a payload of plain data, an idempotency key, and the earliest time it may run. Plain data is the discipline — a job that captures a closure or a live object cannot survive a deploy, a restart, or a move to another process, and those are exactly the events background work exists to outlive. The idempotency key is part of the contract because every real queue delivers at least once; a handler that cannot recognise its own second run will send the email twice, and "the queue duplicated it" is not an excuse the customer accepts.

Retry ownership is the decision teams make by accident. If the adapter retries, the core must classify failures as retryable or terminal, or a permanently invalid job retries until the queue gives up and the dead-letter pile becomes a mystery. If the core retries by re-enqueueing, backoff and attempt counting become core logic that needs the clock port from earlier in this file. Either ownership works; what fails is both layers retrying, multiplying attempts nobody budgeted for, or neither, so a transient outage silently drops work the request already promised. The composition root states the policy once: who retries, how many times, with what backoff, and where exhausted jobs land for a human to see.

### The test for this part

Wire an in-memory adapter into the core and confirm each use case enqueues exactly the jobs it should, with payloads that survive a serialise-deserialise round trip unchanged. Deliver the same job twice and confirm the handler's effect happens once. Make the handler fail with a retryable error and confirm the documented backoff schedule; make it fail terminally and confirm the job lands in the dead-letter path with its payload intact, not in a log line. Finally, grep the core for queue or scheduler imports and confirm there are none outside the port. If a test needs a running queue to pass, background work is still a hidden dependency; if the job is a value, the queue is just one adapter that carries it.

## Files and blobs as a port (2026-12-19)

Every system eventually stores something too big or too binary for the database: the uploaded photo, the generated invoice PDF, the export CSV. The usual implementation hands the core a storage SDK and a bucket name, and within a year bucket paths are string-concatenated in a dozen places, expiry is whoever remembers to clean up, and moving providers means finding every concatenation. Files are a port like the others in this file: the core declares "store these bytes under this logical name, with this lifetime", and an adapter decides where bytes live, how they are addressed, and how they are reached.

### Keys are values, URLs are leases

The port's contract returns a storage key, not a URL. A key is a durable value the core can persist, pass around, and delete by; a URL is a lease — signed, expiring, audience-specific — minted at the edge when a human or another system actually needs the bytes. Systems that persist URLs discover the difference when signatures expire in old emails or a CDN domain changes and every stored link rots. The adapter owns key layout (tenant prefix, date partition, content hash) because layout is an operational concern — listing, lifecycle rules, and blast radius — while the core owns the logical name and the metadata that gives the blob meaning.

Expiry has exactly one owner, stated at the composition root. Either the adapter's lifecycle rules delete by prefix and age, or the core issues deletes through the port when the owning record dies — both is how files leak (each layer assumes the other cleaned up) or vanish early (lifecycle deletes what the core still references). Uploads follow the same split: the core authorises and records intent, the adapter issues a short-lived signed upload target so bytes never transit the API server, and a completion signal — not the client's say-so — marks the blob real. The in-memory adapter for tests stores bytes in a map and mints fake leases, so use cases are tested without a bucket, and the contract tests from earlier in this file pin key stability, lease expiry, and delete semantics across adapters.

### The test for this part

Wire the in-memory adapter into the core and confirm each use case stores, reads, and deletes by key with no URL persisted anywhere. Mint a lease, let it expire, and confirm access fails while the key still resolves to a fresh lease. Delete the owning record and confirm the blob's fate matches the documented expiry owner — gone, or scheduled, but never ambiguous. Finally, grep the core for bucket names, SDK imports, and path concatenation and confirm there are none outside the port. If a stored URL can rot, addressing leaked into the core; if only keys persist, storage is one adapter that can be swapped without a data migration of references.

## Search as a port (2026-12-20)

Search arrives as a feature and stays as a second database nobody designed. The core writes records to the primary store, then someone adds a search engine, and within months queries read from the index while writes go to the store, with no stated rule for which one is true. Search is a port like the others in this file: the core declares "find records matching this intent, ranked this way", and an adapter — SQL full-text, a dedicated engine, an in-memory fake — decides how matching and ranking happen. The index behind the adapter is a projection of the primary store, rebuildable from it, never a source of truth in its own right.

### Indexing is a projection, staleness has an owner

The contract has to state staleness plainly. Indexing is asynchronous in every real system — the record commits, then the projection catches up — so search results are eventually consistent whether the team admits it or not. The design question is who owns the gap: the port's contract names the acceptable lag, what a just-written record's search visibility is (read-your-own-write is a feature with a cost, not a default), and how deletion propagates, because a deleted record that still appears in search is a privacy bug wearing a relevance costume. Rebuild is the other half of the contract: the adapter can be dropped and re-projected from the primary store from scratch, on a schedule and on demand, which is what makes changing engines, mappings, or analysers an operational task instead of a migration.

Ranking and filtering split along the same seam as the other ports. Filters that enforce correctness — tenant, permissions, status — belong in the contract as hard constraints the adapter must apply, never as ranking hints, because a permission filter the engine treats as optional is a data leak with good relevance scores. Ranking itself is adapter territory, tuned with the contract tests from earlier in this file: given this corpus and this query, these records in roughly this order, and the forbidden ones absent at any rank.

### The test for this part

Wire the in-memory adapter into the core and confirm search use cases run with no engine present. Write a record, search before indexing catches up, and confirm the behaviour matches the documented staleness rule rather than surprising the caller. Delete a record and confirm it leaves results within the stated window. Drop the index, rebuild from the primary store, and confirm the same queries return the same records. Finally, grep the core for engine query syntax and confirm there is none outside the port. If a rebuild is scary, the index became a database; if it is routine, search is a projection doing its one job.


## Notifications as a port (2026-12-21)

Every system eventually has to tell someone something: the booking is confirmed, the payment failed, the report is ready. The usual implementation scatters send calls through the core — an email here, an SMS there, a push notification wherever a feature needed one — and within a year the core knows three providers, two template formats, and nobody can answer "did the customer actually get told". Notifications are a port like the others in this file: the core declares "this person must be told this fact, with this urgency", and an adapter decides channel, template, provider, and proof of delivery.

### The fact is the contract, the channel is the adapter

The port's contract carries a notification intent, not a rendered message: recipient, event type, the data the template needs, urgency, and an idempotency key. Rendering belongs to the adapter because templates are channel-shaped — an email, an SMS, and a push notification about the same fact share data, not text — and because template wording changes for marketing and legal reasons that should never require a core deploy. Channel selection is also adapter policy: preferences, quiet hours, fallback from push to email when unacknowledged. What the core owns is the decision that the fact must be communicated and how much it matters; a password reset and a newsletter must not travel with the same priority, retry budget, or delivery proof.

Delivery proof is the part teams skip and then need. "We called the provider" is not "the customer was told": providers accept, queue, bounce, and drop. The adapter records the outcome per notification — accepted, delivered, bounced, suppressed — against the idempotency key, so support can answer from data and the core can react to a hard bounce by flagging the address. Notifications also ride the background-work port from earlier in this file rather than sending inside the request: the request commits the fact and the intent together, and delivery happens after, retried under the stated policy, so a slow provider never holds a checkout hostage and a crashed request never sends a confirmation for an order that did not commit.

### The test for this part

Wire an in-memory adapter into the core and confirm each use case emits exactly the intents it should, with no template text or provider name in the core. Deliver the same intent twice and confirm the recipient is told once. Make the provider bounce and confirm the outcome is recorded against the key and visible to support, not buried in a log. Set quiet hours and confirm a low-urgency intent waits while a security intent does not. Finally, grep the core for provider SDKs and template strings and confirm there are none outside the port. If "did we tell them" needs a log search, notifications leaked; if it is a query, the port is doing its job.


## Identity as a port (2026-12-22)

Every use case in this file eventually asks the same question: who is calling, and may they do this? The usual implementation answers it everywhere — a token parsed in one controller, a session read in another, role strings compared inside business logic — until changing how identity is verified means hunting through the core. Identity is a port like the others here: verification happens at the edge, and the core receives a caller it can trust, stated in the core's own terms.

### Verified at the edge, trusted in the core

The port's contract is a caller value, not a credential: subject id, tenant, roles or capabilities, and how strongly they were authenticated, produced by an adapter that owns the mechanism — session cookie, bearer token, API key, mTLS, or a test double. The core never sees a token, never parses a header, and never knows which provider issued anything; it authorises against capabilities on the caller value, which keeps authorisation rules testable without minting real credentials. Authentication strength belongs in the contract because some actions demand more than a remembered session: changing payout details after a fresh login is a different caller from the same person on a week-old cookie, and the core should be able to say so without knowing what a cookie is.

Failure modes are explicit. An absent or invalid credential is refused at the edge before any use case runs; a valid caller without the capability is refused by the core with a reason support can read. Service-to-service calls carry their own identity through the same port, named and scoped, never a borrowed user token — the audit trail from the notifications port only answers "who did this" if identity was never blurred. Impersonation for support is a first-class caller shape with both identities recorded, not a flag that quietly turns one person into another.

### The test for this part

Wire a test adapter that returns fixed callers and confirm every use case authorises correctly with no token, header, or provider present. Call with no credential and confirm refusal happens before the core runs; call with a valid caller missing the capability and confirm the core refuses with a readable reason. Require fresh authentication for one sensitive action and confirm a stale session is refused while a fresh one passes. Finally, grep the core for token parsing, header names, and provider SDKs and confirm there are none outside the port. If swapping the login provider touches business logic, identity leaked; if it is one adapter, the core only ever meets callers it can trust.

## Time and scheduling as a port (2026-12-23)

Every use case in this file eventually asks what time it is, whether a deadline has passed, or when something should happen next. The usual implementation scatters those answers — a system clock read inside business logic, a timer buried in a service, a cron expression nobody can test — until "what happens at midnight on the last day of the month" can only be answered in production. Time is a port like the others here: the core asks, an adapter answers, and tests supply an answer they control.

### The clock the core can fake

The port offers three things. A clock: now, in the core's terms, with time zone handled at the edge so business rules compare instants and only presentation formats them. A deadline: work carries the instant by which it must finish, and the core checks remaining budget before starting expensive steps rather than discovering expiry halfway through. A scheduler: the core records intents — do this at that instant, expire this hold then — and an adapter owns firing them, with the same idempotency discipline as the notifications port, because a timer that fires twice after a restart must not charge twice. Retries and backoff read the same clock, so a test can advance time and watch the retry happen instead of sleeping through it.

Failure modes are explicit. Clock skew between instances is bounded and stated, not assumed away; anything ordered by timestamp alone is suspect, and sequence numbers carry ordering where it matters. A missed schedule — the process was down at the appointed instant — fires late with its lateness visible, or is dropped by policy, but never silently pretends it ran on time. Daylight-saving and leap edges belong to the adapter's conversion, tested once there, not rediscovered in every use case.

### The test for this part

Wire a fake clock and confirm a hold expires, a deadline refuses late work, and a retry fires, all by advancing time in the test with no sleeping. Restart the scheduler adapter and confirm a due intent fires once, late and labelled late. Set two instances' clocks apart and confirm ordering still holds where sequence numbers carry it. Finally, grep the core for direct clock reads and timer APIs and confirm there are none outside the port. If testing time behaviour needs waiting, time leaked; if it needs a fake, the core only ever asks what time it is.

## Payments as a port (2026-12-24)

Charging money is where the ports in this file stop being tidy and start being consequential: a duplicated charge is a refund, a complaint, and possibly a regulator, while a lost charge is free service. The core should express intent — charge this customer this amount for this order, refund that charge — and never meet a provider SDK, a card token format, or a webhook signature scheme.

### Intent in the core, mechanics at the edge

The port takes an idempotency key the core derives from the business event (order id plus attempt purpose), so a retry after a timeout asks the provider "did that charge happen?" instead of charging again. Outcomes are three-valued, not boolean: succeeded, declined with a reason the core can act on, and unknown — the timeout case — which parks the order in a reconciling state until a status query or webhook settles it. Treating unknown as failure is how double charges are born. Refunds and voids are separate intents with their own keys, partial amounts explicit, and the ledger the core keeps records intent, provider reference, and settled outcome as separate facts, because the provider's view and the books must be reconcilable line by line at month end.

Webhooks enter through an adapter that verifies signatures and translates events into the same outcome vocabulary; the core never trusts an unverified callback, and a webhook that arrives before the synchronous response is normal, not an error. Provider quirks — currency minor units, statement descriptors, dispute deadlines — live in the adapter, and a fake adapter with scriptable declines and timeouts makes the ugly paths testable without a sandbox account.

### The test for this part

Charge with a fake adapter that times out after succeeding and confirm the retry reconciles to one charge, not two. Decline with each reason class and confirm the core's response differs appropriately (retry later, ask for another method, stop). Deliver the success webhook before the charge response returns and confirm one settled outcome. Reconcile a day of ledger entries against provider references and confirm every line matches or is named as an exception. Finally, grep the core for provider SDKs, card fields, and signature code and confirm there are none outside the port. If a provider swap touches pricing or order logic, payments leaked; if it is one adapter and a reconciliation run, the core only ever states intent about money.

## Audit trail as a port (2026-12-25)

Payments, identity, and notifications in this file all leave the same question behind: who did what, when, and what changed? If each use case answers it with its own log line, the record is scattered, inconsistently shaped, and missing exactly where an incident needs it. The audit trail is a port: the core records facts, an adapter stores them where they cannot be quietly rewritten.

### Facts in the core, storage at the edge

The port takes one shape for every event: actor, action, subject, before and after values for the fields that changed, reason where a human supplied one, and the correlation id that ties it to the request. The core emits the fact in the same transaction as the change it describes — an audit record written afterwards, best-effort, is a record that can be absent precisely when the change succeeded and the process died. Sensitive fields are redacted by policy in the core, not by hoping the adapter filters them, and secrets never enter the trail at all. Reads are a separate, narrower port: support and compliance query by subject and time, and the query itself is audited, because reading the record of who did what is itself an action worth recording.

Retention and tamper-evidence belong to the adapter: append-only storage, hash-chaining or write-once buckets where the risk justifies it, and a stated retention period per event class. The fake adapter in tests is a list, so a use-case test can assert the exact fact recorded — including that a refused action records the refusal, because denied attempts are often the most important entries in the trail.

### The test for this part

Perform a change and kill the process immediately after commit; confirm the audit fact exists with before and after values. Attempt a forbidden action and confirm the refusal is recorded with actor and reason. Query the trail as support and confirm the query itself appears. Try to update or delete a stored entry through the adapter and confirm refusal. Finally, grep the core for log-format strings describing business actions and confirm there are none outside the port. If reconstructing an incident means reading application logs, the trail leaked; if one query by subject tells the story, the core records facts and the edge keeps them honest.

### What I will add next in this file

## 2026-12-26 — Caching as a port
- A cache is an adapter, not a sprinkle: define a `CachePort` (`get`, `put` with TTL, `invalidate` by key or tag) and let the use case own the policy — what may be stale, for how long, and what event invalidates it.
- Freshness is a domain decision: a price list can be five minutes stale, a seat count cannot. If the tolerance is not written next to the use case, the TTL someone picked in the adapter becomes accidental product behaviour.
- Invalidation beats expiry where correctness matters: writes invalidate the keys they change (tag by aggregate id); TTL is only the safety net for the invalidations you forgot.
- Stampede protection belongs in the adapter contract: on a cold key, one caller recomputes while others wait briefly or serve stale (stale-while-revalidate). Without it, cache expiry becomes a self-inflicted load spike.
- Negative caching is a policy too: caching "not found" speeds up scans but delays newly created records appearing — set a much shorter TTL and say why.
- Contract tests, same as every port: expiry honoured, invalidate removes, tags clear together, and the no-cache adapter passes the same suite so local dev and tests run the real policy code.
## 2026-12-27 — Feature flags as a port
- A flag check is a port call, not a vendor call: define `FlagPort` (`isEnabled(flag, context)`, `variant(flag, context)`) and let use cases depend on that. Env vars, a config file, or a flag service become interchangeable adapters.
- Context is explicit: pass user id, tenant and plan in the context object rather than reading globals inside the adapter. The same flag can be on for staff, off for free tenants, and at 10% for everyone else — that decision needs the context to be visible at the call site.
- Rollout must be deterministic: hash flag name + user id into a bucket, so the same user always lands the same way. Random-per-request rollout makes bugs irreproducible and support conversations impossible.
- Default to the safe side: if the flag service is unreachable, the adapter returns the flag's declared default (usually off for new behaviour, on for a kill switch protecting an old path). Decide per flag, in code, not in the vendor console.
- Kill switches are flags with a different job: they exist to turn a feature off in production in seconds, so they must be evaluated fresh (short cache, no build-time baking) and tested like a fire drill.
- Flags are debt with a due date: every flag gets an owner and a removal condition when created, and the codebase keeps a list. A flag older than its rollout is a branch nobody tests both sides of.
- Contract tests, same as every port: deterministic bucketing, context targeting, default on adapter failure, and the static adapter (fixed values) passing the same suite so tests never call a flag service.
## 2026-12-28 — Notifications as a port
- The domain sends intent, not messages: `notify(userId, template, data, dedupeKey)` says what happened; the adapter decides channel, wording and provider. Use cases never import an email or SMS SDK.
- Templates are versioned artefacts, owned with the code: subject, body and required data fields checked at build time, so a missing placeholder fails in CI instead of in a customer's inbox.
- Preferences and quiet hours are policy, evaluated in one place: channel opt-ins, marketing vs transactional, and local-time windows. A booking confirmation and a promotion are different classes with different rules — the port carries the class explicitly.
- Send-once needs a dedupe key: retries, duplicate events and redeploys must not re-send. The adapter records (dedupeKey, channel) before sending, the same idempotency discipline as the payments port.
- Delivery is asynchronous and fallible: queue the intent, send with bounded retries, and record the outcome (sent, bounced, suppressed) as a receipt the domain can query. The use case that triggered it must not fail because an SMS provider is down.
- Channel fallback is a policy decision: "email, and SMS if unread in 2 hours" belongs in the notification service, stated once, not re-implemented per feature with timers.
- Contract tests, same as every port: preference suppression, dedupe on retry, quiet-hours deferral, and a recording fake adapter so use-case tests assert intent without sending anything.
## 2026-12-29 — Search as a port
- Two operations, one port: `index(document)` on the write side and `search(query, filters, page)` on the read side, both in domain terms. Use cases never build engine-specific query DSL or import the search SDK.
- The indexed document is a projection, not the entity: a flat, versioned shape built for finding (title, body, tags, owner, visibility), rebuilt from the source of truth. When the shape changes, reindex from the database — the index is disposable, the data is not.
- Permissions are part of the query, not a filter afterwards: visibility (owner, team, tenant) is indexed with the document and applied inside the search, so result counts and facets do not leak what the user cannot open. Post-filtering a page of results gives short pages and wrong totals.
- Freshness is a budget, stated explicitly: how stale may results be after a write (seconds? minutes?), who waits, and what the UI promises. Indexing via the outbox (same transaction as the write, published after) keeps the index from drifting when a process dies mid-update.
- Ranking is a product decision with tests: field weights, recency boosts and typo tolerance live in the adapter behind named profiles, and a small set of golden queries ("searching X must return Y first") runs in CI so a tuning change cannot silently bury the important result.
- Degrade, do not break: if search is down, the feature falls back (database substring search, browse-by-category, or an honest "search unavailable") chosen per surface in advance. Search is rarely on the critical path and must not take checkout down with it.
- Contract tests, same as every port: index-then-find, permission exclusion, delete removes from results, reindex rebuilds an empty index to the same answers — run against the fake in unit tests and the real engine in integration.
## 2026-12-30 — email and document generation as a port
- The domain asks for an outcome, not a mechanism: `sendInvoice(invoiceId)`, `renderStatement(accountId, period)`. It never sees templates, SMTP, provider SDKs or PDF libraries — those are adapter concerns that change for reasons the domain does not care about.
- Split rendering from delivery. Rendering (data + template -> HTML/PDF) is pure and unit-testable: golden-file tests catch a broken total or a missing legal line before a customer does. Delivery (provider API, retries, bounce handling) is the unreliable part and belongs behind the same port's other adapter.
- Templates are versioned artefacts, not strings in code. Keep them with the adapter, review changes like code, and record which template version produced a given document — when a customer disputes an invoice, "what did we actually send them" needs an answer.
- Delivery is a lifecycle, not a boolean: queued, sent, delivered, bounced, complained. Provider webhooks land in the adapter, get translated into domain events, and the domain reacts (flag the address, stop reminders) without knowing which provider reported it.
- Idempotency applies here too: a retried "send receipt" must not email the customer twice. Carry a dedupe key (order id + document type) through the port and let the adapter or an outbox enforce send-once.
- Preview is a first-class operation: the same rendering path powers the admin "view as customer" screen and the test suite. If preview uses different code from sending, preview proves nothing.
- Failure policy per document type: a password reset that fails is urgent and retries loudly; a monthly statement retries quietly and alerts on backlog. The port makes that policy explicit instead of inheriting whatever the provider client does by default.
## 2026-12-31 — File storage and uploads as a port
- Bytes never pass through the app server by default: the port issues short-lived presigned URLs and the client uploads directly to object storage. The use case records intent (owner, purpose, expected type/size) and gets back a file id; bandwidth and timeouts become the storage provider's problem.
- Metadata is domain data, bytes are not: file id, owner, tenant, content type, size, checksum, scan status and retention class live in the database where permissions and queries work. The bucket holds opaque objects keyed by file id — never by user-supplied filename, which is display data, not a path.
- Upload is a lifecycle, not an event: initiated, uploaded, scanned, available, quarantined, expired. The domain only ever links to "available" files; an upload that was initiated but never completed is garbage-collected by rule, not discovered by accident.
- Scan before serve: virus/malware scanning and content-type verification (sniff the bytes, do not trust the declared type) run as a pipeline step, and downloads are presigned only for files that passed. Quarantined files keep their metadata for audit and lose their download path.
- Permissions are checked when the URL is minted, not when it is used: a presigned URL is a bearer capability, so keep expiry short, scope it to one object and one operation, and re-check ownership on every mint. Long-lived public URLs are a decision to publish, made explicitly per file class.
- Lifecycle rules encode retention policy: temporary uploads expire in days, invoices keep for years, deleted-account files purge on schedule. Put the rule on the file class in code and let storage lifecycle policies execute it — retention by tribal knowledge fails audits.
- Contract tests, same as every port: presigned round-trip against a fake, permission refusal for another tenant's file, scan-quarantine blocks download, expired upload is collected. The in-memory fake adapter keeps use-case tests free of any bucket.

## 2027-01-01 — Cache invalidation per data class
- One TTL for everything is the bug: reference data (price lists, config) can live for hours, session data minutes, derived aggregates until their inputs change, and personal data should barely be cached at all. Classify first, then pick a strategy per class.
- Reference data: long TTL plus explicit purge on publish. The publish event is known, so invalidation is exact and cheap.
- Derived data (totals, summaries, search indexes): invalidate on write to any input, or version the cache key with the input version. TTL here just sets how wrong you are willing to be.
- Personal/sensitive data: shortest TTL, per-user keys, never shared caches, and purge on logout and on permission change — a stale permission is a security bug, not a freshness bug.
- Stampede protection belongs in the port, not each caller: single-flight refresh (one loader, others wait or serve stale briefly) so an expired hot key does not send a thousand identical queries at the database.
- Serve-stale-while-revalidate suits reference and derived classes; it never suits permissions or balances, where stale means wrong in a way that costs money or access.
- Measure hit rate and staleness per class, not overall: a 95% overall hit rate can hide a personal-data class that should not be cached and a reference class expiring far too often.
## 2027-01-02 — Idempotency keys end to end
- An idempotency key only at the API edge stops duplicate HTTP requests; it does not stop the duplicate charge, email or booking three layers down when a worker retries. Carry the same key (or a derived one per step) through every write that must happen once.
- Derive downstream keys deterministically: order id + step name ("order-123:charge") so a retry of the same step produces the same key, while a genuinely new attempt after a refund gets a new one. Random keys per retry defeat the whole mechanism.
- Store the first result with the key: status, response body or resource id, and a hash of the request. A replay returns the stored result; the same key with a different payload hash is a client bug and gets a 409, not a silent second execution.
- Claim the key before doing the work, in the same transaction as the first write where possible. Two concurrent requests with the same key must not both pass the check — a unique constraint is the arbiter, not an application-level read-then-write.
- Decide replay semantics per operation: returning the original 201 is right for creation; for a payment, replaying should return the original outcome even if the card has since been cancelled. The stored result is the truth for that key.
- Expire keys on a stated horizon (24 hours is common) and say so in the API docs. After expiry the same key is a new operation; clients that retry after days need a new key and a status check first.
- Make the key visible in logs and support tooling: when a customer says "I was charged twice", the key is how you prove one charge, find the replay, or find the missing downstream key.
- - Next: optimistic locking and version fields for concurrent edits.
