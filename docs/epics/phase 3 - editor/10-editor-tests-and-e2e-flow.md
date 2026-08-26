# Task 10 — Editor Component Tests and the E2E Formatting-Persistence Flow

**Phase:** 3 — Editor
**Depends on:** 05, 07, 08, 09
**Blocks:** —

---

## Objective

Close out the phase's test coverage: consolidate the editor/toolbar/hook tests written across tasks 03–09, and add the Playwright flow from `docs/testing-strategy.md` §5.1 — format content, reload, and verify it survives exactly.

---

## Context

Every prior task in this phase added its own narrow unit or component tests as it went; this task's job is the one test nothing else in the phase can cover in isolation — a real browser, a real database, exercising the editor, the debounce, the API, and rehydration together. `docs/testing-strategy.md` §5.1 calls this "the single most important user-facing guarantee: work is not lost," and notes it "exercises the editor, the debounce, the API, the database, and rehydration in one path" — exactly why it belongs last, after every piece it exercises already exists.

The risk this task specifically guards against is a suite that proves the *pieces* work (schema validation, debounce timing, toolbar active-states) without ever proving they work *together*, on the exact path a reviewer will run manually within the first three minutes per `docs/design.md` §1's success criteria.

---

## Implementation

### 1. Consolidate and audit existing component tests

Review `tests/unit/document-editor.test.tsx`, `editor-toolbar.test.tsx`, `use-autosave.test.ts`, and `save-status.test.tsx` from tasks 03, 04, 06, 07, and 09. Confirm no gaps against the phase's Definition of Done — in particular, that the legacy-content case (tasks 02/03) and the sequence-guard case (task 06) both have an assertion, since both are easy to lose track of once the phase's visible surface — the toolbar, the status indicator — looks complete.

### 2. `tests/e2e/editor-formatting.spec.ts`

```
Login as Alice
  ↓
Create a document
  ↓
Type a heading, apply H1
  ↓
Type a paragraph, select part of it, apply bold and italic
  ↓
Add a bullet list with two items
  ↓
Wait for "Saved ✓" in the header
  ↓
Reload the page
  ↓
Assert: H1 text and level match; bold/italic marks match; bullet list has two items with matching text
```

This is `docs/testing-strategy.md` §5.1, Flow 1, verbatim. Assert on structure, not rendered text alone — a bug that strips a mark or flattens a heading level would still show the right *words* on screen while losing the formatting a reviewer explicitly applied, so check the DOM for the actual `<h1>`, `<strong>`, `<em>`, and `<ul><li>` elements Tiptap renders, not just `textContent`.

### 3. Additional case: reload during a pending save does not corrupt content

Add one variant: type, then reload the page *before* the 800ms debounce would have fired naturally, relying on task 07's flush-on-unload. This is not in `docs/testing-strategy.md`'s enumerated flows, but it is the direct behavioral claim of task 07's Definition of Done ("no edit is lost when navigating away... within the 800ms debounce window") and belongs in the E2E suite rather than resting on a unit test's simulated `beforeunload` event alone, since real browser teardown timing is exactly what a unit test cannot faithfully reproduce.

### 4. Fixture data

Add any reusable seed/document fixtures this spec needs under `tests/e2e/fixtures/`, following whatever pattern Phase 1's Playwright setup already established for logging in as a seeded user — do not invent a new authentication helper if one already exists.

### 5. Do not test Tiptap's own editing behavior

Per `docs/testing-strategy.md` §6, "Tiptap's own behaviour" is explicitly out of scope — this phase's tests verify *this application's* integration (extension configuration, validation, persistence, save timing), not that ProseMirror correctly handles arbitrary text editing, which is the library's own test responsibility.

---

## Files Created

```
tests/e2e/editor-formatting.spec.ts
tests/e2e/fixtures/                              (only if new fixtures are needed beyond Phase 1's)
tests/unit/document-editor.test.tsx              modified — coverage audit, gap-fill only
tests/unit/use-autosave.test.ts                  modified — coverage audit, gap-fill only
```

---

## How to Test

### Running the suite

```bash
npm run test           # unit + integration, including all tasks 01-09 additions
npm run test:e2e       # Playwright, requires the app running against a test database
```

| Case | Expected |
|---|---|
| Full formatting flow (heading, bold, italic, list) | Content and structure match exactly after reload |
| Reload immediately after typing, before the natural debounce fires | Content still persists (flush-on-unload covered it) |
| `lib/permissions.ts` coverage (from Phase 1/2, unaffected by this phase) | Still 100% branch coverage — this phase must not regress it |
| Every task 01–09 file | Has at least one corresponding test, per each task's files-created list |

---

## Acceptance Criteria

- [ ] The Playwright flow matches `docs/testing-strategy.md` §5.1 exactly: format, wait for "Saved ✓", reload, assert structure
- [ ] Assertions check actual formatting elements (`h1`, `strong`, `em`, `ul`/`li`), not just visible text
- [ ] A flush-on-unload E2E case exists proving no edit is lost on immediate navigation
- [ ] Every component/hook introduced in tasks 01–09 has at least one unit or component test
- [ ] No test in this phase asserts on Tiptap's own internal editing correctness
- [ ] `lib/permissions.ts`'s 100% branch coverage requirement (`docs/testing-strategy.md` §10) is unaffected
- [ ] `npm run test`, `npm run test:e2e`, `npm run typecheck`, `npm run lint`, and `npm run build` all pass

---

## Pitfalls

**Do not assert on `textContent` alone in the E2E flow.** A formatting-stripping bug can still produce correct-looking text; the test exists specifically to catch structural loss, so it must inspect the actual DOM elements or the underlying JSON.

**Do not write a new login/fixture helper if Phase 1's Playwright setup already has one.** Duplicated auth helpers drift independently and double the maintenance cost of every future credential or session change.

**Do not treat this task as "write the E2E test and stop."** The consolidation pass over existing unit tests is explicitly part of the objective — a phase-ending task is the natural, and last, point to catch coverage gaps left by tasks done in isolation.

**Do not test library-level Tiptap/ProseMirror behavior.** `docs/testing-strategy.md` §6 excludes it deliberately; tests here should fail only when *this application's* configuration, validation, or persistence breaks.

---

## References

- `docs/testing-strategy.md` §5.1 — Flow 1, the exact scenario this task implements
- `docs/testing-strategy.md` §6 — what is deliberately not tested, and why
- `docs/testing-strategy.md` §10 — the `lib/permissions.ts` coverage floor this phase must not regress
- `docs/design.md` §1 — the three-minute reviewer flow this phase's editor and auto-save must support
- Tasks 01–09 — every prior task's Definition-of-Done items this task verifies in combination
