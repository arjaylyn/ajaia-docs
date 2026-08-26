# Task 09 — VIEW-Permission Read-Only Enforcement

**Phase:** 4 — Sharing
**Depends on:** 02
**Blocks:** 10

---

## Objective

Prove and, if needed, harden that a `VIEW` share cannot write to a document via any path, and wire the editor to render read-only with a visible "View only" indicator for that user.

---

## Context

Before this phase, a `VIEW` share could never be granted — task 07 is the first UI that can create one. This task is where the distinction Phase 3 built the editor without needing to consider becomes real for the first time.

The critical framing, stated in `docs/security.md` §3.6: **client-side permission is UI only.** `GET /api/documents/:id` returns a `permission` field so the editor knows whether to render editable, but "the server re-checks independently on every write, so tampering with the client value yields a `403` rather than an unauthorized edit." This task's server-side half is therefore mostly verification, not new logic — `canEdit` (task 02) already denies `VIEW`, and `PATCH /api/documents/:id` (Phase 2/3) already calls it. What this task adds is the integration test that proves the two are wired together correctly for a share that, until now, could never exist, plus the editor UI that makes the restriction legible rather than a silent, confusing failure.

`docs/product-scope.md` P1 lists "VIEW vs EDIT UI treatment" separately from the underlying enum, which has existed since Phase 1's schema: "the enum exists in the schema from day one; only the read-only rendering is deferred." This task is that deferred rendering, now brought forward because Phase 4 is the first point a `VIEW` share can exist to render.

---

## Implementation

### 1. Server-side — verify, do not newly build

Confirm `document.service.ts`'s update path (Phase 2/3) is:

```
updateDocument(userId, documentId, patch)
   ↓
document = document.repository.findById(documentId)
   ↓
not found?           → 404
   ↓
canEdit(user, document, shares)?   NO → 403
   ↓
apply patch
```

If a `VIEW` share currently passes this check, that is a Phase 2/3 regression relative to `docs/design.md` §5.3 — fix it here, since this is the first task with a way to test it end to end (there was no `VIEW` share obtainable before task 07 existed).

### 2. Integration test — the case that could not exist until now

```
Alice owns a document
 ↓
Alice shares it with Bob at VIEW
 ↓
Bob calls PATCH /api/documents/:id
 ↓
403
```

This is the direct proof of `docs/design.md` §5.3's "Shared VIEW: Update content/title → 403" cell, exercised through the real HTTP path rather than only the unit-level predicate (task 02 already proved the predicate in isolation; this proves the route actually calls it for a real `VIEW` grant).

### 3. Editor — read-only rendering

`src/components/editor/document-editor.tsx` (Phase 3, modified) already receives the document's `permission` from the page's `GET /api/documents/:id` call. Extend it:

```
permission === "VIEW"
   ↓
Tiptap editor initialized with editable: false
   ↓
toolbar buttons disabled (or hidden — pick one, apply consistently)
   ↓
"View only" indicator rendered in the header
```

Per `docs/design.md` §9.3: "A read-only (shared VIEW) document renders with the toolbar disabled and a clear 'View only' indicator rather than silently failing saves." The emphasis matters — the failure mode being designed against is a `VIEW` user typing, believing they are editing, and later discovering nothing saved. Setting `editable: false` at the Tiptap level prevents the keystroke from ever being accepted, so there is no save to fail silently in the first place.

### 4. Auto-save must not fire for a read-only document

The debounced save controller (`docs/design.md` §10, Phase 3) triggers on editor change events. With `editable: false`, Tiptap does not emit content-change events from user input, so the normal case requires no special-casing. Still, add an explicit guard against calling the save controller at all when `permission === "VIEW"` — defense against a future editor-config change that makes `editable: false` less than airtight, and it avoids ever sending a `PATCH` that both sides already know will be rejected.

### 5. What this task does not do

It does not add a "request edit access" flow, a comment mode, or any other `VIEW`-specific feature beyond read-only rendering. `docs/product-scope.md` scopes `VIEW` as P1 exactly to this: the distinction exists and is enforced, nothing more.

---

## Files Created

```
src/components/editor/document-editor.tsx   modified — editable: false, save guard for VIEW
src/components/editor/editor-toolbar.tsx    modified — disabled state for VIEW
tests/integration/view-permission.test.ts
tests/e2e/view-only.spec.ts
```

---

## How to Test

### Manual

```
Alice shares a document with Bob at VIEW
 ↓
Bob opens the document
 ↓
Toolbar is disabled, "View only" indicator visible
 ↓
Bob clicks into the content area and types
 ↓
Nothing is inserted
```

```bash
# Direct API attempt, bypassing the UI entirely
curl -i -X PATCH http://localhost:3000/api/documents/<doc-id> \
  -H "Content-Type: application/json" \
  -H "Cookie: <bob-view-session-cookie>" \
  -d '{"title":"Hacked title"}'
# must be 403, regardless of what the client UI would have allowed
```

### Integration tests

| Case | Expected |
|---|---|
| `VIEW` share, `PATCH` title | `403` |
| `VIEW` share, `PATCH` content | `403` |
| `VIEW` share, `GET` | `200` — read access is unaffected |
| `EDIT` share, `PATCH` | `200` — confirms the denial is specific to `VIEW`, not a regression that blocks all shares |
| Owner, `PATCH` | `200` |

### E2E

| Case | Expected |
|---|---|
| `VIEW` share opens the document | Toolbar disabled, "View only" indicator visible |
| Typing in the content area | No characters appear |
| No `PATCH` request is sent while typing is attempted | Confirmed via network assertion in the test |

---

## Acceptance Criteria

- [ ] `PATCH /api/documents/:id` returns `403` for a real `VIEW` share, verified by an integration test created for this task
- [ ] The Tiptap instance is initialized with `editable: false` when `permission === "VIEW"`
- [ ] The toolbar is disabled (or hidden) for `VIEW`
- [ ] A "View only" indicator is visibly rendered, per `docs/design.md` §9.3
- [ ] The auto-save controller does not attempt a `PATCH` at all when `permission === "VIEW"`
- [ ] `EDIT` shares and owners remain fully functional — this task's changes are additive, not a regression
- [ ] E2E test confirms no edit is possible and no save request fires for a `VIEW` session
- [ ] `npm run test`, `typecheck`, `lint`, and `build` pass

---

## Pitfalls

**Do not rely on the client-side `editable: false` as the actual security control.** It is the UX layer only. The server-side `canEdit` check (already covered by task 02's unit tests) is what makes this safe; this task's server-side work is to prove that check is actually reached by a real `VIEW` grant, not to invent a new one.

**Do not let the toolbar merely look disabled while the underlying commands still execute on click.** Disabling must prevent the Tiptap command from running, not just apply a visual style to the button.

**Do not silently drop keystrokes without the "View only" indicator.** `docs/design.md` §9.3 is explicit that silent failure is the wrong behavior — a `VIEW` user needs to understand *why* nothing happens, immediately, not infer it from the absence of a "Saved ✓" indicator.

**Do not build any additional `VIEW`-specific feature (comments, edit requests, etc.).** `docs/product-scope.md` scopes `VIEW` narrowly; expanding it here is scope creep outside this task's objective.

---

## References

- `docs/design.md` §5.3, §9.3 — the permission matrix and the required read-only UI treatment
- `docs/security.md` §3.6 — "client-side permission is UI only"
- `docs/product-scope.md` — VIEW vs EDIT UI treatment scoped as P1, enum present since Phase 1
- `docs/architecture.md` §4.3 — editor state ownership, relevant to why `editable: false` is set at the Tiptap level rather than intercepted after the fact
- Task 02 — `canEdit`, the predicate this task verifies is actually enforced end to end
