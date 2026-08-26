# Task 08 — "Shared with Me" Dashboard Section

**Phase:** 4 — Sharing
**Depends on:** 06
**Blocks:** 10

---

## Objective

Render the "Shared with me" section on `src/app/(dashboard)/documents/page.tsx`, per `docs/design.md` §9.1, using the `shared` array task 06 added to `GET /api/documents`.

---

## Context

Phase 1's dashboard task explicitly deferred this: "Do **not** render a 'Shared with me' section yet. An empty section for a feature that does not exist is noise; Phase 4 adds it" (`docs/epics/phase 1 - foundation/11-dashboard-shell.md`). This task is that deferred work landing.

This is also half of the phase's headline deliverable made visible. `docs/design.md` §13.3 Flow 2 requires "Bob sees it under 'Shared with me'" as a discrete, checkable step — it is not enough for Bob to be able to *open* the document by URL; the point of this task is that he can *discover* it without being told the ID.

`docs/design.md` §9.1 shows the section as visually distinct from "My Documents," each card labelled with who shared it:

```
│  Shared with me                                              │
│                                                              │
│  ┌──────────────────────┐                                    │
│  │ Product Requirements │                                    │
│  │ Shared by Bob        │                                    │
│  └──────────────────────┘                                    │
```

---

## Implementation

### 1. Page — `src/app/(dashboard)/documents/page.tsx` (modified)

This remains a server component (Phase 1/2 established the pattern). It now renders two sections from the one `GET /api/documents`-equivalent server-side call — either by calling `document.service.listForUser` directly (server components can call services, bypassing HTTP) or via the same data path Phase 2 already established for "My Documents." Follow whichever pattern Phase 2 used for `owned`, applied identically to `shared`.

```
DocumentsPage
   ↓
{ owned, shared } = documentService.listForUser(user.id)
   ↓
render "My Documents" section (owned)      — existing, Phase 2
render "Shared with me" section (shared)   — new, this task
```

### 2. Section rendering

```
shared.length === 0  → section omitted entirely, not shown empty
shared.length > 0    → render heading "Shared with me" + one card per item
```

Unlike "My Documents" (which always shows, with its own empty-state copy per Phase 1/2), "Shared with me" with zero items is omitted rather than shown with placeholder copy. Most users will never receive a share, and a permanently visible empty section for a feature most visits never touch is exactly the "noise" the Phase 1 task file already flagged. If the design later wants a persistent section for discoverability, that is a UX call to revisit — this task follows the mock in `docs/design.md` §9.1 literally, which shows the section only when populated.

### 3. Card content

Each card in "Shared with me" shows:

```
Title
"Shared by <owner name>"
```

`docs/design.md`'s mock does not show a permission badge on the dashboard card — the `VIEW`/`EDIT` distinction becomes visible to the user when they open the document (task 09's read-only indicator), not on the list. Do not add a badge here; it would be inventing UI the design does not specify, and the place that distinction actually matters (whether the editor accepts input) is task 09.

### 4. Reuse the existing card component

`src/components/documents/document-card.tsx` (Phase 2) already renders title and a metadata line for owned documents ("Edited 2 hours ago"). Extend it to accept an optional `subtitle` prop (`"Shared by Alice"`) rather than building a second, near-identical card component — the two card types differ only in that one line.

### 5. Navigation

Clicking a shared card navigates to `/documents/:id`, exactly like an owned card. The editor page itself (task 09) is what decides whether the result is editable — the dashboard does not need to know the permission beyond what it displays.

---

## Files Created

```
src/app/(dashboard)/documents/page.tsx        modified — Shared with me section
src/components/documents/document-card.tsx    modified — optional subtitle prop
tests/e2e/dashboard-sharing.spec.ts
```

---

## How to Test

### Manual

```
Log in as Bob with no shares       → dashboard shows only "My Documents"
Alice shares a document with Bob   → Bob reloads /documents
                                    → "Shared with me" section appears
                                    → card reads the document title and "Shared by Alice"
Click the card                     → navigates to /documents/<id>
```

### E2E

```
Alice creates and shares a document with Bob
 ↓
Bob logs in
 ↓
/documents shows a "Shared with me" heading
 ↓
The card under it is labelled "Shared by Alice"
 ↓
Clicking it navigates to the document
```

| Case | Expected |
|---|---|
| No shares | "Shared with me" heading absent entirely |
| One share | Heading and one card present |
| Multiple shares from different owners | Each card shows its own owner's name correctly, not the last owner's name applied to all |
| Card click | Navigates to `/documents/:id` |

---

## Acceptance Criteria

- [ ] "Shared with me" renders only when the `shared` array is non-empty
- [ ] Each card shows the document title and "Shared by `<owner name>`"
- [ ] No permission badge is added to the dashboard card — that distinction is deferred to the editor (task 09)
- [ ] `document-card.tsx` is extended with an optional subtitle rather than duplicated into a second component
- [ ] Cards in this section link to the same `/documents/:id` route as owned cards
- [ ] The page remains a server component with one data fetch, not a client-side fetch waterfall
- [ ] E2E test confirms the section appears only after a share exists
- [ ] `npm run build`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not render an empty "Shared with me" section with placeholder copy.** `docs/epics/phase 1 - foundation/11-dashboard-shell.md` already established the reasoning against noise for a feature not yet in use — the same logic applies now that the feature exists but a given user has no shares.

**Do not add a permission badge to the card just because the API returns `permission`.** Having the field available is not the same as the design calling for it to be displayed here; `docs/design.md` §9.1's mock does not include one, and the meaningful place to show read-only status is where it has consequences — the editor itself.

**Do not duplicate `document-card.tsx` into `shared-document-card.tsx`.** The two are one component with one optional prop apart; a second component would drift the first time someone updates card styling in only one place.

**Do not fetch the share list (`GET .../shares`) to populate this section.** That endpoint is owner-only (task 04) and would `403` for every recipient. This section is built entirely from `GET /api/documents`'s `shared` array (task 06), which is scoped to "documents shared *with me*," a different query.

---

## References

- `docs/design.md` §9.1 — the dashboard mock this section implements
- `docs/design.md` §13.3 — E2E Flow 2's "Bob sees it under 'Shared with me'" step
- `docs/epics/phase 1 - foundation/11-dashboard-shell.md` — why this section was deliberately deferred, and the noise argument this task now resolves
- Task 06 — the `shared` array this section renders
- Task 09 — where the `VIEW`/`EDIT` distinction actually surfaces to the user
