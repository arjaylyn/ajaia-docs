# Task 07 — Document List UI

**Phase:** 2 — Documents
**Depends on:** 05
**Blocks:** 08, 11

---

## Objective

Build `document-card.tsx` and `document-list.tsx`, and wire the "My Documents" section on `/documents` to real data from `GET /api/documents`, replacing Phase 1's hardcoded empty state.

---

## Context

Phase 1 task 11 left `/documents` rendering only a heading and a static empty-state message, with an explicit pitfall: "do not build document features here." This task is where that placeholder becomes a genuine data-backed view — the first of the four required UI states (`docs/design.md` §9.3) actually driven by a database query rather than hardcoded markup.

Per `docs/architecture.md` §4.2, the document list belongs to the "server component — data fetched server-side, no client fetch waterfall" row of the server/client split. There is no reason for this page to make a client-side `fetch` to its own API when it can call `documentService.listDocuments` directly during server rendering, exactly as the Phase 1 dashboard layout calls `getCurrentUser()` directly rather than hitting an endpoint.

---

## Implementation

### 1. `src/components/documents/document-card.tsx`

A presentational server component. Props: `{ id, title, updatedAt }`. Renders the title, a relative "Edited X ago" string derived from `updatedAt`, and links to `/documents/:id`. No client-side state, no interactivity — matches the mockup in `docs/design.md` §9.1:

```
┌──────────────────────┐
│ Project Notes        │
│ Edited 2 hours ago   │
│ Owned                │
└──────────────────────┘
```

### 2. `src/components/documents/document-list.tsx`

Props: `{ items: DocumentSummary[] }`. Renders a grid of `document-card.tsx` when `items.length > 0`; renders the Phase 1 empty-state copy ("You don't have any documents yet. Create one to get started.") when it is empty. This is the single place the empty-vs-populated branch lives, so task 11's later audit of UI states has exactly one component to check for the dashboard's empty case.

### 3. `src/app/(dashboard)/documents/page.tsx` (modified)

```
page (server component)
  ↓
getCurrentUser()                    (already resolved in the layout; this task adds the document fetch)
  ↓
documentService.listDocuments(user.id)
  ↓
render "My Documents" heading + New Document button + <DocumentList items={owned} />
```

Do **not** render a "Shared with me" section. This is the same pitfall Phase 1 task 11 called out for its own reason (the feature didn't exist); the reason now is that `shared` is always `[]` until Phase 4 — an empty section for a feature nothing can populate is noise, not a state worth showing.

The "+ New Document" button remains disabled/non-functional in this task, exactly as Phase 1 left it — task 08 wires it up. This task's scope is the list, not creation.

---

## Files Created

```
src/components/documents/document-card.tsx
src/components/documents/document-list.tsx
src/app/(dashboard)/documents/page.tsx    modified — renders the owned document list instead of the Phase 1 static empty state
```

---

## How to Test

### Manual

```
Log in as Alice with zero documents  → empty-state copy renders
Create two documents via curl (task 05's POST) as Alice
Reload /documents                    → both appear, most-recently-updated first
Log in as Bob                        → Bob's dashboard shows none of Alice's documents
```

| Case | Expected |
|---|---|
| 0 owned documents | Empty-state message, no cards |
| 2+ owned documents | Cards sorted by `updatedAt` descending |
| Another user's documents | Never appear on this user's dashboard |
| Dashboard render | No "Shared with me" heading anywhere in the DOM |

---

## Acceptance Criteria

- [ ] `document-card.tsx` renders title, relative-updated-time, and links to `/documents/:id`
- [ ] `document-list.tsx` renders the Phase 1 empty-state copy when `items` is empty
- [ ] `/documents` fetches real data via `documentService.listDocuments`, not a client-side `fetch`
- [ ] No "Shared with me" section is rendered anywhere on the page
- [ ] The "+ New Document" control exists but is not wired to a working action yet
- [ ] No component test file is added for `document-card`/`document-list` (see Pitfalls)
- [ ] `npm run build`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not add a "Shared with me" section.** `docs/api-design.md` §2.1 defines the field; Phase 4 is what makes it non-empty and adds the section that renders it.

**Do not fetch document `content` for the list.** `documentService.listDocuments` already excludes it (task 02, task 04) — do not add a second call that requests it.

**Do not write a component-level test for `document-card` or `document-list`.** `docs/testing-strategy.md` §6 explicitly excludes individual UI components from the test plan ("low bug-cost, high maintenance; E2E covers the paths that matter") — this view is verified end-to-end in task 12, not in isolation here.

**Do not wire up document creation in this task.** The button stays inert until task 08; this task's only job is displaying data that already exists.

---

## References

- `docs/design.md` §9.1, §9.3 — dashboard layout and required UI states
- `docs/architecture.md` §4.2 — server component data-fetching for the list
- `docs/api-design.md` §2.1 — list response shape
- `docs/testing-strategy.md` §6 — component tests explicitly out of scope
- Phase 1 task 11 — the empty-state precedent this task replaces
