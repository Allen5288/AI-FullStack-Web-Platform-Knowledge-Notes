# Defence in Depth — Designing a System That Fails Closed, Layer by Layer

> Daily note, started 2026-11-24. Principal-engineer level design
> for security architecture: how to layer defences so that one
> failure is a logged event, not a breach. This file will be extended
> over the next few days — one design topic, one file, dated sections.

## 2026-11-24 — Part 1: the layers, and what each one is allowed to trust

### The idea in one paragraph

Defence in depth means no single layer is trusted to be perfect. Each layer assumes the layer outside it has already failed, and still has to hold: the edge assumes the client is hostile, the app assumes the edge let something through, the data layer assumes the app is compromised. A system is only as strong as its weakest layer, so the design question is never "is this layer secure?" but "what happens when this layer fails?"

### The layers, outside in

| Layer | Owns | Assumes the outside failed, so it... |
|---|---|---|
| Edge / network | TLS, WAF, rate limiting, IP allow-lists | ...still validates every request as if it came from the open internet |
| Identity | Auth, tokens, MFA, least-privilege roles | ...checks the token on every call, never trusts a header the client set |
| Application | Input validation, authorisation, error handling | ...validates and authorises at the boundary, even for internal callers |
| Data | Encryption at rest, per-tenant isolation, backups | ...encrypts and scopes every query by tenant, even if the app is breached |
| AI / model | Prompt guardrails, output filtering, retrieval filters | ...treats tool output and retrieved text as untrusted input, never as instructions |
| Observability | Logs, alerts, audit trail | ...records enough to reconstruct an incident after the fact |

### The rules that make the layers work

1. **Fail closed.** When a check cannot run — the auth service is down, the filter errors — deny, do not allow. A failed-open check is worse than no check: it looks like protection while letting everything through.
2. **Validate at the boundary, authorise at the resource.** Validation ("is this input well-formed?") happens where data enters; authorisation ("may this user touch this record?") happens where the record is read, with the tenant/user id from the token — never from a client-supplied field.
3. **Least privilege, per layer.** Each layer gets the smallest access it needs: the app's database user can read/write only its own tables; the queue trigger can read one queue and write one table; a compromised function cannot reach the whole database.
4. **Secrets never travel with the code.** Connection strings and keys live in the platform secret store (Key Vault, Secrets Manager, app settings) and arrive as environment variables. A leaked repo is an embarrassment; a leaked repo with keys in it is a breach.
5. **Never trust the model's input or output.** Retrieved chunks and tool results are data, not instructions — prompt injection arrives exactly that way. And model output is untrusted text until it passes the same validation as any other user input.

### Worked mapping — the two systems in this collection

**Async User Register API (AWS + Azure mirror).** The HTTP trigger validates the body and the idempotency key (application layer); Cosmos DB / DynamoDB uniqueness is the second guard against duplicate users (data layer); the Service Bus / SQS queue means a bad message is retried then dead-lettered, not lost or endlessly retried (edge of the async boundary). What is still missing, and next: API Management keys in front of the HTTP trigger (identity layer), and per-tenant scoping if the API ever serves more than one client.

**Medical AI Assistant (RAG).** Retrieval filters by `tenant_id` before vector search (data layer) — one tenant's PDFs never leak into another's answers, even if the app layer has a bug. The generation prompt requires citations from retrieved chunks only (AI layer), and the faithfulness check fails any answer with an unsupported claim. What is still missing: an output filter for disallowed medical advice, and an audit log of which chunks supported each answer, so a bad answer can be traced back to its source.

### What this sets up

The next parts in this folder take one layer each and go deep: identity and token design, tenant isolation in the data layer, and AI-specific threats (prompt injection, data exfiltration through the model).


## 2026-11-27 — Part 2: identity and token design — what a token is, and what it is not

Part 1 said the identity layer "checks the token on every call".
Today that layer gets its design: tokens are the currency of
identity, and most token bugs are not crypto bugs — they are design
bugs about lifetime, storage and revocation.

### Three tokens, three jobs

One sign-in produces three different things. Confusing them is the
most common identity mistake:

| Token | Proves | Lifetime | If stolen |
|---|---|---|---|
| **ID token** | Who the user is (name, email, `sub`) | Minutes | The thief knows who you are — they cannot act as you |
| **Access token** | What the client may do, right now | Short: 15–60 min | Useful for at most an hour — then it dies on its own |
| **Refresh token** | The right to ask for a new access token | Long: days–30 days | Full account access until revoked — guard it hardest |

The access token is the only one the API checks on each call. The
ID token is for the client to display ("signed in as Allen"), never
for authorisation — an API that accepts an ID token as an access
token has confused "who you are" with "what you may do". The
refresh token never leaves the client–identity-provider exchange:
it is never sent to the API, never put in a URL, never logged.

### Lifetime is the security control

A token's lifetime is how long a stolen token is useful. That is
the whole trade-off:

- **Short access tokens (15–60 min)** bound the damage. A token
  scraped from a log is dead within the hour. The cost is refresh
  traffic — the client silently swaps the refresh token for a new
  access token, so the user never notices.
- **Rotating refresh tokens** close the remaining hole. Each refresh
  returns a *new* refresh token and invalidates the old one. If an
  old refresh token is ever presented twice, something is wrong —
  the token was stolen and both the thief and the real user are
  refreshing. The correct response is to revoke the whole token
  family (every token from that sign-in) and force a fresh login.
  Cognito supports rotation; turn it on instead of issuing one
  long-lived refresh token that never changes.
- **Never a token that does not expire.** A "remember me" that is
  really a permanent token is a password that cannot be changed.

### Where tokens live — the storage decision

| Place | Risk |
|---|---|
| `localStorage` / `sessionStorage` | Any script on the page can read it. One XSS hole leaks every token. Do not use it. |
| `httpOnly`, `Secure`, `SameSite` cookie | The browser sends it automatically; JavaScript cannot read it. The right default for a browser client. Needs CSRF protection, because the browser sends it on every request — a `SameSite=Lax` cookie plus an anti-CSRF token, or `SameSite=Strict` where the UX allows. |
| Memory only (SPA) | Safest from XSS theft, but a page reload loses the session — pair it with a refresh-token cookie and silent refresh. |
| Mobile secure storage | Keychain / Keystore, not plain files. Same rule as cookies: the OS guards it, the app does not. |

And the negatives, which are rules, not preferences: never put a
token in a URL (URLs land in logs, browser history and referrer
headers), never log a token (log the `sub` and the token's `jti`,
never the token), never commit a token, never email one.

### Verify every time — and prefer the platform's verifier

A JWT is a signed JSON blob. Accepting it without checking the
signature is accepting a note the client wrote itself. Every call,
check all five: signature against the issuer's JWKS (cached, with
rotation), `iss` is your identity provider, `aud` / `client_id` is
your app, `exp` has not passed, `token_use` is `access`. Do not
hand-roll this: use the platform authorizer — API Gateway's JWT
authorizer, Azure API Management's `validate-jwt` policy — so the
Lambda / Function never sees an unverified token at all. The
authorizer runs before your code, which is exactly where the
identity layer belongs (Part 1: the edge assumes the client is
hostile).

### Service-to-service: no user tokens downstream

When the API calls another service, it must not forward the user's
access token. That is the confused-deputy problem: the downstream
service cannot tell whether the call came from the user or from a
compromised API, and the token's scope is the user's, not the
service's. Services authenticate as themselves — managed identity
(Azure), IAM role (AWS), or mutual TLS — with short-lived tokens
scoped to the one thing they need. The user token stops at the
first service boundary.

### Revocation, honestly

A stateless JWT cannot be revoked individually — that is the price
of not calling the identity provider on every request. The design
accepts it and compensates:

- **Short access tokens** make revocation mostly unnecessary: the
  token dies on its own within the hour.
- **Revoke the refresh token** to end a session (logout, ban, stolen
  device). The access token still works for up to an hour — a known
  gap, priced and accepted, not a surprise.
- **A denylist is for emergencies only** ("log out everywhere,
  now"). It needs a lookup on every request, which is a database
  call on the hot path — the thing stateless tokens were meant to
  avoid. Use it for incidents, not for routine logout.

### Worked mapping — the two systems in this collection

- **Async User Register API.** Cognito User Pool (AWS notes,
  2026-11-25): the JWT authorizer checks the token; the Lambda
  then authorises with `sub` — only the board creator edits the
  board. On the Azure mirror, API Management's `validate-jwt`
  policy does the same job against Entra ID. The refresh-token
  rotation above is the setting to turn on in the app client.
- **Medical AI Assistant (RAG).** The `tenant_id` that scopes
  retrieval comes from the token claim, never from the request
  body. A client that can set its own tenant id can read another
  tenant's documents — Part 1's rule ("authorise at the resource,
  with the id from the token") applied to the AI layer. The token
  is also what the audit log records: which `sub` asked which
  question, and which chunks supported the answer.

### Checklist before the next deploy

- [ ] Access tokens 1 hour or less; refresh rotation on, reuse
      detected and revokes the family
- [ ] Tokens in `httpOnly` cookies (browser) or secure storage
      (mobile); nothing in `localStorage`, nothing in URLs, nothing
      in logs
- [ ] Authorizer (API Gateway / APIM) verifies signature, `iss`,
      `aud`, `exp`, `token_use` before the function runs
- [ ] Revocation path tested: revoke refresh token, confirm the
      next refresh fails

## 2026-11-29 — Secrets handling across layers: where a secret lives, who can read it, and how it dies

Part 1 stated one rule — "secrets never travel with the code" —
and Part 2 applied the same discipline to tokens: short-lived,
stored in the right place, verified every time. A secret is not a
token, though. A token is issued to a user and expires in an hour;
a secret is issued to a system and lives for months. The failure
modes are different: a token leaks through a log line, a secret
leaks through a repo, a backup, a screenshot, or a teammate who
left six months ago and still has the `.env` file on their laptop.
Today: where each kind of secret lives at each layer, how it gets
to the code that needs it, how it is rotated, and the places
secrets leak that nobody checks — logs and traces included.

### What counts as a secret

Anything that, on its own, grants access. The obvious ones —
provider API keys, database connection strings, storage keys,
signing keys — and the ones teams forget are secrets: the webhook
signing secret, the idempotency-key salt, the encryption key for
data at rest, the service principal's client secret, the API
Management subscription key. A useful test: if you would rotate it
after a repo leak, it is a secret, and it belongs in the secret
store, not in the code, the config file, or the chat message where
someone pasted it "just this once".

### Where secrets live, per layer

One store per platform, and the rule is the same at every layer:
code reads a secret from the environment; the environment is
populated by the platform, not by a file a developer wrote.

| Layer | Secret | Lives in |
|---|---|---|
| Edge | API Management subscription key, WAF / TLS private key | Platform secret store (Key Vault / Secrets Manager), referenced by the gateway, never in the repo |
| Identity | Signing key for tokens, client secret for the service principal | Managed identity where the platform allows it — no secret at all; otherwise the secret store, rotated on a schedule |
| Application | Provider API key (Groq / Azure OpenAI), queue connection string | Secret store, injected as environment variables at deploy time |
| Data | Database connection string, encryption key | Secret store; the database user itself is least-privilege per Part 1, rule 3 |
| AI / model | Embedding and generation keys | Same as application — but note the model key is the one secret whose leak also leaks the *user's* data, because it can be used to call the model as you |
| Observability | Log ingestion key, alerting webhook secret | Secret store; the log pipeline's key is the least-watched secret in most systems, and the one that would let an attacker write fake "all clear" logs |

The shape that makes this work is **managed identity wherever the
platform offers it**: the function or app authenticates as itself
(Azure managed identity, AWS IAM role) and there is no secret to
leak, rotate, or paste into a chat message. A secret you do not
have cannot be stolen. Where managed identity is not available —
a third-party provider key always is — the secret store is the
only home, and the code never sees anything but an environment
variable name.

### How a secret reaches the code — and what must never happen

- **Deploy time, not build time.** The secret is injected when
  the app starts in its environment (app settings, Key Vault
  reference, Secrets Manager). A secret baked into a container
  image or a build artifact is a secret shipped to everyone who
  can pull the image.
- **No secret in source control, ever.** Not in `.env` committed
  by mistake, not in a test fixture, not in a commented-out line,
  not in the README's example config. Scan on every PR (a
  secret scanner in CI, e.g. gitleaks or the platform's own) and
  treat a hit as a build failure, not a warning. A warning is
  read by nobody.
- **No secret in the developer's shell history.** `.env` files
  stay local, are gitignored, and are never pasted into a ticket,
  a chat message, or a screenshot of a terminal. The test for
  this is social, not technical: can a new developer get running
  without anyone sending them a secret in chat? If not, the
  onboarding path is the leak.
- **No secret in the URL.** Connection strings and keys in query
  parameters end up in access logs, in browser history, in the
  referrer header of the next request. Part 2 said the same about
  tokens; the rule covers secrets too.

### Rotation: a secret that cannot be rotated is a liability

Rotation is not a chore for the security review; it is the test
of whether the secret handling is real. A secret that can only be
changed by editing code in five places and redeploying by hand
will never be rotated, and will still be valid a year after the
person who created it leaves.

- **Two versions live side by side during rotation.** The store
  holds the old and the new secret; the app reads "current", and
  the platform flips which version "current" points to. Code that
  reads the secret once at startup and caches it forever breaks
  this — read the secret at startup *and* reload it on a signal,
  or restart the app as part of the rotation.
- **Rotate on a schedule, not on an incident.** Provider keys
  every 90 days, database passwords every 90 days, signing keys
  yearly. A scheduled rotation is a rehearsal: if rotation is
  painful, it is painful in peacetime, when you can fix it —
  instead of during an incident, when you cannot.
- **Rotate on departure and on leak, immediately.** A teammate
  leaves, a repo goes public by mistake, a key appears in a log:
  rotate first, investigate second. The investigation can wait;
  the validity of the secret cannot.
- **Managed identity removes the problem.** No secret, no
  rotation. Every secret replaced by a managed identity is one
  rotation schedule deleted.

### The leak nobody checks: logs and traces

This is where the secrets rule meets the Provider Abstraction
observability note (Part 6, same day): the trace that records a
model call must never carry the provider key, and the error that
records a failed database connection must never carry the
connection string.

- **Providers echo secrets in errors.** A failed call can return
  an error message containing part of the key or the request
  headers. Sanitise error text before logging it — redact anything
  matching the key's shape — and test the sanitiser with a fake
  key in a unit test, not by hoping the provider is polite.
- **Connection strings appear in stack traces.** A database driver
  that fails to connect often includes the connection string in
  the exception. Log the error *type* and the host, never the full
  exception text, or redact the credential portion first.
- **Traces are a second copy of the secret.** The observability
  layer (Part 1's table) is its own layer with its own secrets —
  the log ingestion key — and its own discipline: the trace fields
  are fixed (provider, model, tokens, cost, latency), and free
  text is not allowed in them, precisely so a secret cannot
  wander in through an error message.
- **Audit who read a secret.** The secret store logs every read:
  which identity, when. A read from an identity that never reads
  secrets is an incident, not a curiosity. Check the read log
  after any deployment that touches secret handling.

### Worked mapping — the two systems in this collection

- **Async User Register API.** AWS: Cognito client secret and
  the DynamoDB table access live behind the Lambda's IAM role —
  no stored credential in the function at all. Azure mirror: the
  Function's managed identity reads Cosmos DB and Service Bus;
  the only stored secret is the APIM subscription key, which
  rotates on the 90-day schedule. The welcome-email path (SES /
  SendGrid key) is the one secret that cannot be a managed
  identity — it lives in the secret store, injected at deploy
  time, and never appears in the welcome-send logs.
- **Medical AI Assistant (RAG).** The provider key (Groq, then
  Azure OpenAI) is the most dangerous secret in the system: it
  can spend money and it can be used to call the model with the
  user's documents. It lives in the secret store, is injected as
  an environment variable, and the Part 6 trace records the
  provider and the cost — never the key, never the prompt, never
  the completion. The MongoDB connection string is read by the
  API only, from the secret store; the retrieval index is reached
  through the API, never directly by the frontend.

### Checklist before the next deploy

- [ ] No secret in the repo — secret scanner green on the PR
- [ ] Every secret read from the platform secret store or a
      managed identity; none from a committed file
- [ ] Rotation schedule written down per secret, with an owner
- [ ] Error text sanitised before logging; unit test with a fake
      key passes
- [ ] Secret-store read log reviewed after the deploy


## 2026-12-01 — Part 3: tenant isolation in the data layer

Part 2 was about secrets — one credential, one owner, one rotation
schedule. This part is about the secret's bigger sibling: the
tenant. A multi-tenant system holds many customers' data in one
place, and the question is not whether the data is encrypted (it
is) but whether one tenant's query can ever return another
tenant's rows. That failure has a name in the industry — a
cross-tenant leak — and it is the one security failure that no
amount of encryption fixes, because the data is served correctly,
to the wrong customer.

### The rule

**Every row carries a tenant id, and every query is scoped by it —
in the data layer, not in the handler.** The scoping lives in the
repository, the store, or the database itself. A handler that
forgets the filter must get an empty result, not another tenant's
rows. If the only thing standing between two clinics' patients is
a `WHERE` clause the handler remembered to write, the isolation
does not exist — it is a habit, and habits fail under deadline.

### The three shapes, and when each wins

| Shape | Isolation | Cost | When to choose it |
|---|---|---|---|
| One database per tenant | Strongest — a connection string is the boundary | Highest ops cost: N backups, N migrations, N connection pools | Regulated data (health, finance), few tenants, or tenants who ask "is our data in its own database?" and mean it |
| One database, one schema per tenant | Strong — a schema is the boundary, and a wrong schema is an error, not a leak | Medium: one server, N schemas to migrate | Tens of tenants, same app, tenants who want separation they can see |
| Shared tables, `tenant_id` on every row | Weakest — the boundary is a filter in code | Lowest: one of everything | Hundreds of tenants, no regulation forcing separation, and the team accepts the discipline below |

The honest way to read the table: the cheaper the shape, the more
the isolation depends on discipline instead of structure. Shared
tables are not wrong — most SaaS runs on them — but they are a
promise the code has to keep on every query, forever. The day the
team stops being able to keep it is the day to move up the table,
not the day after a leak.

### What the data layer must enforce

Whichever shape is chosen, the data layer — not the handler —
owns these four:

- **Scoping is the default, not a parameter.** `listBookings()`
  does not exist; `listBookings(tenantId)` does. A call without a
  tenant id does not compile, or throws — it never returns all
  tenants' rows. The signature is the control.
- **Writes carry the tenant id from the authenticated identity,
  never from the request body.** A booking posted with
  `tenantId: "other-clinic"` is stored under the caller's tenant,
  because the tenant comes from the token (Part 2's identity
  design), not from a field the caller controls. A body field that
  can reassign ownership is an IDOR vulnerability with a polite
  name.
- **The database enforces what the code promises, where it can.**
  Postgres row-level security (`CREATE POLICY ... USING
  (tenant_id = current_setting('app.tenant_id'))`) makes a missing
  filter return nothing instead of everything — the database
  becomes the second pair of eyes. It is not free (every query
  pays the policy check, and migrations get harder), but for
  shared tables it is the difference between a rule and a hope.
- **Cross-tenant reads are tested with two tenants, not one.**
  A test suite with a single tenant cannot catch a missing filter:
  every query returns the right rows, because there are no wrong
  rows to return. Seed two tenants, run every read as tenant B,
  and assert zero rows from tenant A. That test is the control;
  everything else is commentary.

### The failure mode — the missed filter

The leak never looks like an attack. It looks like a new endpoint
— "list all bookings for the dashboard" — written in a hurry,
tested against one clinic's data, shipped, and working perfectly.
A month later a receptionist at clinic A sees clinic B's patients
on the dashboard, and the post-mortem finds the query had no
tenant filter because the developer copied the admin report query,
which legitimately had none. Three things would have caught it:
the repository signature (no tenant-less list exists), the
two-tenant test (it would have failed on the first run), and the
review checklist (Part 1's "validate at the boundary, authorise
at the resource" — the resource here is the tenant's data, and the
check is the filter). None of them is exotic. All of them were
skipped for speed.

### Worked mapping — the two systems in this collection

- **Physio Clinic Assistant (RAG).** The tenant is the clinic.
  `conditions.json` is one clinic's services today; when a second
  clinic onboards, the conditions carry a `clinic_id`, the
  retriever loads only the calling clinic's conditions, and the
  citations can only name that clinic's treatments. The retrieval
  index is the data layer here — and the Medical AI case already
  did this once: the Azure AI Search index from 22 Nov filters by
  `tenant_id`, so a query for one clinic's documents cannot return
  another's. The rule transfers exactly: the filter is in the
  index query, not in the prompt.
- **Async User Register API.** The tenant is the business using
  the API — today there is one, so the tenant id is a constant,
  and that is fine: the schema carries the column from day one,
  the repository requires it, and the day a second business
  onboards nothing in the query layer changes. The cheap time to
  add a tenant column is before the first row that needs it.
- **BookingApi (salon).** One salon, one tenant — but the day
  sheet (`GET /bookings`) is behind the API key for exactly this
  reason (commit 4, 29 Nov): the bookings of one business are not
  public data, and the key is the tenant boundary until there is a
  second salon to separate from.

### Checklist before the next deploy

- [ ] Every table that holds customer data has a tenant column,
      or the database-per-tenant shape is documented with why
- [ ] No repository method lists rows without a tenant id
- [ ] Tenant id on writes comes from the token, never the body
- [ ] Two-tenant test seeds both tenants and asserts zero
      cross-tenant rows on every read
- [ ] Row-level security (or the equivalent) is on where the
      database supports it, and its cost is measured, not assumed

### Decision record: shared tables with a tenant column, RLS on

"We run shared tables with `tenant_id` on every row, and Postgres
row-level security enforcing it, for the clinic and salon cases —
one tenant each today, hundreds possible tomorrow, and no
regulation forcing separate databases. The repository signature
requires a tenant id, the two-tenant test runs on every PR, and a
missed filter fails closed (empty result, not a leak). Revisit when
a tenant asks for their own database, or when a regulator does —
that is a sales conversation, not an incident."

## 2026-12-03 — Part 4: secrets and credential lifecycle — from issue to revocation

Part 1 said "secrets never travel with the code", Part 2 applied
the same discipline to tokens, and the 2026-11-29 note covered
where each secret lives, how it is rotated, and where it leaks
through logs. This part is the frame those pieces sit in: every
credential — secret, key, certificate, service principal — has a
lifecycle, five phases from issue to retirement, and a credential
whose lifecycle nobody owns is a credential that is still valid
a year after the person who created it left. Rotation is one phase
of the lifecycle, not the whole of it.

### The five phases

| Phase | What happens | Owned by | Ends when |
|---|---|---|---|
| Issue | Created with least privilege, named owner, expiry set at creation | The service owner | The credential exists |
| Use | Read from the secret store, never copied, every read logged | The running service | — |
| Rotate | Replaced on schedule, two versions live side by side | The owner, on the schedule | The old version is revoked |
| Revoke | Invalidated immediately, on incident or departure | Whoever finds the leak | The credential stops working |
| Retire | Deleted from the store, confirmed no reader still needs it | The owner | Nothing references it |

Three rules follow from the table. First, **expiry is set at
issue, not discovered later**: a credential created without an
expiry date is a credential that will be valid forever, because
nobody will remember to end it. Second, **every credential has a
named owner** — a person, not a team — because a rotation schedule
owned by "the team" is a schedule nobody runs. Third, **retire is
a phase, not an afterthought**: a revoked credential that stays
in the store is a credential someone will re-enable by mistake.

### Short-lived credentials: the rotation you do not have to do

The best rotation schedule is the one that does not exist.
Short-lived credentials — issued for minutes, not months — make
rotation automatic, because the credential dies on its own:

- **Managed identity / IAM role.** The function authenticates as
  itself (Part 1's rule); there is no stored secret at all, and
  nothing to leak, rotate, or paste into a chat message.
- **Workload identity federation / OIDC.** The deployment
  pipeline, or the function, presents an identity token to the
  cloud and receives a short-lived access token in return — no
  long-lived service-principal secret stored in CI.
- **Cloud STS tokens.** A service that needs temporary access to
  another account or resource asks for a token that lasts
  15 minutes and is scoped to one action, instead of holding a
  permanent key.

The limit is honest: a third-party provider key (Groq, SendGrid)
cannot be short-lived, because the provider issues long-lived
keys. Those are the credentials that keep the rotation schedule
— and the schedule is the price of using a provider that does not
offer federation. Every secret replaced by a managed identity is
one rotation schedule deleted, and one leak that cannot happen.

### The credential inventory — you cannot rotate what you cannot list

The inventory is a table, kept with the code, reviewed quarterly:

| Credential | Owner | Scope | Expires | Last rotated | Last used |
|---|---|---|---|---|---|
| Groq API key | Allen | Model calls, clinic assistant | 90-day rotation | 2026-11-15 | Yesterday |
| APIM subscription key | Allen | Register API gateway | 90-day rotation | 2026-11-20 | Today |
| SendGrid key | Allen | Welcome emails | 90-day rotation | 2026-10-30 | Today |

The test of the inventory is the question "is there a credential
not on this list?" — and the honest answer is usually yes, which
is why the list is built by auditing the secret store and the
deployment settings, not by asking the team to remember. A secret
with no owner, no expiry and no last-used date is a secret that
has been valid since before anyone can remember, and it is the
first one to rotate. "Last used" matters: a credential unused for
90 days is a credential to retire, not to rotate — rotation
preserves access nobody needs.

### When a secret leaks — the runbook

A leak is discovered in one of four ways: the secret scanner on a
PR, a key in a log, a repo that went public, or a teammate's
laptop. The response is the same every time, and the order is the
point:

| Step | Time | Action |
|---|---|---|
| 1. Revoke | Minutes | Revoke the credential and issue a replacement. The investigation can wait; the validity of the secret cannot. |
| 2. Contain | Minutes | Put the new credential in the secret store, redeploy or restart the services that read it, confirm they work on the new secret. |
| 3. Audit | Hours | Who used the old credential? The secret-store read log, the provider's usage log, anomalous calls — a read from an identity that never reads secrets is an incident (2026-11-29 note). |
| 4. Scope | Hours | What could the old credential reach? One service's database, or the whole account? The blast radius is set by the scope granted at issue — which is why least privilege at issue matters. |
| 5. Fix the path | Days | Find how it leaked — the committed file, the log line, the screenshot — and close it: scanner rule, log redaction, gitignore. |
| 6. Tell | Days | If customer data may have been reached, the disclosure follows the clinic's breach process. "We rotated it" is not the same as "nothing was accessed". |

The mistake is step order: investigating before revoking. Every
minute spent understanding the leak is a minute the leaked key
is still live, and the attacker does not need the investigation
to finish. Rotate first, investigate second — the 2026-11-29 note
said the same, and it bears repeating because it is the step
teams skip under pressure.

### Service-to-service credentials

When the API calls another service, the credential is the
service's own, not the user's — Part 2's confused-deputy rule.
The design, in order of preference:

1. **Managed identity / IAM role.** No stored credential, no
   rotation, no leak. The default for cloud-to-cloud calls.
2. **Mutual TLS.** Each service holds a certificate, issued by
   the team's own CA, short-lived and auto-renewed. The cost is
   running the CA; the payoff is that a stolen certificate dies
   in hours, not months.
3. **Per-service secret, scoped to one thing.** Where neither of
   the above exists, each service gets its own credential, scoped
   to the one resource it needs. Never one shared key for all
   services: one leak compromises every service, and rotating it
   breaks every service at once.

The shared API key is the anti-pattern to name in review: it
looks simple, and it couples the blast radius of every service to
the weakest one.

### Worked mapping — the two systems in this collection

- **Async User Register API.** The Lambda / Function reads Cosmos
  DB and the queue through managed identity — no stored credential
  in the function at all. The APIM subscription key is the one
  stored secret, rotating on the 90-day schedule, and it is the
  first entry in the inventory above. The welcome-email key
  (SendGrid) is the one that cannot be a managed identity, and the
  leak runbook for it is: revoke the key, issue a new one, check
  the SendGrid usage log for sends the clinic did not make.
- **Medical AI Assistant (RAG).** The provider key is the most
  dangerous secret in the system: it can spend money and it can
  be used to call the model with the user's documents. Its scope
  is the model call only, its rotation is on the 90-day schedule,
  and its leak runbook starts with the provider's usage log —
  because spend is the fastest signal that a leaked model key is
  being used. The MongoDB connection string is read by the API
  only, from the secret store; the frontend never sees it.

### Checklist before the next deploy

- [ ] Credential inventory lists every credential, with owner,
      scope, expiry and last-used date
- [ ] Rotation schedule exists per credential, with a named owner
- [ ] Short-lived credentials (managed identity, OIDC) used
      wherever the platform supports them
- [ ] Leak runbook written, and rehearsed in a game day
      (Cloud notes, Part 3) — revoke a test credential and
      confirm the calls fail
- [ ] Secret-store read log reviewed after the deploy

## 2026-12-04 — Part 5: authorisation at the resource — BOLA and object-level checks

Part 1's rule was "authorise at the resource, with the id from
the token". Part 3 applied it to the tenant: every query scoped by
tenant id, in the data layer. This part applies it to a single
object: the booking, the user record, the enquiry — the thing the
URL points at. The vulnerability has a name in the OWASP API
Security Top 10 (2023): Broken Object Level Authorization, BOLA,
the easiest API vulnerability to write and the hardest to see.

### The bug, in one request

`GET /bookings/4821` — a receptionist at clinic A asks for booking
4821. The handler loads booking 4821 and returns it. The booking
belongs to clinic B. Nothing in the request was malformed, no token
was forged, no secret leaked. The handler did exactly what it was
written to do: load the object named by the id. The missing step is
the question the handler never asked: is this caller allowed to
see this object? The id in the URL is an address, not a permission
— and every API that confuses the two has this bug, on every
endpoint that takes an id. The leak never looks like an attack:
it looks like a normal read by a normal user, of an object that
exists. The attacker changes one digit in the URL and reads the
next record. Sequential ids make it trivial, but unguessable ids
do not fix it — an id copied from an email or a shared link is
enough. Obscurity is not authorisation.

### The rule

**Load the object, then check the caller may touch it, then act
— with the identity from the token, never from the request.**
Three steps, in that order: authenticate (Part 2 — the caller's
`sub`, tenant id and roles come from the token's claims); load the
object by the id in the URL; authorise against the loaded object —
does the caller's tenant own it (Part 3), is the caller the owner,
or does the caller's role grant access? If not, deny. Then, and
only then, act. The order matters: authorising before loading
means authorising against an id the caller supplied, not the
object it names — which is how "my bookings" endpoints that take
a `userId` parameter fail.

### Where the check lives

The check belongs in the service or repository layer, not the
handler — for the same reason Part 3 put tenant scoping in the
data layer. A handler-level check protects one endpoint; a
service-level check protects every caller of that service, the
batch job and the admin tool included. If the only thing standing
between two clinics' patients is a check the handler remembered
to write, the protection does not exist — it is a habit, and
habits fail under deadline. The service method takes the caller's
identity as a parameter and returns the object only when the
check passes:

```
getBooking(caller, bookingId):
    booking = store.get(bookingId)          # load
    if booking is None: return NOT_FOUND
    if booking.tenantId != caller.tenantId: return DENIED
    return booking
```

There is no `getBooking(bookingId)` without a caller, the same
way Part 3 forbids a `listBookings()` without a tenant id. The
signature is the control: a service that cannot be called without
authorisation cannot be called without it by the next developer.

### The sibling: broken function-level authorisation (BFLA)

BOLA is about the object; BFLA is about the endpoint. An admin
endpoint that checks authentication ("are you signed in?") but
not the role ("are you an admin?") is the same bug on a different
axis. The fix is the same shape: the role check lives in the same
service layer, and a route with no declared role is denied by
default. The two checks compose — endpoint check and object check
— and both must pass.

### The dangerous shapes — what to look for in review

- **"My X" endpoints that take an id.** `GET /users/{userId}/bookings`
  where `userId` comes from the URL, not the token. The endpoint
  must take the id from the token claim (Part 2), or load the user
  and check ownership.
- **Bulk endpoints.** `POST /bookings/export` with a list of ids
  that checks the first id and trusts the rest. Authorise every
  id in the list, or authorise the query that produced the list
  (Part 3's tenant scope) and refuse a caller-supplied list.

### 403 or 404 — decide once, per resource

When the check fails, the API answers 403 or 404: 403 says "it
exists, and you may not touch it" — use it when existence is not
sensitive, such as a public listing; 404 says nothing — use it
when existence is itself sensitive, such as a booking or a medical
record. For the clinic and salon cases the default is 404: a
receptionist probing booking ids learns nothing, and a patient who
mistypes an id gets the same answer as a stranger who guesses one.
For public listings (the real-estate case), 403 is honest — the
listing is public.
The decision is per resource, written in the design doc, and
consistent across every endpoint for that resource — a 403 on one
endpoint and a 404 on another for the same object leaks the
existence through the gap. Log the real reason server-side (with
the caller's `sub`, Part 2), because a genuinely missing object
and a denied one look identical in the logs.

### Testing it — the two-user test

Tenant isolation (Part 3) is tested with two tenants; object
authorisation is tested with two users. The test is the control,
and it is small: seed two users, A and B, each with one booking.
As A, request A's booking — expect 200. As A, request B's booking
— expect 403 or 404, per the decision above, and assert the
response body contains no field from B's booking. Repeat for every
endpoint that takes an id — read, update, delete, and the bulk
endpoint with a mixed list (expect the whole request denied, or
the other user's ids dropped — decided in advance). Repeat for
every role: receptionist, admin, patient link. A test suite with
one user cannot catch a missing object check, for the same reason
a single-tenant suite cannot catch a missing tenant filter
(Part 3): every request returns the right object, because there
is no wrong object to return. The two-user test runs on every PR,
on every id-taking endpoint — a new endpoint without one does not
merge.

### Worked mapping — the two systems in this collection

- **Physio Clinic Assistant (bookings).** `POST /bookings`
  guards duplicates by phone + condition (case, commit 3) — but
  a duplicate guard is not authorisation: anyone who knows a
  patient's phone number could list that patient's bookings.
  `GET /bookings` is an agent view, behind the agent's identity
  and scoped to the agent's clinic (Part 3). A patient-facing
  `GET /bookings/{id}` needs the object check, and 404 when the
  booking's patient id does not match the caller's token.
- **Async User Register API.** A user record fetched by id must
  check the caller's `sub` against the record's owner — the
  Cognito note from 2026-11-25 said exactly this, and the check
  belongs in the service, so the welcome sender and the admin
  tool inherit it. The idempotency key (2026-11-21) is not an
  authorisation token: knowing the key must not grant access.
- **BookingApi / InventoryApi / SalonBooking.** The day sheet is
  behind the API key (commit 4, 29 Nov) — the key is the tenant
  boundary until there is a second salon. Inside it, a booking
  fetched by id still needs the object check: the key proves
  which business is calling, not which booking the caller owns.

### Checklist before the next deploy

- [ ] Every endpoint that takes an object id runs load-then-check
      in the service layer, with the identity from the token
- [ ] No "my X" endpoint takes the owner id from the URL or body
- [ ] 403 vs 404 decided per resource, written down, consistent
- [ ] Two-user test covers every id-taking endpoint, on every PR
- [ ] Bulk endpoints authorise every id in the list, or refuse a
      caller-supplied list
- [ ] Admin and user queries are separate methods, never reused
- [ ] Denied access is logged server-side with the caller's `sub`
      and the object id attempted

### Decision record: object checks in the service layer, 404 by default

"We authorise at the resource, in the service layer: load the
object, check tenant and owner against the token claims, then act.
No service method takes an object id without a caller. Denied
reads return 404 for bookings, enquiries and user records, and
403 for public listings. The two-user test runs on every PR for
every id-taking endpoint. Revisit when a patient portal arrives —
the patient role will need its own object checks."

### What I will add next in this folder

- Part 6: audit logging and incident response — who touched
  what, when, and what the log must prove after a breach.
