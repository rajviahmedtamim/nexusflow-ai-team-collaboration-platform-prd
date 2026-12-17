# 70 — Development Roadmap

Ten phases. Each has complexity, dependencies, deliverables, acceptance criteria, and testing requirements.

The ordering is not arbitrary — it follows the dependency graph in [02](02-architecture.md#module-dependency-graph). Building Tasks before Projects, or Notifications before Realtime, means building scaffolding you throw away.

## Estimates

Complexity is **S / M / L / XL**, not days. Estimating a solo learning project in days produces fiction: the person is learning the stack while building, so the estimate is really a guess about how fast they learn.

Rough calibration for one person working evenings and weekends:

| Complexity | Feel |
|---|---|
| **S** | A weekend |
| **M** | 1–2 weeks |
| **L** | 3–4 weeks |
| **XL** | 5–8 weeks |

Add ~40% for the first two phases. Phase 0 is where you fight the toolchain rather than write features, and Phase 1's auth is where the unknown-unknowns live.

## Timeline

```mermaid
gantt
    title NexusFlow — build order
    dateFormat YYYY-MM-DD
    axisFormat %b

    section Foundation
    Phase 0 · Scaffold        :p0, 2026-08-01, 14d
    Phase 1 · Auth            :p1, after p0, 28d

    section Core
    Phase 2 · Organizations   :p2, after p1, 21d
    Phase 3 · Projects        :p3, after p2, 14d
    Phase 4 · Tasks + Realtime:p4, after p3, 35d

    section Depth
    Phase 5 · Files           :p5, after p4, 14d
    Phase 6 · AI              :p6, after p5, 28d
    Phase 7 · Notify + Search :p7, after p6, 21d

    section Business
    Phase 8 · Analytics+Admin :p8, after p7, 21d
    Phase 9 · Billing         :p9, after p8, 21d
    Phase 10 · Production     :p10, after p9, 14d
```

**Every phase ships to staging.** Not "ships to a branch" — deployed, reachable, exercised. A phase that only exists locally has not proven it deploys, and deployment problems found in Phase 10 are ten phases of accumulated assumptions to unpick.

---

## Phase 0 — Scaffold

**Complexity: M** · Depends on: nothing

Not in the brief's phase list, and non-negotiable. Every later phase assumes it. Retrofitting CI, RLS, or the contracts package after Phase 4 means touching every file written so far.

### Deliverables
- pnpm + Turborepo monorepo per [60](60-folder-structure.md)
- `packages/contracts`, `packages/db`, `packages/utils`, `packages/config`
- NestJS API skeleton: guards, interceptors, filters, `AsyncLocalStorage` context
- Next.js skeleton: route groups, shell, TanStack Query, shadcn/ui
- Prisma with `users`, `organizations`, `memberships` — enough to prove RLS
- **RLS enabled and `FORCE`d, with the isolation test suite green**
- Docker Compose dev stack ([50](50-devops.md#docker-compose))
- CI: lint, typecheck, unit, integration ([50](50-devops.md#cicd))
- Sentry, Pino, `/health`, `/ready`
- `.env.example` + Zod boot validation

### Acceptance
- [ ] `pnpm dev` brings up web, api, pg, redis, minio, mailhog
- [ ] A change to `contracts` produces a type error in both apps
- [ ] **RLS proven: a query without the session variable returns zero rows**
- [ ] CI green on a trivial PR in <5 minutes
- [ ] Missing env var → the process refuses to boot
- [ ] Both containers build, run non-root, respond to `/health`

### Testing
- Tenancy isolation harness ([80](80-testing.md#tenancy-isolation-tests)) — **written now, before there is anything to isolate**
- One integration test proving the guard chain runs in order

### Why RLS first

RLS is the backstop for every module built later ([ADR-001](01-decisions.md#adr-001-shared-schema-multi-tenancy-with-row-level-security)). Turning it on in Phase 8 means auditing every query written in Phases 1–7 — and RLS turned on late tends to be turned off again the first time it breaks something under deadline.

Turn it on when there are three tables and it costs an afternoon.

---

## Phase 1 — Authentication

**Complexity: L** · Depends on: Phase 0 · Blocks: **everything**

Spec: [10](10-auth.md)

### Deliverables
- Register, login, logout, refresh with rotation + reuse detection
- Email verification, password reset (Resend + MailHog locally)
- Argon2id, breached-password check
- TOTP MFA + recovery codes
- Session list and revocation
- Google + GitHub OAuth with PKCE
- `jti` denylist in Redis
- Full rate limiting

### Acceptance
- [ ] Full signup → verify → login → refresh → logout
- [ ] **Reused refresh token revokes the family**
- [ ] **Concurrent refresh across 5 tabs does not log anyone out** (10s grace)
- [ ] Registering an existing address is indistinguishable in body **and timing**
- [ ] OAuth linking follows the [verified-email rules](10-auth.md#edge-cases)
- [ ] MFA cannot be bypassed by password reset
- [ ] Login rate-limited by IP+email
- [ ] Password change revokes other sessions

### Testing
- Unit: token generation/rotation/reuse, Argon2, TOTP window
- Integration: every flow end-to-end
- Security: enumeration timing, rate limits, JWT tampering, expired-token replay
- E2E: signup → verify → login → MFA → dashboard

### Risks

| Risk | Mitigation |
|---|---|
| Refresh rotation logs people out | The 10s grace window; test it explicitly with 5 concurrent refreshes |
| OAuth account takeover | The verified-email rule ([10](10-auth.md#edge-cases)); test the unverified-collision case |
| Timing oracle on register | Dummy Argon2 on the existing-user path; assert timing in a test |

This phase takes longer than it looks. Auth is where every edge case is a security bug and none of them are visible in the happy path.

---

## Phase 2 — Organizations

**Complexity: M–L** · Depends on: 1 · Blocks: everything tenant-scoped

Spec: [11](11-organizations.md), [12](12-profile.md), [05](05-permissions.md)

### Deliverables
- Org CRUD, slug generation, reserved list
- Invitations: create, accept (signed in/out), revoke, resend
- Members: list, role change, remove, suspend
- Ownership transfer (atomic, re-auth)
- Org switcher
- **The compiled permission matrix + guard**
- `audit_logs` + interceptor
- Profile, preferences, account deletion with anonymisation
- Data export job

### Acceptance
- [ ] Create org → invite → accept → appear in members
- [ ] Signed-out invitee: sign-up → auto-accept
- [ ] **ADMIN cannot act on ADMIN or OWNER** (strict rank)
- [ ] **Nobody can change their own role**
- [ ] **OWNER cannot leave; must transfer or delete**
- [ ] Transfer is atomic — never 0 or 2 owners
- [ ] Removal revokes org-scoped access immediately
- [ ] Suspension beats every role including OWNER
- [ ] Account deletion anonymises rather than destroying others' context
- [ ] **Cross-tenant: org A member gets 404 on every org B resource**

### Testing
- Unit: matrix (every role × every permission, generated)
- Integration: invite lifecycle, transfer atomicity, escalation attempts
- **Tenancy: the full generated cross-tenant suite** ([80](80-testing.md#tenancy-isolation-tests))
- E2E: create → invite → accept → change role → remove

### Risks

| Risk | Mitigation |
|---|---|
| Ownership invariant violated | Single `UPDATE … CASE` transfer; invariant test asserting no org ever has ≠1 owner |
| Permission drift | Matrix compiled from one source; CI asserts seed == compiled |

---

## Phase 3 — Projects + Dashboard

**Complexity: M** · Depends on: 2 · Blocks: 4

Spec: [14](14-projects.md), [13](13-dashboard.md)

### Deliverables
- Project CRUD, key generation, `task_counter`
- Visibility (`org` / `private`), `project_members`
- Archive/unarchive, delete/restore
- Project list, cards, progress
- Dashboard aggregate endpoint (≤4 queries)
- Empty states

### Acceptance
- [ ] Key auto-derived, deduplicated, unique per org
- [ ] **Private project invisible to non-members including OWNER**
- [ ] `org` → `private` **snapshots current viewers** into `project_members`
- [ ] `private` → `org` confirms with a count
- [ ] Archived project: readable, not writable
- [ ] **Dashboard renders in ≤4 queries** (budget test)
- [ ] Dashboard LCP <2s p75

### Testing
- Unit: key derivation, visibility rules
- Integration: visibility transitions, dashboard query budget
- Tenancy: private projects across orgs
- E2E: create → set private → verify non-member 404

---

## Phase 4 — Tasks + Realtime

**Complexity: XL** · Depends on: 3 · Blocks: 5, 6, 7, 8

Spec: [15](15-tasks.md), [18](18-realtime.md)

The largest phase. Tasks is the hub; Realtime ships with it because a board without live updates is a board that needs rebuilding.

### Deliverables
- Task CRUD, per-project numbering (trigger)
- **Optimistic concurrency (ETag / `If-Match`)** with conflict diffs
- **Fractional-index reordering**
- Board (drag, virtualised, **keyboard-accessible**) + list view
- Task detail slide-over
- Comments with one-level threading, `@mentions`
- Subtasks (one level)
- Labels
- Bulk edit with per-item results
- Filtering, sorting, cursor pagination
- Socket.IO gateway + Redis adapter, rooms, auth, expiry timer
- Sequence numbers + refetch-on-gap
- Polling fallback

### Acceptance
- [ ] Task numbers gapless and race-free under concurrent creates
- [ ] **Concurrent edit → 409 with a usable diff, not a silent overwrite**
- [ ] **Board drag writes exactly one row**
- [ ] **Two simultaneous drags converge; no deadlock** (load test)
- [ ] **Board fully operable by keyboard with announcements**
- [ ] Live updates <500ms p95
- [ ] **Socket disconnects at token expiry**
- [ ] Reconnect with a gap → refetch → correct state
- [ ] **App fully functional with Redis stopped**
- [ ] Bulk edit: 47 succeed, 3 fail, reported per item
- [ ] No N+1 on task list with expansions

### Testing
- Unit: fractional index, ETag, mention parsing, cycle detection
- Integration: concurrency (parallel `PATCH`), numbering races, bulk partial failure
- Realtime: multi-instance fan-out via Redis, force-leave on revocation
- **Load: 20 concurrent drags on one project — no deadlocks**
- A11y: keyboard drag with a screen reader
- E2E: create → drag → comment → mention → resolve

### Risks

| Risk | Mitigation |
|---|---|
| Reordering deadlocks | Fractional indexing; load test at 20 concurrent |
| Realtime leaks private data | Project rooms, not org rooms; force-leave; tenancy tests |
| Board inaccessible | `@dnd-kit` keyboard sensors from day one, not retrofitted |
| Lost updates | ETags — `UPDATE … WHERE updated_at = $x`, not read-then-write |

---

## Phase 5 — Files

**Complexity: M** · Depends on: 4 · Blocks: 6

Spec: [16](16-files.md)

### Deliverables
- Presign → PUT → complete flow
- Size verification at complete
- Attachments (task, comment)
- Drag-drop, paste-to-upload, progress, cancel
- Image/PDF preview
- ClamAV scan worker + thumbnails
- Quotas, MIME allowlist
- Orphan sweeper
- **Separate files origin**

### Acceptance
- [ ] **The API never receives file bytes** (assert `client_max_body_size`)
- [ ] Declared/actual size mismatch → rejected, row and object deleted
- [ ] Quota enforced at presign
- [ ] **SVG and HTML always served `attachment`, never `inline`**
- [ ] **Files served from `files.nexusflow.app`, cookieless**
- [ ] Infected file blocked; downloaders notified
- [ ] Abandoned upload swept within 24h
- [ ] Paste a screenshot into a comment → attached in <4s

### Testing
- Unit: key generation, filename sanitisation (`../../etc/passwd`)
- Integration: full flow, size mismatch, quota
- **Security: SVG with script served as attachment; no cookies on the files origin**
- E2E: drag-drop with progress

### Risks

| Risk | Mitigation |
|---|---|
| Stored XSS via SVG | Separate origin + forced attachment + `nosniff`. Tested. |
| Quota bypass | Size verified at complete, not trusted at presign |

---

## Phase 6 — AI Assistant

**Complexity: L** · Depends on: 5 · Blocks: 7 (semantic search)

Spec: [17](17-ai-assistant.md)

### Deliverables
- Chat with SSE streaming
- Vector retrieval with **four-layer scoping**
- Embedding worker + chunking
- Citations, source-first rendering
- Summarisation (worker, content-hash cached)
- Task extraction (proposals, structured outputs)
- `ai_usage` + cost model
- **Prompt caching** + cache-hit dashboard
- Per-org caps, hard stop at 100%

### Acceptance
- [ ] Answers grounded and cited
- [ ] **Sources stream before the first token**
- [ ] **Retrieval never crosses a tenant** (assertion layer throws)
- [ ] **Private projects excluded from retrieval for non-members**
- [ ] **Cache-hit rate >80% on repeat queries** (`cache_read_input_tokens` > 0)
- [ ] Cost <$2/org/month at typical use
- [ ] Hard stop at cap → 402
- [ ] Extraction proposes, never creates
- [ ] **Anthropic down → AI 503, everything else unaffected**
- [ ] `stop_reason: "refusal"` handled before reading content

### Testing
- Unit: chunking, cost maths, citation validation
- Integration: retrieval scoping (**the four-layer test**), cap enforcement
- **Tenancy: seed identical content in two orgs, assert retrieval never crosses**
- Security: prompt injection via task content — assert no data escapes
- Cost: assert `cache_read_input_tokens` > 0 on the second identical request

### Risks

| Risk | Mitigation |
|---|---|
| Cross-tenant retrieval | Four layers + a post-retrieval assertion that throws and pages |
| Silent cache invalidation → 10× cost | Dashboard panel + a test asserting cache reads occur |
| Prompt injection | No tools on the chat path — nothing dangerous to do |
| Runaway spend | App cap **and** a provider-side cap |

---

## Phase 7 — Notifications + Search

**Complexity: M–L** · Depends on: 4, 6

Spec: [19](19-notifications.md), [20](20-search.md)

### Deliverables
- Notification creation, dedup, collapse, inverse-pair suppression
- In-app panel, badge, mark-read
- Email via Resend + templates
- Hourly digest grouped by task
- Preferences matrix, pause
- One-click unsubscribe (RFC 8058)
- Keyword search (FTS + trigram), key detection
- Semantic search
- `⌘K` palette

### Acceptance
- [ ] **Actor never notified about their own action**
- [ ] Assign → unassign within 5m → **both suppressed**
- [ ] **Preferences applied at send, not creation**
- [ ] Digest groups by task; **skipped entirely when empty**
- [ ] One-click unsubscribe works from Gmail (POST)
- [ ] **Mention in an inaccessible project → no notification created**
- [ ] Search <300ms p95
- [ ] `NEX-142` returns that task first, exactly
- [ ] **Cross-tenant search returns zero — including for a dual-org user**
- [ ] `websearch_to_tsquery` survives an unbalanced quote

### Testing
- Unit: dedup windows, mention parsing, key detection
- Integration: digest batching, preference timing
- **Tenancy: [the dual-org search test](20-search.md#testing)** — the one that catches `IN (user's orgs)`
- E2E: mention → notification → email → deep link

---

## Phase 8 — Analytics + Admin

**Complexity: M–L** · Depends on: 4

Spec: [21](21-analytics.md), [22](22-admin.md)

### Deliverables
- `analytics_daily` + incremental rollup job
- Overview, throughput, cycle time, burndown, bottlenecks
- CSV export
- Admin app + API (separate deployables)
- Staff auth with mandatory MFA
- Org/user search (**column-allowlisted**)
- Suspend, GDPR erasure
- Queue and health dashboards
- `admin_audit_logs` (append-only)
- Feature flags

### Acceptance
- [ ] **Analytics never queries base tables** on the read path
- [ ] Renders <1s p95 at 100k tasks
- [ ] Rollup idempotent (run twice → same rows)
- [ ] Medians, not means
- [ ] **No per-person productivity metric exists**
- [ ] Private projects excluded from org rollups for non-members
- [ ] **Admin cannot read any task title, description, comment, or file**
- [ ] Staff account without MFA cannot exist (schema `NOT NULL`)
- [ ] Every admin action logged with a ≥20-char reason
- [ ] **The panel's DB role cannot UPDATE or DELETE `admin_audit_logs`**

### Testing
- Unit: rollup maths, median vs mean, projection
- Integration: rollup idempotency, gap self-heal
- **Security: assert every admin endpoint's response contains no content columns**
- Integration: assert the audit log is append-only at the grant level

---

## Phase 9 — Billing

**Complexity: L** · Depends on: 2

Spec: [23](23-billing.md)

### Deliverables
- Stripe Checkout + Portal
- Webhook receiver with **unique-constraint idempotency**
- Signature verification on the **raw body**
- Out-of-order guard
- Subscription projection + entitlement cache
- Plan limits wired into every module
- Dunning (14d full access → read-only → 30d → cancel)
- Invoice list, proration preview
- Seat sync
- **Daily reconciliation with alerting**

### Acceptance
- [ ] Checkout → webhook → plan granted
- [ ] **Duplicate webhook → exactly one effect**
- [ ] **Out-of-order webhook → stale event ignored**
- [ ] Bad signature → 400 + alert
- [ ] Unknown event type → 200, no processing
- [ ] **Entitlements read our table, never Stripe's API**
- [ ] **Stripe down → existing entitlements unaffected**
- [ ] Dunning: full access for 14 days
- [ ] **Data never deleted for non-payment**
- [ ] Reconciliation detects drift **and alerts** (not silent repair)
- [ ] Proration preview matches Stripe's actual charge
- [ ] Pending state never shows an error after payment

### Testing
- Every webhook type (Stripe fixtures)
- **Duplicate delivery** → one effect
- **Out-of-order** → older ignored
- **Full dunning timeline** (clock-advanced, day 0 → 44)
- Reconciliation drift → repair + alert
- Proration against Stripe **test mode**, not our arithmetic
- E2E in test mode, never live

### Risks

| Risk | Mitigation |
|---|---|
| Double charge | Unique constraint as the lock, not a `SELECT` check |
| Silent entitlement drift | Daily reconciliation that **alerts** — a silent auto-fix masks a broken handler for months |
| Raw-body signature failure | Route-specific `express.raw` **before** the JSON parser |
| Cutting off a paying customer | 14 days of full access during dunning |

---

## Phase 10 — Production

**Complexity: M** · Depends on: all

Spec: [50](50-devops.md), [30](30-nfr.md)

### Deliverables
- DigitalOcean droplet, managed PG + Redis
- Cloudflare DNS, WAF, TLS
- Nginx per [50](50-devops.md#nginx)
- Rolling deploy + rollback
- Backups + **verified restore**
- Prometheus, Grafana, Loki
- Alerts + **one runbook each**
- Load test at target scale
- Legal pages, DPA, sub-processors
- Marketing site

### Acceptance
- [ ] **The entire [production checklist](50-devops.md#production-checklist)**
- [ ] Zero-downtime deploy verified under load
- [ ] **Rollback tested end to end, <5 minutes**
- [ ] **Restore drill completed; RTO recorded <1h**
- [ ] Load test passed
- [ ] Lighthouse >90 all categories
- [ ] SSL Labs A+, securityheaders.com A+
- [ ] **Every alert has a runbook**
- [ ] GDPR export and erasure verified in production
- [ ] Provider-side AI spend caps set

### Testing
- Full E2E against production
- Load test at 100 concurrent
- Chaos: kill an API container mid-request → no user-visible error
- Chaos: **stop Redis → app still works**
- Restore drill

---

## After v1

Not committed. Ordered by expected value.

| Phase | Content | Why |
|---|---|---|
| **11** | Import (Jira, Linear, CSV) | Biggest adoption blocker. After the model settles. |
| **12** | Slack + Teams integration | Most-requested integration in this category |
| **13** | Public API + keys + docs | Unlocks integrations we don't build |
| **14** | Teams / sub-groups | Needed above ~50 members |
| **15** | Custom fields + statuses | Enterprise table stakes |
| **16** | SAML + SCIM | First enterprise buyer |
| **17** | Mobile apps | Only if responsive web proves insufficient |
| **18** | Collaborative editing (CRDT) | Large; only if demanded |

## Cross-cutting

Never a phase, always ongoing:

| Concern | Practice |
|---|---|
| Tenancy tests | Extended with **every** new endpoint. Generated from the route table. |
| Accessibility | axe in CI from Phase 0. Never a cleanup phase. |
| Performance budgets | Enforced from Phase 0. A budget added later is a budget already exceeded. |
| Docs | Updated with the code, in the same PR |
| Dependencies | Dependabot weekly |
| Runbooks | Written with the alert, not after the incident |

## Phase gate

No phase is "done" until:

- [ ] Every MUST in its spec is implemented
- [ ] Every acceptance criterion passes
- [ ] Tests green, coverage thresholds met
- [ ] **Tenancy suite green** (grows every phase)
- [ ] axe clean
- [ ] Lighthouse >90
- [ ] Budgets not exceeded
- [ ] Deployed to staging and exercised
- [ ] Docs updated
- [ ] No known P0/P1

The tenancy line is the one that matters most. It is not a per-phase checkbox — the suite accumulates, and every phase must leave it green. A cross-tenant leak introduced in Phase 7 and caught in Phase 10 is three phases of code to re-audit; caught in Phase 7's gate, it is an afternoon.
