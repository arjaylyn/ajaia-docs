# Task 04 — Markdown Parser

**Phase:** 5 — Import
**Depends on:** —
**Blocks:** 06, 08

---

## Objective

Build a pure function that converts Markdown text into Tiptap JSON, mapping the supported subset directly and degrading every unsupported construct to plain text — never dropping content, never passing raw markup through.

---

## Context

This is the highest-risk module in the phase. `docs/architecture.md` AD-7 keeps the editor schema deliberately small (bold, italic, underline, H1/H2, two list types, nothing else), which means most real-world Markdown files contain at least one construct this parser cannot represent natively: a table, an image, a code fence, a third-level heading, or — the case that matters most — a raw HTML block.

`docs/security.md` §5 explains why the application stores Tiptap JSON instead of HTML in the first place: there is no code path anywhere that renders arbitrary markup, which eliminates the XSS class structurally rather than by filtering it. A Markdown importer that converts `<script>` or any other raw HTML block into something the editor renders as markup would reopen that exact hole through the one door left ajar — an import feature nobody thought of as a rendering path. `docs/file-storage.md` §3.3 states the resolution plainly: unsupported constructs **degrade to plain text**, they are never dropped (data loss) and never passed through (the XSS reintroduction). This task is graded primarily on the raw-HTML case, not the happy path.

---

## Implementation

### 1. Parse to an intermediate AST, then walk it

Use a Markdown parsing library (e.g. `remark`/`mdast`, or an equivalent CommonMark-compliant parser already used elsewhere in the project's dependency tree) to produce a syntax tree first, rather than hand-rolling regex-based Markdown parsing. Regex-based Markdown parsing is a well-known source of both correctness bugs and injection bugs; a real parser guarantees raw HTML is a distinct, identifiable node type in the tree rather than something that might slip through string manipulation unnoticed.

```
Markdown text
   ↓
parse to AST (mdast or equivalent)
   ↓
walk AST, node by node
   ↓
map or degrade each node → Tiptap node/mark
   ↓
wrap in `doc`
```

### 2. Supported mappings — direct

Per `docs/file-storage.md` §3.2:

| Markdown | Tiptap output |
|---|---|
| `# Heading` | `heading`, `attrs: { level: 1 }` |
| `## Heading` | `heading`, `attrs: { level: 2 }` |
| Paragraph text | `paragraph` |
| `**bold**` / `__bold__` | `bold` mark |
| `*italic*` / `_italic_` | `italic` mark |
| `- item` / `* item` | `bulletList` > `listItem` > `paragraph` |
| `1. item` | `orderedList` > `listItem` > `paragraph` |

These map one-to-one onto `docs/data-model.md` §4.2's supported set. Nested inline marks (e.g. bold inside a list item) must compose correctly — a `listItem` containing a `paragraph` containing a `text` node with a `bold` mark, not a flattened string.

### 3. Unsupported constructs — degrade to text

Per `docs/file-storage.md` §3.2 and §3.3, every one of these preserves its **text content** as a plain `paragraph`, with formatting discarded:

| Markdown | Degraded handling |
|---|---|
| `### Heading` and deeper | Text content as a `paragraph` — not rendered as any heading level |
| Tables | Cell text concatenated into paragraphs, row by row |
| Images (`![alt](src)`) | Alt text preserved as a paragraph; the image reference is dropped |
| Links (`[text](url)`) | Link text preserved as a paragraph; the URL is dropped — no `link` mark exists in the schema |
| Code fences / inline code | Text content preserved as a plain paragraph, no code formatting |
| Blockquotes | Text content preserved as paragraphs |
| **Raw HTML blocks** | **Text content only, extracted from the HTML node's source, never interpreted as markup** |
| Horizontal rules | Dropped entirely — there is no text content to preserve |

**The raw HTML case is the one to get exactly right.** When the AST parser hands back an `html` node (mdast's node type for both inline and block HTML), do not pass its `value` through to the Tiptap output as-is expecting the editor to escape it — extract only the human-readable text (e.g. strip tags with a text-extraction pass, or treat the entire raw block as literal displayable text if a tag-strip is ambiguous) and emit it as a plain `paragraph`. The output must contain zero HTML-like strings that any future rendering path could reinterpret as markup; if in doubt, treat the whole raw block as literal text rather than attempting a partial tag-strip that could leave a mismatched angle bracket.

### 4. Nodes with no text content

Horizontal rules and any other construct with no textual payload are simply omitted from the output — this is not a "drop" in the data-loss sense the degradation rule guards against, because there is no user-authored content to lose.

### 5. What this task does not do

Title extraction from a leading H1 is task 05's responsibility, not this parser's. This parser converts the full document, headings included; task 05 (or the calling service in task 06) is responsible for detecting a leading level-1 heading, pulling its text out for the title, and removing that node from the body before it is persisted. Keeping this separation means the Markdown parser has one job — Markdown-to-Tiptap conversion — and stays testable independent of title logic.

---

## Files Created

```
src/lib/parsers/markdown-parser.ts
tests/unit/parsers/markdown-parser.test.ts
tests/fixtures/import/headings-and-lists.md
tests/fixtures/import/unsupported-constructs.md
tests/fixtures/import/raw-html.md
```

---

## How to Test

### Manual

```ts
import { parseMarkdown } from "@/lib/parsers/markdown-parser";

const doc = parseMarkdown(`
# Title

Some **bold** and *italic* text.

- First
- Second

<script>alert('xss')</script>

| A | B |
|---|---|
| 1 | 2 |
`);
console.log(JSON.stringify(doc, null, 2));
```

Confirm the `<script>` tag never appears verbatim anywhere in the output — only its text content (if any) does, and here there is none, so the block should contribute no paragraph or an empty one that is filtered out.

### Unit tests

| Case | Expected |
|---|---|
| `# H1`, `## H2` | `heading` nodes with correct `level` attrs |
| `**bold**`, `*italic*` | `text` nodes with `bold`/`italic` marks |
| `- a`, `- b` | `bulletList` with two `listItem`s |
| `1. a`, `2. b` | `orderedList` with two `listItem`s |
| Bold nested inside a list item | Mark preserved within the nested structure |
| `### H3` | Rendered as a plain `paragraph`, not a `heading` |
| A table | Cell text preserved as paragraphs; no `table` node in the output |
| An image `![alt](src.png)` | Alt text preserved; no image reference anywhere in the output |
| A link `[text](url)` | Link text preserved; no URL anywhere in the output |
| A fenced code block | Code text preserved as a plain paragraph, no code mark |
| A blockquote | Text preserved as a paragraph |
| **A raw `<script>` or `<div>` block** | **No HTML tag string appears anywhere in the output; only extracted text, if any, as a plain paragraph** |
| A horizontal rule | Contributes no node to the output |
| Every produced node/mark type | Is one of the types listed in `docs/data-model.md` §4.2 — assert this exhaustively, e.g. via a schema-conformance check over the whole output tree |

---

## Acceptance Criteria

- [ ] All seven supported Markdown constructs map to their exact Tiptap node/mark per the table in `docs/file-storage.md` §3.2
- [ ] Every unsupported construct in the degradation table preserves its text content as a plain paragraph
- [ ] No test input, including a raw HTML block, ever produces an HTML tag string anywhere in the parser's output
- [ ] Horizontal rules and other content-free constructs are omitted without error
- [ ] The parser uses a real Markdown AST parser, not hand-rolled regex matching
- [ ] Output is validated against the full `docs/data-model.md` §4.2 node/mark allowlist in at least one test that walks the entire tree
- [ ] `parseMarkdown` is pure — no HTTP, no database, no filesystem access
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not pass raw HTML nodes through as an "escaped string" and call it safe.** Escaping is a rendering-time concern; this parser produces persisted Tiptap JSON, and any HTML-shaped string sitting in that JSON is one future refactor away from being rendered unsafely. Strip it to text at parse time, permanently.

**Do not silently drop unsupported constructs.** A table's cell text vanishing on import is a data-loss bug, not a limitation — `docs/file-storage.md` §3.3 is explicit that dropping and passing-through are both wrong; only degrading is correct.

**Do not implement Markdown parsing with regular expressions.** CommonMark has enough edge cases (nested emphasis, escaped characters, mixed list markers) that a hand-rolled parser will both mis-render supported syntax and, worse, fail to correctly identify raw HTML blocks that need to be caught by the degradation rule.

**Do not let this parser make title decisions.** Extracting and removing a leading H1 belongs to task 05 / task 06's orchestration, not here — keep this module's contract to "Markdown in, full Tiptap doc out."

---

## References

- `docs/file-storage.md` §3.2 — supported and unsupported construct tables
- `docs/file-storage.md` §3.3 — the degradation principle and its three-way comparison (drop / pass-through / degrade)
- `docs/security.md` §5 — why no HTML rendering path exists anywhere in the application
- `docs/data-model.md` §4.2 — the exact node/mark allowlist this parser's output must never exceed
- `docs/architecture.md` AD-7 — why the schema is constrained, and the consequence for this parser
- `docs/testing-strategy.md` §3.2 — "raw HTML never becomes markup" as an explicit unit test requirement
- Task 05 — title derivation, which detects and strips a leading heading from this parser's AST before this parser's node-mapping pass runs
