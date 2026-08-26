# Task 12 — Integration and E2E Tests for the Persistence Flow

**Phase:** 2 — Documents
**Depends on:** 05, 06, 11
**Blocks:** —

---

## Objective

Cover the Phase 2 API and UI with integration tests (route → service → repository → database) and E2E tests proving create → save → reload persistence and the negative 403/404 case, per `docs/testing-strategy.md` §4 and §5.

---

## Context

Task 03's unit tests prove the permission predicates are correct in isolation, with no database or HTTP involved. `docs/testing-strategy.md` §4.2 frames exactly why that is not sufficient on its own: "The unit tests prove the predicates are correct. These prove the predicates are actually called." This task is where the phase's Definition of Done — reproduced in the epic — stops being a manual checklist and becomes something `npm run test` and `npm run test:e2e` verify mechanically.

The persistence assertion is deliberately structural, not textual: `docs/testing-strategy.md` §4.1 asserts on the full JSON structure, "including heading levels, marks, and list structure," specifically because a bug that strips structure while preserving extracted text would pass a text-only assertion. Phase 2 has no headings or marks yet, but the same principle applies to paragraph structure — a bug that flattens three paragraphs into one must fail this test.

---

## Implementation

### 1. `tests/integration/documents-api.test.ts`

Covers `GET`/`POST /api/documents` end to end, against the routes built in task 05:

- Create ignores a client-supplied `ownerId`
- List always returns `{ owned, shared }`, `shared: []` (no share-creation endpoint exists yet)
- List excludes `content` from every item
- Unauthenticated requests return `401`

### 2. `tests/integration/document-detail-api.test.ts`

Covers `GET`/`PATCH`/`DELETE /api/documents/:id`, against task 06's routes:

- Unrelated user `GET`/`PATCH`/`DELETE` → `403`; nonexistent ID → `404`
- Shared `VIEW` user (seeded directly via `prisma.documentShare.create`, since no UI creates one yet — the same technique task 03 uses) → `403` on `PATCH`
- Shared `EDIT` user → `200` on `PATCH`, `403` on `DELETE`
- Empty `PATCH` body → `422`
- `PATCH` with `ownerId` in the body → ignored, row unchanged

### 3. `tests/integration/document-persistence.test.ts`

The round trip from `docs/testing-strategy.md` §4.1:

```
Create document
 ↓
PATCH content with a multi-paragraph body
 ↓
GET the document
 ↓
Assert the returned content matches the sent content exactly — full JSON structure, not extracted text
```

### 4. `tests/e2e/document-persistence.spec.ts`

Adapts `docs/testing-strategy.md` §5.1 to Phase 2's scope (no rich-text formatting yet):

```
Login as Alice
 ↓
Click "+ New Document"
 ↓
Type multi-line text into the textarea
 ↓
Click Save → wait for "Saved"
 ↓
Reload the page
 ↓
Content is unchanged
 ↓
Rename the title → reload → title persists
```

Note in the test file that this is the Phase 2-scoped version of `docs/testing-strategy.md` §5.1's flow — Phase 3 extends it with formatting steps rather than replacing it.

### 5. `tests/e2e/document-access-negative.spec.ts`

Adapts `docs/testing-strategy.md` §5.3:

```
Alice creates a document, the test captures its ID
 ↓
Charlie logs in (a separate browser context — not a sequential login in the same one)
 ↓
Charlie navigates directly to /documents/<alice's-id>
 ↓
Assert the 403 UI state from task 11 renders — no content visible anywhere in the DOM
 ↓
Charlie navigates to /documents/<a nonexistent id>
 ↓
Assert the distinct 404 UI state renders
```

Two browser contexts are used, matching `docs/testing-strategy.md` §5.2's reasoning: a single context with sequential logins can mask session-handling bugs that two genuinely independent sessions would catch.

---

## Files Created

```
tests/integration/documents-api.test.ts
tests/integration/document-detail-api.test.ts
tests/integration/document-persistence.test.ts
tests/e2e/document-persistence.spec.ts
tests/e2e/document-access-negative.spec.ts
```

---

## How to Test

```bash
npm run test        # unit + integration, ephemeral Postgres per docs/testing-strategy.md §2
npm run test:e2e    # Playwright, requires the app running
```

| Spec file | Asserts |
|---|---|
| `documents-api.test.ts` | List shape, `content` excluded from list, `ownerId` ignored on create |
| `document-detail-api.test.ts` | Full 403/404/422 matrix on the single-document endpoints |
| `document-persistence.test.ts` | Exact structural round trip of saved content |
| `document-persistence.spec.ts` | Create → save → reload → content and title persist |
| `document-access-negative.spec.ts` | Unrelated user gets a visibly-distinct 403; nonexistent ID gets a visibly-distinct 404 |

---

## Acceptance Criteria

- [ ] Every integration test creates its own documents and cleans up — no cross-test dependencies (`docs/testing-strategy.md` §7)
- [ ] The persistence test asserts on full JSON structure, not extracted or concatenated text
- [ ] The negative E2E test uses two independent browser contexts, not sequential logins in one
- [ ] The negative E2E test asserts the 403 and 404 pages render visibly different content
- [ ] `lib/permissions.ts` remains at 100% branch coverage when the full suite runs (task 03's requirement, reverified here)
- [ ] Every Phase 2 API endpoint has at least one authorization-focused test (`docs/testing-strategy.md` §10)
- [ ] `npm run test`, `npm run test:e2e`, `typecheck`, `lint`, and `build` all pass

---

## Pitfalls

**Do not assert on extracted or concatenated text instead of full JSON structure** in the persistence test. `docs/testing-strategy.md` §4.1 exists specifically to catch a bug that strips structure while the visible text still matches.

**Do not let E2E tests depend on execution order or data left over from another test.** Each spec creates the documents and users state it needs and does not assume a prior spec ran first.

**Do not skip the negative 403/404 case.** `docs/testing-strategy.md` §5.3 exists precisely because a suite that only proves the happy path — Alice can save her own document — cannot distinguish a correct authorization model from no authorization model at all.

**Do not seed a `DocumentShare` row through the UI in these tests.** No UI path creates one until Phase 4; use `prisma.documentShare.create` directly, exactly as task 03's unit tests do.

---

## References

- `docs/testing-strategy.md` §3, §4.1, §4.2, §5.1, §5.3, §7, §10 — test levels, persistence and authorization cases, E2E flows, test-data hygiene, coverage requirements
- `docs/api-design.md` §6.2 — the 403-vs-404 distinction this suite verifies at both the API and UI layers
- `docs/data-model.md` §8 — seeded users this suite relies on, including why Charlie exists
- Task 03 — the permission-predicate unit tests this task's integration tests build on top of
