# Task 08 — Accessibility and Responsive Pass

**Phase:** 6 — Quality
**Depends on:** 06
**Blocks:** —

---

## Objective

Make the toolbar and share dialog fully keyboard-operable with correct focus management, add labels sufficient for screen readers, verify adequate contrast, and implement the P1 mobile layout — as a practical baseline, not a formal audit.

---

## Context

`docs/product-scope.md` §7 states plainly that the project is "not accessibility-audited... semantic HTML and keyboard operation in the editor, but no formal WCAG conformance claim." This task does not change that boundary — it delivers the "semantic HTML and keyboard operation" half of that sentence for real, since up to this point the editor and share dialog have only ever been exercised with a mouse. `docs/product-scope.md` §3's P1 table lists "Improved mobile layout" as deferred with the reasoning "Reviewers will use a desktop browser" — true for grading, but the responsive pass is cheap relative to everything else in this phase and closes a named, tracked P1 item, so it is included here rather than left indefinitely deferred.

---

## Implementation

### 1. Toolbar keyboard operability — `src/components/editor/editor-toolbar.tsx`
Every button (bold, italic, underline, H1, H2, bullet list, ordered list, undo, redo) must be a real `<button>` (not a `<div onClick>`), reachable by `Tab`, and activatable by `Enter`/`Space`. Add `aria-pressed` reflecting each mark/node's active state so a screen reader announces "Bold, pressed" rather than presenting an unlabeled toggle.

### 2. Toolbar labels — `src/components/editor/editor-toolbar.tsx`
Icon-only buttons need an `aria-label` (e.g. `aria-label="Bold"`) since there is no visible text label to fall back on; verify against the toolbar layout in `docs/design.md` §9.2.

### 3. Share dialog focus management — `src/components/documents/share-dialog.tsx`
On open, focus moves to the first interactive element (the email input); `Escape` closes the dialog; `Tab` cycles only within the dialog while open (a focus trap) rather than leaking to the page behind it; on close, focus returns to the control that opened it (the "Share" button). This is the most commonly broken accessibility pattern in custom dialogs, and `docs/design.md`'s mockups don't show it because it's a behavior, not a visual.

### 4. Share dialog labels — `src/components/documents/share-dialog.tsx`
The email input and permission selector need associated `<label>` elements (or `aria-label`), and the dialog itself needs `role="dialog"` and `aria-modal="true"` with `aria-labelledby` pointing at its heading.

### 5. Contrast check — `src/app/globals.css` or the Tailwind config
Check the "View only" indicator, disabled toolbar state, and any status text (Saving…/Saved ✓/error red) against WCAG AA's 4.5:1 text-contrast ratio using a contrast checker tool; adjust colors that fail. This is a practical check against a known numeric threshold, not a formal audit.

### 6. Mobile layout — `src/app/(dashboard)/layout.tsx`, `document-list.tsx`, `header.tsx`, `editor-toolbar.tsx`
Below a defined breakpoint (match Tailwind's `sm`/`md`), the document grid collapses to a single column, the header's user menu collapses to an icon, and the toolbar wraps or scrolls horizontally rather than overflowing the viewport. Verify the login page (already simple) and the share dialog remain usable at 375px width.

---

## Files Created

```
src/components/editor/editor-toolbar.tsx        modified — button semantics, aria-pressed, labels
src/components/documents/share-dialog.tsx       modified — focus trap, dialog roles, labels
src/app/(dashboard)/layout.tsx                  modified — responsive header
src/components/documents/document-list.tsx      modified — responsive grid
src/components/ui/header.tsx                    modified — responsive collapse
tests/e2e/accessibility.spec.ts
```

---

## How to Test

### Manual

```
Tab through the editor toolbar with no mouse -> every control reachable and
  operable via Enter/Space, active states announced
Open the share dialog with keyboard only (Enter on the Share button) ->
  focus lands in the email field; Tab cycles within the dialog; Escape closes
  and returns focus to the Share button
Resize the browser to 375px width -> document grid single-column, toolbar
  usable, share dialog fits without horizontal scroll
Run a contrast checker against the "View only" badge and error-red status text
```

| Check | Expected |
|---|---|
| Toolbar buttons | Real `<button>`, reachable by `Tab`, `aria-label` present, `aria-pressed` reflects state |
| Share dialog open | Focus moves to first field |
| Share dialog `Tab` | Cycles only within the dialog |
| Share dialog `Escape` | Closes, returns focus to trigger |
| "View only" badge / error text | ≥ 4.5:1 contrast ratio |
| Viewport at 375px | No horizontal overflow; document grid is single-column |
| Login page at 375px | Usable, unchanged from desktop in substance |

---

## Acceptance Criteria

- [ ] Every toolbar control is keyboard-reachable and operable, with `aria-label` and `aria-pressed` where applicable
- [ ] The share dialog traps focus, supports `Escape` to close, and returns focus to its trigger on close
- [ ] The share dialog and its inputs have correct `role`, `aria-modal`, and label associations
- [ ] Status and indicator text meets a 4.5:1 contrast ratio
- [ ] The dashboard, document list, and editor toolbar are usable at a 375px viewport width with no horizontal overflow
- [ ] `tests/e2e/accessibility.spec.ts` covers keyboard navigation of the toolbar and the share dialog's focus trap
- [ ] `npm run test`, `npm run test:e2e`, `typecheck`, `lint`, and `build` all pass

---

## Pitfalls

**Do not claim WCAG conformance anywhere in the codebase or docs.** `docs/product-scope.md` §7 deliberately does not make that claim; this task delivers real, verifiable improvements, not a certification the project explicitly disclaims.

**Do not build a custom focus trap from scratch if the project already depends on a headless UI/dialog primitive.** Reimplementing focus trapping is a common source of new bugs (e.g. trapping focus but breaking `Escape`); use an existing accessible primitive if one is already in the dependency tree, and only hand-roll it if none is.

**Do not rely on color alone to convey the "View only" state.** Pair it with text and/or an icon, since color-only indicators fail for colorblind users regardless of contrast ratio.

**Do not test the mobile layout only in a resized desktop browser window.** Resizing approximates viewport width but not touch-target sizing or the mobile browser's UI chrome; spot-check on an actual device or emulator if one is available.

---

## References

- `docs/product-scope.md` §3, §7 — the P1 mobile layout item and the explicit no-formal-audit boundary
- `docs/design.md` §9.2 — the toolbar layout this task makes operable
- `docs/security.md` §3.6 — the "View only" indicator's role is UI-only, reinforcing why it must be genuinely perceivable, not just present in markup
- Task 06 — UI states audit, which this task's dialog and toolbar work builds directly on top of
