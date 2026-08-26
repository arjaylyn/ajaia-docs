# Task 07 — Test Suite Completion

**Phase:** 6 — Quality
**Depends on:** 02, 05, 06
**Blocks:** —

---

## Objective

Bring the test suite up to the complete plan in `docs/testing-strategy.md` — full permission unit coverage, the persistence and authorization integration suites, both E2E flows, and the negative 403 check — closing whatever gaps accumulated while Phases 1–5 each wrote tests scoped only to their own feature.

---

## Context

`docs/testing-strategy.md` §1 states the goal is "a small number of tests that each protect something that would actually break," prioritized by where a bug would be worst (authorization) and by negative cases, not coverage percentage. Each earlier phase wrote tests against its own slice — Phase 1 covered auth and the dashboard shell — but the *complete* plan in §3–§5 (the full permission matrix, the persistence round trip with formatting, both E2E flows, and the IDs-are-not-capabilities negative check) was never verified as a single, complete set until now, because it depends on validation (task 01), authorization (task 02), error handling (task 05), and UI states (task 06) all being finished first. This task is the closing verification pass, not new feature testing.

---

## Implementation

### 1. Unit — permission matrix, `tests/unit/permissions.test.ts`
Confirm every row of `docs/testing-strategy.md` §3.1's table exists as a test, with special attention to the bolded denial cases (shared EDIT cannot delete or manage shares; shared VIEW cannot edit or delete; unrelated user is denied both read and write). This should already be complete from task 02 — this step re-runs coverage to confirm.

### 2. Unit — parsers and schemas, `tests/unit/markdown-parser.test.ts`, `text-parser.test.ts`, `validation.test.ts`
Confirm §3.2's table: Markdown node/mark mapping, degrade-not-drop for unsupported constructs, raw HTML never becoming markup, title derivation (filename fallback, H1 override, empty → "Untitled document"), and Zod boundary cases (title bounds, empty `PATCH` rejected, invalid permission rejected).

### 3. Integration — persistence, `tests/integration/persistence.test.ts`
Implement §4.1's round trip exactly: create → save formatted content (heading, marks, list) → retrieve → assert the full JSON structure matches, not just extracted text — a bug that strips marks or flattens headings would pass a text-only assertion.

### 4. Integration — authorization at the API boundary
Reuse `tests/integration/authorization-matrix.test.ts` from task 02, and add §4.2's specific `ownerId`-ignored case if not already present.

### 5. Integration — sharing behavior, `tests/integration/sharing.test.ts`
Cover §4.3's table in full: share with a registered user, re-share upserts rather than erroring, unknown email → 404, self-share → 422, revoke → immediate 403, delete cascades shares.

### 6. Integration — import, `tests/integration/import.test.ts`
Cover §4.4's table: valid `.md`/`.txt`, leading-H1 title override, `.exe` renamed to `.md` rejected, mismatched MIME rejected, over-size → 413, raw HTML in Markdown stored as literal text.

### 7. E2E — both flows plus the negative check, `tests/e2e/persistence.spec.ts`, `sharing.spec.ts`, `authorization.spec.ts`
Implement §5.1 (persistence: login → create → format → reload → content remains), §5.2 (sharing, using two separate Playwright browser contexts so the sessions are genuinely independent, per §5.2's explicit warning against a single context with sequential logins), and §5.3 (Charlie navigates directly to Alice's document ID → 403, no content rendered).

### 8. Coverage gate
Confirm §10's two hard requirements hold in CI output: `lib/permissions.ts` at 100% branch coverage, and every one of the 11 endpoints in `docs/api-design.md` §8 has at least one authorization test (cross-check against task 02's matrix).

---

## Files Created

```
tests/unit/markdown-parser.test.ts          (if gaps found)
tests/unit/text-parser.test.ts              (if gaps found)
tests/unit/validation.test.ts               (if gaps found)
tests/integration/persistence.test.ts
tests/integration/sharing.test.ts
tests/integration/import.test.ts
tests/e2e/persistence.spec.ts
tests/e2e/sharing.spec.ts
tests/e2e/authorization.spec.ts
```

---

## How to Test

```bash
npm run test                        # unit + integration
npm run test:unit -- --coverage     # confirm lib/permissions.ts at 100% branch coverage
npm run test:e2e                    # requires the app running against a seeded database
```

| Suite | Case | Expected |
|---|---|---|
| Unit | Full permission matrix | Every row passes, including all bolded denials |
| Integration | Persistence round trip | Full JSON structure matches, not just text |
| Integration | `ownerId` in `POST` body | Ignored; session user is the owner |
| Integration | Revoke then retry | 403 on the very next request |
| Integration | Import raw HTML in Markdown | Stored as literal text |
| E2E | Flow 1 — persistence | Content and formatting remain after reload |
| E2E | Flow 2 — sharing | Bob sees, opens, and edits Alice's shared document across two browser contexts |
| E2E | Negative — Charlie direct navigation | 403, no document content renders |
| Coverage | `lib/permissions.ts` | 100% branch |
| Coverage | Every endpoint in `docs/api-design.md` §8 | At least one authorization test |

---

## Acceptance Criteria

- [ ] Every case in `docs/testing-strategy.md` §3–§5 exists as a passing test
- [ ] The persistence integration test asserts on full JSON structure, not extracted text
- [ ] The sharing E2E flow uses two independent Playwright browser contexts
- [ ] The negative E2E check confirms both the 403 status and that no document content renders
- [ ] `lib/permissions.ts` is confirmed at 100% branch coverage in CI output
- [ ] Every one of the 11 endpoints has at least one authorization test
- [ ] No test depends on execution order or leaves cross-test state (`docs/testing-strategy.md` §7)
- [ ] `npm run test`, `npm run test:e2e`, `typecheck`, `lint`, and `build` all pass

---

## Pitfalls

**Do not assert on extracted plain text for the persistence test.** `docs/testing-strategy.md` §4.1 is explicit that this is deliberate — a formatting-stripping bug must fail this test, and a text-only assertion would let it through.

**Do not use a single Playwright context with sequential logins for the sharing flow.** §5.2 calls this out directly as something that "can mask session-handling bugs" — use two contexts so the sessions are genuinely independent.

**Do not chase a coverage percentage outside of `lib/permissions.ts`.** `docs/testing-strategy.md` §10 deliberately sets no global target; padding coverage elsewhere does not protect against the bugs this suite is designed to catch.

**Do not write a new test for something already covered by an earlier phase's tests.** Read the existing suite first — this task closes gaps against the plan, it does not duplicate what's already passing.

---

## References

- `docs/testing-strategy.md` §1–§10 — the complete plan this task implements in full
- `docs/security.md` §11 — the security properties these tests assert
- `docs/api-design.md` §8 — the endpoint surface the coverage requirement applies to
- Task 02 — the authorization matrix this task's integration suite reuses
- Task 06 — UI states must be stable before E2E tests can assert on them reliably
