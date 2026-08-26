# Task 02 — Authorization Hardening Audit

**Phase:** 6 — Quality
**Depends on:** 01
**Blocks:** 03, 07

---

## Objective

Verify that every read and every write on every document-related endpoint runs the same server-side access check, produce a written endpoint × role × expected-status matrix, and close any gap where an endpoint trusts a client-supplied identity.

---

## Context

`docs/security.md` §3.1 states the rule this task enforces: the acting user is resolved server-side from the session on every request, and no endpoint accepts a user ID, owner ID, or email identifying the caller. §3.5 names the exact mistake this guards against — treating a document ID as a bearer capability, so anyone who obtains one (a shared link, a log line, a screenshot) gains permanent access. `docs/architecture.md` AD-2 puts the enforcement point in the service layer specifically so a route handler cannot reach the database without it; this task verifies that boundary held across five phases of feature work, not just at the moment `lib/permissions.ts` was first written. `docs/testing-strategy.md` §10 makes this non-negotiable: `lib/permissions.ts` must be at 100% branch coverage, and every API endpoint must have at least one authorization test — "a new endpoint without one is an incomplete endpoint."

---

## Implementation

### 1. Build the matrix — `tests/integration/authorization-matrix.test.ts`
One row per (endpoint, role) pair from `docs/security.md` §3.4, expanded across all 11 endpoints in `docs/api-design.md` §8: owner, shared `EDIT`, shared `VIEW`, unrelated user, and no session. For endpoints not covered by the original matrix (list documents, list shares, import) reason from `docs/security.md` §3.1's resolution order and record the expected status. This file *is* the audit — a matrix that lives only in prose would drift the first time someone adds an endpoint.

### 2. Re-verify `lib/permissions.ts` coverage — `src/lib/permissions.ts`, `tests/unit/permissions.test.ts`
Confirm every predicate (`canView`, `canEdit`, `canDelete`, `canManageShares`) has both an allow and a deny test per `docs/testing-strategy.md` §3.1's bolded denial cases, and run coverage specifically on this file to confirm 100% branch coverage per §10.

### 3. Confirm `ownerId` is never honoured — `src/app/api/documents/route.ts`, `src/services/document.service.ts`
Add the specific test from `docs/testing-strategy.md` §4.2: `POST /api/documents` with an `ownerId` in the body creates a document owned by the session user, not the supplied value. That document calls this "the kind of thing a well-meaning refactor... reintroduces silently," so it needs a permanent test, not a one-time check.

### 4. Confirm every repository call passes through a service
Grep `src/repositories/` for any import from `src/app/api/**`. Per `docs/architecture.md` §2's layer table, repositories must never be called directly from a route handler; any hit here is a bypass of the authorization enforcement point and must be routed through the relevant service.

### 5. Confirm revoke takes effect immediately — `tests/integration/sharing-authorization.test.ts`
Per `docs/security.md` §3.5 and `docs/testing-strategy.md` §4.3: share a document, confirm access, revoke the share, confirm the *very next* request from the same user returns `403`. Access must be derived from current database state, not cached anywhere.

### 6. Confirm the 403-vs-404 rule is applied consistently
Audit every document-scoped route against `docs/security.md` §10's trade-off: an existing document the caller cannot access returns `403`; a nonexistent one returns `404`. A route written under time pressure sometimes returns `404` for both — this reverts to a stricter but undocumented behavior and should be made consistent.

---

## Files Created

```
tests/integration/authorization-matrix.test.ts
tests/integration/sharing-authorization.test.ts   modified or created — revoke-immediacy case
tests/unit/permissions.test.ts                    modified — coverage gap closure
src/lib/permissions.ts                            modified — any missing predicate branch
```

---

## How to Test

### Manual — the negative case that matters most

```bash
# Charlie (unrelated) requests Alice's document directly
curl -i http://localhost:3000/api/documents/<alice-doc-id> \
  -H "Cookie: session=<charlie-session>"
# expect 403

# Alice revokes Bob's share, Bob immediately retries
curl -i -X DELETE http://localhost:3000/api/documents/<id>/shares/<bob-id> \
  -H "Cookie: session=<alice-session>"
curl -i -X PATCH http://localhost:3000/api/documents/<id> \
  -H "Cookie: session=<bob-session>" -d '{"title":"x"}'
# expect 403 on the second call
```

### Matrix excerpt (the complete version lives in the test file)

| Endpoint | Owner | Shared EDIT | Shared VIEW | Unrelated | No session |
|---|---|---|---|---|---|
| `GET /api/documents/:id` | 200 | 200 | 200 | 403 | 401 |
| `PATCH /api/documents/:id` | 200 | 200 | 403 | 403 | 401 |
| `DELETE /api/documents/:id` | 204 | 403 | 403 | 403 | 401 |
| `GET /api/documents/:id/shares` | 200 | 403 | 403 | 403 | 401 |
| `POST /api/documents/:id/shares` | 201 | 403 | 403 | 403 | 401 |
| `DELETE /api/documents/:id/shares/:userId` | 204 | 403 | 403 | 403 | 401 |

---

## Acceptance Criteria

- [ ] The full endpoint × role × status matrix exists as executable tests, not prose
- [ ] Every cell in `docs/security.md` §3.4 has a passing test, including every bolded denial case in `docs/testing-strategy.md` §3.1
- [ ] `lib/permissions.ts` is at 100% branch coverage
- [ ] `POST /api/documents` with a client-supplied `ownerId` creates a document owned by the session user
- [ ] No repository is imported directly from a route handler
- [ ] A revoked share denies access on the recipient's very next request
- [ ] 403-vs-404 behavior is consistent across every document-scoped route
- [ ] Every one of the 11 endpoints in `docs/api-design.md` §8 has at least one authorization test
- [ ] `npm run test`, `typecheck`, `lint`, and `build` all pass

---

## Pitfalls

**Do not treat a passing matrix cell as proof the check runs in the right place.** A route that hardcodes a status for a specific test fixture would pass and fail in production; verify the check calls into `lib/permissions.ts`, not that it returns the right status by coincidence.

**Do not skip the "no session" column.** An endpoint that silently defaults to some fallback user for an anonymous caller is a more severe bug than a wrong permission, and it is easy to miss if every test supplies a cookie.

**Do not fix a discovered authorization gap by adding a check in the route handler.** Per `docs/architecture.md` AD-2, the fix belongs in the service, backed by `lib/permissions.ts` — a route-level patch reintroduces the exact drift this design avoids.

**Do not consider a role/endpoint combination covered by omission.** If a cell has no test, assume deny-by-default is untested, not assumed correct.

---

## References

- `docs/security.md` §3.1–§3.6 — the authorization rule, enforcement point, and matrix
- `docs/architecture.md` AD-2 — why enforcement lives in the service layer
- `docs/testing-strategy.md` §3.1, §4.2, §10 — the matrix as tests, the `ownerId` case, coverage requirements
- `docs/api-design.md` §8 — the complete endpoint surface the matrix must cover
- Task 01 — validation runs first so a `422` never masks what would otherwise be a `403`
