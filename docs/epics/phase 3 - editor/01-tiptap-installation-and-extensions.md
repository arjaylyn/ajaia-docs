# Task 01 — Tiptap Installation and the Constrained Extension Set

**Phase:** 3 — Editor
**Depends on:** —
**Blocks:** 02, 03

---

## Objective

Install Tiptap and define the exact, closed extension set the editor is allowed to use, in `src/editor/extensions.ts` — no more and no less than bold, italic, underline, headings 1–2, bullet/ordered lists, and undo/redo history.

---

## Context

`docs/architecture.md` AD-7 settles this before any component exists: "every node type added to the schema must also be handled by the Markdown importer, the JSON validator, and any future export path." Phase 5's importer and every validation task in this phase depend on the extension list being fixed and enumerable in one place, so it has to be built as a standalone, non-React module before the editor component (task 03) or the validator (task 02) can exist.

The risk this guards against is scope creep through Tiptap's own defaults. `StarterKit` bundles code blocks, blockquotes, strikethrough, and horizontal rules by default — `docs/design.md` §9.2 lists none of them. Importing it unmodified would silently widen the schema past what `docs/data-model.md` §4.2 defines as supported, and every extra node type would then need importer and validator support that Phase 5 never budgeted for.

---

## Implementation

### 1. Install dependencies

```bash
npm install @tiptap/react @tiptap/core @tiptap/starter-kit @tiptap/extension-underline
```

`@tiptap/extension-underline` is separate because `StarterKit` does not include it; `underline` is nonetheless a required mark (`docs/design.md` §9.2).

### 2. `src/editor/extensions.ts`

Build the extension array by disabling everything `StarterKit` provides beyond the supported set, rather than composing marks/nodes individually — this keeps history, input rules, and keymap wiring that `StarterKit` already gets right.

```ts
import StarterKit from "@tiptap/starter-kit";
import Underline from "@tiptap/extension-underline";

export const editorExtensions = [
  StarterKit.configure({
    heading: { levels: [1, 2] },
    codeBlock: false,
    code: false,
    blockquote: false,
    horizontalRule: false,
    strike: false,
  }),
  Underline,
];
```

Export the list, not a configured editor instance — task 02 needs it to build a schema with no DOM, and task 03 needs it to build a browser editor. Neither should reach into the other's concerns.

### 3. Verify the resulting node/mark set

Confirm against `docs/data-model.md` §4.2 by inspecting `StarterKit`'s composed extension names: `doc`, `paragraph`, `text`, `heading`, `bulletList`, `orderedList`, `listItem`, `bold`, `italic`, plus `underline` from the added extension, plus `history` (undo/redo is command-level, not a node/mark, so it never appears in persisted content). `hardBreak` remains enabled by default — it is not called out in `docs/design.md` §9.2, but a document with no way to line-break inside a paragraph is worse for reviewers than one with a rarely used newline. Note this choice explicitly as a comment at the top of the file.

### 4. Export a name-only allowlist alongside the extensions

```ts
export const allowedNodeTypes = [
  "doc", "paragraph", "heading", "bulletList", "orderedList", "listItem", "text", "hardBreak",
] as const;
export const allowedMarkTypes = ["bold", "italic", "underline"] as const;
```

Task 02's validator asserts against this list directly rather than re-deriving it from the extension objects, so the allowlist is legible in code review without knowing Tiptap's internals.

---

## Files Created

```
src/editor/extensions.ts
package.json                            modified — @tiptap/react, @tiptap/core, @tiptap/starter-kit, @tiptap/extension-underline
package-lock.json                       modified
```

---

## How to Test

No UI exists yet — verification is structural.

```bash
npm run typecheck
npx tsx -e "import('./src/editor/extensions.ts').then(m => console.log(m.editorExtensions.length, m.allowedNodeTypes, m.allowedMarkTypes))"
```

| Case | Expected |
|---|---|
| `editorExtensions` array | Contains exactly StarterKit (configured) + Underline |
| Heading configuration | `levels: [1, 2]` only |
| `codeBlock`, `code`, `blockquote`, `horizontalRule`, `strike` | Explicitly `false` |
| `allowedNodeTypes` / `allowedMarkTypes` | Match `docs/data-model.md` §4.2 exactly |

---

## Acceptance Criteria

- [ ] `@tiptap/react`, `@tiptap/core`, `@tiptap/starter-kit`, `@tiptap/extension-underline` are installed and in `package.json`
- [ ] `src/editor/extensions.ts` exports `editorExtensions` with no Tiptap node/mark enabled beyond the supported set
- [ ] `codeBlock`, `code`, `blockquote`, `horizontalRule`, and `strike` are explicitly disabled, not merely unused
- [ ] Heading is configured for levels 1–2 only
- [ ] `allowedNodeTypes` and `allowedMarkTypes` are exported and match `docs/data-model.md` §4.2
- [ ] The module has no React import and no browser API usage
- [ ] `npm run typecheck` and `npm run lint` pass

---

## Pitfalls

**Do not import `StarterKit` unconfigured.** Its defaults include code blocks, blockquotes, and strikethrough — none in the approved schema, and each would need importer and validator work Phase 5 never scoped.

**Do not put `editorExtensions` behind a function that also constructs a Tiptap `Editor` instance.** Task 02 needs the raw extension array in a Node context with no DOM; coupling it to editor construction would force a browser environment onto server-side validation.

**Do not add extensions "just in case."** `docs/architecture.md` AD-7 is explicit that every addition here has a cost multiplied across the importer, the validator, and any future export path.

---

## References

- `docs/design.md` §9.2 — the closed capability set: bold, italic, underline, H1/H2, lists, undo/redo
- `docs/architecture.md` AD-7 — rationale for the constrained schema
- `docs/data-model.md` §4.2 — the exact supported node and mark types
- Task 02 — consumes `editorExtensions` to build the validation schema
- Task 03 — consumes `editorExtensions` to construct the browser editor
