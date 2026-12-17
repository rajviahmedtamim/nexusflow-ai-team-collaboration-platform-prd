# 02 — Architecture

## Correcting the brief's architecture line

The source brief describes the architecture as:

```
Cloudflare -> Nginx -> Next.js -> NestJS -> PostgreSQL -> Redis -> BullMQ -> Cloudflare R2 -> OpenAI -> Resend -> Sentry
```

This reads as a linear chain and is not one. Postgres does not call Redis; Redis does not call BullMQ; R2 does not call OpenAI. What the line actually conflates is two different things:

- **A request path:** Cloudflare → Nginx → Next.js → NestJS → Postgres. This part *is* a chain.
- **A set of dependencies hanging off NestJS:** Redis, BullMQ (which is itself *implemented on* Redis, not a peer of it), R2, Anthropic/OpenAI, Resend, Sentry. These are leaves, not links.

The real shape is below.

## System context

```mermaid
graph TB
    subgraph client["Client"]
        Browser["Browser<br/>React 19 + TanStack Query"]
    end

    subgraph edge["Edge — Cloudflare"]
        CF["CDN · WAF · TLS · DDoS"]
    end

    subgraph droplet["DigitalOcean Droplet — Docker Compose"]
        NGINX["Nginx<br/>reverse proxy · rate limit · gzip"]
        WEB["Next.js<br/>App Router · SSR · RSC"]
        API["NestJS API<br/>REST + WebSocket gateway"]
        WORKER["BullMQ Workers<br/>separate container"]
    end

    subgraph data["Managed data services"]
        PG[("PostgreSQL 16<br/>+ pgvector")]
        REDIS[("Redis 7<br/>cache · queue · pub/sub")]
    end

    subgraph external["Third parties"]
        R2["Cloudflare R2<br/>object storage"]
        ANTHROPIC["Anthropic API<br/>claude-opus-4-8"]
        OPENAI["OpenAI API<br/>text-embedding-3-small"]
        RESEND["Resend<br/>transactional email"]
        STRIPE["Stripe<br/>billing"]
        SENTRY["Sentry<br/>errors"]
    end

    Browser --> CF
    CF --> NGINX
    NGINX --> WEB
    NGINX --> API
    WEB -.->|"server-side fetch"| API
    Browser -.->|"WebSocket"| NGINX
    Browser -.->|"presigned PUT/GET"| R2

    API --> PG
    API --> REDIS
    API --> R2
    API --> STRIPE
    API -.-> SENTRY

    API -->|"enqueue"| REDIS
    REDIS -->|"dequeue"| WORKER
    WORKER --> PG
    WORKER --> ANTHROPIC
    WORKER --> OPENAI
    WORKER --> RESEND
    WORKER --> R2
    WORKER -.-> SENTRY

    STRIPE -.->|"webhooks"| NGINX

    classDef ext fill:#f5f0e8,stroke:#8a7f6d,color:#2c2a26
    classDef data fill:#e8eef5,stroke:#5a7a9a,color:#2c2a26
    class R2,ANTHROPIC,OPENAI,RESEND,STRIPE,SENTRY ext
    class PG,REDIS data
```

Three things in that diagram are worth stating explicitly because the brief's chain hides them:

1. **The browser talks to R2 directly.** Uploads and downloads never transit the API ([ADR-010](01-decisions.md#adr-010-direct-to-r2-uploads-with-presigned-urls)).
2. **BullMQ is not a service.** It is a library that uses Redis. The queue *is* Redis. Workers are a separate container that connects to the same Redis.
3. **Slow third parties are only ever called from workers**, never from the request path. Anthropic, OpenAI, and Resend all have multi-second tail latencies. An API request that awaits one of them is an API request that blows the 300ms budget.

## Component responsibilities

| Component | Owns | Explicitly does not own |
|---|---|---|
| **Cloudflare** | TLS termination, CDN, WAF, DDoS, bot rules | Business logic; app-level rate limits |
| **Nginx** | Reverse proxy, routing `/api` vs `/`, gzip/brotli, connection limits, WS upgrade | Auth decisions |
| **Next.js** | SSR/RSC, routing, forms, client cache, optimistic UI | Direct database access — **it has no DB credentials** |
| **NestJS API** | AuthN/AuthZ, validation, business rules, persistence, event emission, job enqueue | Long-running work; anything > 300ms |
| **Workers** | Email, AI calls, embeddings, exports, scans, digests, rollups, sweepers | Serving HTTP |
| **Postgres** | System of record, tenancy enforcement via RLS, full-text + vector search | Job state |
| **Redis** | Cache, BullMQ queues, Socket.IO pub/sub, rate-limit counters, token denylist | Durable state — **anything here must be reconstructible** |
| **R2** | Blobs | Metadata (lives in `files`) |

### Why Next.js has no database credentials

This is a deliberate constraint and an agent will be tempted to violate it, because the App Router makes `await prisma.task.findMany()` in a Server Component look natural.

It is forbidden. If the web app talks to the database it bypasses every authorisation check, every audit log, every rate limit, and every RLS session variable that the API sets. There would then be two write paths with two security models. The web app calls the API over HTTP for server-rendered data, forwarding the user's credentials. Slower by one hop, and worth it.

## Request paths

### Authenticated API read

```
Browser
  → Cloudflare (TLS, cache miss for /api/*)
  → Nginx (proxy_pass :4000, rate limit by IP)
  → NestJS
      → JwtAuthGuard      verify signature, check jti denylist in Redis
      → TenantGuard       resolve membership, load org role
      → SET LOCAL app.current_organization_id  (activates RLS)
      → PermissionGuard   check the compiled matrix
      → ValidationPipe    parse against the Zod contract
      → Controller → Service → Prisma → Postgres
  ← ResponseInterceptor (envelope, request id)
  ← JSON
```

The order matters. Authentication precedes tenancy resolution precedes RLS activation precedes authorisation precedes validation. Reordering any pair introduces a hole — validating before authenticating, for example, means unauthenticated users can probe your validation logic for schema details.

### Server-rendered page

```
Browser → Cloudflare → Nginx → Next.js (RSC)
                                  → fetch API with the user's cookie forwarded
                                  → NestJS (same guard chain as above)
                                ← JSON → render → HTML stream
```

### Write with realtime fan-out

```mermaid
sequenceDiagram
    actor U as User A
    participant API as NestJS
    participant DB as Postgres
    participant R as Redis
    participant WS as Socket.IO<br/>(all API instances)
    actor B as User B

    U->>API: PATCH /tasks/:id {status:"done"}
    API->>API: authn → tenant → RLS → authz → validate
    API->>DB: BEGIN
    API->>DB: UPDATE tasks SET status='done'
    API->>DB: INSERT audit_logs
    API->>DB: COMMIT
    Note over API,DB: Event emitted only after commit.<br/>Emitting inside the transaction<br/>broadcasts writes that may roll back.
    API->>R: PUBLISH org:{id} task.updated
    API->>R: LPUSH queue:notifications
    API-->>U: 200 {task}
    R-->>WS: fan-out to subscribers
    WS-->>B: task.updated
    B->>B: TanStack Query cache patch
```

The `Note` is the important part. Emitting the event inside the transaction means a subsequent rollback leaves every connected client showing a change that never happened, with no event to correct it. Events go out **after commit**, always.

### AI chat with streaming

```mermaid
sequenceDiagram
    actor U as User
    participant API as NestJS
    participant DB as Postgres
    participant AN as Anthropic

    U->>API: POST /ai/conversations/:id/messages
    API->>API: authz + rate limit + quota check
    API->>DB: INSERT ai_messages (role=user)
    API->>DB: vector search → relevant org context
    API->>AN: messages.stream({model:"claude-opus-4-8",<br/>thinking:{type:"adaptive"},<br/>cache_control on system+context})
    loop token stream
        AN-->>API: content_block_delta
        API-->>U: SSE data: {delta}
    end
    AN-->>API: message_stop (usage)
    API->>DB: INSERT ai_messages (role=assistant)
    API->>DB: INSERT ai_usage (tokens, cost, cache hits)
    API-->>U: SSE done
```

This is the **one** place a third-party call happens on the request path, and it is deliberate: streaming chat has no alternative — the user is watching tokens arrive. It is exempted from the 300ms API budget and tracked as its own metric. Everything else that touches Anthropic (summaries, digests, extraction) goes through a worker.

Note the response is **SSE**, not WebSocket, despite [ADR-003](01-decisions.md#adr-003-realtime-is-a-first-class-module) choosing WebSocket for realtime. Chat streaming is a request-scoped response to one caller, not a broadcast; SSE is the natural fit and keeps the socket free.

## Background jobs

Every queue is BullMQ over Redis. Workers run in a separate container so a memory-hungry export cannot take down the API.

| Queue | Trigger | Job | Retry | Concurrency |
|---|---|---|---|---|
| `email` | Signup, invite, reset, mention | Send via Resend | 5×, exp backoff from 2s | 10 |
| `ai-generation` | Summary requested | Claude call, persist result | 3×, exp from 5s | 3 |
| `embeddings` | Task/comment/file created or updated | Chunk → embed → upsert `embeddings` | 3× | 5 |
| `notifications` | Domain event | Fan-out to recipients, respect prefs | 3× | 10 |
| `digest` | Cron, hourly | Batch unread → one email | 2× | 2 |
| `file-scan` | Upload completed | AV scan, set `scan_status` | 2× | 5 |
| `export` | User request | Build ZIP/CSV → R2 → email link | 1× | 1 |
| `analytics-rollup` | Cron, every 15m | Refresh `analytics_daily` | 2× | 1 |
| `stripe-sync` | Cron, daily | Reconcile subscriptions vs Stripe | 2× | 1 |
| `sweeper` | Cron, hourly | Purge orphaned uploads, expired tokens, old soft-deletes | 1× | 1 |

Rules that apply to every job:

- **Idempotent.** A job will run twice — a worker dies after doing the work but before acking, and BullMQ redelivers. Every handler must tolerate it. Where the work is not naturally idempotent, use a deterministic `jobId` so BullMQ dedupes at enqueue.
- **Small payloads.** Enqueue an ID, not an object. The object may be stale by the time the job runs, and Redis is not a document store.
- **Dead-letter.** Exhausted retries move to a failed set with the full error. A Prometheus alert fires on any DLQ growth; failures that nobody looks at are the same as work that never happened.
- **Bounded.** A job that runs > 5 minutes is a design error. Split it.

## Caching

Cache invalidation is where this class of application goes wrong, so the strategy is deliberately conservative: cache few things, with short TTLs, and delete on write rather than trying to be clever.

| Key | Contents | TTL | Invalidated by |
|---|---|---|---|
| `session:{jti}` | Denylist tombstone | = token TTL | Self-expiring |
| `membership:{userId}:{orgId}` | Role + status | 5m | Membership write (explicit `DEL`) |
| `org:{slug}` | ID + plan | 5m | Org update |
| `analytics:{orgId}:{range}` | Rollup payload | 15m | Rollup job |
| `ratelimit:{scope}:{id}` | Sliding counter | Window | Self-expiring |

Two rules:

- **Nothing is cached in process memory.** The API is stateless ([ADR-004](01-decisions.md#adr-004-design-for-100k-deploy-for-100)); an in-process cache is a correctness bug the moment there are two instances, because instance A cannot invalidate instance B's copy.
- **Redis loss must be survivable.** Every cached value is reconstructible from Postgres. A cold Redis means a latency spike and dropped realtime, not incorrect data or data loss. This is why sessions live in a *denylist* (fail-open on a Redis miss, backed by the 15-minute token TTL) rather than an *allowlist* (which would fail-closed and log every user out on a Redis restart).

## Observability

| Signal | Tool | Detail |
|---|---|---|
| Errors | Sentry | Both apps. Release tagging, source maps. `user.id` + `org.id` on every event. **PII scrubbed before send.** |
| Metrics | Prometheus → Grafana | `/metrics` on API and workers. RED per route, queue depth/latency, pool saturation, AI tokens + cost. |
| Logs | Pino → stdout → Loki | Structured JSON. `requestId` on every line, propagated into jobs. |
| Traces | Deferred to phase 11 | OpenTelemetry. Not v1 — logs plus metrics are sufficient at single-node. |
| Uptime | Cloudflare health check | `/health` every 60s. |

`/health` (liveness — is the process up) and `/ready` (readiness — can it reach Postgres and Redis) are separate endpoints. Conflating them means a transient DB blip triggers a container restart, which does not fix a transient DB blip and does add a cold start.

## Failure modes

Designing the failure behaviour up front, because "what happens when Redis dies" is not a question to answer during the incident.

| Failure | Blast radius | Behaviour |
|---|---|---|
| Redis down | Realtime, queues, cache | API **stays up**. Realtime silently degrades (client polls on an interval). Caches miss through to Postgres. Enqueues fail loudly → 503 on endpoints that require a job. Rate limiting fails **open**. |
| Postgres down | Everything | Full outage. `/ready` fails. Nothing to do but restore. |
| R2 down | Uploads/downloads | Rest of the app functions. Presign returns 503. Existing pages render with broken thumbnails. |
| Anthropic down / rate limited | AI features | AI endpoints return 503 with a retry hint. Summary jobs retry with backoff. **No other feature is affected** — this is why AI is not on any critical path. |
| Resend down | Email | Jobs retry for ~1h then DLQ. Signup still succeeds; the verification email arrives late. |
| Stripe down | Checkout | Existing entitlements unaffected (read from **our** table, per [ADR-009](01-decisions.md#adr-009-stripe-checkout-and-the-customer-portal-not-a-custom-billing-ui)). New purchases fail. Webhooks redeliver on Stripe's schedule. |
| One worker crashes | That job | BullMQ redelivers to another worker. Idempotency makes the re-run safe. |
| API instance crashes | In-flight requests | Load balancer removes it. Sockets reconnect elsewhere via the Redis adapter. |

The pattern across that table: **only Postgres is a single point of failure.** Everything else degrades to a smaller product rather than no product. That is the actual test of whether the architecture is sound.

## Deployment topology

### Launch (day one)

```mermaid
graph TB
    subgraph cf["Cloudflare"]
        DNS["DNS · WAF · CDN"]
    end
    subgraph do["DigitalOcean"]
        subgraph d1["Droplet — 4 vCPU / 8GB"]
            N["nginx"]
            W["web:3000"]
            A["api:4000"]
            K["worker"]
        end
        PG[("Managed PG 16<br/>2 vCPU / 4GB<br/>daily backup + PITR")]
        RD[("Managed Redis 7<br/>1GB")]
    end
    DNS --> N
    N --> W
    N --> A
    A --> PG
    A --> RD
    K --> PG
    K --> RD
```

Roughly $100/month. Serves the target segments for a long time.

### Scale-out (when [ADR-004](01-decisions.md#adr-004-design-for-100k-deploy-for-100)'s triggers fire)

```mermaid
graph TB
    subgraph cf["Cloudflare"]
        DNS["DNS · WAF · CDN"]
    end
    LB["Load Balancer"]
    subgraph app["App tier — autoscaled"]
        A1["api-1"]
        A2["api-2"]
        A3["api-N"]
    end
    subgraph web["Web tier"]
        W1["web-1"]
        W2["web-N"]
    end
    subgraph wk["Worker tier"]
        K1["worker-1"]
        K2["worker-N"]
    end
    PGP[("PG primary")]
    PGR[("PG replica<br/>reads: analytics, search")]
    RD[("Redis<br/>cache · queue · pub/sub")]

    DNS --> LB
    LB --> W1 & W2
    LB --> A1 & A2 & A3
    A1 & A2 & A3 --> PGP
    A1 & A2 & A3 -.-> PGR
    A1 & A2 & A3 --> RD
    K1 & K2 --> PGP
    K1 & K2 --> RD
    PGP -.->|"streaming replication"| PGR
```

**Nothing in the application changes between these two diagrams.** No refactor, no rewrite — a stateless API, externalised state, and the Socket.IO Redis adapter are precisely what make the second diagram a deployment change rather than a project. That is the whole return on the design commitments in ADR-004.

## Module dependency graph

```mermaid
graph TD
    AUTH["10 Auth"] --> ORG["11 Organizations"]
    AUTH --> PROF["12 Profile"]
    ORG --> PROJ["14 Projects"]
    PROJ --> TASK["15 Tasks"]
    TASK --> FILE["16 Files"]
    TASK --> RT["18 Realtime"]
    TASK --> NOTIF["19 Notifications"]
    FILE --> AI["17 AI Assistant"]
    TASK --> AI
    RT --> NOTIF
    TASK --> SEARCH["20 Search"]
    FILE --> SEARCH
    TASK --> ANALYTICS["21 Analytics"]
    ORG --> BILLING["23 Billing"]
    ORG --> DASH["13 Dashboard"]
    TASK --> DASH
    ORG --> ADMIN["22 Admin"]

    classDef p1 fill:#e8f0e8,stroke:#5a8a5a
    classDef p2 fill:#e8eef5,stroke:#5a7a9a
    classDef p3 fill:#f5f0e8,stroke:#8a7f6d
    class AUTH p1
    class ORG,PROF,PROJ,TASK p2
    class FILE,AI,RT,NOTIF,SEARCH,ANALYTICS,BILLING,DASH,ADMIN p3
```

This graph is why the roadmap in [70](70-roadmap.md) is ordered the way it is. Auth blocks everything; Organizations blocks everything tenant-scoped; Tasks is the hub that Files, Realtime, Notifications, Search, Analytics, and AI all attach to. Building Tasks before Projects, or Notifications before Realtime, means building throwaway scaffolding.
