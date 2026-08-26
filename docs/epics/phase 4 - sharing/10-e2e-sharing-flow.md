# Task 10 — E2E Sharing Flow and Negative Test

**Phase:** 4 — Sharing
**Depends on:** 07, 08, 09
**Blocks:** —

---

## Objective

Implement the Playwright suite for `docs/design.md` §13.3 Flow 2 (sharing) and its negative check (IDs are not capabilities), closing out the phase's Definition of Done.

---

## Context

This is the task that proves everything else in the phase actually works together, not just in isolation. `docs/testing-strategy.md` §5 calls Flow 2 "the strongest demonstration in the suite, and the flow a reviewer will run manually" — every prior task in this phase exists so this test can pass.

The negative check matters at least as much as the positive flow, and `docs/testing-strategy.md` §5.3 explains why the seed data includes a third user specifically for it: "With only Alice and Bob, there is no way to test the unrelated-user case at all — and that is precisely the case that distinguishes a working authorization model from an absent one." A suite that only proves sharing works cannot tell a correct implementation apart from one where every document is world-readable.

Two independent browser contexts are required, not two sequential logins in one context — `docs/testing-strategy.md` §5.2 notes "a single context with sequential logins can mask session-handling bugs" (e.g. a session variable leaking between "users" that are really just sequential states of one browser).

---

## Implementation

### 1. Positive flow — `tests/e2e/sharing.spec.ts`

```
Context A: Alice logs in
 ↓
Alice creates a document, enters some content
 ↓
Alice opens the Share dialog, shares with bob@example.com at EDIT
 ↓
Context B: Bob logs in (separate browser context)
 ↓
Bob's /documents shows the document under "Shared with me", labelled "Shared by Alice"
 ↓
Bob opens the document
 ↓
Bob edits the content
 ↓
Bob waits for "Saved ✓"
 ↓
Bob reloads
 ↓
Bob's edit persisted
```

The final reload-and-verify step is what distinguishes "Bob's edit appeared to save" from "Bob's edit actually persisted" — an auto-save indicator alone is a UI claim, not proof.

### 2. Negative check — same file or a dedicated spec

```
Context A: Alice creates a document, capture its ID from the URL
 ↓
Context C: Charlie logs in (no share, not the owner)
 ↓
Charlie navigates directly to /documents/<alice's-id>
 ↓
Assert: no document content is rendered
 ↓
Assert: the underlying GET /api/documents/:id returned 403
```

Assert both the UI outcome (no content leaked into the DOM, even transiently) and the network-level status code. A UI-only assertion could pass if the page merely renders an error state while the response body still contained document content in an early paint; asserting the response status directly closes that gap.

### 3. Revoke-in-session check — optional but recommended

`docs/security.md` §11 lists "a revoked share denies access on the next request" as one of the E2E-verified properties. If time allows within this task, extend the positive flow:

```
Bob has the document open (from step above)
 ↓
Alice revokes Bob's access
 ↓
Bob attempts to save an edit
 ↓
Bob's save fails with a visible error, not a silent no-op
```

If deferred, note explicitly in the test file (a comment, not a `TODO` to a later phase — this is in-phase work being sequenced, not deferred scope) that this case is covered at the integration level by task 05 and left out of E2E for time, since the integration test already proves the mechanism.

### 4. Test data isolation

Each test creates its own document rather than relying on seeded documents, consistent with `docs/testing-strategy.md` §7 ("each integration test creates its own documents and cleans up; no cross-test dependencies"). Reuse the seeded **users** (Alice, Bob, Charlie) — they exist specifically for this purpose (`docs/data-model.md` §8) — but not seeded documents, since a shared fixture document would let one test's share grant leak into another's assertions.

---

## Files Created

```
tests/e2e/sharing.spec.ts
tests/e2e/sharing-negative.spec.ts
```

---

## How to Test

```bash
npm run build
npm run test:e2e
```

| Scenario | Expected |
|---|---|
| Full sharing flow (Alice shares, Bob discovers, opens, edits, reloads) | Passes; content matches after reload |
| Charlie requests Alice's document ID directly | `403`; no document content rendered at any point |
| Bob's dashboard before the share exists | Document does not appear under "Shared with me" |
| Two contexts used, not one with sequential logins | Verified by test structure — separate `browser.newContext()` calls for Alice, Bob, and Charlie |

---

## Acceptance Criteria

- [ ] The sharing flow runs in two genuinely separate Playwright browser contexts
- [ ] The flow asserts discovery ("Shared with me," "Shared by Alice"), not just direct navigation to a known URL
- [ ] The flow asserts persistence after a full page reload, not merely a "Saved ✓" indicator
- [ ] The negative test uses Charlie, not Bob, and asserts both no rendered content and a `403` network response
- [ ] Each test creates and cleans up its own document; no test depends on another's data or execution order
- [ ] The suite runs via `npm run test:e2e` and passes locally against a running app instance
- [ ] `npm run build`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not use one browser context with sequential logins for Alice and Bob.** `docs/testing-strategy.md` §5.2 flags this directly — it can mask session bugs that two independent contexts would catch, such as a session cookie or in-memory cache bleeding between "users."

**Do not test the negative case with Bob instead of Charlie.** Bob has a share in this suite's positive flow; testing "Bob can't access a *different*, unshared document" is a weaker and more confusing assertion than the clean unrelated-user case Charlie exists for.

**Do not assert only on the UI's error message for the negative check.** Also assert the HTTP status of the underlying request. A future regression that returns `200` with an empty body, while the UI happens to render an error state anyway for unrelated reasons, would pass a UI-only assertion and hide a real authorization bug.

**Do not depend on seeded documents for either test.** A document owned by Alice in the seed data could accumulate shares or edits across CI runs if a prior test failed mid-way and left state behind; a freshly created document per test avoids that entirely.

---

## References

- `docs/design.md` §13.3 — Flow 2 and the negative check this task implements
- `docs/testing-strategy.md` §5.2–§5.3 — exact flow steps, the two-context requirement, and why Charlie specifically
- `docs/testing-strategy.md` §7 — test data isolation rules
- `docs/security.md` §11 — the negative case and revoke-on-next-request as verified security properties
- `docs/data-model.md` §8 — why Charlie is seeded
- Tasks 07, 08, 09 — the UI surfaces this end-to-end test exercises together
