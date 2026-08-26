# Task 10 — Inline Title Rename

**Phase:** 2 — Documents
**Depends on:** 06, 09
**Blocks:** 11

---

## Objective

Make the document title on `/documents/:id` editable inline, persisting via the same `PATCH /api/documents/:id` endpoint the content editor already uses.

---

## Context

`docs/api-design.md` §2.4's schema already supports `title` independently of `content` — the `.refine` from task 01 requires at least one field, not both. `docs/design.md` §10 notes "rename shares the same path" in the context of auto-save, but the path itself (`PATCH`, either field alone) is identical for Phase 2's explicit-save model — this task is proof that the endpoint built in task 06 needs no changes to serve a second, independent UI action.

This task also closes the loop on task 07's list: after a rename, the dashboard must show the updated title on the next visit, since `document-list.tsx` renders whatever `documentService.listDocuments` currently returns — no separate cache to invalidate.

---

## Implementation

### 1. `src/components/documents/document-title.tsx`

Client component. Click-to-edit pattern:

```
displayed as text
   ↓ click / focus
becomes a single-line <input>, pre-filled with the current title
   ↓ Enter or blur
commit: PATCH /api/documents/:id { title: newTitle }
   200 → display the new title
   4xx → revert to the last-saved title, show a brief inline error
   ↓ Escape
cancel: revert to the last-saved title, discard the edit, no request sent
```

An empty title is rejected client-side before sending the request, mirroring `createDocumentSchema`'s `min(1)` (task 01) so an obviously-invalid request is never sent — but this is a UX shortcut, not the enforcement point. The server's own `422` on an empty title (via `updateDocumentSchema`) must still be handled gracefully, since a direct API call or a modified client bypasses the client-side check entirely.

`Enter` commits the edit; it must not insert a newline — this is a single-line title field, not the multi-line textarea from task 09.

### 2. `src/app/(dashboard)/documents/[id]/page.tsx` (modified)

Replace the static title text from task 09 with `<DocumentTitle documentId={id} initialTitle={title} />`.

### 3. Request Shape

The `PATCH` sends `{ title: newTitle }` only — `content` is never resent on a rename, keeping the two mutations independent per `docs/api-design.md` §2.4's "either field may be sent alone." Renaming a document must not touch its content, and vice versa.

---

## Files Created

```
src/components/documents/document-title.tsx
src/app/(dashboard)/documents/[id]/page.tsx    modified — renders DocumentTitle instead of static text
```

---

## How to Test

### Manual

```
Open a document as its owner
Click the title, type a new one, press Enter
Reload the page                    → new title persists
Rename, then press Escape mid-edit → previous title unchanged, no request sent
Navigate back to /documents         → the card shows the new title
```

### Additional cases

```bash
# empty title forced past the client check
curl -i -X PATCH http://localhost:3000/api/documents/<id> \
  -H "Content-Type: application/json" -H "Cookie: ajaia_session=<alice>" \
  -d '{"title":""}'
```

| Case | Expected |
|---|---|
| Rename via Enter | Persists; visible after reload |
| Rename via blur | Same as Enter |
| Escape mid-edit | No request sent, title unchanged |
| Empty title, client-side | Rejected before any request is sent |
| Empty title, forced via curl | `422`; UI (if triggered this way) shows an error and reverts |
| Rename by an unrelated user (via curl) | `403` |
| Rename reflected on dashboard | Title updates on next `/documents` visit |

---

## Acceptance Criteria

- [ ] Clicking the title enters edit mode; Enter or blur commits; Escape cancels without a request
- [ ] The `PATCH` request body contains only `title`, never `content`
- [ ] An empty title is rejected client-side, and a `422` from a forced empty request is handled without crashing the page
- [ ] A failed rename reverts the displayed title to the last-saved value
- [ ] Enter does not insert a newline into the title field
- [ ] The renamed title appears on the dashboard list after navigating back to it
- [ ] `npm run build`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not rely on the client-side empty-title check alone.** It improves the common case, but devtools, curl, or a future client bug can bypass it — the component must handle a `422` from the server without breaking.

**Do not resend `content` on a title-only rename.** Sending both fields on every `PATCH` would make renaming quietly dependent on the editor's current in-memory content, coupling two independent actions that `docs/api-design.md` §2.4 deliberately keeps separable.

**Do not allow Enter to insert a newline.** This is a single-line title input, not a textarea; treat Enter as "commit," always.

---

## References

- `docs/api-design.md` §2.4, §7 — `PATCH` contract, the `.refine`, and `title`'s `min(1)`/`max(200)` bounds
- `docs/design.md` §10 — "rename shares the same path" as content updates
- `docs/product-scope.md` §3 — P0 "Rename document: Title editable inline, persisted"
- Task 06 — the endpoint this component calls
- Task 07 — the dashboard list this task's changes must be reflected in
