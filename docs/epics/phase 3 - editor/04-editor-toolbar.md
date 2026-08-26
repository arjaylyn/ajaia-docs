# Task 04 — The Toolbar

**Phase:** 3 — Editor
**Depends on:** 03
**Blocks:** 05, 09

---

## Objective

Build `src/components/editor/editor-toolbar.tsx` — a fixed command bar for bold, italic, underline, H1/H2, and both list types, each reflecting the current selection's active state and disabling itself when the command cannot be applied.

---

## Context

`docs/design.md` §9.2 mocks a single-row toolbar (`B I U | H1 H2 | • 1. | ↶ ↷ | Upload`); this task builds every group except undo/redo (task 05) and Upload (Phase 5). Active-state reflection is not cosmetic — a toolbar that always looks the same regardless of cursor position teaches the user nothing about what they are about to type, a well-known failure mode of rich-text toolbars wired to commands without also being wired to `editor.isActive()`.

The risk this guards against is a toolbar that issues a command Tiptap will silently refuse. Toggling a bullet list while the selection spans a heading, for instance, is not always a legal transaction; a button with no disabled state gives no feedback when nothing happens.

---

## Implementation

### 1. Command table — `src/components/editor/editor-menu.tsx`

Centralize the toolbar's commands as data rather than duplicating `onClick`/`isActive`/`canExecute` per button:

```ts
export const toolbarGroups: ToolbarGroup[] = [
  { commands: [
      { label: "Bold", command: (e) => e.chain().focus().toggleBold().run(), isActive: (e) => e.isActive("bold"), canExecute: (e) => e.can().toggleBold() },
      { label: "Italic", command: (e) => e.chain().focus().toggleItalic().run(), isActive: (e) => e.isActive("italic"), canExecute: (e) => e.can().toggleItalic() },
      { label: "Underline", command: (e) => e.chain().focus().toggleUnderline().run(), isActive: (e) => e.isActive("underline"), canExecute: (e) => e.can().toggleUnderline() },
  ]},
  { commands: [
      { label: "H1", command: (e) => e.chain().focus().toggleHeading({ level: 1 }).run(), isActive: (e) => e.isActive("heading", { level: 1 }), canExecute: (e) => e.can().toggleHeading({ level: 1 }) },
      { label: "H2", command: (e) => e.chain().focus().toggleHeading({ level: 2 }).run(), isActive: (e) => e.isActive("heading", { level: 2 }), canExecute: (e) => e.can().toggleHeading({ level: 2 }) },
  ]},
  { commands: [
      { label: "Bullet list", command: (e) => e.chain().focus().toggleBulletList().run(), isActive: (e) => e.isActive("bulletList"), canExecute: (e) => e.can().toggleBulletList() },
      { label: "Numbered list", command: (e) => e.chain().focus().toggleOrderedList().run(), isActive: (e) => e.isActive("orderedList"), canExecute: (e) => e.can().toggleOrderedList() },
  ]},
];
```

Undo/redo (task 05) is a fourth group, added there rather than here, so this file's diff in task 05 is purely additive.

### 2. `src/components/editor/editor-toolbar.tsx`

```tsx
"use client";
export function EditorToolbar({ editor }: { editor: Editor }) {
  const [, forceRender] = useReducer((c) => c + 1, 0);
  useEffect(() => {
    editor.on("selectionUpdate", forceRender);
    editor.on("transaction", forceRender);
    return () => {
      editor.off("selectionUpdate", forceRender);
      editor.off("transaction", forceRender);
    };
  }, [editor]);

  return (
    <div className="editor-toolbar" role="toolbar" aria-label="Formatting">
      {toolbarGroups.map((group, i) => (
        <div className="editor-toolbar__group" key={i}>
          {group.commands.map((c) => (
            <button
              key={c.label}
              type="button"
              aria-pressed={c.isActive(editor)}
              disabled={!editor.isEditable || !c.canExecute(editor)}
              onClick={() => c.command(editor)}
            >
              {c.label}
            </button>
          ))}
        </div>
      ))}
    </div>
  );
}
```

### 3. Why the toolbar force-renders on `transaction`, not on React state

Tiptap's `Editor` instance is mutable and lives outside React's render cycle — `isActive()`/`can()` read live ProseMirror state, not a React-tracked value. Subscribing to `editor.on("transaction", ...)` and forcing a re-render is the documented Tiptap pattern for keeping a toolbar in sync; mirroring editor state into `useState` would still require the same subscription, with an extra layer of indirection.

### 4. Disabled, not hidden

Per `docs/design.md` §9.3, a control that cannot currently act should read as disabled rather than disappear — a toolbar whose buttons come and go retrains the user's spatial memory on every selection change.

---

## Files Created

```
src/components/editor/editor-toolbar.tsx
src/components/editor/editor-menu.tsx
tests/unit/editor-toolbar.test.tsx
```

---

## How to Test

### Manual

```
Select bold text          → Bold button shows pressed state
Place cursor in H1         → H1 button shows pressed state, H2 does not
Select text inside a list  → toggling the other list type converts it
Click a disabled button    → nothing happens, no console error
```

### Component tests

| Case | Expected |
|---|---|
| Cursor in bold text | Bold button `aria-pressed="true"` |
| Cursor in plain text | All mark buttons `aria-pressed="false"` |
| Click Bold | Selection becomes bold; button flips active |
| Cursor in H1 | H1 active, H2 inactive |
| `editable={false}` editor | Every button `disabled` |
| Click a button while `canExecute` is false | `onClick` handler does not run (button is `disabled`) |

---

## Acceptance Criteria

- [ ] Every command in `docs/design.md` §9.2's toolbar row (except undo/redo and Upload) has a working button
- [ ] Each button's active state reflects `editor.isActive()` for the current selection
- [ ] Each button is `disabled` when `editor.can()` reports the command is not applicable, or when the editor is not editable
- [ ] The toolbar re-renders on selection and content changes without a full component remount
- [ ] `toolbarGroups` is data, not per-button duplicated JSX logic
- [ ] `role="toolbar"` and `aria-pressed` are present for accessibility
- [ ] `npm run test`, `npm run typecheck`, and `npm run lint` pass

---

## Pitfalls

**Do not wire buttons to commands without also wiring `isActive`/`canExecute`.** A toolbar that always looks the same regardless of selection actively misinforms the user about what will happen next.

**Do not use React state to track editor state.** `editor.isActive()`/`can()` must be called live against the current ProseMirror state on every render; caching them in `useState` reintroduces the exact staleness problem the `transaction` subscription exists to prevent.

**Do not hide buttons instead of disabling them.** Per `docs/design.md` §9.3, controls should communicate unavailability, not vanish.

**Do not forget to unsubscribe in the `useEffect` cleanup.** `document-editor.tsx` may remount (route change, key change); a leaked `transaction` listener on a destroyed editor throws on the next keystroke of a *different* document.

---

## References

- `docs/design.md` §9.2 — the toolbar row and its exact command set
- `docs/design.md` §9.3 — disabled vs. hidden control states
- Task 03 — provides the `editor` instance this component subscribes to
- Task 05 — adds the undo/redo group to `toolbarGroups`
- Task 09 — the `editable=false` disabled-toolbar case
