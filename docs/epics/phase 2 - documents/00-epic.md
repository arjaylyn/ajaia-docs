# Epic — Phase 2: Documents

**Source:** `docs/design.md` §15
**Deliverable:** Create → save → list → open → rename, with plain textarea content.

---

## 1. Goal

Prove the full persistence and authorization stack — route handler → service → repository → Prisma → PostgreSQL, with every read and write access-checked — using the smallest possible editor surface. At the end of this phase, Alice can log in, create a document, type into a plain `<textarea>`, save explicitly, reload and see the content unchanged, rename the document inline, and see it in her "My Documents" list. Charlie, an unrelated user, gets `403` if he requests Alice's document by ID.

What deliberately does not exist yet: no Tiptap editor, no formatting, no auto-save, no sharing UI. Content is stored as a minimal Tiptap-shaped JSON document (`doc` → `paragraph` → `text` nodes) so Phase 3 replaces the editor's internals without a data migration or a new column.

`lib/permissions.ts` **is** built in this phase, complete with owner/share resolution, even though nothing can create a share yet. It is the highest-value unit-test target in the codebase (`docs/design.md` §13.1), the `DocumentShare` table already exists from Phase 1's full schema migration, and Phase 4 should only have to feed real rows into a resolver that already works.

---

## 2. Why This Order

Documents are the second vertical slice for the same reason Phase 1 came first: everything after this phase — the editor, sharing, import — operates on a document that must already exist, persist, and be access-controlled. Building the editor before persistence (the temptation Phase 1's epic already rejected once) would just move the same mistake one phase later.

Within the phase, the order is bottom-up through the layers (types → repository → permissions → service → routes) and then top-down through the UI (list → create → open/edit → rename → states), closing with tests that prove the seams actually hold under HTTP and in a browser. This mirrors Phase 1's own sequencing (schema before session, session before routes, routes before UI) and keeps each task reviewable against a narrow, already-built dependency rather than against speculation about what a later task will need.

Permissions are built directly after the repository and before the service, not deferred to Phase 4, because the service's very first responsibility — enforcing that only the owner can read/write a document — cannot be written honestly without it. Writing the service first and hand-rolling an "is owner" check inline would be exactly the drift `docs/architecture.md` AD-2 warns against.

---

## 3. Task Index

| # | Task | Depends on |
|---|---|---|
| 01 | Document types and Zod schemas | — |
| 02 | Document repository | 01 |
| 03 | Permission resolver | 01 |
| 04 | Document service | 01, 02, 03 |
| 05 | `GET`/`POST /api/documents` | 04 |
| 06 | `GET`/`PATCH`/`DELETE /api/documents/:id` | 04 |
| 07 | Document list UI | 05 |
| 08 | Create-document flow | 05, 07 |
| 09 | Document page with textarea editing | 06, 08 |
| 10 | Inline title rename | 06, 09 |
| 11 | Loading, empty, and error states | 07, 08, 09, 10 |
| 12 | Integration and E2E tests | 05, 06, 11 |

### Dependency Graph

```mermaid
flowchart LR
  T01["01 Types + Schemas"] --> T02["02 Repository"]
  T01 --> T03["03 Permissions"]
  T02 --> T04["04 Document Service"]
  T03 --> T04
  T04 --> T05["05 List + Create API"]
  T04 --> T06["06 Single-Document API"]
  T05 --> T07["07 Document List UI"]
  T05 --> T08["08 Create-Document Flow"]
  T07 --> T08
  T06 --> T09["09 Document Page"]
  T08 --> T09
  T06 --> T10["10 Inline Rename"]
  T09 --> T10
  T07 --> T11["11 Loading/Empty/Error States"]
  T08 --> T11
  T09 --> T11
  T10 --> T11
  T05 --> T12["12 Integration + E2E Tests"]
  T06 --> T12
  T11 --> T12
  T12 --> DONE([Phase 2 complete])
```

### Parallelisable Work

Tasks 02 (repository) and 03 (permissions) are both pure functions of the types in 01 and share no code — they can be built in parallel. Once 04 lands, 05 and 06 depend only on it and can likewise proceed in parallel; they touch different route files and never conflict.

---

## 4. Scope

### In Scope

- `src/types/document.ts` and the plain-text ↔ Tiptap-shaped-JSON conversion helper
- `createDocumentSchema` / `updateDocumentSchema` in `src/lib/validation.ts`
- `src/repositories/document.repository.ts` — create, find-by-id-with-shares, find-owned, find-shared, update, delete
- `src/lib/permissions.ts` as a pure module, with the full owner/share resolution matrix and its unit tests
- `src/services/document.service.ts` — authorization, `ownerId` derivation from session, content size cap, 403-vs-404 policy
- `GET`/`POST /api/documents` and `GET`/`PATCH`/`DELETE /api/documents/:id`
- Dashboard "My Documents" list, backed by real data
- Create-document flow (`/documents/new`)
- `/documents/:id` page: plain `<textarea>`, explicit Save, inline title rename
- Loading, empty, and error states for every view this phase introduces
- Integration tests (persistence, authorization) and E2E tests (create → save → reload; negative 403/404)

### Out of Scope

Deferred deliberately, with the phase or priority tier that owns each:

| Deferred | Owner |
|---|---|
| Tiptap editor, toolbar, rich formatting | Phase 3 |
| Debounced auto-save (`docs/design.md` §10) | Phase 3 |
| Sharing — share dialog, `POST`/`DELETE /shares`, "Shared with me" section | Phase 4 |
| VIEW vs EDIT read-only editor UI | Phase 4 |
| TXT/MD import | Phase 5 |
| Rate limiting on shares/import | Phase 6 |
| Delete-document UI | P1, unscheduled (`docs/product-scope.md` §3) |

**The `GET /api/documents` response ships its final shape now.** `{ owned: [...], shared: [...] }` is implemented in full even though `shared` always returns `[]` until Phase 4 writes a `DocumentShare` row — so the dashboard, the client types, and the route contract never change shape, only content.

---

## 5. Definition of Done

The phase is complete when all of the following hold:

1. `npm run typecheck` and `npm run lint` pass clean
2. `npm run test` passes, with `lib/permissions.ts` at 100% branch coverage (`docs/testing-strategy.md` §10)
3. Alice can click "+ New Document" and land on a new, empty document she owns
4. Typing into the textarea and clicking Save persists content; reloading `/documents/:id` shows the same content
5. Alice's dashboard lists her documents under "My Documents", sorted by `updatedAt` descending, with no "Shared with me" section rendered
6. Renaming a document inline persists the new title and is reflected on the next dashboard visit
7. Charlie requesting Alice's document ID directly via `GET` or `PATCH` receives `403`; a nonexistent ID receives `404`
8. A `PATCH` body containing `ownerId` is ignored — the row's `ownerId` is unchanged after the request
9. Every dashboard and document view has a distinguishable loading, empty, error, and loaded state
10. `npm run build` succeeds
11. The E2E flow passes: login → create → type → save → reload → content persists

Criterion 7 is the one that proves the phase's purpose: it is the only criterion that requires `lib/permissions.ts`, the service's enforcement of it, and the repository's shaping of owner/share data to all be correct at once — a hardcoded `200` or a hardcoded `404` fails it immediately.

---

## 6. Key Decisions Made in This Phase

### Content Is a Minimal Tiptap Document, Not a Plain String

The simplest possible schema for "a textarea's content" is a `String` column. `docs/data-model.md` §2.2 already fixes `Document.content` as `Json`, and `docs/design.md` §4.4 explains why: round-tripping through anything other than the editor's own node format is lossy, and Phase 3 must be able to open a Phase-2 document without a migration.

The resolution is to store the textarea's content as the smallest possible Tiptap document — one `paragraph` node per line, `text` nodes inside — using the same line-splitting rule `docs/file-storage.md` §3.1 defines for `.txt` import. The textarea component converts to and from this shape at its boundary; the API, the database, and the size cap never see a bare string.

### `lib/permissions.ts` Ships With Full Resolution, Not Just "Is Owner"

Phase 2 has no way to create a `DocumentShare` row through the UI, so the tempting shortcut is a service that only checks `document.ownerId === userId` and defers real resolution to Phase 4. That would mean rewriting the service's core check later, and it would leave the highest-risk logic in the codebase untested until the phase that is *also* introducing the attack surface it protects.

The resolution is to build the full predicate set (`canRead`, `canEdit`, `canDelete`, `canManageShares`) now, against the real `DocumentShare` shape, and to unit-test the EDIT/VIEW/unrelated branches by constructing share rows directly in tests — exactly as `docs/testing-strategy.md` §3.1 specifies. Phase 4 then only has to write rows; it changes no resolution code.

---

## 7. Reference Documents

| Document | Relevance |
|---|---|
| `docs/design.md` §11 | Target folder structure |
| `docs/design.md` §4.4, §5.2 | Content format rationale and authorization model |
| `docs/data-model.md` §2.2, §4, §6 | `Document` entity, content format, query patterns |
| `docs/api-design.md` §2 | Document endpoint contracts and response shapes |
| `docs/architecture.md` §2, §7 (AD-2) | Layering rules and the single-enforcement-point decision |
| `docs/security.md` §3 | Authorization resolution order and permission matrix |
| `docs/testing-strategy.md` §3, §4, §10 | Permission unit-test matrix, integration coverage, coverage requirement |
| `docs/file-storage.md` §3.1 | Text→paragraph-node conversion reused for textarea content |
