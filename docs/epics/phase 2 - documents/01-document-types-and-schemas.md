# Task 01 — Document Types and Zod Schemas

**Phase:** 2 — Documents
**Depends on:** —
**Blocks:** 02, 03, 04

---

## Objective

Define the shared `Document` domain types, the minimal Tiptap-shaped content type, and the `createDocumentSchema` / `updateDocumentSchema` Zod schemas that every later task in this phase builds on.

---

## Context

Every task after this one — repository, permissions, service, routes, UI — needs one agreed shape for a document and its content. Getting that shape right here, before any of them exist, is what lets Phase 3 replace the editor without touching the API contract or the database column.

`docs/data-model.md` §2.2 fixes `Document.content` as a `Json` column holding a Tiptap/ProseMirror document, not a string (`docs/design.md` §4.4). Phase 2's UI is a plain `<textarea>`, so this task also defines the pure conversion between "a string a textarea can edit" and "the JSON the column stores." That conversion reuses the exact line-splitting rule `docs/file-storage.md` §3.1 defines for `.txt` import — one `paragraph` node per line, blank lines as separators — so Phase 5's importer and Phase 2's textarea converge on identical output instead of drifting into two slightly different notions of "plain text as a document."

The Zod schemas mirror `docs/api-design.md` §7 exactly. `updateDocumentSchema`'s `.refine` rejecting an empty body is not incidental — without it, an empty `PATCH` would pass validation and bump `updatedAt` on a document nothing changed about.

---

## Implementation

### 1. Content types — `src/types/document.ts`

Define the closed node/mark set from `docs/data-model.md` §4.2, but scoped to what Phase 2 actually produces:

```ts
export type TiptapMark = { type: "bold" | "italic" | "underline" };

export type TiptapTextNode = {
  type: "text";
  text: string;
  marks?: TiptapMark[];
};

export type TiptapParagraphNode = {
  type: "paragraph";
  content?: TiptapTextNode[];
};

// Headings and lists are added to this union in Phase 3 — the union,
// not the column or the API shape, is what changes.
export type TiptapNode = TiptapParagraphNode;

export type TiptapDoc = {
  type: "doc";
  content: TiptapNode[];
};
```

Phase 2 only ever produces `paragraph`/`text` nodes. The type is written as an extensible union on purpose, so Phase 3 adding `heading`/`bulletList`/`orderedList` is a union extension, not a breaking change to this file's exports.

### 2. Document domain types — `src/types/document.ts`

```ts
export type DocumentSummary = { id: string; title: string; updatedAt: string };

export type SharedDocumentSummary = DocumentSummary & {
  sharedBy: string;
  permission: "VIEW" | "EDIT";
};

export type DocumentListResponse = {
  owned: DocumentSummary[];
  shared: SharedDocumentSummary[];
};

export type DocumentDetail = {
  id: string;
  title: string;
  content: TiptapDoc;
  permission: "OWNER" | "EDIT" | "VIEW";
  updatedAt: string;
};
```

`SharedDocumentSummary` and the `shared` array are defined now even though nothing populates them until Phase 4 (`docs/api-design.md` §2.1). `permission` on `DocumentDetail` includes `EDIT`/`VIEW` for the same reason — Phase 4 must not need to touch this file.

### 3. Plain text ↔ Tiptap conversion — `src/types/document.ts`

```
toTiptapDoc(text: string): TiptapDoc
  split on "\n"
  each line → { type: "paragraph", content: line ? [{ type: "text", text: line }] : [] }

fromTiptapDoc(doc: TiptapDoc): string
  each paragraph → its text content, or "" if empty
  join with "\n"
```

This is a **lossless round trip for Phase 2's own writes** — empty lines become empty paragraphs, not dropped ones, so `fromTiptapDoc(toTiptapDoc(x)) === x`. Marks are never produced by `toTiptapDoc` (the textarea has no formatting), but `fromTiptapDoc` still concatenates a node's text content regardless of marks, so a document that reaches Phase 2 with bold text (unlikely, but not impossible via the API) degrades to plain text in the textarea rather than crashing.

### 4. Zod schemas — `src/lib/validation.ts` (additions)

```ts
const tiptapTextNodeSchema = z.object({
  type: z.literal("text"),
  text: z.string(),
  marks: z.array(z.object({ type: z.enum(["bold", "italic", "underline"]) })).optional(),
});

const tiptapParagraphNodeSchema = z.object({
  type: z.literal("paragraph"),
  content: z.array(tiptapTextNodeSchema).optional(),
});

export const tiptapDocSchema = z.object({
  type: z.literal("doc"),
  content: z.array(tiptapParagraphNodeSchema),
});

export const createDocumentSchema = z.object({
  title: z.string().min(1).max(200),
  content: tiptapDocSchema,
});

export const updateDocumentSchema = z
  .object({
    title: z.string().min(1).max(200).optional(),
    content: tiptapDocSchema.optional(),
  })
  .refine((data) => data.title !== undefined || data.content !== undefined, {
    message: "At least one of title or content must be provided.",
  });
```

`tiptapDocSchema` only accepts `paragraph`/`text` nodes today. Phase 3 extends the node union in this same schema; it does not replace it, and existing Phase 2 documents already satisfy the extended schema unchanged.

Serialized content **size** is deliberately not checked here — `docs/data-model.md` §4.3 and `docs/security.md` §4 put the size cap in the service layer, because it depends on the encoded byte length, not the parsed shape. Zod validates structure; task 04's service enforces the cap.

---

## Files Created

```
src/types/document.ts
src/lib/validation.ts               modified — adds tiptapDocSchema, createDocumentSchema, updateDocumentSchema
tests/unit/document-schemas.test.ts
tests/unit/document-content.test.ts
```

---

## How to Test

Pure functions and pure schemas — unit tests only, no database.

| Case | Expected |
|---|---|
| `createDocumentSchema` with valid title + empty doc | Passes |
| Title over 200 characters | Fails |
| Empty title | Fails |
| Content missing `type: "doc"` | Fails |
| Content with an unknown node type (e.g. `"heading"`) | Fails — not yet in the union |
| `updateDocumentSchema` with only `title` | Passes |
| `updateDocumentSchema` with neither field | Fails — the `.refine` |
| `toTiptapDoc("a\n\nb")` | Three paragraphs: `"a"`, empty, `"b"` |
| `fromTiptapDoc(toTiptapDoc(x)) === x` | Holds for any multi-line string `x` |

---

## Acceptance Criteria

- [ ] `src/types/document.ts` exports `TiptapDoc`, `DocumentSummary`, `SharedDocumentSummary`, `DocumentListResponse`, `DocumentDetail`
- [ ] `toTiptapDoc` / `fromTiptapDoc` round-trip any plain-text string exactly
- [ ] `tiptapDocSchema` rejects any node type outside `paragraph`/`text`
- [ ] `createDocumentSchema` and `updateDocumentSchema` match `docs/api-design.md` §7 exactly, including the `.refine`
- [ ] No size-cap logic exists in this file — it belongs to task 04
- [ ] Unit tests cover every row in the table above
- [ ] `npm run test:unit`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not model `content` as a plain string anywhere in these types.** The column is `Json` (`docs/data-model.md` §2.2) precisely so Phase 3 never migrates it; a string type here would force a conversion at the ORM boundary instead of at the UI boundary, which is the wrong place for it.

**Do not add heading or list node types yet.** They are unused in Phase 2 and their absence is what keeps `tiptapDocSchema` provably closed for this phase's tests. Phase 3 extends the union deliberately, in its own task.

**Do not put the content size cap in Zod.** It depends on the serialized byte length, which Zod's parsed-shape validation cannot see cheaply; `docs/security.md` §4 places it in the service layer for this reason.

---

## References

- `docs/api-design.md` §7 — validation schemas, reproduced verbatim
- `docs/data-model.md` §2.2, §4.2, §4.3, §4.4 — content column, supported node/mark set, size limit, JSON-over-HTML rationale
- `docs/file-storage.md` §3.1 — the line/paragraph conversion rule this task reuses
- `docs/design.md` §11 — target file paths
