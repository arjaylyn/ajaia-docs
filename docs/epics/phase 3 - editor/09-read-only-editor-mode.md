# Task 09 — Read-Only Editor Mode

**Phase:** 3 — Editor
**Depends on:** 03, 04
**Blocks:** 10

---

## Objective

Give `document-editor.tsx` and `editor-toolbar.tsx` a real, working `editable={false}` mode — the toolbar fully disabled, the content non-editable, a visible "View only" indicator — as a capability with no wiring to a live permission yet.

---

## Context

`docs/design.md` §9.3 requires that "a read-only (shared VIEW) document renders with the toolbar disabled and a clear 'View only' indicator rather than silently failing saves." Phase 4 is what makes a `VIEW` share actually exist; until then, this task builds the *rendering mode* so Phase 4's job is limited to computing the right boolean and passing it in — it should not need to touch the editor or toolbar internals at all.

The risk this guards against is deferring read-only support until Phase 4 discovers, mid-implementation, that the editor was never built to support it — turning what should be a one-line permission check into editor surgery under a later phase's time pressure. Building the capability now, exercised only by tests and a manually-toggled prop, keeps Phase 4 additive.

---

## Implementation

### 1. `document-editor.tsx`'s existing `editable` prop

Task 03 already threads `editable` into `useEditor({ editable, ... })` — this task verifies and hardens that path rather than introducing it. Tiptap's `editable: false` makes the ProseMirror view non-editable at the DOM level (`contenteditable="false"`), which is the correct control: it is enforced by the browser's own editing model, not by application code intercepting keystrokes.

### 2. Toolbar fully disabled, not partially

`editor-toolbar.tsx` (task 04) already disables individual buttons via `!editor.isEditable || !c.canExecute(editor)` — confirm `editor.isEditable` (Tiptap's own reflection of the `editable` option) is checked first, so every button disables uniformly the instant `editable={false}`, rather than depending on `canExecute` evaluating consistently across every command.

### 3. "View only" indicator

Add a header badge, rendered in `document-editor.tsx` alongside the title and `SaveStatus` (task 07):

```tsx
{!editor.isEditable && <span className="document-editor__readonly-badge">View only</span>}
```

### 4. Auto-save must not attempt to run in read-only mode

`use-autosave.ts`'s `update` listener (task 06) fires on any transaction — but a non-editable editor cannot produce local edits in the first place, so no additional guard is strictly required there. Add one defensively regardless: a future extension or a programmatic `editor.commands.setContent()` call should not trigger a save attempt against a document the current view cannot legally write to.

```ts
useEffect(() => {
  if (!editor || !editor.isEditable) return;
  const onUpdate = () => scheduleContentSave(editor.getJSON());
  editor.on("update", onUpdate);
  return () => editor.off("update", onUpdate);
}, [editor, scheduleContentSave]);
```

### 5. No server enforcement changes here

This task is entirely a rendering-mode capability. The server-side check that actually prevents a `VIEW` user from writing — `canEdit()` in `lib/permissions.ts`, applied in `document.service.ts` — is Phase 4 work per `docs/security.md` §3.4. A client that somehow ignored `editable` and sent a `PATCH` anyway must still receive `403` once Phase 4 exists; this task neither weakens nor duplicates that boundary, it only makes the honest path (a genuinely non-editable view) available.

```
TODO(Phase 4): wire editable={document.permission !== "VIEW"} in [id]/page.tsx
using the real `permission` field from GET /api/documents/:id (api-design.md §2.3).
```

Leave this `TODO` at the call site in `[id]/page.tsx` referencing Phase 4 explicitly.

### 6. Test with a mocked permission, not a real share

Because `DocumentShare` and VIEW-permission resolution do not exist until Phase 4, this task's tests pass `editable={false}` directly as a prop rather than attempting to construct a real VIEW scenario — the capability under test is the rendering mode, not the authorization decision.

---

## Files Created

```
src/components/editor/document-editor.tsx      modified — "View only" badge, guarded autosave listener
src/app/(dashboard)/documents/[id]/page.tsx     modified — TODO(Phase 4) left at the editable expression
tests/unit/document-editor.test.tsx             modified — read-only mode cases
```

---

## How to Test

### Manual

```
Render <DocumentEditor editable={false} .../> via a temporary hardcoded prop
  → content is not editable (clicking/typing does nothing)
  → every toolbar button is disabled
  → "View only" badge renders in the header
  → no PATCH requests fire regardless of interaction
```

### Component tests

| Case | Expected |
|---|---|
| `editable={false}` | `EditorContent`'s DOM node has `contenteditable="false"` |
| `editable={false}` | Every toolbar button is `disabled` |
| `editable={false}` | "View only" badge renders |
| `editable={true}` | No badge renders |
| `editable={false}`, programmatic `setContent()` call | No `PATCH` request fires |
| `editable={true}` (regression) | All task 03–08 behavior still works |

---

## Acceptance Criteria

- [ ] `editable={false}` renders a genuinely non-editable ProseMirror view (`contenteditable="false"`)
- [ ] Every toolbar button disables uniformly when `editable={false}`
- [ ] A "View only" badge renders in the header when not editable, and never when editable
- [ ] No auto-save request can fire while the editor is not editable
- [ ] A `TODO(Phase 4)` marks the exact call site where `editable` will be wired to the real permission
- [ ] No changes are made to `lib/permissions.ts` or `document.service.ts`'s access checks in this task
- [ ] `npm run test`, `npm run typecheck`, and `npm run lint` pass

---

## Pitfalls

**Do not wire this to a real permission check yet.** `DocumentShare` and VIEW resolution belong to Phase 4; wiring it early with only `OWNER` ever in play would produce untested code paths that Phase 4 has no reason to revisit, and might not.

**Do not treat client-side `editable={false}` as a security control.** It is a rendering convenience; a tampered or outdated client must still be rejected server-side, per `docs/security.md` §3.6 — this task changes nothing about that boundary.

**Do not disable buttons by CSS/visual styling alone.** Use the actual `disabled` attribute so assistive technology and click handlers agree with what the UI shows.

**Do not skip the defensive autosave guard because "a read-only editor can't be edited anyway."** Programmatic content changes should not be able to trigger a save the server would reject anyway — failing locally and silently is better than a guaranteed round-trip `403`.

---

## References

- `docs/design.md` §9.3 — required read-only treatment: disabled toolbar, "View only" indicator
- `docs/security.md` §3.4, §3.6 — VIEW cannot write; client-side permission is UI only
- Task 03 — the `editable` prop this task hardens
- Task 04 — the toolbar disabled-state logic this task verifies
- Task 06 — the autosave listener this task guards
- Phase 4 — owns wiring `editable` to the real `permission` value
