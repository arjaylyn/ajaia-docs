# Task 06 — UI States Audit

**Phase:** 6 — Quality
**Depends on:** 05
**Blocks:** 07, 08

---

## Objective

Verify that every data-backed view — document list, editor, share dialog, import — implements all four required states (loading, empty, error, loaded) per `docs/design.md` §9.3, and that optimistic updates roll back correctly on failure.

---

## Context

`docs/design.md` §9.3 requires "every data-backed view" to handle loading, empty, error, and loaded explicitly, and specifies that a read-only (shared `VIEW`) document must render with the toolbar disabled and a clear "View only" indicator rather than silently failing saves. Phase 1 task 11 implemented only the empty state for the documents page — correctly, since nothing else existed yet — and explicitly deferred "loaded" to Phase 2 in its own states table. No later phase task was scoped to close that table out for the views Phases 2–5 subsequently built. This task is that closure. It also covers a state `docs/design.md` doesn't name explicitly but §10 implies: auto-save can fail after the user has already seen their keystroke rendered, so the save-status indicator ("Saving… → Saved ✓") needs a genuine failure state with retry, not just the two states shown in the mockup.

---

## Implementation

### 1. Document list — `src/components/documents/document-list.tsx`, `src/app/(dashboard)/documents/page.tsx`
Verify: loading (skeleton or spinner while the initial fetch resolves), empty (Phase 1's existing copy, now correctly gated on an actual zero-result query rather than always rendering), error (a failed fetch renders a retry affordance, not a blank list), loaded (both owned and shared sections render per `docs/design.md` §9.1).

### 2. Editor — `src/components/editor/document-editor.tsx`
Verify: loading while the document `GET` resolves, error if the fetch 403s or 404s (a distinct message for each, not a generic failure), loaded with content rendered, and the auto-save status cycle `Saving… → Saved ✓ → Save failed, retry` per `docs/design.md` §10 — the failure branch is the gap most likely to be missing, since the happy path is what gets exercised during normal development.

### 3. Read-only rendering — `src/components/editor/document-editor.tsx`, `editor-toolbar.tsx`
Confirm a `permission: "VIEW"` document (`docs/api-design.md` §2.3) disables every toolbar control and shows the "View only" indicator `docs/design.md` §9.3 requires, rather than allowing edits that will `403` on save.

### 4. Share dialog — `src/components/documents/share-dialog.tsx`
Verify: loading while the current share list fetches, empty ("No one else has access yet"), error on a failed grant/revoke (surfacing the specific message from task 05's error contract — distinguishing "unknown email" from "already shared"), loaded showing the current grants.

### 5. Optimistic update rollback — `src/components/documents/share-dialog.tsx`, and any other view that updates UI before the server confirms
If sharing or revoking is implemented optimistically (list updates immediately, request fires in the background), verify a failed request reverts the list to its prior state and surfaces the error. An optimistic UI that doesn't roll back on failure silently lies to the owner about who has access — a correctness problem, not just a UX one, given `docs/security.md` §3's emphasis on access being derived from actual database state.

### 6. Import — `src/components/upload/file-upload.tsx`
Verify: loading during upload/parse, error per `docs/file-storage.md` §7's message table (size, type, encoding, empty-content), and the redirect-on-success path (loaded is implicitly "you're now in the editor," covered by step 2's editor states).

---

## Files Created

```
src/components/documents/document-list.tsx    modified — loading/error states
src/components/editor/document-editor.tsx     modified — save-failed state, VIEW-only rendering
src/components/editor/editor-toolbar.tsx      modified — disabled state for VIEW permission
src/components/documents/share-dialog.tsx     modified — all four states, rollback on failure
src/components/upload/file-upload.tsx         modified — error state per file-storage.md §7
tests/e2e/ui-states.spec.ts
```

---

## How to Test

### Manual

```
Open a document as a shared VIEW user  -> toolbar disabled, "View only" shown
Disconnect network, edit                -> auto-save shows "Save failed" with retry
Reconnect, click retry                  -> "Saved ✓"
Open share dialog on a document with no shares -> empty-state copy
Share with an unknown email while network is throttled -> optimistic entry
  appears, then reverts and shows the 404 error when the request resolves
```

| View | Loading | Empty | Error | Loaded |
|---|---|---|---|---|
| Document list | Skeleton | "No documents yet" | Retry affordance | Owned + shared sections |
| Editor | Spinner | n/a — documents always have content | 403 vs 404 distinct messages | Content rendered, editable per permission |
| Share dialog | Spinner | "No one else has access yet" | Inline message on failed grant/revoke | Current grants listed |
| Import | Progress indicator | n/a | Message per `docs/file-storage.md` §7 table | Redirects to editor |

---

## Acceptance Criteria

- [ ] Every view in the table above renders all applicable states
- [ ] A `VIEW`-permission document disables the toolbar and shows a "View only" indicator
- [ ] Auto-save has a distinct failure state with a retry affordance, not just Saving/Saved
- [ ] A failed optimistic share or revoke rolls the UI back to the pre-request state
- [ ] Import surfaces the specific `docs/file-storage.md` §7 message for each failure mode, not a generic error
- [ ] `tests/e2e/ui-states.spec.ts` exercises the loading, error, and rollback cases, not just the happy path already covered by `docs/testing-strategy.md`'s Flow 1/2
- [ ] `npm run test`, `typecheck`, `lint`, and `build` all pass

---

## Pitfalls

**Do not treat "loaded" as the default state that needs no test.** It's the state every developer sees constantly during manual testing, which is exactly why the other three are the ones that regress silently.

**Do not let a VIEW user's toolbar merely be styled as disabled while the underlying commands still fire.** The control must actually be inert — a CSS-only disable that still dispatches on click relies on the server's `403` as the only real protection, which is correct but should not be the *only* layer given `docs/design.md` §9.3 promises a functional read-only editor, not just an eventually-rejected one.

**Do not implement optimistic updates without a rollback path.** An optimistic UI that never reverts on failure is worse than a non-optimistic one — it shows the owner a share list that doesn't match reality.

**Do not reuse the same generic error message across different failure reasons in the share dialog.** "Unknown email," "already shared," and "self-share" are three different, actionable messages per `docs/api-design.md` §3.2's behavioral rules table — collapsing them into one loses the information task 05 worked to preserve.

---

## References

- `docs/design.md` §9.1, §9.3, §10 — dashboard layout, required states, auto-save status cycle
- `docs/api-design.md` §2.3, §3.2 — the `permission` field for read-only rendering; share behavioral rules
- `docs/file-storage.md` §7 — import error messages
- `docs/security.md` §3.6 — client-side permission is UI only, server re-checks independently
- Phase 1 task 11 — the original states table this task completes
