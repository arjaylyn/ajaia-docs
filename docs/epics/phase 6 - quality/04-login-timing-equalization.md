# Task 04 — Login Timing Equalization

**Phase:** 6 — Quality
**Depends on:** 03
**Blocks:** 05, 09

---

## Objective

Close the login enumeration oracle Phase 1 task 08 deferred by performing a dummy password-hash verification on the unknown-email path, so it takes comparable time to the real verification a known user's wrong password triggers.

---

## Context

Phase 1 task 08 implemented the uniform *response* (identical status, code, and message for an unknown email vs. a wrong password, per `docs/security.md` §2.3) but explicitly left the uniform *timing* for Phase 6: "When the email is unknown there is no hash to verify, so the endpoint returns measurably faster... The mitigation is to perform a dummy hash verification against a fixed, precomputed hash when the user is not found, so both paths do comparable work." Response-shape uniformity alone is not sufficient — `docs/security.md` §1's threat model lists "registered emails / enumeration" as a named threat, and a timing side-channel defeats a uniform-body defense just as effectively as a different error code would; it just requires an attacker to measure instead of read.

---

## Implementation

### 1. Precompute the dummy hash — `src/services/auth.service.ts`
Generate a constant Argon2 hash once (via a one-off script, committed as a literal string constant `DUMMY_PASSWORD_HASH`), not derived from any real password or user. This must not be computed fresh per request — hashing on every unknown-email login would itself be a resource-exhaustion vector layered on top of the rate limiting task 03 already added to this route.

### 2. Update `login()` — `src/services/auth.service.ts`
Change the flow so both branches call the same `verifyPassword` function with the same cost parameters:

```
findByEmail(email)
   ↓
found?     → verifyPassword(user.passwordHash, password)
not found? → verifyPassword(DUMMY_PASSWORD_HASH, password)   [result discarded]
   ↓
either branch: mismatch or dummy → throw UnauthorizedError("Invalid email or password.")
```

The dummy branch's result is never used to authenticate — it exists purely to make the two code paths cost the same.

### 3. Verify no early return remains — `src/services/auth.service.ts`
Confirm there is no `if (!user) return early` before the dummy verification runs. Any branch that returns before doing comparable work reopens the timing gap regardless of what the dummy hash constant looks like.

### 4. Add a structural test — `tests/integration/auth-timing.test.ts`
Because timing tests are inherently noisy (`docs/testing-strategy.md` §6 notes "rate limiter timing... awkward to test reliably; the wiring is verified manually"), assert the *structural* property — that `verifyPassword` is called exactly once on both the unknown-email and wrong-password paths — rather than asserting on wall-clock duration. Use a spy/mock on the hashing function to confirm call count and argument shape, not a stopwatch.

### 5. Manual timing spot-check
Document the method in the test file's header comment: run both curl calls from Phase 1 task 08's "How to Test" section 50–100 times each locally, discard the first few (JIT warmup), and confirm the mean and distribution are close. This is the manual verification `docs/testing-strategy.md` §6 expects for timing-sensitive behavior, and it is not part of CI.

---

## Files Created

```
src/services/auth.service.ts               modified — dummy hash branch
tests/integration/auth-timing.test.ts
```

---

## How to Test

### Manual — structural

```bash
# both should feel similarly slow; neither should be near-instant
time curl -s -o /dev/null -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"wrong"}'

time curl -s -o /dev/null -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"nobody@example.com","password":"whatever"}'
```

| Case | Expected |
|---|---|
| Known email, wrong password | `verifyPassword` called once, against the real hash |
| Unknown email | `verifyPassword` called once, against `DUMMY_PASSWORD_HASH` |
| Both cases | Identical status, code, message (regression on task 08's existing test) |
| Both cases | Comparable elapsed time under manual spot-check |
| `DUMMY_PASSWORD_HASH` | Not derived from any seeded user's real password or hash |

---

## Acceptance Criteria

- [ ] `verifyPassword` is invoked exactly once on both the unknown-email and wrong-password branches, with no early return before it
- [ ] The dummy hash is a fixed, precomputed constant, never generated per request
- [ ] The dummy branch's verification result is discarded and never grants a session
- [ ] The response body and status for both branches remain byte-identical (regression check on task 08's existing test)
- [ ] The Phase 1 task 08 timing follow-up is resolved and referenced as closed in the auth service's comments
- [ ] `npm run test`, `typecheck`, `lint`, and `build` all pass

---

## Pitfalls

**Do not hash a fresh dummy value on every request.** That reintroduces a CPU-cost vector on top of the very endpoint task 03 rate-limited — precompute the constant once.

**Do not derive the dummy hash from a real seeded user's password.** It must correspond to no real credential; a hash of a random unrelated string works identically without carrying that risk.

**Do not assert on wall-clock time in CI.** Shared CI runners have enough jitter to make a duration assertion flaky; assert on call count and argument shape instead, and reserve wall-clock comparison for manual spot-checks.

**Do not skip this because the response body is already uniform.** A uniform body with a non-uniform timing side channel is still an oracle — it just requires a stopwatch instead of reading the response.

---

## References

- `docs/security.md` §2.3, §1 — uniform login responses; enumeration threat
- Phase 1 task 08, "Timing consideration" section — the original deferral this task closes
- `docs/testing-strategy.md` §6 — why timing itself isn't asserted in the automated suite
- Task 03 — rate limiting shares the login route file this task also modifies
