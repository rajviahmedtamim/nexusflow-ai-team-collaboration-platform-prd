# 20 — Search

**Phase 7** · Complexity: **Medium** · Depends on: [15 Tasks](15-tasks.md), [16 Files](16-files.md), [17 AI Assistant](17-ai-assistant.md) (semantic) · Blocks: nothing

## Goal

Find anything in the organization in under 300ms, from a keystroke, without leaving the current screen.

Search is where tenancy bugs surface as data breaches: an unscoped `LIKE` across `tasks` is a full cross-tenant dump behind a text box. Every query here is scoped four ways, and the [testing section](#testing) treats that as the module's primary risk.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | Member | Search tasks by title/description | I find work without browsing |
| 2 | Member | Jump to `NEX-142` by typing it | Direct navigation is instant |
| 3 | Member | Search by meaning, not exact words | I find things I can't name |
| 4 | Member | Search across tasks, projects, files, people | One box, everything |
| 5 | Member | Filter results by type and project | I narrow down |
| 6 | Member | Search from anywhere with `⌘K` | It's never more than a keystroke away |
| 7 | Member | Never see another org's data | Obviously |

## Two search modes

| Mode | Engine | Good at | Bad at | Latency |
|---|---|---|---|---|
| **Keyword** (default) | Postgres FTS + trigram | Exact terms, names, IDs, typos | Synonyms, paraphrase | ~20ms |
| **Semantic** (opt-in) | pgvector + embeddings ([17](17-ai-assistant.md)) | Meaning, paraphrase, "that thing about auth" | Exact IDs, rare proper nouns | ~80ms |

**Keyword is the default.** Semantic search is a worse default than it sounds: someone typing `NEX-142` or `Grace` wants an exact match, and a semantic engine returns "conceptually similar" tasks instead — which reads as broken. Semantic wins only when the user cannot name the thing, and that is the minority case.

Hybrid ranking (running both and fusing) is [a future improvement](#future-improvements), not v1. Fusing two rankings well is its own project, and the naive version is worse than either engine alone.

## Acceptance criteria

### Keyword
- **MUST** use `tsvector` with title weighted above description ([03](03-database.md#projects-and-tasks)).
- **MUST** use trigram similarity for typo tolerance.
- **MUST** detect a task key pattern (`NEX-142`) and return that task **first**, exactly.
- **MUST** search tasks, projects, files, comments, and members.
- **MUST** return in <300ms p95.
- **MUST** highlight matched terms.

### Semantic
- **MUST** be opt-in per query.
- **MUST** use the same four-layer scoping as retrieval ([17](17-ai-assistant.md#retrieval-and-tenancy)).
- **MUST** fall back to keyword when embeddings are unavailable.
- **MUST NOT** count toward the AI cap — embedding a query costs ~$0.000002 and metering it would cost more than the query.

### Scoping
- **MUST** scope to the current org via RLS **and** an explicit filter.
- **MUST** exclude private projects the actor is not a member of.
- **MUST** exclude soft-deleted rows.
- **MUST** exclude archived projects' tasks by default, includable via a filter.

### UX
- **MUST** open with `⌘K` / `Ctrl+K` anywhere.
- **MUST** debounce 150ms.
- **MUST** cancel in-flight requests on a new keystroke.
- **MUST** be fully keyboard-navigable.
- **MUST** show recent searches when empty.

## API endpoints

| Method | Path | Permission | Purpose |
|---|---|---|---|
| `GET` | `/search` | `org.read` | Unified search |
| `GET` | `/search/suggest` | `org.read` | Typeahead |

### `GET /search`

```http
GET /api/v1/search?q=login+redirect&type=task,file&projectId=018f…&mode=keyword&limit=20
```

```json
{
  "data": {
    "results": [
      {
        "type": "task",
        "id": "018f…",
        "key": "NEX-142",
        "title": "Fix <mark>login</mark> <mark>redirect</mark> loop",
        "excerpt": "Users with expired sessions bounce between /<mark>login</mark> and /dashboard…",
        "score": 0.94,
        "project": { "id": "018f…", "key": "NEX", "name": "NexusFlow Core" },
        "status": "in_progress",
        "assignee": { "id": "018f…", "name": "Ada Lovelace", "avatarUrl": null },
        "updatedAt": "2026-07-16T14:00:00.000Z"
      },
      {
        "type": "file",
        "id": "018f…",
        "title": "login-flow-v2.pdf",
        "excerpt": "…the <mark>redirect</mark> chain after token expiry…",
        "score": 0.71,
        "attachedTo": { "type": "task", "key": "NEX-142" }
      }
    ],
    "counts": { "task": 7, "project": 0, "file": 2, "comment": 3, "member": 0 }
  },
  "meta": { "mode": "keyword", "tookMs": 24 }
}
```

`counts` powers type-filter chips showing result counts before the user clicks — so they can see there are 3 comments without switching tabs to find out.

`<mark>` tags come from `ts_headline`. The client renders them **as an allowlisted tag through a sanitiser**, never `dangerouslySetInnerHTML` on raw server output. A task titled `<img onerror=alert(1)>` must not execute — the content is user-generated, and search is exactly where it gets reflected back.

### Key detection

```http
GET /api/v1/search?q=NEX-142
```

`^([A-Z][A-Z0-9]{1,9})-(\d+)$` short-circuits to an exact lookup on `tasks_project_number_uk`, returning that task with `score: 1.0` **first**, followed by any text matches.

Someone typing a task key wants that task. Not "tasks mentioning NEX-142", not fuzzy matches — that one. Ranking it by text relevance would bury it under tasks whose descriptions happen to reference it.

## The query

```sql
WITH accessible_projects AS (
  SELECT p.id FROM projects p
  WHERE p.organization_id = $orgId
    AND p.deleted_at IS NULL
    AND (
      p.visibility = 'org'
      OR EXISTS (SELECT 1 FROM project_members pm
                 WHERE pm.project_id = p.id AND pm.user_id = $userId)
    )
)
SELECT
  t.id, t.number, t.title, t.status,
  ts_rank(t.search_vector, websearch_to_tsquery('english', $q)) AS rank,
  similarity(t.title, $q)                                       AS trgm,
  ts_headline('english', t.description,
              websearch_to_tsquery('english', $q),
              'MaxWords=25, MinWords=10, StartSel=<mark>, StopSel=</mark>') AS excerpt
FROM tasks t
JOIN accessible_projects ap ON t.project_id = ap.id
WHERE t.organization_id = $orgId          -- explicit, alongside RLS
  AND t.deleted_at IS NULL
  AND (
    t.search_vector @@ websearch_to_tsquery('english', $q)
    OR t.title % $q                        -- trigram, typo tolerance
  )
ORDER BY (ts_rank(...) * 0.7 + similarity(t.title, $q) * 0.3) DESC,
         t.updated_at DESC
LIMIT $limit;
```

Notes:

- **`websearch_to_tsquery`**, not `to_tsquery` or `plainto_tsquery`. It parses what people actually type — quoted phrases, `or`, `-exclusion` — without throwing a syntax error on an unbalanced quote. `to_tsquery` on raw user input is a 500 waiting for someone to type an apostrophe.
- **`accessible_projects` is a CTE joined in**, not a post-filter. Filtering after would fetch inaccessible rows into memory (already a leak if anything logs them) and break `LIMIT` — you would ask for 20 and get 6.
- **Rank blends FTS and trigram** 70/30. FTS alone misses typos; trigram alone ranks nonsense highly. The blend catches `redriect` while still ranking real matches first.
- **`updated_at` breaks ties.** Equal relevance → the more recent one is more likely what you meant.

## Semantic mode

```sql
SELECT e.source_type, e.source_id, e.content,
       1 - (e.embedding <=> $queryEmbedding) AS similarity
FROM embeddings e
JOIN accessible_projects ap ON …          -- identical scoping CTE
WHERE e.organization_id = $orgId
  AND 1 - (e.embedding <=> $queryEmbedding) > 0.25   -- floor
ORDER BY e.embedding <=> $queryEmbedding
LIMIT $limit;
```

The **similarity floor** matters. Vector search always returns the *k* nearest neighbours — even when everything is unrelated. Without a floor, searching "pineapple" in an engineering org returns your five most pineapple-adjacent tasks with a straight face. The floor makes "no results" possible, which is the honest answer.

0.25 is empirical; tune against a labelled set rather than intuition.

The query embedding is cached in Redis by `sha256(q)` for 1 hour. Repeated searches for the same term across a team cost one embedding call.

## Database tables

No tables of its own. Reads `tasks`, `projects`, `files`, `comments`, `memberships`, `embeddings`.

Indexes it requires:

```sql
-- Already defined in 03
CREATE INDEX tasks_search_idx ON tasks USING GIN (search_vector);
CREATE INDEX embeddings_vector_idx ON embeddings USING hnsw (embedding vector_cosine_ops);

-- Added by this module
CREATE INDEX tasks_title_trgm_idx    ON tasks    USING GIN (title gin_trgm_ops);
CREATE INDEX projects_name_trgm_idx  ON projects USING GIN (name  gin_trgm_ops);
CREATE INDEX files_filename_trgm_idx ON files    USING GIN (filename gin_trgm_ops);

CREATE INDEX comments_search_idx ON comments
  USING GIN (to_tsvector('english', body));
```

`comments` has no stored `search_vector` — the expression index computes it. Comments are searched less than tasks and the table is larger; a stored column plus trigger would cost a write on every comment for a read path used a fraction as often. Tasks earn the stored column; comments do not.

## Validation rules

| Param | Rule |
|---|---|
| `q` | 1–200 chars, trimmed; <2 chars → empty results, no query |
| `type` | Subset of `task,project,file,comment,member` |
| `projectId` | Accessible to the actor |
| `mode` | `keyword` \| `semantic` |
| `limit` | 1–50, default 20 |
| `includeArchived` | Boolean, default false |

Queries under 2 characters return empty without touching the database. `q=a` matches half the org, ranks meaninglessly, and costs a full index scan per keystroke.

## Error handling

| Condition | Status | Code | Behaviour |
|---|---|---|---|
| `q` empty/too short | 200 | — | Empty results + recent searches |
| Malformed query | 200 | — | `websearch_to_tsquery` never throws — that's why we use it |
| Inaccessible `projectId` | 404 | `NOT_FOUND` | — |
| Semantic while embeddings absent | 200 | — | Fall back to keyword, flag `mode: "keyword"` in meta |
| OpenAI down (semantic) | 200 | — | Fall back to keyword |
| Timeout >2s | 200 | — | Partial + `truncated: true` |
| Rate limit | 429 | `RATE_LIMITED` | 60/min/user |

Search **never returns 5xx to the user**. A broken search shows zero results with an error state; it does not blank the page. Users search from a modal over their work, and losing that context because the query engine hiccupped is disproportionate.

## UI flow

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: ⌘K
    Open --> Recent: empty input
    Recent --> Typing: keystroke
    Typing --> Debouncing: 150ms
    Debouncing --> Loading: fire
    Loading --> Results
    Loading --> Empty: no matches
    Results --> Entity: enter / click
    Empty --> SemanticSuggest: "try semantic?"
    SemanticSuggest --> Loading
    Results --> Typing: keep typing
    Open --> Closed: esc
    Entity --> Closed
```

### Command palette

```
┌──────────────────────────────────────────────────────┐
│  ⌕  login redirect                              esc  │
├──────────────────────────────────────────────────────┤
│  Tasks (7)   Files (2)   Comments (3)      ✦ Semantic│
├──────────────────────────────────────────────────────┤
│  ▸ NEX-142   Fix login redirect loop                 │
│              NexusFlow Core · In progress · (AL)     │
│              Users with expired sessions bounce…     │
│                                                      │
│    NEX-089   Login page redesign                     │
│              NexusFlow Core · Done · (GH)            │
│                                                      │
│    📄 login-flow-v2.pdf                              │
│              Attached to NEX-142                     │
├──────────────────────────────────────────────────────┤
│  ↑↓ navigate   ↵ open   ⌘↵ new tab   ⌘K close        │
└──────────────────────────────────────────────────────┘
```

- **Modal over the current page.** Not a route — searching must not lose your place.
- **Grouped by type** with counts as filter chips.
- **First result pre-selected**; `Enter` opens it. Typing `NEX-142` + `Enter` is a two-second navigation.
- **Semantic toggle** on the right, remembered per user.
- **Keyboard hints** in the footer. Discoverability for a keyboard-first feature.
- **Recent searches** when empty, from `localStorage` (per org). Search history is not worth a server round trip or a table.
- **Result rows are 3 lines**: title, context, excerpt. Dense enough to scan 8 without scrolling.

### States

| State | Treatment |
|---|---|
| Empty input | Recent searches + "Search tasks, projects, files, people" |
| <2 chars | Recent searches, no query fired |
| Loading | Skeleton rows — **not** a spinner. A spinner on a 20ms query flashes and looks broken. |
| No results | "No matches for 'x'. Try semantic search?" with a one-click toggle |
| No results, semantic | "Nothing found. Try different words." — a dead end honestly labelled |
| Error | "Search is having trouble. Try again." + retry |

## Edge cases

### Task key in a sentence

`q="the fix for NEX-142 broke"` — key detection requires the **whole query** to match the pattern. Embedded keys go through normal FTS, which matches the description text. Extracting an embedded key and jumping to it would hijack a legitimate text search.

### Search returns a task in an archived project

Excluded by default; `includeArchived=true` shows them with an "Archived" badge. Archiving means "get this out of my way", and search results are the most common way things get back in your way.

### Two orgs, same task key

`NEX-142` exists in both. Search is org-scoped, so only the current org's is returned. There is no cross-org search — the tenancy boundary is absolute ([ADR-001](01-decisions.md#adr-001-shared-schema-multi-tenancy-with-row-level-security)), and "search all my orgs" would require a query that spans tenants, which is precisely the thing RLS exists to make impossible.

### Query with an unbalanced quote

`q='login "redirect` — `websearch_to_tsquery` handles it. `to_tsquery` would throw a syntax error and 500. This is the entire reason for the function choice.

### Very common term

`q="the"` — an English stopword, stripped by the `english` config, leaving an empty tsquery matching nothing. Trigram still fires on `title % 'the'`, capped at 50. No table scan.

### Member search leaking emails

Member results use the public user shape ([04](04-api.md#the-public-user-shape)) — email included only because search is org-scoped and shared membership is already established. A user who is not an org member is never in results, because the query joins `memberships` on the current org.

### Comment matches in an inaccessible task

Comments inherit task access, which inherits project visibility. The `accessible_projects` CTE applies to the comment query via its task join. A comment in a private project never surfaces.

Worth stating explicitly because comments are the easiest to get wrong: their own table has no `project_id`, so an implementer joining only `tasks` and forgetting `projects` gets a query that looks scoped and is not.

### Embeddings missing for a new task

Embedding is async ([17](17-ai-assistant.md)) — a task created 3 seconds ago is not yet semantically searchable. Keyword finds it immediately, because `search_vector` is maintained by a synchronous trigger.

Another reason keyword is the default: it has no eventual-consistency window.

## Testing

The cross-tenant test is the module's reason for existing carefully. From [80](80-testing.md#tenancy-isolation-tests):

1. Seed orgs A and B with tasks sharing identical titles.
2. As a member of A, search that title in every mode.
3. Assert **zero** results from B.
4. Repeat for every entity type.
5. Repeat with a user who is a member of **both** — the highest-risk case, because the naive bug (scoping to "the user's orgs" rather than "the current org") passes every single-org test.

Step 5 is the one that catches real bugs. A user in one org cannot detect a query scoped to `WHERE organization_id IN (user's orgs)` — it returns identical results either way. A user in two orgs sees the other one's data immediately.

## Permissions

`org.read` — any active member. Results are filtered by entity access, not by a permission gate: a VIEWER searches and sees everything they could reach by browsing. Search grants no access; it only surfaces what is already reachable.

See [05](05-permissions.md).

## Future improvements

| Improvement | Trigger |
|---|---|
| Hybrid ranking (reciprocal rank fusion) | When users toggle modes often — the signal that neither alone is right |
| Saved searches | Power users |
| Search-as-you-type on the board | If the palette proves too heavy for in-context filtering |
| Filters in query syntax (`assignee:ada status:open`) | Power users; needs a parser |
| Dedicated engine (Meilisearch/Typesense) | If Postgres FTS p95 exceeds 300ms — unlikely below ~1M tasks |
| Search analytics (zero-result queries) | High value; shows exactly what people can't find |
| Cross-project ranking by personal relevance | Once there's enough interaction data |
