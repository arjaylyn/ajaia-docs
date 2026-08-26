# Task 02 — Tiptap JSON Validation and Serialization Helpers

**Phase:** 3 — Editor
**Depends on:** 01
**Blocks:** 03, 06

---

## Objective

Build `src/editor/serializers.ts`: a pure-Node ProseMirror schema derived from `editorExtensions`, a `validateDocument()` guard used by the service layer, a serialized-size cap check, and a normalizer that tolerates the plain-paragraph JSON shape Phase 2 already wrote to the database.

---

## Context

Two existing commitments meet here. `docs/data-model.md` §4.2 requires that "content containing anything outside this set is rejected on write and stripped on read rather than rendered," and `docs/data-model.md` §4.3 (echoed in `docs/security.md` §4) requires a hard serialized-size cap enforced in the service layer. Both checks must exist before `document.service.ts`'s update path can safely accept Tiptap content — which is why this task blocks the editor component (task 03 loads through the same normalizer) as much as auto-save (task 06 writes through the same validator).

The specific risk this guards against is a document row that predates this phase. Phase 2 stored `content` as a Json column holding a minimal Tiptap-shaped document (one `paragraph` node per line of the `<textarea>`, no marks), because Phase 1's schema committed to Tiptap JSON before Tiptap existed. Every one of those rows must still open correctly once Tiptap is the renderer — a validator stricter than what Phase 2 actually wrote would turn every existing document into a `422` the instant this phase ships.

---

## Implementation

### 1. Build the schema — `src/editor/serializers.ts`

```ts
import { getSchema } from "@tiptap/core";
import { Node } from "@tiptap/pm/model";
import { editorExtensions } from "./extensions";
import { ValidationError } from "@/lib/errors";

export const documentSchema = getSchema(editorExtensions);
```

`getSchema` is a pure function over the extension list — it builds a ProseMirror `Schema` object with no DOM, so this file is safely importable from `document.service.ts`, from Node test files, and from `document-editor.tsx` alike. This is the payoff of keeping `extensions.ts` free of browser dependencies in task 01.

### 2. Structural validation

```ts
export function validateDocument(content: unknown): void {
  let node: Node;
  try {
    node = Node.fromJSON(documentSchema, content);
  } catch {
    throw new ValidationError("Document content failed schema validation.");
  }
  try {
    node.check();
  } catch {
    throw new ValidationError("Document content is structurally invalid.");
  }
}
```

`Node.fromJSON` against the derived schema is what enforces `allowedNodeTypes`/`allowedMarkTypes` — an unrecognized `type` throws during construction rather than needing a hand-written tree walk. This is the mechanism behind `docs/data-model.md` §4.2's "unknown node types are rejected on load."

### 3. Size cap

```ts
export const MAX_CONTENT_BYTES = 500_000; // ~500KB serialized

export function assertContentSize(content: unknown): void {
  const bytes = Buffer.byteLength(JSON.stringify(content), "utf8");
  if (bytes > MAX_CONTENT_BYTES) {
    throw new ValidationError("Document content exceeds the maximum size.");
  }
}
```

Per `docs/data-model.md` §4.3 and `docs/security.md` §4, this is checked on the *serialized* payload, separately from structural validation — a document can be small in node count but large in text, or the reverse, and the cap protects request memory and row width regardless of shape. Call both `validateDocument` and `assertContentSize` from `document.service.ts`'s update path, before the repository is touched.

### 4. Legacy normalization

```ts
export function normalizeLegacyContent(content: unknown): TiptapDoc {
  const candidate = (content ?? { type: "doc", content: [] }) as { type?: string; content?: unknown[] };
  if (candidate.type === "doc" && Array.isArray(candidate.content) && candidate.content.length === 0) {
    return { type: "doc", content: [{ type: "paragraph" }] };
  }
  return candidate as TiptapDoc;
}
```

Phase 2's empty-document case (`{ type: "doc", content: [] }`, created on "New Document") is structurally valid per the schema but unhelpful to hand to Tiptap's `useEditor` — an empty content array renders with no place to put a cursor. Normalizing it to a single empty paragraph on load (never on write) keeps the stored representation untouched while making the editor immediately usable. Call this in task 03's `document-editor.tsx` on the value fetched from `GET /api/documents/:id`, not in the service layer — normalization is a rendering concern, not a persistence one.

### 5. Do not write a migration script

No Prisma migration or backfill is needed. Phase 2's paragraph-per-line shape already satisfies `allowedNodeTypes`/`allowedMarkTypes` because `paragraph` and `text` are both in the supported set — `validateDocument` accepts existing rows unchanged. Confirm this with a unit test using a fixture shaped exactly like Phase 2's output, rather than asserting it by inspection alone.

---

## Files Created

```
src/editor/serializers.ts
src/services/document.service.ts        modified — call validateDocument + assertContentSize before update
tests/unit/editor-serializers.test.ts
```

---

## How to Test

### Unit tests

| Case | Expected |
|---|---|
| Valid document (heading + bold text + bullet list) | Passes `validateDocument` |
| Document with an unsupported node (`codeBlock`, `table`) | Throws `ValidationError` |
| Document with an unsupported mark (`strike`) | Throws `ValidationError` |
| Phase 2-shaped fixture (paragraphs only, no marks) | Passes `validateDocument` unchanged |
| Empty `{ type: "doc", content: [] }` through `normalizeLegacyContent` | Returns a doc with one empty paragraph |
| Non-empty document through `normalizeLegacyContent` | Returned unchanged |
| Content serializing to over 500KB | Throws via `assertContentSize` |
| Content just under the cap | Passes |

### Manual

```bash
curl -i -X PATCH http://localhost:3000/api/documents/<id> \
  -H "Content-Type: application/json" \
  -b "session=<cookie>" \
  -d '{"content":{"type":"doc","content":[{"type":"table"}]}}'
# expect 422
```

---

## Acceptance Criteria

- [ ] `documentSchema` is built via `getSchema(editorExtensions)` with no duplicated node/mark list
- [ ] `validateDocument` rejects any node or mark type outside `docs/data-model.md` §4.2
- [ ] `assertContentSize` enforces a documented byte cap on the serialized payload
- [ ] `document.service.ts`'s update path calls both checks before the repository is invoked
- [ ] `normalizeLegacyContent` converts only the empty-array case; all other input passes through unchanged
- [ ] A Phase 2-shaped fixture document passes validation with no special-casing
- [ ] `serializers.ts` has no React import and no browser API usage
- [ ] `npm run test`, `npm run typecheck`, and `npm run lint` pass

---

## Pitfalls

**Do not hand-write a second list of allowed node/mark types.** `Node.fromJSON` against `documentSchema` already enforces exactly what `extensions.ts` declares; a parallel allowlist would drift the first time task 01's file changes.

**Do not normalize legacy content in the service layer.** Persisted rows must stay exactly as written; only the rendering path (task 03) needs an editable starting point.

**Do not skip the size cap because structural validation "already caught" pathological input.** A 10MB document made entirely of valid `paragraph`/`text` nodes passes `validateDocument` cleanly and still needs to be rejected.

**Do not check size before structural validity.** A malformed payload should fail fast on schema construction rather than doing a needless byte count first — order checks cheapest-first, consistent with `docs/file-storage.md` §2's validation-gate ordering.

---

## References

- `docs/data-model.md` §4.2 — supported node/mark types, rejection rule
- `docs/data-model.md` §4.3 — size limit rationale
- `docs/security.md` §4 — content size cap as a denial-of-service control
- `docs/architecture.md` §2 — validation belongs before the repository, in the service
- Task 01 — `editorExtensions`, `allowedNodeTypes`, `allowedMarkTypes`
- Task 03 — consumes `normalizeLegacyContent` on load
- Task 06 — consumes `assertContentSize` client-side as a pre-flight check
