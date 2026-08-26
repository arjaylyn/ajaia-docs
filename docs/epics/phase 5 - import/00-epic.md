# Epic — Phase 5: Import

**Source:** `docs/design.md` §15
**Deliverable:** `TXT/MD → parse → Tiptap JSON → document` works end to end.

---

## 1. Goal

Let a user upload a `.txt` or `.md` file and land in the editor with an editable document whose content matches the source file. The upload is validated, parsed into the same Tiptap JSON that `Document.content` already stores, and persisted through the existing document-creation path — an imported document is not a distinct kind of thing, it is just a document that happened to be created from a file instead of the "New Document" button.

At the end of this phase: `src/lib/storage.ts` exists and is disabled by default, `src/lib/upload-validation.ts` rejects anything outside the `.txt`/`.md` allowlist before it is read, two pure parsers convert file content to Tiptap JSON, `POST /api/documents/import` wires validation → parsing → document creation together, and the editor toolbar's Upload control drives the whole flow from the browser.

What deliberately does not exist: DOCX import (`docs/design.md` §2 — out of scope entirely), any code path that writes an uploaded file to the application filesystem, and any object-storage write in the default configuration. `lib/storage.ts` ships as an abstraction with a no-op implementation; the S3 path is designed in but stays behind configuration, per `docs/file-storage.md` §6.

---

## 2. Why This Order

Import depends on two things that only exist because of earlier phases: a document-creation path with a real authorization boundary (Phase 2) and a Tiptap schema to convert into (Phase 3). Building import any earlier would mean inventing a throwaway document shape and redoing the parser once the real schema landed — so import is sequenced after the editor, not alongside it, even though nothing here touches sharing (Phase 4).

Within the phase, the order runs from the least trusted input to the most visible output: filename and byte validation first (01, 02), because rejecting a bad upload should never require parsing it; then the two content parsers (03, 04) and title derivation (05), which are pure and independently testable; then the service and endpoint that compose them (06); then the UI that drives the endpoint (07); then the tests that prove the pipeline (08). Each task produces something that unit-tests on its own before anything is wired to HTTP, which matches the layering rule in `docs/architecture.md` §2 — validation and parsing are not business rules that belong in a route handler, and they are not persistence concerns that belong in a repository.

The storage abstraction (01) is built first and touched last. It has no dependents inside this phase — the import pipeline works whether or not `lib/storage.ts` is configured — but it is listed first because `docs/architecture.md` AD-5 treats it as a standing structural decision, not an afterthought bolted onto the endpoint.

---

## 3. Task Index

| # | Task | Depends on |
|---|---|---|
| 01 | Storage abstraction | — |
| 02 | Upload validation | — |
| 03 | TXT parser | — |
| 04 | Markdown parser | — |
| 05 | Title derivation | — |
| 06 | Upload service and import endpoint | 01, 02, 03, 04, 05 |
| 07 | File upload UI | 06 |
| 08 | Parser unit tests and import integration test | 03, 04, 05, 06 |

### Dependency Graph

```mermaid
flowchart LR
  T01["01 Storage abstraction"] --> T06["06 Upload service + endpoint"]
  T02["02 Upload validation"] --> T06
  T03["03 TXT parser"] --> T06
  T04["04 Markdown parser"] --> T06
  T05["05 Title derivation"] --> T06
  T06 --> T07["07 File upload UI"]
  T03 --> T08["08 Parser + import tests"]
  T04 --> T08
  T05 --> T08
  T06 --> T08
  T07 --> DONE([Phase 5 complete])
  T08 --> DONE
```

### Parallelisable Work

Tasks 01–05 share no code and touch no common file, so all five can proceed in parallel once Phase 3's `tiptapDocSchema` and Phase 2's document-creation path exist. That is the natural seam if splitting work: one pass over the pure, dependency-free modules (storage, validation, both parsers, title), then a second pass that composes them (06), then UI and tests.

---

## 4. Scope

### In Scope

- `src/lib/storage.ts` — `FileStorage` interface, `NoopStorage` default, `S3Storage` behind `STORAGE_*` environment variables
- `src/lib/upload-validation.ts` — extension allowlist, MIME allowlist, 5 MB size cap enforced during the read, filename sanitization
- Pure `.txt` parser — line-to-paragraph conversion, blank-line handling, UTF-8 decode failure surfaced as a typed error
- Pure Markdown parser — the supported subset only (headings 1–2, paragraphs, bold, italic, bullet/ordered lists), with every unsupported construct degrading to plain text rather than being dropped or passed through
- Title derivation — filename minus extension, with a leading Markdown H1 permitted to override it, bounded to 200 characters
- `src/services/upload.service.ts` orchestrating validation → parse → document creation
- `POST /api/documents/import` route handler
- `src/components/upload/file-upload.tsx` and the toolbar Upload control, including navigation to the created document
- Unit tests for both parsers and title derivation; an integration test for the full import round trip

### Out of Scope

Deferred deliberately, with the phase that owns each:

| Deferred | Owner |
|---|---|
| DOCX import | Never — explicitly out of scope, `docs/design.md` §2 |
| Rate limiting on `POST /api/documents/import` | Phase 6 |
| Retaining the original uploaded file in S3 by default | P1 / future work — `lib/storage.ts` §6 ships disabled |
| Full validation audit across all endpoints | Phase 6 |
| E2E coverage of the import flow in a browser | Phase 6 (`docs/testing-strategy.md` covers only 2 E2E flows + 1 negative check, neither of which is import) |
| UI loading/error/empty states beyond what the upload control itself needs | Phase 6 |

**The storage abstraction ships even though nothing in the MVP calls its S3 path.** `docs/architecture.md` AD-5 accepts that the exact original bytes are unrecoverable in the MVP specifically because the abstraction exists to add S3 later as configuration, not as a redesign. Building it now, while the import pipeline is being written, is cheaper than retrofitting it once callers assume no storage layer exists.

---

## 5. Definition of Done

The phase is complete when all of the following hold:

1. `src/lib/storage.ts` exports a `FileStorage` interface with a default `NoopStorage` implementation selected when `STORAGE_*` environment variables are absent
2. Uploading a file with a disallowed extension or MIME type returns `415` before any file content is read
3. Uploading a file over 5 MB returns `413`, and the limit is enforced while the stream is read, not after buffering the whole file
4. A filename containing `../` or a path separator is rejected
5. Uploading a `.txt` file with multiple paragraphs and blank lines produces a Tiptap document whose paragraph count matches the source
6. Uploading a `.md` file with headings, bold, italic, and both list types produces the corresponding Tiptap nodes and marks
7. A `.md` file containing a table, an image, a code fence, or a raw HTML block imports successfully with that content's text preserved as plain text — never dropped, never rendered as markup
8. A `.md` file with a leading H1 uses that heading as the document title, and the heading node is absent from the body
9. `POST /api/documents/import` returns `201 { documentId }` on success and the client navigates to `/documents/:id`, which renders the imported content through the normal document-load path
10. A `TODO` referencing Phase 6 marks the deferred rate limit on the import endpoint
11. `npm run test`, `npm run typecheck`, `npm run lint`, and `npm run build` all pass

Criterion 7 is the one that proves the phase's purpose: it is the case that distinguishes a parser that actually implements the degrade-not-drop-not-pass-through rule from one that merely handles the happy path.

---

## 6. Key Decisions Made in This Phase

### Degrade, Don't Drop, Don't Pass Through

`docs/file-storage.md` §3.3 gives the Markdown parser three options for anything outside the supported node set: silently drop the content, pass it through unmodified, or degrade it to plain text. Dropping loses user data outright. Passing through — specifically raw HTML — reopens the exact XSS vector that storing Tiptap JSON instead of HTML was chosen to close (`docs/security.md` §5, `docs/architecture.md` AD-1).

The resolution is degradation: every unsupported construct's text content survives as a plain paragraph, with only its formatting lost. This is the one rule every parser task in this phase is built around, and it is why the parser must never hand raw HTML fragments to anything downstream — not even as an intermediate representation.

### No Object Storage Write in the Default Path

`docs/file-storage.md` §1 observes that for text formats the parsed document *is* the content, so nothing is lost by never persisting the original bytes. The tension is that a "file upload" feature intuitively suggests a stored file somewhere. The resolution is to build `lib/storage.ts` as a real interface with a real default (`NoopStorage`) rather than skip it, so the abstraction is validated by actual use in the import pipeline even though its S3 implementation is never exercised by the MVP's default configuration.

---

## 7. Reference Documents

| Document | Relevance |
|---|---|
| `docs/design.md` §7, §11 | Import summary and target folder structure |
| `docs/file-storage.md` | Full upload pipeline, parsing rules, and storage abstraction — primary reference for this phase |
| `docs/api-design.md` §4 | Import endpoint contract and error codes |
| `docs/security.md` §6, §7 | Upload security controls and the deferred rate limit |
| `docs/data-model.md` §4.2 | Supported Tiptap node and mark set the parsers must target |
| `docs/architecture.md` §3.3, AD-1, AD-5, AD-7 | Import request lifecycle and the decisions behind JSON content, optional storage, and the constrained schema |
| `docs/testing-strategy.md` §3.2, §4.4 | Parser unit tests and import integration tests expected of this phase |
