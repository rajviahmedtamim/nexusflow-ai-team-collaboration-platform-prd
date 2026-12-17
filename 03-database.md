# 03 — Database Design

PostgreSQL 16. Prisma for the client and migrations; raw SQL for RLS policies, partial indexes, and search indexes that Prisma's schema language cannot express.

## Principles

1. **`organization_id` on every tenant-scoped table.** Not derivable via a join — denormalised onto the row. Joining through `projects` to find a task's tenant means RLS on `tasks` would need a subquery per row, which is both slow and fragile. The redundancy is the point.
2. **`organization_id` leads every composite index** on a tenant table. The planner narrows by tenant first, always.
3. **Foreign keys everywhere**, with explicit `ON DELETE` chosen per relation, not defaulted.
4. **`CHECK` constraints over application validation** where the rule is invariant. Application validation is a UX affordance; the constraint is the guarantee.
5. **No `ENUM` types.** Postgres enums cannot have values removed and adding one is a lock. Use `text` + `CHECK`, which Prisma still surfaces as a TS union.
6. **UUIDv7 primary keys** ([ADR-007](01-decisions.md#adr-007-uuidv7-for-all-primary-keys)), generated app-side.
7. **`created_at`/`updated_at` on every table.** `updated_at` maintained by trigger, not by the application — an application that forgets is a silent bug.

## Entity relationship diagram

```mermaid
erDiagram
    users ||--o{ oauth_accounts : "links"
    users ||--o{ refresh_tokens : "holds"
    users ||--o{ memberships : "joins via"
    organizations ||--o{ memberships : "has"
    organizations ||--o{ invitations : "issues"
    users ||--o{ invitations : "invited_by"

    roles ||--o{ role_permissions : "grants"
    permissions ||--o{ role_permissions : "granted by"
    roles ||--o{ memberships : "typed by"

    organizations ||--o{ projects : "contains"
    projects ||--o{ project_members : "scoped to"
    users ||--o{ project_members : "member of"
    projects ||--o{ tasks : "contains"
    tasks ||--o{ tasks : "parent of"
    users ||--o{ tasks : "assigned"
    organizations ||--o{ labels : "defines"
    tasks ||--o{ task_labels : "tagged"
    labels ||--o{ task_labels : "tags"

    tasks ||--o{ comments : "discussed in"
    comments ||--o{ comments : "replies to"
    users ||--o{ comments : "authors"

    organizations ||--o{ files : "stores"
    users ||--o{ files : "uploads"
    files ||--o{ attachments : "attached via"

    organizations ||--o{ notifications : "scopes"
    users ||--o{ notifications : "receives"
    users ||--o{ notification_preferences : "configures"

    organizations ||--o{ ai_conversations : "scopes"
    users ||--o{ ai_conversations : "owns"
    ai_conversations ||--o{ ai_messages : "contains"
    organizations ||--o{ ai_usage : "accrues"
    organizations ||--o{ embeddings : "indexes"

    organizations ||--|| subscriptions : "billed by"
    organizations ||--o{ invoices : "receives"
    organizations ||--o{ audit_logs : "records"
    organizations ||--o{ analytics_daily : "rolls up"

    users {
        uuid id PK
        citext email UK
        text password_hash "null for OAuth-only"
        text name
        text avatar_url
        text timezone
        text locale
        text mfa_secret_encrypted
        timestamptz mfa_enabled_at
        timestamptz email_verified_at
        timestamptz last_login_at
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    organizations {
        uuid id PK
        text name
        citext slug UK "unique among non-deleted"
        text logo_file_id FK
        text plan "free|pro|business"
        uuid owner_user_id FK
        jsonb settings
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    memberships {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        text role FK "owner|admin|member|viewer"
        text status "active|suspended"
        timestamptz joined_at
        timestamptz created_at
        timestamptz updated_at
    }

    projects {
        uuid id PK
        uuid organization_id FK
        text key "NEX — unique per org"
        text name
        text description
        text status "active|paused|completed"
        text visibility "org|private"
        uuid lead_user_id FK
        int task_counter "sequence for task.number"
        date start_date
        date target_date
        timestamptz archived_at
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    tasks {
        uuid id PK
        uuid organization_id FK
        uuid project_id FK
        int number "NEX-142"
        text title
        text description
        text status "backlog|todo|in_progress|in_review|done|cancelled"
        text priority "none|low|medium|high|urgent"
        uuid assignee_user_id FK
        uuid reporter_user_id FK
        uuid parent_task_id FK
        timestamptz due_at
        numeric estimate_hours
        text position "fractional index"
        tsvector search_vector
        timestamptz completed_at
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    files {
        uuid id PK
        uuid organization_id FK
        uuid uploader_user_id FK
        text bucket_key UK
        text filename
        text mime_type
        bigint size_bytes
        text checksum_sha256
        text status "pending|ready|failed"
        text scan_status "pending|clean|infected|skipped"
        timestamptz created_at
        timestamptz deleted_at
    }

    ai_usage {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        uuid conversation_id FK
        text feature
        text model
        int input_tokens
        int output_tokens
        int cache_read_tokens
        int cache_write_tokens
        bigint cost_usd_micros
        timestamptz created_at
    }

    subscriptions {
        uuid id PK
        uuid organization_id FK UK
        text stripe_customer_id UK
        text stripe_subscription_id UK
        text plan
        text status
        int seats
        timestamptz current_period_start
        timestamptz current_period_end
        bool cancel_at_period_end
        timestamptz trial_ends_at
    }

    audit_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_user_id FK
        text action
        text entity_type
        uuid entity_id
        jsonb before
        jsonb after
        inet ip
        text user_agent
        timestamptz created_at
    }
```

## Extensions

```sql
CREATE EXTENSION IF NOT EXISTS citext;      -- case-insensitive email/slug
CREATE EXTENSION IF NOT EXISTS pg_trgm;     -- fuzzy search, trigram indexes
CREATE EXTENSION IF NOT EXISTS vector;      -- pgvector, embeddings
CREATE EXTENSION IF NOT EXISTS btree_gin;   -- composite GIN with scalar columns
```

`citext` for email is a correctness decision, not a convenience: `Alice@example.com` and `alice@example.com` are the same mailbox, and storing both as distinct users is an account-takeover vector during OAuth linking.

## Schema

### Identity

```sql
CREATE TABLE users (
  id                uuid PRIMARY KEY,
  email             citext NOT NULL,
  password_hash     text,                       -- NULL => OAuth-only account
  name              text NOT NULL CHECK (length(name) BETWEEN 1 AND 100),
  avatar_url        text,
  timezone          text NOT NULL DEFAULT 'UTC',
  locale            text NOT NULL DEFAULT 'en',
  mfa_secret_encrypted text,                    -- AES-256-GCM, key from env
  mfa_enabled_at    timestamptz,
  email_verified_at timestamptz,
  last_login_at     timestamptz,
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now(),
  deleted_at        timestamptz,

  CONSTRAINT users_email_format CHECK (email ~ '^[^@\s]+@[^@\s]+\.[^@\s]+$'),
  CONSTRAINT users_mfa_requires_secret
    CHECK (mfa_enabled_at IS NULL OR mfa_secret_encrypted IS NOT NULL)
);

-- Email unique only among live accounts, so a deleted user frees their address.
CREATE UNIQUE INDEX users_email_active_uk ON users (email) WHERE deleted_at IS NULL;
CREATE INDEX users_deleted_at_idx ON users (deleted_at) WHERE deleted_at IS NOT NULL;
```

`users` is **not** tenant-scoped — a user may belong to many organizations. It has no `organization_id` and no RLS policy. This is the one table where cross-tenant visibility is correct, and it is why every query that exposes user data must project only the fields in the public user shape ([04](04-api.md#the-public-user-shape)). Leaking `users.email` across a tenant boundary is a real risk here and RLS will not save you.

```sql
CREATE TABLE oauth_accounts (
  id                  uuid PRIMARY KEY,
  user_id             uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  provider            text NOT NULL CHECK (provider IN ('google','github')),
  provider_account_id text NOT NULL,
  access_token_encrypted  text,
  refresh_token_encrypted text,
  expires_at          timestamptz,
  created_at          timestamptz NOT NULL DEFAULT now(),
  updated_at          timestamptz NOT NULL DEFAULT now(),

  UNIQUE (provider, provider_account_id)
);
CREATE INDEX oauth_accounts_user_idx ON oauth_accounts (user_id);

CREATE TABLE refresh_tokens (
  id          uuid PRIMARY KEY,
  user_id     uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  family_id   uuid NOT NULL,              -- rotation lineage
  token_hash  text NOT NULL,              -- SHA-256; the raw token is never stored
  expires_at  timestamptz NOT NULL,
  used_at     timestamptz,                -- non-null => rotated; reuse means theft
  revoked_at  timestamptz,
  user_agent  text,
  ip          inet,
  created_at  timestamptz NOT NULL DEFAULT now(),

  UNIQUE (token_hash)
);
CREATE INDEX refresh_tokens_user_idx   ON refresh_tokens (user_id, expires_at DESC);
CREATE INDEX refresh_tokens_family_idx ON refresh_tokens (family_id);

CREATE TABLE verification_tokens (
  id          uuid PRIMARY KEY,
  user_id     uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  purpose     text NOT NULL CHECK (purpose IN ('email_verify','password_reset','email_change')),
  token_hash  text NOT NULL,
  payload     jsonb,                      -- e.g. the new address for email_change
  expires_at  timestamptz NOT NULL,
  consumed_at timestamptz,
  created_at  timestamptz NOT NULL DEFAULT now(),

  UNIQUE (token_hash)
);
CREATE INDEX verification_tokens_user_purpose_idx
  ON verification_tokens (user_id, purpose) WHERE consumed_at IS NULL;
```

Both token tables store **hashes**. A database read — a backup leak, a SQL injection, a curious contractor — must not yield usable credentials. `used_at` on `refresh_tokens` is what powers reuse detection ([ADR-002](01-decisions.md#adr-002-self-rolled-authentication-with-passport-and-jwt)): a token presented when `used_at IS NOT NULL` means it was captured and replayed, so the whole `family_id` is revoked.

### Tenancy and RBAC

```sql
CREATE TABLE organizations (
  id            uuid PRIMARY KEY,
  name          text NOT NULL CHECK (length(name) BETWEEN 1 AND 100),
  slug          citext NOT NULL,
  logo_file_id  uuid,                     -- FK added after files (circular)
  plan          text NOT NULL DEFAULT 'free'
                CHECK (plan IN ('free','pro','business')),
  owner_user_id uuid NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  settings      jsonb NOT NULL DEFAULT '{}',
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz NOT NULL DEFAULT now(),
  deleted_at    timestamptz,

  CONSTRAINT orgs_slug_format CHECK (slug ~ '^[a-z0-9][a-z0-9-]{1,48}[a-z0-9]$')
);
CREATE UNIQUE INDEX orgs_slug_active_uk ON organizations (slug) WHERE deleted_at IS NULL;
CREATE INDEX orgs_owner_idx ON organizations (owner_user_id);
```

`owner_user_id` is `ON DELETE RESTRICT`, deliberately. A user cannot be deleted while they own an organization — they must transfer ownership or delete the org first. `CASCADE` here would let one account deletion silently destroy a company's data.

```sql
-- Seed tables. Keys are stable slugs, referenced from code (ADR-007 exception).
CREATE TABLE roles (
  key         text PRIMARY KEY CHECK (key IN ('owner','admin','member','viewer')),
  name        text NOT NULL,
  description text NOT NULL,
  rank        int  NOT NULL              -- higher outranks lower
);

CREATE TABLE permissions (
  key         text PRIMARY KEY,          -- 'task.create', 'org.billing.manage'
  resource    text NOT NULL,
  action      text NOT NULL,
  description text NOT NULL
);

CREATE TABLE role_permissions (
  role_key       text NOT NULL REFERENCES roles(key)       ON DELETE CASCADE,
  permission_key text NOT NULL REFERENCES permissions(key) ON DELETE CASCADE,
  PRIMARY KEY (role_key, permission_key)
);
```

These three tables exist because the brief asks for Roles and Permissions in the ERD, and they earn their place as documentation and as the seed for future custom roles. **They are not read on the request path.** Enforcement uses a matrix compiled into the application at build time from the same source ([05](05-permissions.md)) — a permission check is a hash lookup, not a query. A CI test asserts the seeded rows and the compiled matrix agree, so the documentation cannot drift from the behaviour.

```sql
CREATE TABLE memberships (
  id              uuid PRIMARY KEY,
  organization_id uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  user_id         uuid NOT NULL REFERENCES users(id)         ON DELETE CASCADE,
  role            text NOT NULL REFERENCES roles(key)        ON DELETE RESTRICT,
  status          text NOT NULL DEFAULT 'active'
                  CHECK (status IN ('active','suspended')),
  joined_at       timestamptz NOT NULL DEFAULT now(),
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now(),

  UNIQUE (organization_id, user_id)
);
CREATE INDEX memberships_user_idx ON memberships (user_id, status);
CREATE INDEX memberships_org_role_idx ON memberships (organization_id, role);
```

Hard-deleted on removal ([ADR-008](01-decisions.md#adr-008-soft-deletes-on-user-facing-entities-only)); the `audit_logs` entry is the record.

```sql
CREATE TABLE invitations (
  id                 uuid PRIMARY KEY,
  organization_id    uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  email              citext NOT NULL,
  role               text NOT NULL REFERENCES roles(key),
  token_hash         text NOT NULL UNIQUE,
  invited_by_user_id uuid NOT NULL REFERENCES users(id) ON DELETE SET NULL,
  expires_at         timestamptz NOT NULL,
  accepted_at        timestamptz,
  revoked_at         timestamptz,
  created_at         timestamptz NOT NULL DEFAULT now(),

  CONSTRAINT invitations_role_not_owner CHECK (role <> 'owner')
);
-- One live invite per address per org.
CREATE UNIQUE INDEX invitations_pending_uk ON invitations (organization_id, email)
  WHERE accepted_at IS NULL AND revoked_at IS NULL;
```

`invitations_role_not_owner` enforces at the database level that ownership is transferred, never invited. There is exactly one owner per org and it is an explicit act.

### Projects and tasks

```sql
CREATE TABLE projects (
  id              uuid PRIMARY KEY,
  organization_id uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  key             text NOT NULL CHECK (key ~ '^[A-Z][A-Z0-9]{1,9}$'),
  name            text NOT NULL CHECK (length(name) BETWEEN 1 AND 100),
  description     text CHECK (length(description) <= 5000),
  status          text NOT NULL DEFAULT 'active'
                  CHECK (status IN ('active','paused','completed')),
  visibility      text NOT NULL DEFAULT 'org'
                  CHECK (visibility IN ('org','private')),
  lead_user_id    uuid REFERENCES users(id) ON DELETE SET NULL,
  task_counter    int  NOT NULL DEFAULT 0,
  start_date      date,
  target_date     date,
  archived_at     timestamptz,
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now(),
  deleted_at      timestamptz,

  CONSTRAINT projects_dates_ordered
    CHECK (start_date IS NULL OR target_date IS NULL OR start_date <= target_date)
);
CREATE UNIQUE INDEX projects_org_key_uk ON projects (organization_id, key)
  WHERE deleted_at IS NULL;
CREATE INDEX projects_org_status_idx ON projects (organization_id, status)
  WHERE deleted_at IS NULL;

CREATE TABLE project_members (
  id         uuid PRIMARY KEY,
  project_id uuid NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
  user_id    uuid NOT NULL REFERENCES users(id)    ON DELETE CASCADE,
  role       text NOT NULL DEFAULT 'contributor'
             CHECK (role IN ('lead','contributor','viewer')),
  created_at timestamptz NOT NULL DEFAULT now(),

  UNIQUE (project_id, user_id)
);
CREATE INDEX project_members_user_idx ON project_members (user_id);
```

`project_members` is only consulted when `projects.visibility = 'private'`. For `visibility = 'org'` every active member of the organization has access at their org role. This keeps the common case a single check and avoids materialising a membership row per user per project.

```sql
CREATE TABLE tasks (
  id                uuid PRIMARY KEY,
  organization_id   uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  project_id        uuid NOT NULL REFERENCES projects(id)      ON DELETE CASCADE,
  number            int  NOT NULL,
  title             text NOT NULL CHECK (length(title) BETWEEN 1 AND 200),
  description       text CHECK (length(description) <= 50000),
  status            text NOT NULL DEFAULT 'backlog'
                    CHECK (status IN ('backlog','todo','in_progress','in_review','done','cancelled')),
  priority          text NOT NULL DEFAULT 'none'
                    CHECK (priority IN ('none','low','medium','high','urgent')),
  assignee_user_id  uuid REFERENCES users(id) ON DELETE SET NULL,
  reporter_user_id  uuid NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  parent_task_id    uuid REFERENCES tasks(id) ON DELETE SET NULL,
  due_at            timestamptz,
  estimate_hours    numeric(6,2) CHECK (estimate_hours IS NULL OR estimate_hours >= 0),
  position          text NOT NULL,          -- fractional index, see below
  search_vector     tsvector,
  completed_at      timestamptz,
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now(),
  deleted_at        timestamptz,

  CONSTRAINT tasks_no_self_parent CHECK (parent_task_id <> id),
  CONSTRAINT tasks_completed_consistency CHECK (
    (status = 'done' AND completed_at IS NOT NULL) OR
    (status <> 'done' AND completed_at IS NULL)
  )
);

CREATE UNIQUE INDEX tasks_project_number_uk ON tasks (project_id, number);

-- The workhorse: board and list views filter by project then status, ordered by position.
CREATE INDEX tasks_project_status_position_idx
  ON tasks (project_id, status, position) WHERE deleted_at IS NULL;

-- "My tasks" across the org.
CREATE INDEX tasks_org_assignee_idx
  ON tasks (organization_id, assignee_user_id, status) WHERE deleted_at IS NULL;

-- Due-date queries and the overdue digest.
CREATE INDEX tasks_org_due_idx
  ON tasks (organization_id, due_at)
  WHERE deleted_at IS NULL AND status NOT IN ('done','cancelled');

CREATE INDEX tasks_parent_idx ON tasks (parent_task_id) WHERE parent_task_id IS NOT NULL;
CREATE INDEX tasks_search_idx ON tasks USING GIN (search_vector);
```

Three notes on `tasks`, the hottest table in the system:

**`tasks_completed_consistency`** makes "done implies a completion timestamp" impossible to violate. Every analytics query about cycle time depends on `completed_at` being present exactly when `status = 'done'`; a constraint is the only way to guarantee that across every code path that will ever touch this table.

**`position` is a fractional index**, stored as text (e.g. `"a0"`, `"a0V"`, `"a1"`). Reordering a task on a board writes **one row** — the moved one — with a position lexicographically between its new neighbours. The naive alternative (integer positions) rewrites every subsequent row on every drag, which is `O(n)` writes per drag and a lock convoy under concurrent use. Fractional indexing makes it `O(1)`.

**`reporter_user_id` is `ON DELETE RESTRICT`** while `assignee_user_id` is `ON DELETE SET NULL`. An unassigned task is a normal state; an authorless task is corrupt. User deletion reassigns reporters to a tombstone user first ([12](12-profile.md#account-deletion)).

`search_vector` is maintained by trigger:

```sql
CREATE FUNCTION tasks_search_vector_update() RETURNS trigger AS $$
BEGIN
  NEW.search_vector :=
    setweight(to_tsvector('english', coalesce(NEW.title,'')), 'A') ||
    setweight(to_tsvector('english', coalesce(NEW.description,'')), 'B');
  RETURN NEW;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER tasks_search_vector_trg
  BEFORE INSERT OR UPDATE OF title, description ON tasks
  FOR EACH ROW EXECUTE FUNCTION tasks_search_vector_update();
```

Title matches outrank description matches via the `A`/`B` weighting.

```sql
CREATE TABLE labels (
  id              uuid PRIMARY KEY,
  organization_id uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  name            text NOT NULL CHECK (length(name) BETWEEN 1 AND 40),
  color           text NOT NULL CHECK (color ~ '^#[0-9a-fA-F]{6}$'),
  created_at      timestamptz NOT NULL DEFAULT now(),

  UNIQUE (organization_id, name)
);

CREATE TABLE task_labels (
  task_id  uuid NOT NULL REFERENCES tasks(id)  ON DELETE CASCADE,
  label_id uuid NOT NULL REFERENCES labels(id) ON DELETE CASCADE,
  PRIMARY KEY (task_id, label_id)
);
CREATE INDEX task_labels_label_idx ON task_labels (label_id);

CREATE TABLE comments (
  id                uuid PRIMARY KEY,
  organization_id   uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  task_id           uuid NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,
  author_user_id    uuid NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  parent_comment_id uuid REFERENCES comments(id) ON DELETE CASCADE,
  body              text NOT NULL CHECK (length(body) BETWEEN 1 AND 10000),
  mentions          uuid[] NOT NULL DEFAULT '{}',
  edited_at         timestamptz,
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now(),
  deleted_at        timestamptz,

  CONSTRAINT comments_no_self_parent CHECK (parent_comment_id <> id)
);
CREATE INDEX comments_task_idx ON comments (task_id, created_at)
  WHERE deleted_at IS NULL;
CREATE INDEX comments_mentions_idx ON comments USING GIN (mentions);
```

`comments.task_id` is concrete rather than a polymorphic `(entity_type, entity_id)` pair. Polymorphic FKs cannot be enforced by the database — you lose referential integrity and gain a join the planner cannot optimise. In v1 only tasks are commentable; when projects become commentable, add `project_comments` or a nullable second FK with a `CHECK` requiring exactly one. Both keep integrity; a polymorphic column does not.

### Files

```sql
CREATE TABLE files (
  id                uuid PRIMARY KEY,
  organization_id   uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  uploader_user_id  uuid NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  bucket_key        text NOT NULL UNIQUE,
  filename          text NOT NULL CHECK (length(filename) BETWEEN 1 AND 255),
  mime_type         text NOT NULL,
  size_bytes        bigint NOT NULL CHECK (size_bytes > 0 AND size_bytes <= 104857600),
  checksum_sha256   text,
  status            text NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending','ready','failed')),
  scan_status       text NOT NULL DEFAULT 'pending'
                    CHECK (scan_status IN ('pending','clean','infected','skipped')),
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now(),
  deleted_at        timestamptz
);
CREATE INDEX files_org_created_idx ON files (organization_id, created_at DESC)
  WHERE deleted_at IS NULL;
-- Drives the orphan sweeper (ADR-010).
CREATE INDEX files_pending_idx ON files (created_at) WHERE status = 'pending';

CREATE TABLE attachments (
  id              uuid PRIMARY KEY,
  organization_id uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  file_id         uuid NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  entity_type     text NOT NULL CHECK (entity_type IN ('task','comment')),
  entity_id       uuid NOT NULL,
  created_at      timestamptz NOT NULL DEFAULT now(),

  UNIQUE (file_id, entity_type, entity_id)
);
CREATE INDEX attachments_entity_idx ON attachments (entity_type, entity_id);
```

`attachments` *is* polymorphic, unlike `comments` — a deliberate inconsistency. The link table is not the system of record for anything; losing referential integrity on `entity_id` costs a periodic orphan sweep, and the alternative (a table per attachable type) is worse for a join table that will grow to cover many types. `size_bytes <= 104857600` is the 100MB hard cap; plan limits are enforced above it in the application.

The circular FK from earlier resolves here:

```sql
ALTER TABLE organizations
  ADD CONSTRAINT orgs_logo_file_fk
  FOREIGN KEY (logo_file_id) REFERENCES files(id) ON DELETE SET NULL;
```

### Notifications

```sql
CREATE TABLE notifications (
  id              uuid PRIMARY KEY,
  organization_id uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  type            text NOT NULL,           -- 'task.assigned', 'comment.mention', ...
  actor_user_id   uuid REFERENCES users(id) ON DELETE SET NULL,
  entity_type     text,
  entity_id       uuid,
  payload         jsonb NOT NULL DEFAULT '{}',
  read_at         timestamptz,
  created_at      timestamptz NOT NULL DEFAULT now()
);
-- Powers the bell: unread first, newest first.
CREATE INDEX notifications_user_unread_idx
  ON notifications (user_id, created_at DESC) WHERE read_at IS NULL;
CREATE INDEX notifications_user_all_idx ON notifications (user_id, created_at DESC);

CREATE TABLE notification_preferences (
  user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  organization_id uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  type            text NOT NULL,
  in_app          boolean NOT NULL DEFAULT true,
  email           boolean NOT NULL DEFAULT true,
  PRIMARY KEY (user_id, organization_id, type)
);
```

Preferences are **opt-out**: a missing row means enabled. The alternative requires writing N rows on signup and again whenever a notification type is added, and any gap silently disables notifications for existing users.

### AI

```sql
CREATE TABLE ai_conversations (
  id              uuid PRIMARY KEY,
  organization_id uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  user_id         uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  project_id      uuid REFERENCES projects(id) ON DELETE SET NULL,
  title           text NOT NULL DEFAULT 'New conversation',
  model           text NOT NULL,
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now(),
  deleted_at      timestamptz
);
CREATE INDEX ai_conversations_user_idx ON ai_conversations (user_id, updated_at DESC)
  WHERE deleted_at IS NULL;

CREATE TABLE ai_messages (
  id              uuid PRIMARY KEY,
  conversation_id uuid NOT NULL REFERENCES ai_conversations(id) ON DELETE CASCADE,
  role            text NOT NULL CHECK (role IN ('user','assistant')),
  content         jsonb NOT NULL,        -- Anthropic content-block array, verbatim
  model           text,
  stop_reason     text,
  input_tokens    int,
  output_tokens   int,
  created_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ai_messages_conversation_idx ON ai_messages (conversation_id, created_at);
```

`ai_messages.content` stores the **content-block array as returned by the API**, not a flattened string. Thinking blocks must be replayed to the model unchanged on subsequent turns, and flattening to text destroys them — the next turn then errors or degrades. Store what the API gave you.

```sql
CREATE TABLE ai_usage (
  id                 uuid PRIMARY KEY,
  organization_id    uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  user_id            uuid REFERENCES users(id) ON DELETE SET NULL,
  conversation_id    uuid REFERENCES ai_conversations(id) ON DELETE SET NULL,
  feature            text NOT NULL,      -- 'chat','summary','extract','embed'
  model              text NOT NULL,
  input_tokens       int NOT NULL DEFAULT 0,
  output_tokens      int NOT NULL DEFAULT 0,
  cache_read_tokens  int NOT NULL DEFAULT 0,
  cache_write_tokens int NOT NULL DEFAULT 0,
  cost_usd_micros    bigint NOT NULL DEFAULT 0,
  created_at         timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ai_usage_org_created_idx ON ai_usage (organization_id, created_at DESC);
CREATE INDEX ai_usage_org_feature_idx ON ai_usage (organization_id, feature, created_at DESC);
```

Cache tokens are tracked separately because they are the primary cost lever ([17](17-ai-assistant.md#prompt-caching)) — cache reads bill at ~10% of input, writes at ~125%. A cache-hit rate that silently drops to zero is a 10× cost increase with no other symptom, so it needs to be visible in a dashboard.

```sql
CREATE TABLE embeddings (
  id              uuid PRIMARY KEY,
  organization_id uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  source_type     text NOT NULL CHECK (source_type IN ('task','comment','file')),
  source_id       uuid NOT NULL,
  chunk_index     int  NOT NULL DEFAULT 0,
  content         text NOT NULL,
  embedding       vector(1536) NOT NULL,
  model           text NOT NULL DEFAULT 'text-embedding-3-small',
  created_at      timestamptz NOT NULL DEFAULT now(),

  UNIQUE (source_type, source_id, chunk_index)
);

CREATE INDEX embeddings_org_idx ON embeddings (organization_id);
CREATE INDEX embeddings_vector_idx ON embeddings
  USING hnsw (embedding vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);
```

HNSW rather than IVFFlat: better recall/latency, and no training step, so it works from the first row. IVFFlat needs a representative sample before its lists are meaningful, which a growing corpus does not have.

Vector search **must** pre-filter by tenant:

```sql
SELECT id, content, 1 - (embedding <=> $1) AS similarity
FROM embeddings
WHERE organization_id = $2          -- RLS enforces this too; belt and braces
ORDER BY embedding <=> $1
LIMIT 10;
```

`model` is per row so an embedding-model migration can proceed incrementally ([ADR-005](01-decisions.md#adr-005-claude-for-generation-openai-for-embeddings)).

### Billing

```sql
CREATE TABLE subscriptions (
  id                     uuid PRIMARY KEY,
  organization_id        uuid NOT NULL UNIQUE REFERENCES organizations(id) ON DELETE CASCADE,
  stripe_customer_id     text NOT NULL UNIQUE,
  stripe_subscription_id text UNIQUE,
  plan                   text NOT NULL DEFAULT 'free'
                         CHECK (plan IN ('free','pro','business')),
  status                 text NOT NULL DEFAULT 'active'
                         CHECK (status IN ('trialing','active','past_due','canceled','incomplete','unpaid')),
  seats                  int NOT NULL DEFAULT 1 CHECK (seats >= 1),
  current_period_start   timestamptz,
  current_period_end     timestamptz,
  cancel_at_period_end   boolean NOT NULL DEFAULT false,
  trial_ends_at          timestamptz,
  created_at             timestamptz NOT NULL DEFAULT now(),
  updated_at             timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE invoices (
  id                uuid PRIMARY KEY,
  organization_id   uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  stripe_invoice_id text NOT NULL UNIQUE,
  amount_due_micros bigint NOT NULL,
  amount_paid_micros bigint NOT NULL,
  currency          text NOT NULL DEFAULT 'usd',
  status            text NOT NULL,
  hosted_invoice_url text,
  pdf_url           text,
  period_start      timestamptz,
  period_end        timestamptz,
  created_at        timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX invoices_org_idx ON invoices (organization_id, created_at DESC);

-- Webhook idempotency (ADR-009). The unique constraint IS the mechanism.
CREATE TABLE webhook_events (
  id           uuid PRIMARY KEY,
  provider     text NOT NULL DEFAULT 'stripe',
  external_id  text NOT NULL,
  type         text NOT NULL,
  payload      jsonb NOT NULL,
  processed_at timestamptz,
  error        text,
  attempts     int NOT NULL DEFAULT 0,
  created_at   timestamptz NOT NULL DEFAULT now(),

  UNIQUE (provider, external_id)
);
CREATE INDEX webhook_events_unprocessed_idx ON webhook_events (created_at)
  WHERE processed_at IS NULL;
```

### Audit and analytics

```sql
CREATE TABLE audit_logs (
  id              uuid PRIMARY KEY,
  organization_id uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  actor_user_id   uuid REFERENCES users(id) ON DELETE SET NULL,
  action          text NOT NULL,          -- 'task.deleted', 'member.role_changed'
  entity_type     text NOT NULL,
  entity_id       uuid,
  before          jsonb,
  after           jsonb,
  ip              inet,
  user_agent      text,
  created_at      timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX audit_logs_org_created_idx ON audit_logs (organization_id, created_at DESC);
CREATE INDEX audit_logs_entity_idx ON audit_logs (entity_type, entity_id, created_at DESC);
CREATE INDEX audit_logs_actor_idx ON audit_logs (actor_user_id, created_at DESC);
```

Append-only. No `UPDATE`, no `DELETE` — enforced by revoking those grants from the application role. An audit log an application can rewrite is not an audit log.

```sql
CREATE TABLE analytics_daily (
  organization_id  uuid NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  project_id       uuid REFERENCES projects(id) ON DELETE CASCADE,
  day              date NOT NULL,
  tasks_created    int NOT NULL DEFAULT 0,
  tasks_completed  int NOT NULL DEFAULT 0,
  tasks_open_eod   int NOT NULL DEFAULT 0,
  comments_created int NOT NULL DEFAULT 0,
  files_uploaded   int NOT NULL DEFAULT 0,
  active_users     int NOT NULL DEFAULT 0,
  ai_cost_micros   bigint NOT NULL DEFAULT 0,
  avg_cycle_hours  numeric(10,2),
  updated_at       timestamptz NOT NULL DEFAULT now(),

  PRIMARY KEY (organization_id, project_id, day)
);
```

Refreshed by the `analytics-rollup` job every 15 minutes. Dashboards read this table, never the base tables — `SELECT count(*) FROM tasks WHERE ...` across a year is a sequential scan that gets slower every day the product succeeds ([21](21-analytics.md)).

## Row-level security

The backstop from [ADR-001](01-decisions.md#adr-001-shared-schema-multi-tenancy-with-row-level-security). Applied to **every** table with an `organization_id`.

```sql
ALTER TABLE projects        ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects        FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON projects
  USING       (organization_id = current_setting('app.current_organization_id', true)::uuid)
  WITH CHECK  (organization_id = current_setting('app.current_organization_id', true)::uuid);
```

Repeat verbatim for: `memberships`, `invitations`, `projects`, `tasks`, `labels`, `comments`, `files`, `attachments`, `notifications`, `notification_preferences`, `ai_conversations`, `ai_usage`, `embeddings`, `subscriptions`, `invoices`, `audit_logs`, `analytics_daily`.

Four details that make this work rather than merely look like it works:

- **`FORCE ROW LEVEL SECURITY`** is required. Without it the table owner bypasses the policy — and in most setups the application role *is* the owner, so the policy silently does nothing.
- **`WITH CHECK`** is required alongside `USING`. `USING` filters reads; without `WITH CHECK`, a client can *write* a row belonging to another tenant. Reads are protected, writes are not.
- **`current_setting(..., true)`** — the second argument makes a missing setting return `NULL` instead of raising. `NULL = uuid` is `NULL`, which is not `TRUE`, so the policy denies. **Unset means deny.** This is the fail-closed default we want.
- **`ai_messages` has no `organization_id`** and therefore no policy. It is reachable only via `ai_conversations`, which is protected. Adding `organization_id` for RLS is defensible; the tenancy test suite covers this path explicitly either way.

Set per request, inside the transaction:

```sql
SET LOCAL app.current_organization_id = '018f...';
```

`SET LOCAL` — not `SET`. Connections are pooled; a plain `SET` persists on the connection after the transaction ends and the next request to borrow that connection inherits the previous tenant's context. This is the single most dangerous mistake available in this design, and it is one word.

Roles:

```sql
-- Application: subject to RLS.
CREATE ROLE nexusflow_app LOGIN PASSWORD '...';
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO nexusflow_app;
REVOKE UPDATE, DELETE ON audit_logs FROM nexusflow_app;   -- append-only

-- Migrations and deliberate cross-tenant jobs only.
CREATE ROLE nexusflow_admin LOGIN PASSWORD '...' BYPASSRLS;
```

## Triggers

```sql
CREATE FUNCTION set_updated_at() RETURNS trigger AS $$
BEGIN
  NEW.updated_at := now();
  RETURN NEW;
END $$ LANGUAGE plpgsql;
-- Attach to every table with an updated_at column.
```

```sql
-- Per-project task numbering. Concurrency-safe: the UPDATE ... RETURNING takes a
-- row lock, so two simultaneous inserts serialise rather than colliding on
-- tasks_project_number_uk. A SELECT-then-INSERT here would be a race.
CREATE FUNCTION assign_task_number() RETURNS trigger AS $$
BEGIN
  UPDATE projects
     SET task_counter = task_counter + 1
   WHERE id = NEW.project_id
  RETURNING task_counter INTO NEW.number;
  RETURN NEW;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER tasks_number_trg
  BEFORE INSERT ON tasks
  FOR EACH ROW WHEN (NEW.number IS NULL)
  EXECUTE FUNCTION assign_task_number();
```

## Migrations

- Prisma Migrate. Every migration is checked in and reviewed.
- **Forward-only in production.** No `migrate reset`, no down-migrations. A bad migration is fixed by a new migration.
- **Expand/contract for anything breaking.** Adding a required column is three deploys: add nullable → backfill and start writing → enforce `NOT NULL` and drop the old path. A single deploy that adds `NOT NULL` to a populated table takes an `ACCESS EXCLUSIVE` lock and fails on existing rows.
- `CREATE INDEX CONCURRENTLY` on any table with data. A plain `CREATE INDEX` locks writes for its duration — on `tasks` at scale that is a user-visible outage.
- RLS policies, partial indexes, trigram/GIN/HNSW indexes, and triggers live in raw SQL migration files, since Prisma's DSL cannot express them.

## Seed data

Development seeds MUST produce: 3 organizations (to make cross-tenant test cases real), 10 users with overlapping memberships (a user in two orgs is the case that finds tenancy bugs), 6 projects, ~200 tasks across every status, comments with mentions, labels, notifications, and one org on each plan. A single-org seed will let tenancy bugs through unnoticed.

Production seeds: `roles`, `permissions`, `role_permissions` only.
