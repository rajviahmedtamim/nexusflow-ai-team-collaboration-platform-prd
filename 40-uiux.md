# 40 — UI/UX

Shared design foundations. Module documents specify their own screens; this document specifies what they all inherit.

## Principles

Five, in priority order. When they conflict, the higher one wins — that is what the ordering is for.

1. **Speed is the feature.** Every interaction responds in under 100ms, optimistically if necessary. A correct-but-slow app loses to a fast-and-slightly-wrong one, because the fast one gets used.
2. **Keyboard-first.** Every common action has a shortcut. The target user is a developer who resents reaching for the mouse.
3. **Density with air.** Show a lot, but let it breathe. This is a professional tool used for hours, not a marketing page seen once.
4. **Progressive disclosure.** One field to create a task; twelve to refine it. Never demand up front what can be added later.
5. **Honest states.** Loading looks like loading. Empty explains itself. Errors say what to do. Never a spinner that means "we don't know".

Where this lands: closer to Linear than to Jira. Opinionated defaults, few settings, fast.

## Information architecture

```mermaid
graph TD
    ROOT["/"] --> AUTH["/login · /register · /forgot"]
    ROOT --> ONBOARD["/onboarding"]
    ROOT --> APP["/app"]

    APP --> DASH["/app<br/>Dashboard"]
    APP --> PROJECTS["/app/projects"]
    PROJECTS --> PROJECT["/app/projects/:key<br/>Board | List"]
    PROJECT --> TASK["?task=NEX-142<br/>slide-over"]
    APP --> MYTASKS["/app/my-tasks"]
    APP --> SEARCH["⌘K palette"]
    APP --> ANALYTICS["/app/analytics"]
    APP --> AI["AI panel · toggleable"]

    APP --> SETTINGS["/app/settings"]
    SETTINGS --> PROFILE["/profile"]
    SETTINGS --> ACCOUNT["/account"]
    SETTINGS --> NOTIF["/notifications"]
    SETTINGS --> SECURITY["/security"]
    SETTINGS --> ORG["/organization"]
    SETTINGS --> MEMBERS["/members"]
    SETTINGS --> BILLING["/billing"]
```

Three rules the URL structure encodes:

- **Task detail is a query param**, not a route. `?task=NEX-142` keeps board context, deep-links, and back-buttons correctly. A route would unmount the board and lose scroll position on every card click.
- **Projects use their key**, not their ID. `/app/projects/NEX` is memorable and typeable; `/app/projects/018f2b3c-…` is not.
- **Search and AI are overlays**, not routes. They accompany work rather than replacing it.

## Navigation

| Surface | Contents |
|---|---|
| Sidebar | Org switcher, Dashboard, Projects, My tasks, Analytics, AI, Settings, user menu |
| Top bar | Search trigger, notification bell, quick-create |
| Command palette (`⌘K`) | Search + every action |
| Breadcrumbs | Project > Task, on detail views only |

Sidebar collapses to icons under 1024px, becomes a bottom tab bar under 640px. Collapsed state persists per user.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `⌘K` / `Ctrl+K` | Command palette |
| `C` | Create task |
| `/` | Focus search |
| `G` then `D` | Go to dashboard |
| `G` then `P` | Go to projects |
| `G` then `T` | Go to my tasks |
| `?` | Shortcut cheatsheet |
| `Esc` | Close panel/modal |
| `J` / `K` | Next / previous in a list |
| `Enter` | Open focused |
| `E` | Edit focused task |
| `A` | Assign focused task |
| `Space` | Lift / drop (board) |
| `⌘Enter` | Submit form |

Shortcuts are **disabled while typing** in an input — except `⌘K` and `Esc`, which are global. Nothing is more irritating than typing "c" in a description and having a create dialog open.

The `G`-then-key pattern is borrowed from Gmail and GitHub: two-key sequences avoid colliding with single-letter actions and are familiar to the target user.

## Design tokens

### Colour

```css
:root {
  /* Neutrals — the interface */
  --gray-50:  #fafafa;  --gray-100: #f4f4f5;  --gray-200: #e4e4e7;
  --gray-300: #d4d4d8;  --gray-400: #a1a1aa;  --gray-500: #71717a;
  --gray-600: #52525b;  --gray-700: #3f3f46;  --gray-800: #27272a;
  --gray-900: #18181b;  --gray-950: #09090b;

  /* Brand — accents only */
  --brand-500: #4f46e5;  --brand-600: #4338ca;  --brand-700: #3730a3;

  /* Semantic */
  --success-500: #16a34a;
  --warning-500: #d97706;
  --danger-500:  #dc2626;
  --info-500:    #0284c7;

  /* Priority */
  --priority-urgent: #dc2626;
  --priority-high:   #ea580c;
  --priority-medium: #ca8a04;
  --priority-low:    #65a30d;
  --priority-none:   var(--gray-400);
}
```

Every pair meets **4.5:1 for text and 3:1 for UI** against its intended background ([30](30-nfr.md#accessibility)). Verified by axe in CI, not by eye — contrast is exactly the thing designers reliably misjudge.

Dark mode inverts the neutral scale and desaturates the semantics slightly (fully-saturated red on near-black vibrates unpleasantly). Both themes ship at launch; retrofitting dark mode means auditing every hardcoded colour, and this audience expects it.

### Type

```css
--font-sans: 'Inter var', system-ui, sans-serif;
--font-mono: 'JetBrains Mono', ui-monospace, monospace;

--text-xs:   0.75rem;   /* 12px — meta, timestamps */
--text-sm:   0.875rem;  /* 14px — body default */
--text-base: 1rem;      /* 16px — inputs (see below) */
--text-lg:   1.125rem;  /* 18px — section headings */
--text-xl:   1.25rem;   /* 20px — page titles */
--text-2xl:  1.5rem;    /* 24px — stat tiles */
```

**14px body, 16px inputs.** 14px suits an information-dense professional tool. But **iOS Safari zooms the viewport on focus of any input below 16px** — a jarring, unrequested zoom on every tap. 16px inputs prevent it. This is a browser quirk, not a preference, and forgetting it produces a mobile bug that is baffling until you know.

Monospace for task keys (`NEX-142`), code, and IDs — anywhere character-level precision matters.

### Spacing

4px base scale: `1=4px, 2=8px, 3=12px, 4=16px, 6=24px, 8=32px, 12=48px, 16=64px`.

Nothing off-scale. A 4px grid is what makes a densely-packed interface feel deliberate rather than cramped.

### Radius, shadow, motion

```css
--radius-sm: 4px; --radius-md: 6px; --radius-lg: 8px; --radius-full: 9999px;

--shadow-sm: 0 1px 2px rgb(0 0 0 / 0.05);
--shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
--shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);

--duration-fast: 100ms;   /* hover, focus */
--duration-base: 150ms;   /* dropdowns */
--duration-slow: 250ms;   /* slide-overs, modals */
--ease-out: cubic-bezier(0.16, 1, 0.3, 1);
```

Nothing exceeds 250ms. Beyond that an animation stops being feedback and becomes a delay — and in a tool used for hours, delays compound into resentment.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

Non-negotiable. For people with vestibular disorders, motion is not decoration — it causes nausea.

## Component library

**shadcn/ui** — copied into the repo, not installed as a dependency.

This is a real trade-off, worth stating. We own the code: every component is editable, there is no version upgrade to fight, no bundle bloat from unused variants, and the accessibility primitives underneath (Radix) are battle-tested. The cost is that upstream fixes do not arrive automatically — we must pull them deliberately.

For a product where the board's keyboard accessibility is a hard requirement ([30](30-nfr.md#the-board-is-the-hard-part)), owning the component code is worth more than automatic updates to components we would have had to fork anyway.

| Need | Component |
|---|---|
| Buttons, inputs, selects | shadcn/ui |
| Dialogs, popovers, dropdowns | shadcn/ui (Radix) |
| Toasts | `sonner` |
| Tables | TanStack Table + shadcn |
| Forms | React Hook Form + Zod |
| Charts | Recharts |
| Drag and drop | `@dnd-kit` — **keyboard sensors are the reason** |
| Virtualisation | `@tanstack/react-virtual` |
| Command palette | `cmdk` |
| Date picker | `react-day-picker` |

## The four states

Every data-driven surface implements all four. A screen that only handles the happy path is unfinished, and this is where most implementations stop.

### Loading

| Context | Treatment |
|---|---|
| Initial page | Server-rendered — **no spinner** |
| Client navigation | Skeleton at final dimensions |
| In-place refetch | Keep old data, subtle top bar |
| Mutation | Optimistic; button shows a spinner |
| <300ms expected | **Nothing.** A flash of skeleton is worse than a brief pause. |

Skeletons must match the final layout's dimensions exactly, or the content arrival causes layout shift — which is both a CLS failure ([30](30-nfr.md#targets)) and the specific thing that makes people misclick.

### Empty

Never a shrug emoji. Every empty state does three things: says what goes here, why it's empty, and what to do.

| Context | Copy | Action |
|---|---|---|
| No projects | "Projects group your work. Create one to get started." | [Create project] |
| No tasks | "No tasks yet. Add the first one." | [Add task] |
| Empty column | "Nothing in To Do." | Drop target stays visible |
| No results | "No matches for 'x'." | [Try semantic search] |
| No notifications | "You're all caught up." | — (genuinely done) |
| Filtered to nothing | "No tasks match these filters." | [Clear filters] |

The last row is the one people forget. A user who filters to nothing sees the same screen as a user with no tasks, and concludes their data is gone. Distinguishing them costs one conditional and prevents a support ticket.

### Error

| Context | Treatment |
|---|---|
| Field validation | Inline, below the field, on blur — not on every keystroke |
| Form submission | Summary at top + inline per field |
| Failed load | Inline within the component boundary, with retry |
| Failed mutation | Toast + revert the optimistic update |
| 403 | "You don't have access to this." + who to ask |
| 404 | "This doesn't exist or was deleted." |
| 500 | "Something broke on our end. We've been notified." + request ID |
| Offline | Persistent banner, queue writes |

**Every error names the next action.** "Something went wrong" is not an error message; it is an apology with no information. The request ID on a 500 is what turns a support ticket from "the app is broken" into a log query.

Errors are **per-component**, not per-page. A failed activity feed must not blank the dashboard ([13](13-dashboard.md#states)) — React error boundaries per widget.

### Success

Mostly invisible. The change appearing *is* the confirmation.

Toasts only for: something that happened elsewhere (queued export), something undoable (task deleted → Undo), something with a delay (summary queued). A toast for "task created" when the task is visibly right there is noise.

## Responsive

| Breakpoint | Width | Layout |
|---|---|---|
| `sm` | <640px | Single column, bottom tabs, full-screen panels |
| `md` | 640–1023px | Icon sidebar, 2-col |
| `lg` | 1024–1279px | Full sidebar, 3-col |
| `xl` | 1280–1535px | + AI panel |
| `2xl` | ≥1536px | Max 1400px content, centred |

Mobile adaptations:

| Desktop | Mobile |
|---|---|
| Board (5 columns) | Horizontal scroll, snap per column |
| Slide-over | Full-screen sheet |
| Sidebar | Bottom tabs |
| Data table | Cards |
| Hover actions | Always visible or long-press |
| `⌘K` palette | Search icon in the header |

Mobile is **responsive web, not a separate app** ([00](00-overview.md#explicitly-out-of-scope-for-v1)). Touch targets ≥44×44px. No hover-only affordances — a hover-revealed action does not exist on a phone.

## Content and voice

| Rule | Yes | No |
|---|---|---|
| Plain words | "Delete" | "Remove permanently" |
| Active voice | "You changed the status" | "The status was changed" |
| Second person | "Your tasks" | "My tasks" (in copy; the nav label is fine) |
| No jargon | "Only you can see this" | "Visibility: private" |
| Sentence case | "Create project" | "Create Project" |
| No exclamation marks | "Task created" | "Task created!" |
| Numbers as digits | "3 tasks" | "three tasks" |
| Relative time <7d | "2 hours ago" | "Jul 16, 14:30" |
| Absolute time ≥7d | "Jul 9" | "7 days ago" |

Error copy specifically:

| Instead of | Write |
|---|---|
| "An error occurred" | "We couldn't save that. Try again." |
| "Invalid input" | "Titles must be under 200 characters." |
| "Unauthorized" | "You don't have access to this project. Ask an admin." |
| "Failed to fetch" | "Couldn't load tasks. Check your connection." |

The pattern: **what happened, then what to do.** Never one without the other.

## Accessibility

Full requirements in [30](30-nfr.md#accessibility). The UI-layer commitments:

| Commitment | Implementation |
|---|---|
| Focus visible always | Never `outline: none` without a replacement |
| Focus trapped in modals | Radix handles it |
| Focus restored on close | Radix handles it |
| Skip to content | First tab stop |
| Landmarks | `<nav>`, `<main>`, `<aside>` |
| Live regions | `aria-live="polite"` for async results |
| Labels | Every input, always. Placeholder is **not** a label. |
| Error association | `aria-describedby`, `aria-invalid` |
| Icon buttons | `aria-label` |
| Decorative icons | `aria-hidden="true"` |
| Keyboard drag | `@dnd-kit` sensors + announcements ([30](30-nfr.md#the-board-is-the-hard-part)) |

"Placeholder is not a label" is worth stating because it is the most common failure and it looks fine to a sighted user. The placeholder disappears on focus — so the person who most needs to remember what the field was for is the person who can no longer see it. Screen readers treat it inconsistently. Use a real `<label>`.

## Wireframes

### App shell

```
┌────────────┬──────────────────────────────────────────────────┐
│ ⬢ Acme Inc▾│  ⌕ Search or jump to…       🔔3   +   (AL)▾      │
├────────────┼──────────────────────────────────────────────────┤
│ ⌂ Dashboard│                                                  │
│ ▣ Projects │                                                  │
│ ☑ My tasks │            [ page content ]                      │
│ ▤ Analytics│                                                  │
│ ✦ AI       │                                                  │
│            │                                                  │
│ ─────────  │                                                  │
│ ⚙ Settings │                                                  │
└────────────┴──────────────────────────────────────────────────┘
```

### Task slide-over

```
                    ┌───────────────────────────────────┐
                    │ NEX-142                    ✕      │
                    ├───────────────────────────────────┤
                    │ Fix login redirect loop           │
                    │                                   │
                    │ ┌───────────┬───────────────────┐ │
                    │ │Status     │ In progress   ▾   │ │
                    │ │Assignee   │ (AL) Ada      ▾   │ │
                    │ │Priority   │ ● High        ▾   │ │
                    │ │Due        │ Jul 25        📅  │ │
                    │ │Labels     │ [bug] [auth] +    │ │
                    │ └───────────┴───────────────────┘ │
                    │                                   │
                    │ Description              [Edit]   │
                    │ Users with expired sessions       │
                    │ bounce between /login and         │
                    │ /dashboard.                       │
                    │                                   │
                    │ Subtasks                    2/3   │
                    │ ☑ Reproduce                       │
                    │ ☑ Find the cause                  │
                    │ ☐ Add a regression test           │
                    │                                   │
                    │ Attachments (1)                   │
                    │ 🖼 login-bug.png  242 KB  ✓       │
                    │                                   │
                    │ Activity                          │
                    │ (GH) Grace → In progress   2h     │
                    │ (AL) Ada: "reproduced on Safari"  │
                    │                            1h     │
                    │ ┌───────────────────────────────┐ │
                    │ │ Comment…                      │ │
                    │ └───────────────────────────────┘ │
                    └───────────────────────────────────┘
```

Comments and activity **interleave in one chronological feed**. Separate tabs force the reader to reconstruct the sequence in their head — "did she comment before or after the status change?" is exactly the question the feed should answer without being asked.

## Onboarding

```mermaid
stateDiagram-v2
    [*] --> Register
    Register --> VerifyEmail
    VerifyEmail --> HasInvite: arrived via invite
    VerifyEmail --> CreateOrg: no invite
    HasInvite --> Dashboard
    CreateOrg --> FirstProject
    FirstProject --> FirstTask
    FirstTask --> InviteTeam
    InviteTeam --> Dashboard
    FirstProject --> Dashboard: skip
    InviteTeam --> Dashboard: skip
```

Every step after org creation is **skippable**. A forced tour is a wall between someone and the thing they came to try. The dashboard's empty state carries the same checklist for anyone who skipped — the guidance is available, not imposed.

Invite-arrivals skip onboarding entirely. They were invited to a working org; there is nothing to set up.

## Anti-patterns

Explicitly forbidden. Each is common, each is worth naming so nobody adds it in good faith.

| Never | Why |
|---|---|
| Full-page spinner on navigation | We have server rendering and skeletons |
| Modal on modal | The user has lost the plot and so have we |
| Confirmation for undoable actions | Undo beats confirm — confirm is a tax on every use to prevent a rare mistake |
| Toast for something visible | Noise |
| Disabled button with no explanation | Tooltip the reason, always |
| Placeholder as label | Vanishes exactly when needed ([Accessibility](#accessibility)) |
| Hover-only actions | Do not exist on touch |
| Infinite scroll on a data table | Users cannot find their place or reach the footer |
| Auto-refresh that moves content | Steals clicks |
| "Are you sure?" for everything | Trains people to click yes without reading, defeating it where it matters |
| Red for anything non-destructive | Cries wolf |
| Progress bars that lie | Worse than none |

The confirm-vs-undo point deserves the emphasis: a confirmation dialog costs every user a click every time to prevent a mistake that happens rarely, and it does not even work — people click through them reflexively. Undo costs nothing until the mistake happens. Reserve confirmation for the genuinely irreversible: delete an org, transfer ownership, drain a queue.
