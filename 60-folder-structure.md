# 60 — Folder Structure

Monorepo per [ADR-006](01-decisions.md#adr-006-pnpm-and-turborepo-monorepo).

## Top level

```
nexusflow/
├── apps/                    # deployable things
│   ├── web/                 # Next.js — customer app
│   ├── api/                 # NestJS — customer API + WebSocket + workers
│   ├── admin/               # Next.js — staff panel (22)
│   └── admin-api/           # NestJS — staff API (22)
├── packages/                # shared libraries
│   ├── contracts/           # Zod schemas — THE API contract
│   ├── db/                  # Prisma schema, client, migrations
│   ├── ui/                  # shared React components
│   ├── config/              # eslint, tsconfig, tailwind presets
│   └── utils/               # pure functions, no I/O
├── docker/                  # Dockerfiles
├── nginx/                   # reverse proxy config
├── scripts/                 # operational scripts
├── docs/
│   ├── prd/                 # this document
│   ├── adr/                 # ADRs after v1 (01-decisions.md holds v1's)
│   └── runbooks/            # one per alert (50)
├── .github/workflows/
├── turbo.json
├── pnpm-workspace.yaml
└── package.json
```

### Why each top-level directory exists

| Directory | Rationale |
|---|---|
| `apps/` | Things that deploy. Each has a Dockerfile and a lifecycle. |
| `packages/` | Things that are imported. Never deployed alone. |
| `docker/` | Dockerfiles live together, not scattered in each app — they share structure and are reviewed together. |
| `nginx/` | One config, version-controlled with the code it fronts. |
| `scripts/` | Operational tooling. Anything a human runs against an environment. |
| `docs/runbooks/` | Adjacent to the code. A runbook in a wiki is a runbook that is wrong. |

**Why `admin` and `admin-api` are separate apps**, not routes inside `web` and `api`:

Different auth (staff accounts), different threat model, different network exposure (IP-allowlisted), different deploy cadence. Mounting `/admin` inside the customer API means one routing mistake exposes admin endpoints to customer tokens ([22](22-admin.md)). Separate processes make that mistake structurally impossible rather than merely unlikely.

**Why workers live inside `apps/api`** rather than `apps/worker`: they share every service, repository, and domain model with the API. A separate app would mean either duplicating that code or extracting a package that only two things import. Same codebase, different entry point (`dist/worker.js`), same image, different command ([50](50-devops.md#docker-compose)).

## `packages/contracts` — the keystone

The single justification for the monorepo. Everything else is convenience; this is the reason.

```
packages/contracts/
├── src/
│   ├── auth/
│   │   ├── login.ts               # LoginRequest, LoginResponse
│   │   ├── register.ts
│   │   └── index.ts
│   ├── tasks/
│   │   ├── create-task.ts
│   │   ├── update-task.ts
│   │   ├── list-tasks.ts          # query params + response
│   │   └── index.ts
│   ├── shared/
│   │   ├── pagination.ts          # CursorSchema, PaginatedResponse
│   │   ├── errors.ts              # ProblemDetails (04)
│   │   ├── user.ts                # PublicUserSchema — the one projection (04)
│   │   └── ids.ts                 # UuidSchema
│   └── index.ts
└── package.json
```

```ts
// packages/contracts/src/tasks/create-task.ts
import { z } from 'zod';

export const CreateTaskRequest = z.object({
  projectId:   z.string().uuid(),
  title:       z.string().min(1).max(200).trim(),
  description: z.string().max(50_000).optional(),
  status:      z.enum(['backlog','todo','in_progress','in_review','done','cancelled'])
                .default('backlog'),
  priority:    z.enum(['none','low','medium','high','urgent']).default('none'),
  assigneeId:  z.string().uuid().nullable().optional(),
  dueAt:       z.string().datetime().nullable().optional(),
  labelIds:    z.array(z.string().uuid()).max(10).default([]),
});
export type CreateTaskRequest = z.infer<typeof CreateTaskRequest>;

export const TaskResponse = z.object({
  id: z.string().uuid(),
  number: z.number().int(),
  key: z.string(),
  title: z.string(),
  status: z.enum(['backlog','todo','in_progress','in_review','done','cancelled']),
  assignee: PublicUser.nullable(),
  createdAt: z.string().datetime(),
});
export type TaskResponse = z.infer<typeof TaskResponse>;
```

Used on both sides of the wire:

```ts
// apps/api — validates inbound
@Post()
create(@Body(new ZodPipe(CreateTaskRequest)) dto: CreateTaskRequest) { … }

// apps/web — infers the type
const { mutate } = useMutation({
  mutationFn: (input: CreateTaskRequest) => api.post('/tasks', input),
});
```

**Change `max(200)` to `max(150)` and the frontend fails to compile if it can send 200.** That property is worth the entire monorepo. Without it, a backend validation change ships, the frontend keeps sending the old shape, and users see a 422 that nobody caught in review.

Rules:

- **Contracts import nothing** except Zod. No Prisma types, no NestJS decorators, no React. The moment a contract imports from `apps/`, the dependency graph inverts and both apps have to build the other.
- **Every endpoint has a request and response schema.** No exceptions.
- **The response schema is the API's public surface.** If a field is not in it, it does not exist to clients.

## `apps/api`

```
apps/api/src/
├── main.ts                  # HTTP entry
├── worker.ts                # BullMQ entry — same code, different bootstrap
├── app.module.ts
│
├── common/
│   ├── guards/
│   │   ├── jwt-auth.guard.ts
│   │   ├── tenant.guard.ts        # resolves org, sets RLS session var
│   │   └── permission.guard.ts    # compiled matrix (05)
│   ├── interceptors/
│   │   ├── response.interceptor.ts
│   │   ├── audit.interceptor.ts
│   │   └── events.interceptor.ts  # emits after commit (02)
│   ├── filters/
│   │   └── problem-details.filter.ts
│   ├── pipes/zod.pipe.ts
│   ├── decorators/
│   │   ├── actor.decorator.ts
│   │   ├── org.decorator.ts
│   │   └── require-permission.decorator.ts
│   └── context/
│       └── request-context.ts     # AsyncLocalStorage — org + user
│
├── modules/
│   ├── auth/                      # 10
│   ├── organizations/             # 11
│   ├── profile/                   # 12
│   ├── dashboard/                 # 13
│   ├── projects/                  # 14
│   ├── tasks/                     # 15
│   ├── files/                     # 16
│   ├── ai/                        # 17
│   ├── realtime/                  # 18
│   ├── notifications/             # 19
│   ├── search/                    # 20
│   ├── analytics/                 # 21
│   └── billing/                   # 23
│
├── infra/
│   ├── prisma/prisma.service.ts
│   ├── redis/redis.service.ts
│   ├── queue/queue.service.ts
│   ├── storage/r2.service.ts
│   ├── anthropic/anthropic.service.ts
│   ├── openai/embeddings.service.ts
│   ├── resend/email.service.ts
│   └── stripe/stripe.service.ts
│
└── workers/
    ├── email.worker.ts
    ├── ai-generation.worker.ts
    ├── embeddings.worker.ts
    ├── notifications.worker.ts
    ├── file-scan.worker.ts
    ├── analytics-rollup.worker.ts
    ├── stripe-sync.worker.ts
    └── sweeper.worker.ts
```

### One module's shape

```
modules/tasks/
├── tasks.module.ts
├── tasks.controller.ts       # HTTP only. No business logic.
├── tasks.service.ts          # Business logic. No HTTP, no Prisma.
├── tasks.repository.ts       # Prisma only. No business logic.
├── tasks.events.ts           # Domain event definitions
├── comments/
│   ├── comments.controller.ts
│   ├── comments.service.ts
│   └── comments.repository.ts
├── labels/
└── __tests__/
    ├── tasks.service.spec.ts        # unit, mocked repo
    ├── tasks.controller.spec.ts     # unit, mocked service
    └── tasks.integration.spec.ts    # real pg + redis
```

Three layers, each with one job:

| Layer | Does | Never |
|---|---|---|
| **Controller** | HTTP: parse, validate, delegate, serialise | Business logic, database access |
| **Service** | Business rules, orchestration, events | Touch HTTP or Prisma directly |
| **Repository** | Prisma queries | Business decisions |

The value is testability. A service with no HTTP and no database is testable in milliseconds with a mocked repository — which is what makes it feasible to test every permission rule and every edge case in [80](80-testing.md), rather than testing the happy path and hoping.

`infra/` wraps every third party. Nothing imports `@anthropic-ai/sdk` outside `infra/anthropic/` — so swapping a provider, adding retries, or recording usage happens in one file rather than nine.

## `apps/web`

```
apps/web/src/
├── app/
│   ├── (marketing)/              # public, SEO'd
│   │   ├── page.tsx
│   │   ├── pricing/page.tsx
│   │   └── layout.tsx
│   ├── (auth)/                   # login/register — no app shell
│   │   ├── login/page.tsx
│   │   ├── register/page.tsx
│   │   └── layout.tsx
│   ├── (app)/                    # authenticated
│   │   ├── layout.tsx            # sidebar + top bar
│   │   ├── page.tsx              # dashboard (13)
│   │   ├── projects/
│   │   │   ├── page.tsx
│   │   │   └── [key]/page.tsx    # board (?task= slide-over)
│   │   ├── my-tasks/page.tsx
│   │   ├── analytics/page.tsx
│   │   └── settings/
│   ├── api/                      # route handlers — BFF only
│   └── layout.tsx
│
├── features/                     # mirrors API modules
│   ├── auth/
│   ├── tasks/
│   │   ├── components/
│   │   │   ├── task-board.tsx
│   │   │   ├── task-card.tsx
│   │   │   └── task-detail.tsx
│   │   ├── hooks/
│   │   │   ├── use-tasks.ts
│   │   │   └── use-update-task.ts
│   │   └── api.ts
│   ├── projects/
│   └── …
│
├── components/                   # app-wide, not feature-specific
│   ├── app-shell/
│   ├── command-palette/
│   └── error-boundary/
│
└── lib/
    ├── api-client.ts             # fetch wrapper: auth, refresh, errors
    ├── query-client.ts
    └── socket.ts                 # Socket.IO client (18)
```

**Route groups** (`(marketing)`, `(auth)`, `(app)`) give each section its own layout without appearing in the URL. Marketing needs no app shell; auth needs no sidebar; the app needs both.

**`features/` mirrors the API's modules.** A change to tasks touches `apps/api/src/modules/tasks/` and `apps/web/src/features/tasks/` — adjacent in the tree and in the diff. Organising the frontend by technical layer (`components/`, `hooks/`, `api/`) instead scatters one feature across four directories and makes every PR touch all of them.

**`app/api/` is a BFF only** — it never talks to the database ([02](02-architecture.md#why-nextjs-has-no-database-credentials)). It exists for cookie handling and server-side fetches, and holds no credentials beyond the user's own.

## `packages/db`

```
packages/db/
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   │   ├── 20260101000000_init/migration.sql
│   │   ├── 20260101000001_rls_policies/migration.sql      # raw SQL
│   │   ├── 20260101000002_search_indexes/migration.sql    # raw SQL
│   │   └── …
│   └── seed.ts
├── src/
│   ├── client.ts              # PrismaClient + extensions
│   ├── extensions/
│   │   ├── tenant.ts          # injects organization_id (ADR-001)
│   │   └── soft-delete.ts     # filters deleted_at (ADR-008)
│   └── index.ts
└── package.json
```

RLS policies, partial indexes, trigram/GIN/HNSW indexes, and triggers live in **raw SQL migration files** — Prisma's DSL cannot express any of them ([03](03-database.md#migrations)). They are numbered and reviewed like any other migration.

The tenant extension is the application half of [ADR-001](01-decisions.md#adr-001-shared-schema-multi-tenancy-with-row-level-security). It reads the org from `AsyncLocalStorage` — never from a function parameter a caller could get wrong.

## `packages/ui` vs `apps/web/components`

| Goes in `packages/ui` | Goes in `apps/web/components` |
|---|---|
| Used by both `web` and `admin` | Used by one app |
| Button, Input, Dialog, Table | AppShell, CommandPalette |
| No business logic | May know about tasks |
| No data fetching | May fetch |

The test: **would `admin` import this?** If not, it belongs in the app. Premature extraction to a shared package is how you end up with a `packages/ui` full of things one app uses, each with a props interface bent to serve a hypothetical second consumer.

## `packages/utils`

Pure functions only. No I/O, no side effects, no framework imports.

```
packages/utils/src/
├── fractional-index.ts     # position keys (15)
├── slug.ts                 # slugify + dedupe
├── task-key.ts             # NEX + 142 → "NEX-142"
├── bytes.ts                # 2147483648 → "2.0 GB"
├── duration.ts             # 31.5 → "1d 7h"
├── money.ts                # micros ↔ display
└── date.ts                 # relative/absolute per 40
```

Everything here is trivially unit-testable and shared by both apps. `fractional-index.ts` in particular is used by the API (to generate) and would be by the client (to predict) — one implementation, one test suite.

`money.ts` centralises the micros convention ([04](04-api.md#timestamps-ids-money)). A float creeping into currency maths is a bug that reaches an invoice; keeping the conversion in one tested file is the control.

## Turborepo

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**", "!.next/cache/**"]
    },
    "lint":      { "dependsOn": ["^build"] },
    "typecheck": { "dependsOn": ["^build"] },
    "test:unit": { "dependsOn": ["^build"], "outputs": ["coverage/**"] },
    "test:integration": {
      "dependsOn": ["^build"],
      "env": ["DATABASE_URL", "REDIS_URL"],
      "cache": false
    },
    "test:e2e": { "dependsOn": ["build"], "cache": false },
    "dev": { "cache": false, "persistent": true }
  }
}
```

`^build` means "build my dependencies first". Changing `contracts` rebuilds `api` and `web`; changing `web` rebuilds nothing else.

Integration and E2E are **uncached** — they depend on external state (a database, a browser) that Turbo cannot hash. Caching them would mean a green run against a schema that has since changed.

## Naming

| Thing | Convention | Example |
|---|---|---|
| Files | `kebab-case.ts` | `task-board.tsx` |
| React components | `PascalCase` | `TaskBoard` |
| Hooks | `use-kebab.ts` → `useCamel` | `use-tasks.ts` → `useTasks` |
| NestJS | `name.type.ts` | `tasks.service.ts` |
| Tests | `*.spec.ts` unit, `*.integration.spec.ts`, `*.e2e.spec.ts` | |
| DB | `snake_case` | `assignee_user_id` |
| API | `camelCase` | `assigneeId` |
| Env | `SCREAMING_SNAKE` | `DATABASE_URL` |

Kebab-case files sidestep the macOS/Linux case-sensitivity trap: `TaskBoard.tsx` imported as `taskBoard.tsx` works on a Mac and fails in CI, which is a confusing five minutes for everyone.

## Import boundaries

Enforced by `eslint-plugin-boundaries` — a lint failure, not a convention:

```
apps/web  → packages/contracts, packages/ui, packages/utils
apps/api  → packages/contracts, packages/db, packages/utils
apps/admin → packages/ui, packages/utils
packages/contracts → (zod only)
packages/db → (prisma only)
packages/utils → (nothing)
```

Forbidden, each for a reason:

| Never | Why |
|---|---|
| `apps/web` → `packages/db` | The web app must not hold database credentials ([02](02-architecture.md#why-nextjs-has-no-database-credentials)) |
| `packages/*` → `apps/*` | Inverts the graph; nothing would build |
| `apps/api` → `apps/web` | Separate deployables |
| `packages/contracts` → anything but zod | Contracts must be importable by both sides with no transitive weight |

The first is the one worth enforcing mechanically. It is a single import away, it looks reasonable in a Server Component, and it silently bypasses every guard, audit log, and RLS session variable in the system. A lint rule catches it in the editor; a code review catches it if someone is paying attention; nothing catches it once it is merged.
