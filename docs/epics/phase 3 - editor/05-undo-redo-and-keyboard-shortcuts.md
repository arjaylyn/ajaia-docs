# Task 05 — Undo/Redo and Keyboard Shortcuts

**Phase:** 3 — Editor
**Depends on:** 04
**Blocks:** 10

---

## Objective

Add the undo/redo toolbar group to `editor-menu.tsx`/`editor-toolbar.tsx`, and verify the keyboard shortcuts Tiptap's `StarterKit` wires by default do not conflict with the browser or the surrounding page.

---

## Context

`docs/design.md` §9.2's toolbar mockup shows `↶ ↷` as its own group, separate from the formatting marks — this task closes that gap and is the last purely-editor-surface task before the phase turns to save timing (tasks 06–08). `StarterKit`'s bundled `history` extension already implements undo/redo and binds `Mod-z`/`Mod-y`/`Mod-Shift-z`; the work here is exposing that as toolbar buttons with correct disabled state, and confirming the shortcuts a reviewer will reflexively try actually reach the editor rather than the browser's own undo or a competing global shortcut.

The risk this guards against is a false sense of completeness: undo/redo "working" via keyboard is easy to eyeball once and move on, but the disabled state at the boundaries of the history stack — nothing left to undo, nothing yet to redo — is exactly the edge case that gets skipped without a deliberate check.

---

## Implementation

### 1. Add the group — `src/components/editor/editor-menu.tsx`

```ts
{ commands: [
    { label: "Undo", command: (e) => e.chain().focus().undo().run(), isActive: () => false, canExecute: (e) => e.can().undo() },
    { label: "Redo", command: (e) => e.chain().focus().redo().run(), isActive: () => false, canExecute: (e) => e.can().redo() },
]},
```

Undo/redo have no "active" state — a command either can run or cannot — so `isActive` is a constant `false` rather than a special case threaded through `editor-toolbar.tsx`. This keeps task 04's rendering loop unchanged; the only new behavior is the `canExecute` gate already built to disable any button.

### 2. Confirm default keymap coverage

`StarterKit`'s `history` extension binds:

```
Mod-z        → undo
Mod-y        → redo   (Windows/Linux convention)
Mod-Shift-z  → redo   (Mac convention)
```

No additional keymap wiring is needed in application code — verify this by testing both shortcuts land inside `EditorContent`, not by re-registering them. Re-binding shortcuts Tiptap already owns is a common source of double-firing bugs (browser default + Tiptap handler both acting on the same keystroke).

### 3. Confirm no shortcut collisions with the page shell

The dashboard shell (Phase 1) and this editor now share a page. Manually check that:

- `Mod-z`/`Mod-Shift-z` do not trigger a browser- or OS-level shortcut while focus is inside `EditorContent`
- `Mod-b`/`Mod-i`/`Mod-u` (bold/italic/underline defaults) do not conflict with any global keyboard handler the dashboard shell registers

If a conflict exists, resolve it by scoping the shell's handler to exclude focus within `.document-editor__content`, not by disabling Tiptap's keymap.

### 4. Toolbar-triggered undo/redo must also refocus the editor

`.chain().focus().undo().run()` — the `.focus()` call matters because clicking a toolbar button moves DOM focus to the `<button>`; without refocusing, the very next keystroke after clicking Undo would land nowhere, and a reviewer's next character would be silently dropped rather than typed into the document.

---

## Files Created

```
src/components/editor/editor-menu.tsx     modified — undo/redo group
tests/unit/editor-toolbar.test.tsx        modified — undo/redo cases
```

---

## How to Test

### Manual

```
Type text                                 → Undo button becomes enabled
Click Undo repeatedly                      → text reverts to empty; Undo disables at the start of history
Click Redo repeatedly                      → text is restored; Redo disables once caught up
Press Cmd/Ctrl+Z with cursor in editor      → same effect as clicking Undo
Press Cmd+Shift+Z (Mac) / Ctrl+Y (Windows)  → same effect as clicking Redo
Click Undo, then type immediately           → new keystroke appears in the document, not dropped
```

### Component tests

| Case | Expected |
|---|---|
| Fresh editor, no edits | Undo and Redo both disabled |
| After one edit | Undo enabled, Redo disabled |
| Undo once | Redo becomes enabled |
| Undo to the start of history | Undo becomes disabled |
| `Mod-z` keydown inside `EditorContent` | Content reverts, equivalent to the Undo button |
| Click Undo button, then type | Typed character appears in the document |

---

## Acceptance Criteria

- [ ] Undo and Redo render as their own toolbar group per `docs/design.md` §9.2
- [ ] Both buttons disable correctly at the boundaries of the history stack
- [ ] `Mod-z`, `Mod-y`, and `Mod-Shift-z` all work with focus inside the editor
- [ ] No application code re-registers a keymap `history` already owns
- [ ] No keyboard shortcut used by the editor is intercepted by the dashboard shell
- [ ] Clicking Undo/Redo refocuses the editor so the next keystroke is not dropped
- [ ] `npm run test`, `npm run typecheck`, and `npm run lint` pass

---

## Pitfalls

**Do not re-bind `Mod-z`/`Mod-y` in application code.** `StarterKit`'s `history` extension already owns these; a second handler risks double-undoing or racing against Tiptap's own transaction.

**Do not forget `.focus()` in the undo/redo chain.** A toolbar click that leaves DOM focus on the `<button>` silently swallows the reviewer's next keystroke — a subtle, high-annoyance bug precisely because it only appears after using the toolbar, not the keyboard.

**Do not assume keyboard shortcuts "just work" without checking the surrounding shell.** A global shortcut registered anywhere in the dashboard layout can intercept a keystroke before it reaches the editor's `contentEditable` region.

---

## References

- `docs/design.md` §9.2 — undo/redo as a toolbar group
- Task 01 — `history` is enabled implicitly via `StarterKit`
- Task 04 — the toolbar rendering loop and disabled-state pattern this task reuses
- Task 10 — component tests extended here are exercised again in the E2E formatting flow
