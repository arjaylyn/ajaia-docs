# File Storage and Import

**Parent document:** `design.md` §7
**Scope:** the upload pipeline, parsing rules for each supported format, conversion to Tiptap JSON, and the storage abstraction.

---

## 1. The Core Decision

For text formats, **the parsed document is the content**. Once a `.txt` or `.md` file has been converted to Tiptap JSON and written to `Document.content`, the original bytes carry no additional information the application needs.

This means the MVP requires **no permanent object storage at all**. Import is a pure transformation:

```
Upload README.md
       ↓
Parse Markdown
       ↓
Convert to Tiptap JSON
       ↓
Create "README" document
       ↓
Open in editor
```

Two things follow, and both are worth stating plainly:

1. **The product flow is clean.** The user uploads a file and lands in the editor with their content. There is no separate "attachments" concept, no download-to-view step, no second-class file view.
2. **An entire vulnerability class disappears.** Files are never written to disk, so there is no path traversal, no symlink attack, no stale-file disclosure, and nothing to accidentally serve or execute. Bytes exist in memory only for the duration of the parse.

Retaining the original file in S3 is a **P1 enhancement** behind `lib/storage.ts`, not a prerequisite. See §6.

---

## 2. Upload Pipeline

```
Browser
   │ multipart/form-data, field: file
   ▼
Next.js Route Handler
   │  extract file from form data
   ▼
upload.service
   │
   ├── 1. validate filename        → 400 / 422
   ├── 2. validate extension       → 415
   ├── 3. validate MIME type       → 415
   ├── 4. validate size            → 413
   ├── 5. decode text (UTF-8)      → 422
   ├── 6. parse to Tiptap JSON     → 422
   ├── 7. validate against schema  → 422
   │
   ▼
document.service
   │  create document, owner = session user
   ▼
PostgreSQL
   │
   └── (P1, optional) archive original → Object Storage
```

Validation runs **before** parsing, and each gate is cheap relative to the one after it. Rejecting a 200 MB `.exe` should not require reading or decoding it.

### 2.1 Validation Gates

| # | Gate | Rule | Failure |
|---|---|---|---|
| 1 | Filename | Non-empty; path separators (`/`, `\`) and traversal sequences (`..`) rejected; length bounded | `400` / `422` |
| 2 | Extension | Allowlist: `.txt`, `.md` | `415` |
| 3 | MIME type | Allowlist: `text/plain`, `text/markdown`, `text/x-markdown` | `415` |
| 4 | Size | ≤ 5 MB, enforced server-side while reading | `413` |
| 5 | Encoding | Must decode as UTF-8 | `422` |
| 6 | Parse | Must yield at least one content node | `422` |
| 7 | Schema | Result must validate against the supported node/mark set | `422` |

### 2.2 Why Both Extension and MIME

Either alone is trivially spoofed:

- A file named `notes.md` can contain anything at all
- A `Content-Type` header is set by the client and is not evidence of anything

Neither check is strong on its own. Together they raise the cost of a mismatch and, more importantly, they are backed by gates 5–7 — the content must actually decode as UTF-8 text and parse into valid schema nodes. **The parse is the real validation.** A binary payload renamed to `.md` with a forged MIME type still fails at decode.

### 2.3 Why Size Is Enforced During the Read

A cap applied after buffering the whole file does not protect memory — the damage is already done. The limit is enforced as the stream is consumed, so an oversized upload is abandoned early.

Client-side limits are advisory: they improve the user experience by failing fast, and are ignored for security purposes.

---

## 3. Parsing Rules

### 3.1 Plain Text (`.txt`)

Deliberately literal — no formatting is inferred.

| Input | Output |
|---|---|
| A line of text | One `paragraph` node |
| Consecutive lines | Separate `paragraph` nodes |
| Blank line | Paragraph separator (not an empty node) |
| Leading/trailing whitespace | Preserved within the line, trimmed at file boundaries |
| Markdown-looking syntax (`# Heading`, `**bold**`) | Left as literal text |

That last row is intentional. A `.txt` file that happens to contain `# Heading` means the characters `# Heading`, not a level-1 heading. Guessing at intent based on file content, when the user explicitly chose a plain-text extension, produces surprising results that are hard to undo.

### 3.2 Markdown (`.md`)

Parsed into the subset of the editor schema that the application supports (`data-model.md` §4.2).

**Supported — mapped directly**

| Markdown | Tiptap node/mark |
|---|---|
| `# Heading` | `heading` level 1 |
| `## Heading` | `heading` level 2 |
| Paragraph text | `paragraph` |
| `**bold**` / `__bold__` | `bold` mark |
| `*italic*` / `_italic_` | `italic` mark |
| `- item` / `* item` | `bulletList` + `listItem` |
| `1. item` | `orderedList` + `listItem` |

**Unsupported — degraded to plain text**

| Markdown | Handling |
|---|---|
| `### Heading` and deeper | Text content preserved as a `paragraph` |
| Tables | Cell text preserved as paragraphs |
| Images | Alt text preserved; the reference is dropped |
| Links | Link text preserved; the URL is dropped |
| Code fences / inline code | Text preserved without code formatting |
| Blockquotes | Text preserved as paragraphs |
| Raw HTML blocks | **Text content only**, never interpreted as markup |
| Horizontal rules | Dropped |

### 3.3 The Degradation Principle

Unsupported constructs **degrade to plain text rather than being silently dropped or passed through**. This is the important rule, and each of the three possible behaviours has a distinct consequence:

- **Dropping** loses user data. A table's contents vanishing on import is a data-loss bug, regardless of how it is labelled.
- **Passing through** — particularly raw HTML — reintroduces exactly the XSS vector the JSON content format was chosen to eliminate (`security.md` §5).
- **Degrading** preserves the information while conforming to the schema. The user's words survive; only the formatting is lost, and that loss is visible and correctable in the editor.

The user's content is never destroyed by the importer, and the importer never becomes an injection path.

### 3.4 Title Derivation

1. Default: the filename with its extension stripped — `README.md` → `"README"`
2. Override: if a `.md` file begins with a level-1 heading, that heading's text becomes the title and the node is removed from the body

The override avoids the common duplicate-title result where the document is called `README` *and* opens with an H1 reading `README`.

3. Fallback: `"Untitled document"` if neither yields a non-empty string
4. Bounded: truncated to the 200-character `title` limit

---

## 4. Conversion Output

A `.md` file:

```markdown
# Project Notes

Some **bold** text.

- First
- Second
```

Becomes:

```json
{
  "type": "doc",
  "content": [
    {
      "type": "paragraph",
      "content": [
        { "type": "text", "text": "Some " },
        { "type": "text", "marks": [{ "type": "bold" }], "text": "bold" },
        { "type": "text", "text": " text." }
      ]
    },
    {
      "type": "bulletList",
      "content": [
        { "type": "listItem", "content": [
          { "type": "paragraph", "content": [{ "type": "text", "text": "First" }] }
        ]},
        { "type": "listItem", "content": [
          { "type": "paragraph", "content": [{ "type": "text", "text": "Second" }] }
        ]}
      ]
    }
  ]
}
```

Title: `"Project Notes"` — extracted from the leading H1, which is consequently absent from the body.

The result is written to `Document.content` and is indistinguishable from content typed directly into the editor. There is no "imported document" mode, no provenance flag, and no separate code path — imported documents are just documents.

---

## 5. Post-Import Flow

```
POST /api/documents/import
   ↓
201 { "documentId": "abc123" }
   ↓
Client navigates → /documents/abc123
   ↓
Editor page performs its normal GET
```

The import response returns only the ID. The editor then loads the document through the same `GET /api/documents/:id` it uses for every other document.

This keeps **one** document-loading code path rather than two. An import response that returned full content would need its own hydration logic, which would then drift from the normal path and require its own tests.

---

## 6. Storage Abstraction

`lib/storage.ts` defines a narrow interface so archiving the original file can be enabled without restructuring the import pipeline:

```ts
interface FileStorage {
  put(key: string, body: Buffer, contentType: string): Promise<string>;
  get(key: string): Promise<Buffer>;
  delete(key: string): Promise<void>;
}
```

| Implementation | When |
|---|---|
| `NoopStorage` | Default. Import discards the original after parsing |
| `S3Storage` | P1. Writes the original to an S3-compatible bucket, keyed by document ID |

If `STORAGE_*` environment variables are absent, `NoopStorage` is selected and import works normally. The application never requires object storage to be configured — a missing bucket degrades a P1 feature, it does not break P0.

### 6.1 If S3 Is Enabled

- Objects keyed by document ID, not by user-supplied filename
- Original filename retained as object metadata, never used to construct a path
- Buckets are private; no public-read ACLs
- Any future retrieval would use time-limited pre-signed URLs, generated only after the same document access check the API applies

### 6.2 Why Not the Database

Storing file bytes in PostgreSQL bloats rows, inflates every backup, and slows queries that never needed the blob. Object storage is the correct tier for opaque bytes. This holds even though the MVP stores nothing — the abstraction exists so the wrong choice is not made later under time pressure.

---

## 7. Error Handling

| Condition | Status | Message shown |
|---|---|---|
| No file in the request | `400` | "No file was provided." |
| Extension not allowed | `415` | "Only .txt and .md files are supported." |
| MIME type not allowed | `415` | "Only .txt and .md files are supported." |
| Over 5 MB | `413` | "File is too large. Maximum size is 5 MB." |
| Not valid UTF-8 | `422` | "File could not be read as text." |
| Parsed to nothing | `422` | "File appears to be empty." |
| Rate limited | `429` | "Too many uploads. Please wait and try again." |

Messages state the constraint and the remedy. They never echo the filename back into the UI unescaped, and never reveal server paths or parser internals.

---

## 8. Testing

Covered in `testing-strategy.md`; the import-specific cases:

- `.txt` with multiple paragraphs → correct paragraph node count
- `.md` with headings, bold, italic, and both list types → correct node and mark structure
- Leading H1 → becomes the title and is absent from the body
- Unsupported constructs (table, image, code fence) → text preserved, no schema violation
- Raw HTML in Markdown → rendered as literal text, **never** as markup
- `.exe` renamed to `.md` → rejected
- Valid extension with mismatched MIME → rejected
- Over-size file → rejected with `413`
- Round trip: import → reopen → content matches

The raw-HTML case is the security-critical assertion, and is duplicated in the security test set for that reason.

---

## 9. Future Work

| Enhancement | Notes |
|---|---|
| Retain originals in S3 | Flip `lib/storage.ts` to `S3Storage`; no pipeline change |
| DOCX import | Needs a conversion library and a substantially larger fidelity test matrix — deliberately deferred (`architecture.md` AD-4 rationale applies) |
| Export | The inverse transformation, Tiptap JSON → Markdown; straightforward given the constrained schema |
| Richer Markdown | Requires expanding the editor schema first — importer and editor must stay in sync |
| Attachments | A genuinely different feature from import: files kept as files rather than converted to documents |

---

## 10. Related Documents

- `design.md` §7 — summary
- `security.md` §6 — upload security controls
- `data-model.md` §4 — content format and supported node types
- `api-design.md` §4 — the import endpoint
