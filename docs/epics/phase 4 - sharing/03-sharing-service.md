# Task 03 — Sharing Service

**Phase:** 4 — Sharing
**Depends on:** 01, 02
**Blocks:** 04, 05

---

## Objective

Implement `src/services/sharing.service.ts`: `listShares`, `addShare`, `removeShare`, holding every business rule from `docs/api-design.md` §3 — owner-only, unknown-email `404`, self-share `422`, re-share upsert.

---

## Context

This is where task 01's repository and task 02's predicate meet. `docs/architecture.md` §2 puts "authorization checks, orchestration, domain invariants" in the service layer specifically so that a route handler cannot reach the database without passing through it — a new route cannot accidentally skip the owner check because there is no path to the data that bypasses this file.

The three behavioural rules in `docs/api-design.md` §3.2 each guard against a distinct mistake:

- **Unknown email → 404, not a silent no-op or a 201.** Users are seeded; there is no invitation flow, so pretending the share succeeded would leave the owner believing someone has access who does not.
- **Self-share → 422.** The owner already has full access; without this check, the share list would accumulate a meaningless row every time someone fat-fingers their own email.
- **Re-share → upsert, not `409`.** The database's composite unique constraint would otherwise surface as a raw conflict on the ordinary, expected action of changing someone's permission.

---

## Implementation

### 1. `listShares(callerId, documentId)`

```
listShares(callerId, documentId)
   ↓
document = document.repository.findById(documentId)
   ↓
not found?              → throw NotFoundError
   ↓
canManageShares(caller, document)?   NO → throw ForbiddenError
   ↓
sharing.repository.findByDocumentId(documentId)
   ↓
return shares[]
```

Reuses `document.repository.findById` from Phase 2 — this service does not duplicate document lookup logic.

### 2. `addShare(callerId, documentId, email, permission)`

```
addShare(callerId, documentId, email, permission)
   ↓
document = document.repository.findById(documentId)
   ↓
not found?                          → throw NotFoundError
   ↓
canManageShares(caller, document)?  NO → throw ForbiddenError
   ↓
target = user.repository.findPublicByEmail(email)
   ↓
not found?                          → throw NotFoundError("USER_NOT_FOUND")
   ↓
target.id === callerId?             YES → throw ValidationError("CANNOT_SHARE_WITH_SELF")
   ↓
sharing.repository.upsertShare(documentId, target.id, permission)
   ↓
return { userId: target.id, email: target.email, permission }
```

Two `NotFoundError`s occur in this flow — document-not-found and user-not-found — and they must map to distinct `code` values (`docs/api-design.md` §3.2 uses `USER_NOT_FOUND` for the latter) even though both return HTTP `404`. Do not collapse them into one generic message; the route handler and any future client-side error copy need to distinguish "that document doesn't exist" from "that email isn't registered."

### 3. `removeShare(callerId, documentId, targetUserId)`

```
removeShare(callerId, documentId, targetUserId)
   ↓
document = document.repository.findById(documentId)
   ↓
not found?                          → throw NotFoundError
   ↓
canManageShares(caller, document)?  NO → throw ForbiddenError
   ↓
sharing.repository.deleteShare(documentId, targetUserId)
   ↓
return void
```

No "share not found" branch. `docs/api-design.md` §3.3 makes revocation idempotent — removing a grant that does not exist returns `204` because the caller's desired end state (`targetUserId` has no access) is already true. `deleteShare`'s zero-row-affected return (task 01) makes this fall out naturally; do not add a check that turns a no-op into a `404`.

### 4. Enumeration risk — acknowledged, not fixed here

`addShare`'s `USER_NOT_FOUND` response confirms whether an email is registered to anyone who can call this endpoint — but only the document's owner can call it, and only for a document they already own. `docs/security.md` §7 requires rate limiting on this endpoint specifically because of this residual risk. That limiter is **Phase 6** — leave a `TODO` referencing it in the route handler (task 04), not in this service. The service's job is correctness; throttling is a cross-cutting concern that belongs at the edge.

---

## Files Created

```
src/services/sharing.service.ts
tests/integration/sharing-service.test.ts
```

---

## How to Test

### Integration tests (ephemeral database)

| Case | Expected |
|---|---|
| Owner shares with a registered user | Row created, service returns `{ userId, email, permission }` |
| Owner re-shares the same user with a different permission | No duplicate row; permission updated; no thrown error |
| Owner shares with an unregistered email | Throws `NotFoundError` with `USER_NOT_FOUND` |
| Owner shares with their own email | Throws `ValidationError` with `CANNOT_SHARE_WITH_SELF` |
| Non-owner (shared `EDIT`) calls `addShare` | Throws `ForbiddenError` |
| Non-owner calls `listShares` | Throws `ForbiddenError` |
| Caller for a nonexistent document | Throws `NotFoundError` |
| Owner revokes an existing share | Row removed |
| Owner revokes a share that never existed | Resolves without error — no exception thrown |
| Non-owner calls `removeShare` | Throws `ForbiddenError`, row (if any) untouched |

```bash
npm run test -- sharing-service
```

---

## Acceptance Criteria

- [ ] `listShares`, `addShare`, `removeShare` all call `canManageShares` before touching `sharing.repository`
- [ ] Document-not-found and user-not-found produce distinct error codes, both mapping to `404`
- [ ] Self-share produces a `ValidationError`/`422`, checked by user ID, not by email string comparison
- [ ] Re-sharing an existing recipient upserts and never surfaces a database constraint error to the caller
- [ ] `removeShare` on a non-existent grant does not throw
- [ ] No method in this service constructs an HTTP `Response` or reads `Request` headers/cookies directly
- [ ] A `TODO` in this file (or a comment pointing to task 04) notes that rate limiting on `addShare`'s call path is Phase 6, not implemented here
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not check self-share by comparing email strings.** Compare `target.id === callerId`. Email comparison is fragile to casing and is redundant once you already have the resolved user record.

**Do not return `403` for an unknown email.** It must be `404` — `docs/api-design.md` §3.2 is explicit, and conflating "you can't do this" with "that doesn't exist" makes the error message actively misleading to the owner.

**Do not let a duplicate share attempt throw a raw Prisma unique-constraint error up to the route handler.** If you see `P2002` in a test failure, the upsert is not wired correctly — go back to task 01's `upsertShare`, do not add a catch block here to paper over it.

**Do not implement rate limiting in this service "since it's mentioned here."** It is explicitly Phase 6 work; a partial implementation in the service layer would be the wrong layer for it in any case — rate limiting is a route/middleware concern.

---

## References

- `docs/api-design.md` §3.2 — the exact behavioural table (unknown email, self-share, re-share) this service implements
- `docs/data-model.md` §6.4 — the upsert query behind `addShare`
- `docs/security.md` §7 — why `addShare` needs rate limiting, deferred to Phase 6
- `docs/architecture.md` §2, AD-2 — service-layer authorization enforcement
- Task 01 — the repository methods this service composes
- Task 02 — `canManageShares`, the sole predicate this service depends on
