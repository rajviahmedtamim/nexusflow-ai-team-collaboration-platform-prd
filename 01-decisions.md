# 01 — Architecture Decision Records

Every decision the source brief left open is made here, with its rationale and its consequences. An implementing agent MUST NOT re-litigate these; if one turns out to be wrong, supersede it with a new ADR rather than quietly diverging.

Format: Context → Decision → Consequences → Rejected alternatives.

---

## ADR-001: Shared-schema multi-tenancy with row-level security

**Status:** Accepted

### Context

Every tenant-scoped row belongs to exactly one organization. The three standard options are a database per tenant, a schema per tenant, or a shared schema with a tenant discriminator column. The brief says "multi-tenant architecture" without choosing. Agencies — a target segment — treat cross-tenant leakage as an existential risk, so whatever we pick must fail *closed*.

### Decision

**Shared schema.** Every tenant-scoped table carries a non-nullable `organization_id uuid`. Two independent layers enforce isolation:

1. **Application layer.** A Prisma client extension injects `organization_id` into the `where` clause of every query and into the `data` of every write, sourced from request-scoped context (`AsyncLocalStorage`), not from a parameter the caller controls.
2. **Database layer.** Postgres row-level security policies on every tenant-scoped table, keyed off the `app.current_organization_id` session variable, set on the connection at the start of each request.

The application layer is the one doing the work. **The RLS layer exists because the application layer will eventually have a bug.** A forgotten `where` clause is a leak; a forgotten `where` clause under RLS is an empty result set. Empty results are a visible bug caught in development. Leaks are invisible and catastrophic.

Migrations and a small number of deliberately cross-tenant operations (the admin panel, background aggregation jobs) run as a role with `BYPASSRLS`. That role is used in exactly the places listed in [22 — Admin Panel](22-admin.md) and nowhere else.

### Consequences

- One database, one connection pool, one migration to run. Operationally simple, which serves the learning goal.
- Noisy-neighbour risk is real: one enormous org can degrade queries for others. Mitigated by requiring `organization_id` to be the **leading column of every composite index** on a tenant table, so the planner always narrows by tenant first.
- A per-tenant data export means a filtered dump, not `pg_dump` of a schema. Acceptable; specified in [11](11-organizations.md).
- If an enterprise customer ever demands physical isolation, the escape hatch is to move that one org to its own database — the `organization_id` column makes the extraction mechanical. We do not build for this now.
- Every developer must understand RLS is on. A query that mysteriously returns nothing in a script is almost always an unset session variable. This is documented in the runbook.

### Rejected alternatives

- **Schema per tenant.** Migration cost scales linearly with tenant count — 10,000 orgs means 10,000 schema migrations per deploy, and Postgres degrades badly past a few thousand schemas. Kills the operational-simplicity goal for a benefit we do not need.
- **Database per tenant.** Same problem, worse. Appropriate for a handful of large enterprise tenants; wrong for self-serve signup where a tenant may be one developer who never returns.
- **Shared schema, application enforcement only.** This is the common choice and it is what most tutorials do. Rejected because it has no backstop: the failure mode of a single missing `where` clause is silent cross-tenant disclosure. RLS costs a few hours to set up once and converts that failure mode into an obviously-broken feature.

---

## ADR-002: Self-rolled authentication with Passport and JWT

**Status:** Accepted

### Context

The brief lists "Enterprise authentication" as a product goal and NestJS/Passport/JWT in the tech stack, but the stated purpose of the project is learning production-grade architecture. Clerk, Auth0, and Supabase Auth would all be faster and, for a real startup, probably the correct commercial choice.

### Decision

**Build it, using NestJS + Passport.** Auth is one of the highest-value things to understand deeply, and the brief names it as a goal in its own right rather than a means to an end. Outsourcing it would remove the single most instructive module in the project.

The token design:

| Token | Lifetime | Storage | Notes |
|---|---|---|---|
| Access token | 15 minutes | In memory in the client (never `localStorage`) | JWT, HS256, carries `sub`, `org`, `role`, `jti` |
| Refresh token | 30 days, sliding | `httpOnly; Secure; SameSite=Lax` cookie, path-scoped to `/api/v1/auth` | Opaque random 256-bit, **hashed** at rest (SHA-256) |

Refresh tokens **rotate on every use** and are tracked in families. Presenting an already-used refresh token means it was stolen and replayed, so the entire family is revoked and the user is forced to re-authenticate. This is the detection mechanism that makes long-lived refresh tokens defensible.

Access tokens are stateless and therefore cannot be revoked before expiry. A 15-minute window is the accepted blast radius. For immediate revocation (an admin kicking a session), a `jti` denylist in Redis is checked on each request — a single `GET` against Redis on an already-Redis-dependent path, with a TTL matching the token lifetime so it self-cleans.

Passwords: Argon2id, `m=19456, t=2, p=1` (OWASP's 2024 baseline). Not bcrypt — bcrypt silently truncates at 72 bytes and has no memory-hardness.

### Consequences

- We own password reset, email verification, MFA enrolment, and session management. All specified in [10](10-auth.md).
- We own the security bugs. The threat model and its tests are in [80](80-testing.md#security-tests) and are not optional.
- OAuth (Google, GitHub) still goes through Passport strategies, so the account-linking logic is ours too — including the account-takeover edge case where an OAuth email matches an existing unverified password account. Specified in [10](10-auth.md#edge-cases).

### Rejected alternatives

- **Clerk / Auth0.** Correct for a real startup optimising for time-to-market. Rejected here because it deletes the learning goal, which is the *primary* stated goal.
- **Access token in `localStorage`.** Trivially exfiltrated by any XSS. Non-starter.
- **Refresh token in `localStorage` with a JS-readable access token.** Same problem.
- **Long-lived access tokens with no refresh.** Unrevokable for hours. No.

---

## ADR-003: Realtime is a first-class module

**Status:** Accepted

### Context

The brief lists real-time updates under Product Goals and WebSocket under Tech Stack, but the Functional Requirements module list omits it entirely. Left unaddressed, realtime gets sprinkled ad hoc into Tasks and Notifications, and the fan-out logic ends up duplicated and untestable.

### Decision

Realtime is **module 18** with its own spec, gateway, and tests. Every other module publishes domain events to it; none of them own a socket.

- **Transport:** Socket.IO over WebSocket, with HTTP long-polling fallback (corporate proxies still break raw WS).
- **Scale-out:** `@socket.io/redis-adapter`, so any API instance can serve any socket and broadcasts reach all of them. This is what makes the API horizontally scalable ([ADR-004](#adr-004-design-for-100k-deploy-for-100)) rather than sticky.
- **Rooms:** one per organization (`org:{id}`), one per project (`project:{id}`), one per user (`user:{id}`). A socket joins the org room on authentication and project rooms on subscription.
- **Auth:** the client presents its access token in the connection handshake. The token is verified once at connect; on expiry the socket is disconnected with a code that instructs the client to refresh and reconnect. Sockets do not outlive their token.
- **Direction:** server → client only. Clients never mutate state over the socket; they call the REST API, which emits the event. This keeps one write path, one validation path, one audit path.

### Consequences

- Redis moves from "cache" to "load-bearing infrastructure". Its failure degrades realtime to nothing (the app must stay functional without it — see [18](18-realtime.md#degradation)).
- Every mutating endpoint gains an event-emission responsibility, enforced by a shared interceptor rather than by remembering.
- The client needs reconnection-with-backoff and a resync-on-reconnect path, because events emitted while disconnected are simply lost. Specified in [18](18-realtime.md#missed-events).

### Rejected alternatives

- **Server-Sent Events.** Simpler, unidirectional, and honestly a decent fit given the server→client-only decision. Rejected because the brief names WebSocket, and because SSE's one-connection-per-tab limit over HTTP/1.1 is a real constraint.
- **Polling.** Would work at this scale and cost nothing to build. Rejected: the goal is to learn the real thing, and polling at a useful interval costs more in aggregate request load than a held socket.
- **Client-writable sockets.** Two write paths, two validation surfaces, double the security review. No.

---

## ADR-004: Design for 100k, deploy for 100

**Status:** Accepted

### Context

The brief demands 100,000 users, horizontal scaling, a load balancer, multiple app servers, and read replicas. It also says the project is *primarily for learning*. On day one this application will have single-digit users. Provisioning read replicas for zero traffic teaches nothing except how to spend money.

### Decision

Separate the **design** commitment from the **deployment** commitment.

**Design commitments (binding from day one, cheap if done up front, expensive to retrofit):**

- The API is **stateless**. No in-process session state, no in-process caches with correctness implications, no local disk writes. Any instance can serve any request.
- All shared state lives in Postgres or Redis.
- Every list endpoint is **cursor-paginated**. No `OFFSET` anywhere in the codebase — it degrades linearly and breaks under concurrent writes.
- Every tenant-scoped composite index leads with `organization_id`.
- Reads and writes go through an abstraction that *could* target different connections, so introducing a replica is a config change, not a refactor.
- No N+1 queries. Enforced by a test that fails the build if a request exceeds its declared query budget ([80](80-testing.md#performance-tests)).

**Deployment commitments (day one):**

- One DigitalOcean droplet, Docker Compose, Nginx in front, one API container, one web container, one worker container, managed Postgres, managed Redis.
- Cloudflare for TLS, CDN, and WAF.

**Scale-out triggers (do the work when the number is hit, not before):**

| Trigger | Action |
|---|---|
| API p95 > 500ms sustained 1h | Add API instances behind the load balancer |
| DB CPU > 70% sustained | Add a read replica; route analytics + search reads to it |
| Worker queue depth > 1000 for 5m | Add worker instances |
| Redis memory > 75% | Increase the instance, then consider splitting cache from queue |
| Any single org > 1M tasks | Revisit partitioning `tasks` by `organization_id` |

### Consequences

- We can honestly say the architecture scales to 100k without having paid for it. The claim is testable: load tests in [80](80-testing.md#performance-tests) run against seeded data at 100k-user scale.
- A stateless API is a real constraint that will be felt — no convenient in-memory caching of user data, no local file writes for uploads (hence [ADR-010](#adr-010-direct-to-r2-uploads-with-presigned-urls)).
- Some of these design commitments cost extra effort up front (cursor pagination is fiddlier than `OFFSET`). That cost is the point: retrofitting them later is much worse.

### Rejected alternatives

- **Provision the full topology now.** Multiple app servers, replicas, and a load balancer serving no traffic. Costs real money monthly, teaches nothing that a single node doesn't, and the complexity actively slows the feature work the project exists to do.
- **Ignore scale entirely, refactor later.** `OFFSET` pagination and non-tenant-leading indexes are exactly the things that are agonising to retrofit once there is data and clients depending on behaviour.

---

## ADR-005: Claude for generation, OpenAI for embeddings

**Status:** Accepted

### Context

The brief lists "AI: OpenAI, Claude" with no division of labour. Running two providers for the same job doubles the integration surface, the failure modes, the prompt tuning, and the cost tracking, for no benefit.

### Decision

Split by capability, not by preference. Each provider does the thing it is the better fit for, and each is used for exactly one job.

| Job | Provider | Model | Why |
|---|---|---|---|
| Chat, summarisation, task extraction | **Anthropic** | `claude-opus-4-8` | Strongest reasoning for the agentic and long-context work; 1M context window means whole projects fit without chunking gymnastics |
| High-volume / low-stakes generation (notification digests, title suggestions) | **Anthropic** | `claude-sonnet-5` | ~⅗ the input cost of Opus; these tasks do not need frontier reasoning |
| Embeddings for semantic search | **OpenAI** | `text-embedding-3-small` | Anthropic does not ship an embeddings endpoint; 1536 dims, cheap, good enough |

Pricing at time of writing (USD per million tokens), used for the cost model in [17](17-ai-assistant.md#cost-control):

| Model | Input | Output |
|---|---|---|
| `claude-opus-4-8` | $5.00 | $25.00 |
| `claude-sonnet-5` | $3.00 | $15.00 |
| `text-embedding-3-small` | ~$0.02 | — |

Implementation constraints an agent MUST follow:

- Use the official `@anthropic-ai/sdk`. Never an OpenAI-compatible shim pointed at Anthropic.
- Set `thinking: { type: "adaptive" }` explicitly on Opus 4.8 — **omitting the field runs without thinking**. Do not use `budget_tokens`; it is removed on 4.7+ and returns a 400.
- Do not send `temperature`, `top_p`, or `top_k` to Opus 4.8 — removed, returns a 400. Steer with prompting.
- Stream every user-facing generation (`client.messages.stream(...)`) — long responses otherwise hit HTTP timeouts.
- Use `output_config: { effort: "high" }` as the default; `xhigh` for the agentic task-extraction path.
- Cache the system prompt and org context with `cache_control: { type: "ephemeral" }`. This is the single biggest cost lever — cache reads are ~10% of input price. See [17](17-ai-assistant.md#prompt-caching).
- Embeddings are stored in Postgres via `pgvector`, not a separate vector database. One less system to run, and at our scale an HNSW index over a few hundred thousand chunks is comfortably fast.

### Consequences

- Two API keys, two rate limits, two billing dashboards. Accepted — the alternative (a second embedding provider) does not exist.
- Swapping the embedding provider later means re-embedding the corpus. The `embeddings` table records `model` per row so a migration can proceed incrementally rather than as a big-bang re-index.
- Model IDs are pinned in config, not hardcoded at call sites, so a model upgrade is one change.

### Rejected alternatives

- **OpenAI for everything.** Fine, and simpler. Rejected because the brief names Claude and because Opus 4.8's 1M context materially simplifies the "summarise this whole project" feature — no chunk-and-stitch pipeline.
- **Claude for everything.** Not possible; no embeddings endpoint.
- **Both providers for chat, user-selectable.** Doubles prompt tuning and eval work to give users a choice they have no basis to make.
- **A dedicated vector DB (Pinecone/Weaviate/Qdrant).** Another service, another bill, another failure mode, to replace a Postgres extension that already handles this scale.

---

## ADR-006: pnpm and Turborepo monorepo

**Status:** Accepted

### Context

The brief asks for a scalable monorepo with `apps/`, `packages/`, `shared/`. The frontend and backend both use TypeScript and need to share types, validation schemas, and constants. Keeping them in lockstep across two repos means publishing a package or copying types by hand — both of which drift.

### Decision

pnpm workspaces for dependency management, Turborepo for the task graph and caching.

- **pnpm** because its content-addressed store makes installs fast and its strict `node_modules` layout catches undeclared dependencies at install time rather than in production.
- **Turborepo** because build/test/lint across packages needs a dependency-aware task graph with caching, and it is the lightest tool that provides one.

The critical shared package is `@nexusflow/contracts`: Zod schemas that are the single source of truth for API request/response shapes. NestJS validates inbound requests against them; the Next.js client infers its types from them. **A breaking API change becomes a frontend type error at compile time.** That property is the entire justification for the monorepo.

### Consequences

- One `pnpm install`, one CI pipeline, atomic cross-stack changes in a single PR.
- Turborepo's remote cache needs configuring in CI or the caching benefit is local-only.
- Everything must stay on compatible TypeScript versions. Enforced by a single root `tsconfig` base.

### Rejected alternatives

- **Separate repos.** Type sharing requires publishing to a registry; version skew between frontend and backend becomes a runtime error class that the monorepo makes impossible.
- **Nx.** More capable and more opinionated. Rejected as heavier than needed; Turborepo's model is small enough to hold in your head, which matters for the learning goal.
- **npm/yarn workspaces.** Workable. pnpm's strictness and speed win.

---

## ADR-007: UUIDv7 for all primary keys

**Status:** Accepted

### Decision

Every primary key is a UUIDv7, generated in the application layer.

### Consequences

- **Not** auto-increment integers: sequential IDs leak business volume (`/orgs/42` tells a competitor you have 42 customers) and make IDOR bugs trivially exploitable by enumeration.
- **Not** UUIDv4: random UUIDs as a B-tree primary key cause page splits across the whole index on every insert. UUIDv7 is time-ordered in its high bits, so inserts append to the right-hand edge like a sequence, while remaining unguessable. This matters most on `tasks`, `notifications`, and `audit_logs` — the highest-insert tables.
- IDs are sortable by creation time, which gives cursor pagination a free ordering key.
- 16 bytes vs 8 for a bigint. Accepted.
- Generated app-side (not `gen_random_uuid()`) so the application knows the ID before the insert — useful for constructing events and logs without a round trip.

Two exceptions, both deliberate:
- `tasks.number` — a per-project sequential integer for human reference (`NEX-142`). Not a key; a display value. Uniqueness enforced by `(project_id, number)`.
- Lookup/seed tables (`roles`, `permissions`) use stable string slugs as keys, because they are referenced from code.

---

## ADR-008: Soft deletes on user-facing entities only

**Status:** Accepted

### Decision

`deleted_at timestamptz NULL` on `users`, `organizations`, `projects`, `tasks`, `comments`, `files`, `ai_conversations`. Hard deletes everywhere else.

A partial index `WHERE deleted_at IS NULL` backs the common case, and the Prisma extension filters soft-deleted rows by default — an explicit opt-in is required to see them.

### Consequences

- Undo is possible; accidental destruction by an admin is recoverable. This is the point.
- Unique constraints must account for it: an org slug freed by deletion must be reusable, so the constraint is `UNIQUE (slug) WHERE deleted_at IS NULL`.
- Soft deletes are **not** GDPR erasure. A user exercising their right to erasure gets a hard delete plus PII scrubbing, specified in [12](12-profile.md#account-deletion). Conflating the two is a compliance failure.
- A purge job hard-deletes rows soft-deleted more than 30 days ago. Without it the tables grow forever.

### Rejected alternatives

- **Hard delete everywhere.** One misclick destroys a project permanently. Unacceptable for the target segments.
- **Soft delete everything, including join tables.** `memberships` with a `deleted_at` makes "is this user in this org" a query with a subtle trap in every caller. Removing a membership is a hard delete; the `audit_logs` row is the record that it happened.

---

## ADR-009: Stripe Checkout and the Customer Portal, not a custom billing UI

**Status:** Accepted

### Context

Billing is phase 9. We could build card capture with Stripe Elements and a bespoke plan-change UI, or hand off to Stripe's hosted pages.

### Decision

Stripe **Checkout** for purchase, Stripe **Customer Portal** for plan changes, cancellation, and invoice history. We build the plan-selection page and the redirect; Stripe owns everything after that.

Subscription state is **projected from webhooks into our `subscriptions` table**, and entitlement checks read our table — never Stripe's API on the request path. Stripe is the source of truth; our table is a read replica of it.

Webhooks are **idempotent by construction**: every event ID is inserted into `webhook_events` with a unique constraint before processing. A duplicate delivery hits the constraint and short-circuits. Stripe *will* deliver duplicates; this is not a hypothetical.

Seat count is reported to Stripe on membership change, and billing is per active member per month.

### Consequences

- No card data touches our servers. PCI scope drops to SAQ-A, the smallest questionnaire.
- Less UI control; the flow leaves our domain and comes back.
- Webhook handling is now the critical path, and webhook failure means entitlements silently drift from reality. Mitigated by a daily reconciliation job that diffs our `subscriptions` against Stripe's API and alerts on mismatch. This job is not optional — it is the only thing that catches a webhook we dropped on the floor.
- Local development needs the Stripe CLI to forward webhooks.

### Rejected alternatives

- **Stripe Elements + custom UI.** More control, much more work, and we would own the SCA/3DS flows. Not worth it for v1.
- **Reading subscription state from Stripe's API per request.** Adds a third-party network call to the hot path and couples our availability to Stripe's. No.

---

## ADR-010: Direct-to-R2 uploads with presigned URLs

**Status:** Accepted

### Context

Files must land in Cloudflare R2. The API could accept a multipart upload and forward it, or hand the client a presigned URL and step out of the way.

### Decision

The client uploads **directly to R2** using a presigned `PUT` URL issued by the API.

The flow:
1. Client calls `POST /files/presign` with filename, MIME type, and size.
2. API authorises (quota, plan limits, MIME allowlist), creates a `files` row with `status = 'pending'`, returns a presigned URL valid for 5 minutes.
3. Client `PUT`s the bytes straight to R2.
4. Client calls `POST /files/:id/complete`. The API `HEAD`s the object to verify it exists and that the size matches what was declared, then flips `status` to `'ready'`.

Step 4's verification is what makes step 2's declared size trustworthy. Without it a client could declare 1KB and upload 5GB.

Downloads are equally direct, via short-lived presigned `GET` URLs. Files are never public; the R2 bucket has no public access.

### Consequences

- The API never buffers file bytes. Memory stays flat regardless of upload size — which is precisely what makes the stateless-API commitment in [ADR-004](#adr-004-design-for-100k-deploy-for-100) survive contact with a 100MB upload.
- Uploads do not consume an API request slot or a worker.
- Orphaned `pending` rows accumulate when a client abandons an upload between steps 2 and 4. A sweeper job deletes `pending` rows older than 24h along with any R2 object. Specified in [16](16-files.md).
- Virus scanning cannot happen inline. It runs as a background job post-upload, and files are `status = 'ready', scan_status = 'pending'` until it clears. The UI marks them accordingly. See [16](16-files.md#validation-rules).
- Client-side upload logic is more complex than a single form POST — three round trips, with retry handling on each.

### Rejected alternatives

- **Proxy through the API.** Simple, and lets us scan inline. Rejected: it makes API memory proportional to concurrent upload size, blocks a Node event loop on I/O, and turns a 100MB upload into a 100MB spike in a container we are trying to keep small and horizontally scalable.
- **Public bucket with unguessable keys.** Security by URL secrecy. URLs leak — into logs, referrers, shared screenshots. No.
