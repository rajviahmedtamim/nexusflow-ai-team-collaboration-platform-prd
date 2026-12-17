# 50 — DevOps

Docker, Nginx, environment, CI/CD, deployment, rollback, backups, logging, monitoring.

## Docker

Multi-stage builds. Non-root. Distroless-adjacent runtime.

### `docker/api.Dockerfile`

```dockerfile
FROM node:22-alpine AS base
RUN corepack enable && corepack prepare pnpm@9 --activate
WORKDIR /app

# ── deps: cached unless a manifest changes ───────────────────────
FROM base AS deps
COPY pnpm-lock.yaml pnpm-workspace.yaml package.json ./
COPY apps/api/package.json           apps/api/
COPY packages/contracts/package.json packages/contracts/
COPY packages/db/package.json        packages/db/
RUN pnpm install --frozen-lockfile

# ── build ────────────────────────────────────────────────────────
FROM base AS build
COPY --from=deps /app/node_modules ./node_modules
COPY --from=deps /app/apps/api/node_modules ./apps/api/node_modules
COPY . .
RUN pnpm --filter @nexusflow/db run generate \
 && pnpm --filter @nexusflow/api run build \
 && pnpm deploy --filter @nexusflow/api --prod /prod/api

# ── runtime ──────────────────────────────────────────────────────
FROM node:22-alpine AS runtime
RUN apk add --no-cache dumb-init curl \
 && addgroup -g 1001 nodejs \
 && adduser -S -u 1001 -G nodejs nestjs
WORKDIR /app
COPY --from=build --chown=nestjs:nodejs /prod/api ./
USER nestjs
EXPOSE 4000
ENV NODE_ENV=production
HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
  CMD curl -fsS http://localhost:4000/health || exit 1
ENTRYPOINT ["dumb-init", "--"]
CMD ["node", "dist/main.js"]
```

Four decisions, each with a specific reason:

**`dumb-init` as PID 1.** Node does not reap zombies and does not forward signals to children. Without an init, `SIGTERM` from `docker stop` never reaches the app — so graceful shutdown never runs, in-flight requests are killed, and every deploy drops connections. This one line is the difference between zero-downtime deploys and not.

**Non-root.** A container escape from a root process is a host root. `USER nestjs` costs nothing.

**Manifests copied before source.** The `deps` layer rebuilds only when a `package.json` changes. Copying source first invalidates the layer on every code change, and every build reinstalls `node_modules` — turning a 20-second build into three minutes.

**`pnpm deploy --prod`** produces a self-contained tree with no dev dependencies and no workspace symlinks (which do not survive a `COPY` across stages).

### `docker/web.Dockerfile`

Same shape, plus Next's standalone output:

```dockerfile
FROM node:22-alpine AS runtime
RUN addgroup -g 1001 nodejs && adduser -S -u 1001 -G nodejs nextjs
WORKDIR /app
COPY --from=build --chown=nextjs:nodejs /app/apps/web/.next/standalone ./
COPY --from=build --chown=nextjs:nodejs /app/apps/web/.next/static ./apps/web/.next/static
COPY --from=build --chown=nextjs:nodejs /app/apps/web/public ./apps/web/public
USER nextjs
CMD ["node", "apps/web/server.js"]
```

`output: 'standalone'` traces exactly the files needed — a ~120MB image instead of ~1.2GB.

## Docker Compose

### `docker-compose.yml` (development)

```yaml
services:
  postgres:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_USER: nexusflow
      POSTGRES_PASSWORD: dev
      POSTGRES_DB: nexusflow_dev
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U nexusflow"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    ports: ["6379:6379"]
    volumes: ["redisdata:/data"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 5

  minio:                       # R2-compatible, S3 API
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minio
      MINIO_ROOT_PASSWORD: minio123
    ports: ["9000:9000", "9001:9001"]
    volumes: ["miniodata:/data"]

  mailhog:                     # catches every outbound email
    image: mailhog/mailhog
    ports: ["1025:1025", "8025:8025"]

volumes: { pgdata: {}, redisdata: {}, miniodata: {} }
```

`pgvector/pgvector:pg16`, not plain `postgres:16` — the extension must exist or every migration fails at `CREATE EXTENSION vector`.

MinIO and MailHog exist so development never touches real R2 or sends a real email. A dev environment that can email a customer is a dev environment that eventually does.

The app itself runs on the host (`pnpm dev`), not in Compose. Hot reload through a bind mount is slow on macOS and Windows, and the container adds nothing for a Node process.

### `docker-compose.prod.yml`

```yaml
services:
  nginx:
    image: nginx:alpine
    ports: ["80:80", "443:443"]
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/certs:/etc/nginx/certs:ro
    depends_on: [web, api]
    restart: unless-stopped

  web:
    image: ghcr.io/${GH_REPO}/web:${TAG}
    env_file: [.env.production]
    restart: unless-stopped
    deploy:
      replicas: 1
      update_config: { order: start-first, failure_action: rollback }

  api:
    image: ghcr.io/${GH_REPO}/api:${TAG}
    env_file: [.env.production]
    restart: unless-stopped
    deploy:
      replicas: 2                                  # rolling deploys need ≥2
      update_config: { order: start-first, failure_action: rollback }

  worker:
    image: ghcr.io/${GH_REPO}/api:${TAG}           # same image, different command
    command: ["node", "dist/worker.js"]
    env_file: [.env.production]
    restart: unless-stopped
```

`order: start-first` brings the new container up and health-checked **before** stopping the old one. The default (`stop-first`) creates a gap with no healthy container — which is a brief outage on every deploy.

`replicas: 2` on the API is what makes that possible. One replica cannot roll.

Worker shares the API image with a different command — same code, same dependencies, one image to build and scan.

## Nginx

```nginx
worker_processes auto;
events { worker_connections 4096; }

http {
  include /etc/nginx/mime.types;
  sendfile on; tcp_nopush on; tcp_nodelay on;
  server_tokens off;                       # don't advertise the version

  log_format json escape=json '{"time":"$time_iso8601","ip":"$remote_addr",'
    '"method":"$request_method","uri":"$request_uri","status":$status,'
    '"bytes":$body_bytes_sent,"rt":$request_time,"ua":"$http_user_agent",'
    '"rid":"$http_x_request_id"}';
  access_log /var/log/nginx/access.log json;

  gzip on;
  gzip_types text/plain text/css application/json application/javascript
             image/svg+xml application/xml;
  gzip_min_length 1024;

  limit_req_zone $binary_remote_addr zone=api:10m  rate=30r/s;
  limit_req_zone $binary_remote_addr zone=auth:10m rate=1r/s;

  upstream web_up { server web:3000; keepalive 32; }
  upstream api_up { least_conn; server api:4000; keepalive 32; }

  server {
    listen 80;
    server_name nexusflow.app;
    return 301 https://$host$request_uri;        # Cloudflare also does this
  }

  server {
    listen 443 ssl http2;
    server_name nexusflow.app;

    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;               # TLS 1.3: let the client choose
    ssl_session_cache shared:SSL:10m;

    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload" always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;
    add_header Referrer-Policy strict-origin-when-cross-origin always;

    client_max_body_size 1m;                     # no file bodies here — see below

    # Stripe webhooks: raw body, no rate limit, no buffering
    location /api/v1/webhooks/ {
      proxy_pass http://api_up;
      proxy_request_buffering off;
      include /etc/nginx/proxy_params;
    }

    location ~ ^/api/v1/auth/(login|register|password) {
      limit_req zone=auth burst=5 nodelay;
      proxy_pass http://api_up;
      include /etc/nginx/proxy_params;
    }

    location /socket.io/ {
      proxy_pass http://api_up;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_read_timeout 3600s;                  # long-lived sockets
      proxy_send_timeout 3600s;
      include /etc/nginx/proxy_params;
    }

    location /api/ {
      limit_req zone=api burst=20 nodelay;
      proxy_pass http://api_up;
      proxy_buffering off;                       # SSE must not buffer
      proxy_read_timeout 300s;                   # AI streaming
      include /etc/nginx/proxy_params;
    }

    location /_next/static/ {
      proxy_pass http://web_up;
      proxy_cache_valid 200 1y;
      add_header Cache-Control "public, max-age=31536000, immutable";
    }

    location / {
      proxy_pass http://web_up;
      include /etc/nginx/proxy_params;
    }
  }
}
```

Five details that will otherwise cost a debugging session each:

**`client_max_body_size 1m`.** Uploads go direct to R2 ([ADR-010](01-decisions.md#adr-010-direct-to-r2-uploads-with-presigned-urls)), so the API never receives a large body. A generous limit here would only enable an attack, and the small limit documents the architecture.

**`proxy_buffering off` on `/api/`.** With buffering on, Nginx accumulates the whole response before forwarding — so SSE streams arrive all at once at the end. The AI chat appears frozen for 20 seconds and then dumps its entire answer. This is the single most confusing symptom in the stack because the code is correct.

**`proxy_request_buffering off` on webhooks.** Stripe's signature is computed over the raw body ([23](23-billing.md#signature-verification)).

**`proxy_read_timeout 3600s` on `/socket.io/`.** The default 60s kills idle WebSockets every minute, producing a reconnect storm that looks like a network problem.

**`limit_req` on auth at 1r/s.** Nginx-level defence in depth beneath the application's own limits ([04](04-api.md#rate-limiting)), which fail open on Redis loss.

## Environment variables

```bash
# ── Core ──────────────────────────────────────────────────────────
NODE_ENV=production
PORT=4000
WEB_ORIGIN=https://nexusflow.app
API_ORIGIN=https://api.nexusflow.app

# ── Database ──────────────────────────────────────────────────────
DATABASE_URL=postgresql://nexusflow_app:***@pg:5432/nexusflow?sslmode=require
DATABASE_ADMIN_URL=postgresql://nexusflow_admin:***@pg:5432/nexusflow?sslmode=require
DATABASE_POOL_MAX=20

# ── Redis ─────────────────────────────────────────────────────────
REDIS_URL=rediss://:***@redis:6379

# ── Auth ──────────────────────────────────────────────────────────
JWT_SECRET=***                       # 32+ random bytes
JWT_ACCESS_TTL=900
JWT_REFRESH_TTL=2592000
MFA_ENCRYPTION_KEY=***               # 32 bytes, AES-256-GCM
GOOGLE_CLIENT_ID=***
GOOGLE_CLIENT_SECRET=***
GITHUB_CLIENT_ID=***
GITHUB_CLIENT_SECRET=***

# ── Storage ───────────────────────────────────────────────────────
R2_ACCOUNT_ID=***
R2_ACCESS_KEY_ID=***
R2_SECRET_ACCESS_KEY=***
R2_BUCKET=nexusflow-prod
R2_PUBLIC_ORIGIN=https://files.nexusflow.app     # separate origin — see 16

# ── AI ────────────────────────────────────────────────────────────
ANTHROPIC_API_KEY=***
OPENAI_API_KEY=***                   # embeddings only (ADR-005)
AI_MODEL_CHAT=claude-opus-4-8
AI_MODEL_CHEAP=claude-sonnet-5
AI_MODEL_EMBEDDING=text-embedding-3-small

# ── Email ─────────────────────────────────────────────────────────
RESEND_API_KEY=***
EMAIL_FROM=NexusFlow <hello@nexusflow.app>

# ── Billing ───────────────────────────────────────────────────────
STRIPE_SECRET_KEY=***
STRIPE_WEBHOOK_SECRET=***
STRIPE_PRICE_PRO=price_***
STRIPE_PRICE_BUSINESS=price_***

# ── Observability ─────────────────────────────────────────────────
SENTRY_DSN=***
LOG_LEVEL=info
```

**Validated at boot** with Zod. The process refuses to start if anything is missing or malformed:

```ts
export const env = envSchema.parse(process.env);   // throws → container won't start
```

This is deliberate. The alternative — discovering `STRIPE_WEBHOOK_SECRET` is undefined when the first webhook arrives at 3am — turns a config typo into a production incident. Failing at boot means the deploy fails, the rollback fires, and nobody is paged.

Two database URLs because `nexusflow_app` is subject to RLS and `nexusflow_admin` has `BYPASSRLS` ([03](03-database.md#row-level-security)). Migrations and the two sanctioned cross-tenant jobs use admin; everything else uses app. Mixing them up is how RLS silently stops applying.

## CI/CD

```mermaid
graph LR
    PR["Pull request"] --> LINT["lint · typecheck"]
    PR --> UNIT["unit"]
    PR --> INT["integration<br/>(pg + redis services)"]
    PR --> E2E["e2e (Playwright)"]
    PR --> SEC["gitleaks · npm audit"]
    PR --> A11Y["axe"]
    PR --> LH["Lighthouse CI"]
    PR --> SIZE["size-limit"]
    LINT & UNIT & INT & E2E & SEC & A11Y & LH & SIZE --> MERGE["merge to main"]
    MERGE --> BUILD["build + push images"]
    BUILD --> STAGING["deploy staging"]
    STAGING --> SMOKE["smoke tests"]
    SMOKE --> PROD["deploy prod<br/>(manual approval)"]
    PROD --> VERIFY["health + smoke"]
    VERIFY -->|fail| ROLLBACK["auto rollback"]
```

### `.github/workflows/ci.yml`

```yaml
name: CI
on: { pull_request: {}, push: { branches: [main] } }
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  verify:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: pgvector/pgvector:pg16
        env: { POSTGRES_PASSWORD: test, POSTGRES_DB: nexusflow_test }
        options: >-
          --health-cmd pg_isready --health-interval 5s --health-retries 5
        ports: ["5432:5432"]
      redis:
        image: redis:7-alpine
        options: --health-cmd "redis-cli ping" --health-interval 5s
        ports: ["6379:6379"]
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo lint typecheck build
      - run: pnpm db:migrate:deploy
      - run: pnpm turbo test:unit test:integration
      - run: pnpm turbo test:e2e
      - run: pnpm size-limit
      - uses: gitleaks/gitleaks-action@v2
      - run: pnpm audit --audit-level=critical
```

`concurrency` with `cancel-in-progress` kills superseded runs on a force-push. Without it a busy PR queues five redundant runs and the queue backs up.

Turbo's cache means an unchanged package is not rebuilt or retested. A frontend-only PR skips the backend test suite entirely.

### Deploy

```yaml
- name: Deploy
  run: |
    ssh deploy@$HOST <<'EOF'
      set -euo pipefail
      cd /srv/nexusflow
      echo "TAG=${GITHUB_SHA}" > .env.deploy
      docker compose -f docker-compose.prod.yml pull
      docker compose -f docker-compose.prod.yml run --rm api node dist/migrate.js
      docker compose -f docker-compose.prod.yml up -d --no-deps --wait api web worker
    EOF

- name: Verify
  run: |
    for i in {1..30}; do
      curl -fsS https://api.nexusflow.app/health && exit 0
      sleep 2
    done
    exit 1

- name: Rollback on failure
  if: failure()
  run: ssh deploy@$HOST "cd /srv/nexusflow && ./rollback.sh"
```

**Migrations run before the new containers start.** This is why every migration must be **backwards-compatible** with the currently-running code ([03](03-database.md#migrations)) — for the duration of the rollout, old and new code both talk to the new schema. A migration that drops a column the old code still reads takes production down mid-deploy.

`--wait` blocks until health checks pass. Without it the step succeeds the moment the container starts, and the verify step then races a container that is still booting.

## Rollback

```bash
#!/usr/bin/env bash
# rollback.sh — one command, under 5 minutes (30-nfr)
set -euo pipefail

PREV=$(cat /srv/nexusflow/.last-good-tag)
echo "Rolling back to ${PREV}"

echo "TAG=${PREV}" > .env.deploy
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d --no-deps --wait api web worker

for i in {1..30}; do
  curl -fsS https://api.nexusflow.app/health && { echo "Rollback OK"; exit 0; }
  sleep 2
done
echo "Rollback FAILED — escalate" >&2
exit 1
```

`.last-good-tag` is written by the deploy job only **after** verification passes. Rolling back to a tag that never verified is not a rollback.

### Rolling back a migration

**You do not.** Migrations are forward-only in production ([03](03-database.md#migrations)).

A bad migration is fixed by a new migration. Down-migrations are a fiction: they cannot restore a dropped column's data, and running one against production is how you turn a bug into data loss.

This is why expand/contract is mandatory for anything breaking. Adding a required column is three deploys:

1. Add nullable. Old code ignores it. Rollback-safe.
2. Backfill. Start writing it. Rollback-safe.
3. Enforce `NOT NULL`, drop the old path. Only after 1 and 2 are stable.

Each step is independently rollback-safe. A single deploy that adds a `NOT NULL` column takes an `ACCESS EXCLUSIVE` lock and fails against existing rows — with the API down while it tries.

## Backups

| What | Method | Frequency | Retention | Verified |
|---|---|---|---|---|
| Postgres | Managed automated | Daily + PITR | 30 days | **Monthly restore drill** |
| Postgres | `pg_dump` to R2 | Daily 04:00 | 30 days | Monthly |
| R2 objects | Bucket versioning | Continuous | 30 days | Quarterly |
| Redis | None | — | — | — |
| Secrets | Encrypted, offline | On change | — | — |

**Redis is deliberately not backed up.** Everything in it is reconstructible ([02](02-architecture.md#caching)). Backing up a cache is backing up something you have decided is disposable, and it creates the temptation to put something non-disposable in it.

**The monthly restore drill is the only thing that makes a backup real.** An untested backup is a hypothesis. The drill:

1. Restore the latest to a scratch instance.
2. Run migrations — assert no drift.
3. Run the smoke suite against it.
4. Record RTO. If it exceeds 1h ([30](30-nfr.md#availability)), that is a bug to fix.

Every organisation that lost data had backups. They just had never restored one.

## Logging

Pino → stdout → Docker → Promtail → Loki.

```ts
export const logger = pino({
  level: env.LOG_LEVEL,
  redact: {
    paths: [
      'req.headers.authorization', 'req.headers.cookie',
      '*.password', '*.passwordHash', '*.token', '*.accessToken',
      '*.refreshToken', '*.mfaSecret', '*.secret', '*.apiKey',
      '*.cardNumber', '*.email',
    ],
    censor: '[REDACTED]',
  },
  formatters: { level: (label) => ({ level: label }) },
  timestamp: pino.stdTimeFunctions.isoTime,
});
```

```json
{
  "level": "info",
  "time": "2026-07-16T14:30:00.123Z",
  "requestId": "01hq3k5m8n9p2q4r6s8t0v2w4x",
  "userId": "018f…",
  "organizationId": "018f…",
  "method": "PATCH",
  "path": "/api/v1/tasks/018f…",
  "status": 200,
  "durationMs": 42,
  "msg": "request completed"
}
```

`requestId` is generated at the edge and propagated through every log line, every job, and every Sentry event. It is the only way to reconstruct one user's path through an API request, three queue jobs, and an error — and the only useful thing to put in a 500 response ([40](40-uiux.md#error)).

`email` is redacted ([30](30-nfr.md#pii-redaction)).

Logs to stdout only. Never to a file: the container is ephemeral, and a file fills a disk nobody is watching.

## Monitoring

| Signal | Tool | Alert |
|---|---|---|
| Errors | Sentry | New issue, regression, spike |
| Metrics | Prometheus + Grafana | See below |
| Logs | Loki | Query only |
| Uptime | Cloudflare health check | 2 failures |
| Certificates | Cron | <7 days |

### Alerts that page

| Condition | Threshold | Runbook |
|---|---|---|
| 5xx rate | >1% for 5m | `runbooks/high-error-rate.md` |
| API p95 | >2s for 5m | `runbooks/slow-api.md` |
| DB CPU | >80% for 10m | `runbooks/db-cpu.md` |
| DB connections | >90% of pool | `runbooks/pool-exhausted.md` |
| Queue depth | >1000 for 5m | `runbooks/queue-backlog.md` |
| DLQ | any growth | `runbooks/dlq.md` |
| Redis memory | >85% | `runbooks/redis-memory.md` |
| Disk | >85% | `runbooks/disk.md` |
| Cert expiry | <7 days | `runbooks/cert.md` |
| Stripe webhook failures | >5 in 10m | `runbooks/stripe-webhooks.md` |
| Reconciliation drift | any | `runbooks/billing-drift.md` |
| Cross-tenant assertion | **any** | `runbooks/tenancy-breach.md` — **P0** |

**Every alert has a runbook. An alert with no runbook is deleted** ([30](30-nfr.md#operational)).

This is not bureaucracy. An alert nobody knows how to action gets acknowledged and ignored; once one alert is ignorable, the next one is too — including the real one at 3am. The runbook requirement forces the question "what would someone actually do about this?" before the alert exists, and if there is no answer, the alert was noise.

The tenancy alert is P0 and pages immediately. `runbooks/tenancy-breach.md` starts with: stop, page the team, do not deploy, preserve logs, begin the 72-hour GDPR breach clock.

### Grafana dashboards

| Dashboard | Panels |
|---|---|
| **Overview** | RPS, error rate, p50/p95/p99, uptime |
| **API** | Per-route RED, slowest routes, status distribution |
| **Database** | Connections, query time, slow queries, cache hit ratio, table sizes |
| **Queues** | Depth per queue, processing rate, failures, DLQ, job duration |
| **Realtime** | Sockets, events/s, delivery latency, reconnects |
| **AI** | Tokens/hour, cost/hour, **cache-hit rate**, per-org spend |
| **Business** | Signups, orgs, MRR, churn |

The AI cache-hit rate panel exists because a silent drop to zero is a 10× cost increase with no other symptom ([17](17-ai-assistant.md#prompt-caching)). Nothing errors. The bill arrives a month later.

## Production checklist

Before the first real user:

**Security**
- [ ] All secrets in env, none in the repo — `gitleaks` clean
- [ ] `JWT_SECRET` ≥32 random bytes, unique to prod
- [ ] DB uses `nexusflow_app` (RLS), not admin
- [ ] RLS enabled **and `FORCE`d** on every tenant table
- [ ] Tenancy isolation suite green
- [ ] TLS 1.3, HSTS preload submitted
- [ ] Security headers verified (securityheaders.com A+)
- [ ] CSP enforced, not report-only
- [ ] Rate limits verified under load
- [ ] Admin panel IP-allowlisted; staff MFA enrolled
- [ ] `npm audit` — no criticals

**Data**
- [ ] Backups running
- [ ] **Restore drill completed and RTO recorded**
- [ ] PITR verified
- [ ] Retention jobs scheduled
- [ ] Seeds: roles/permissions only, no dev data

**Reliability**
- [ ] Health and readiness respond correctly
- [ ] Graceful shutdown verified (`docker stop` → no dropped requests)
- [ ] Rollback tested end to end
- [ ] Every alert has a runbook
- [ ] On-call defined

**Performance**
- [ ] Load test passed at target scale
- [ ] Lighthouse >90 all categories
- [ ] Bundle within budget
- [ ] No N+1 (harness green)

**Third parties**
- [ ] Stripe **live** keys; webhook endpoint registered and verified
- [ ] Stripe test-mode E2E green
- [ ] Resend domain verified (SPF, DKIM, DMARC)
- [ ] R2 bucket private; CORS scoped to our origin
- [ ] Anthropic/OpenAI keys scoped, spend caps set **at the provider**
- [ ] Sentry receiving, source maps uploaded

**Legal**
- [ ] Privacy policy, terms, DPA published
- [ ] Cookie banner (if analytics)
- [ ] GDPR export and erasure verified end to end
- [ ] Sub-processor list published

The provider-side spend cap is the one people skip. Our AI caps ([17](17-ai-assistant.md#cost-control)) are application logic; a bug in that logic is unbounded. The provider's cap is the backstop that turns a runaway loop from a five-figure bill into a 429.

## Incident response

1. **Detect** — alert or report.
2. **Acknowledge** — within 5 minutes. Post in `#incidents`.
3. **Assess** — severity, blast radius, customer impact.
4. **Mitigate** — rollback first, diagnose after. **Restore service, then find the cause.**
5. **Communicate** — status page within 15 minutes for anything customer-visible.
6. **Resolve** — verify.
7. **Post-mortem** — within 48h. Blameless. Action items with owners and dates.

| Severity | Definition | Response |
|---|---|---|
| **P0** | Down, data loss, or **any** cross-tenant leak | Page immediately, all hands |
| **P1** | Major feature broken, no workaround | Page during hours |
| **P2** | Degraded, workaround exists | Next business day |
| **P3** | Minor | Backlog |

Step 4's ordering is the one that gets violated under pressure. The instinct is to understand the problem before acting — but a rollback takes 5 minutes and a diagnosis takes 40, and the customer is down for the whole diagnosis. Roll back, then investigate the artefact at leisure.

A cross-tenant leak is P0 regardless of size. One row is a breach, and the GDPR clock starts at detection, not at confirmation.
