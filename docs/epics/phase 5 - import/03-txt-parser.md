# Task 03 — TXT Parser

**Phase:** 5 — Import
**Depends on:** —
**Blocks:** 06, 08

---

## Objective

Build a pure function that converts the decoded text of a `.txt` file into a Tiptap document: one paragraph per line, blank lines as separators, no inline formatting inferred.

---

## Context

`.txt` is the simplest of the two import formats, but it sets the pattern the Markdown parser (task 04) follows: **a pure function, `(text: string) => TiptapDoc`, with no HTTP, no database, and no dependency on the upload pipeline.** `docs/architecture.md` §2 lists this as a hard property of the highest-risk logic in the app (`lib/permissions.ts`); the same reasoning applies here — a parser callable directly from a unit test is one that gets tested exhaustively, and a parser reachable only through an HTTP round trip does not.

The specific risk this guards against is scope creep in the "helpful" direction. `docs/file-storage.md` §3.1 is explicit that a `.txt` file containing `# Heading` or `**bold**` must render as those literal characters, not as a heading or bold text. It would be easy to reuse the Markdown parser here "since it's smarter" — that is precisely the mistake this task exists to prevent. A user who explicitly chose a `.txt` extension gets literal text, full stop.

---

## Implementation

### 1. Encoding gate — `decodeText(buffer: Buffer): string`

Runs before the parser proper (`docs/file-storage.md` §2.1 gate 5). Attempt a UTF-8 decode; if the buffer contains invalid UTF-8 byte sequences, throw a typed `InvalidEncodingError` rather than silently substituting replacement characters. Node's `TextDecoder` with `fatal: true` is the correct primitive — the default lenient mode swallows invalid sequences into `�`, which would let malformed input through gate 5 undetected.

### 2. Line splitting and paragraph construction — `parseTxt(text: string): TiptapDoc`

```
split on line breaks (handle \n and \r\n)
   ↓
for each line:
     blank?          → paragraph separator, emit nothing for this line
     non-blank?       → emit one `paragraph` node containing one `text` node
   ↓
trim leading/trailing blank lines at file boundaries
   ↓
wrap all paragraph nodes in a `doc` node
```

Per `docs/file-storage.md` §3.1:

| Input | Output |
|---|---|
| A line of text | One `paragraph` node |
| Consecutive non-blank lines | Separate `paragraph` nodes — not merged into one |
| A blank line | A separator, not an empty paragraph node |
| Leading/trailing whitespace within a line | Preserved |
| Leading/trailing blank lines in the file | Trimmed |

**Consecutive blank lines do not produce multiple separators or empty paragraphs.** Two blank lines in a row are equivalent to one — there is no "extra space" node in the Tiptap schema to represent that, and inventing one would be a schema addition this phase has no mandate to make (`docs/architecture.md` AD-7 — the schema is closed).

### 3. Literal-text guarantee

No character sequence in the input is ever interpreted as Markdown, HTML, or any other markup. Every line becomes a single `text` node with no marks. This is what makes the parser pure and trivial to test: input bytes map to output text 1:1, only the paragraph/blank-line structure changes.

### 4. Empty-file handling

An empty file, or a file containing only blank lines, produces a `doc` with zero content nodes. Per `docs/file-storage.md` §2.1 gate 6, a parse that yields no content node is treated as a failure by the composing service (task 06), which returns `422` with the message "File appears to be empty." — this parser itself just returns the empty result; the empty-content check belongs to the caller so both parsers can share one gate implementation.

---

## Files Created

```
src/lib/parsers/txt-parser.ts
tests/unit/parsers/txt-parser.test.ts
```

---

## How to Test

### Manual

```ts
import { parseTxt, decodeText } from "@/lib/parsers/txt-parser";

const text = decodeText(Buffer.from("First line.\n\nSecond line.\n# Not a heading"));
console.log(JSON.stringify(parseTxt(text), null, 2));
```

Expect three paragraph nodes; the fourth line's `#` is plain text within its paragraph.

### Unit tests

| Case | Expected |
|---|---|
| Single line | One `paragraph` node |
| Multiple lines, no blanks | One `paragraph` node per line, in order |
| Blank line between two lines | Two `paragraph` nodes, no node for the blank line |
| Multiple consecutive blank lines | Collapsed — no duplicate separators |
| Leading and trailing blank lines | Trimmed from the result |
| Line containing `# Heading` | One `paragraph` node with literal text `# Heading`, not a `heading` node |
| Line containing `**bold**` | One `paragraph` node with literal text `**bold**`, no `bold` mark |
| `\r\n` line endings | Parsed identically to `\n` |
| Empty file | `doc` with zero content nodes |
| File with invalid UTF-8 bytes | `decodeText` throws `InvalidEncodingError` |
| Whitespace-only line | Treated as a blank line (paragraph separator) |

---

## Acceptance Criteria

- [ ] `parseTxt` is a pure function — no imports of `fetch`, Prisma, or any Next.js runtime API
- [ ] Each non-blank line produces exactly one `paragraph` node
- [ ] Blank lines separate paragraphs without producing empty paragraph nodes
- [ ] No Markdown or HTML syntax in the input is ever interpreted — output is always literal text
- [ ] `decodeText` throws on invalid UTF-8 rather than substituting replacement characters
- [ ] Output validates against the Tiptap schema types from `docs/data-model.md` §4.2 (`doc`, `paragraph`, `text` — no other node types are ever produced)
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not reuse the Markdown parser "for consistency."** `.txt` and `.md` have deliberately different contracts — a `.txt` file's `#` is a character, not a heading marker. Sharing a parser would silently promote one format's semantics onto the other's extension.

**Do not use a lenient UTF-8 decode.** JavaScript's default `TextDecoder` behavior replaces invalid sequences with `�` instead of failing. That defeats gate 5 of the validation pipeline and lets malformed input reach a "successful" import.

**Do not emit an empty `paragraph` node for a blank line.** `docs/file-storage.md` §3.1 calls blank lines "a paragraph separator (not an empty node)" explicitly — an empty paragraph node in the Tiptap schema renders as visible vertical space, which is not what a blank line in a `.txt` file means.

---

## References

- `docs/file-storage.md` §2.1 — validation gates 5 and 6 (encoding, minimum content)
- `docs/file-storage.md` §3.1 — the complete `.txt` parsing rule table
- `docs/data-model.md` §4.2 — the supported node/mark set this parser's output must stay within
- `docs/testing-strategy.md` §3.2 — text parser unit test expectations
- Task 06 — the caller that treats an empty parse result as `422`
