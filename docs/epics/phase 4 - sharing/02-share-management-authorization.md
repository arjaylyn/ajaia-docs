# Task 02 — Share-Management Authorization

**Phase:** 4 — Sharing
**Depends on:** —
**Blocks:** 03, 09

---

## Objective

Add `canManageShares` to `lib/permissions.ts` and write the unit test suite that covers every cell of the permission matrix in `docs/design.md` §5.3, not just the new predicate.

---

## Context

`lib/permissions.ts` is "the highest-value unit-test target in the codebase" (`docs/design.md` §11) precisely because it is pure — no database, no HTTP, no fixtures (`docs/architecture.md` §2). Phase 2 already implemented `canView` and `canEdit` against the owner-or-share resolution order in `docs/design.md` §5.2, because `GET`/`PATCH /api/documents/:id` have had to reject unrelated users since document access first existed. This task does two things: adds the one predicate Phase 2 had no reason to write, and closes out the matrix so the whole thing is verified in one place before the sharing UI starts calling it.

The risk this guards against is narrow and specific: **a shared `EDIT` user re-sharing the document.** Nothing in the data model prevents a `DocumentShare` row from being created by anyone with database access — the only thing stopping it is this predicate being checked, correctly, on every share-management call. `docs/security.md` §3.4 states the rule plainly: share management is owner-only, with no exception for `EDIT`. A single missed check on one route reopens the exact privilege-escalation path the design closes structurally.

`docs/testing-strategy.md` §10 makes this file's coverage bar explicit and non-negotiable: **100% branch coverage.** An untested branch here is a security hole, not a gap.

---

## Implementation

### 1. New predicate — `lib/permissions.ts`

```
canManageShares(user, document)
   ↓
document.ownerId === user.id ?
   YES → allow
   NO  → deny
```

Deliberately does **not** accept a `shares` array. Unlike `canView`/`canEdit`, whether the caller holds a share is irrelevant to this decision — `EDIT` and `VIEW` are both denied identically. Giving the function a parameter it never reads would misstate what the check actually depends on.

```ts
export function canManageShares(user: SessionUser, document: DocumentOwnerRef): boolean {
  return document.ownerId === user.id;
}
```

### 2. Confirm the existing predicates against §5.3

Verify `canView` and `canEdit` (Phase 2) already implement:

```
canView(user, document, shares)
   owner            → true
   share (any perm) → true
   no share         → false

canEdit(user, document, shares)
   owner              → true
   share, EDIT        → true
   share, VIEW        → false
   no share           → false
```

If either diverges from `docs/design.md` §5.3 — most commonly, `canEdit` returning `true` for a `VIEW` share — fix it here rather than in task 09. This is the one place the fix belongs, and task 09 depends on it being correct.

### 3. `canDelete` — verify only, do not change scope

`docs/design.md` §5.3 lists Delete as owner-only. `DELETE /api/documents/:id` is Phase 2 CRUD, so `canDelete` should already exist. Include it in this task's test suite for completeness — the matrix is only proven once every row is covered — but do not add delete functionality or routes if any piece is missing; flag it back to Phase 2 rather than building it here.

### 4. Unit test suite — the full matrix

One consolidated spec exercising every cell in `docs/design.md` §5.3 / `docs/testing-strategy.md` §3.1:

```
Owner:        read ✅  edit ✅  delete ✅  manage shares ✅
Shared EDIT:  read ✅  edit ✅  delete ❌  manage shares ❌
Shared VIEW:  read ✅  edit ❌  delete ❌  manage shares ❌
Unrelated:    read ❌  edit ❌  delete ❌  manage shares ❌
```

The four bolded denials from `docs/testing-strategy.md` §3.1 — shared `EDIT` cannot delete, shared `EDIT` cannot manage shares, shared `VIEW` cannot edit, unrelated cannot read — are the assertions that matter most. Structure the test file so each is its own named test, not a loop iteration, so a failure names the exact denial that broke.

---

## Files Created

```
src/lib/permissions.ts                    modified — add canManageShares
tests/unit/permissions.test.ts            modified — full §5.3 matrix, including canManageShares
```

---

## How to Test

```bash
npm run test -- permissions
npm run test:unit -- --coverage
```

| Case | Expected |
|---|---|
| Owner manages shares | `true` |
| Shared `EDIT` manages shares | `false` |
| Shared `VIEW` manages shares | `false` |
| Unrelated user manages shares | `false` |
| `canManageShares` called with a user holding no share record at all | `false` — no exception, no crash on a missing `shares` argument |
| Full matrix (owner/EDIT/VIEW/unrelated × read/edit/delete/manage-shares) | Matches `docs/design.md` §5.3 exactly, 16 cells |
| Coverage report for `lib/permissions.ts` | 100% branches |

---

## Acceptance Criteria

- [ ] `canManageShares(user, document)` returns `true` only when `document.ownerId === user.id`
- [ ] `canManageShares` does not accept or inspect a `shares` array
- [ ] `canEdit` denies a `VIEW` share (verified or fixed here, not deferred)
- [ ] All 16 cells of the `docs/design.md` §5.3 matrix have an explicit, individually named test
- [ ] The four bolded denial cases from `docs/testing-strategy.md` §3.1 each have their own test
- [ ] `lib/permissions.ts` shows 100% branch coverage in the coverage report
- [ ] No I/O, database call, or `async` appears anywhere in `lib/permissions.ts`
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not let `canManageShares` accept a `permission` argument "for consistency" with `canEdit`.** A function signature that accepts data it never uses invites a future caller to assume it matters, which is exactly the kind of confusion that produces a privilege-escalation bug later.

**Do not test the matrix as a single parameterized loop with one assertion.** `docs/testing-strategy.md` §3.1 calls the denial cases "the point of the suite" — a loop failure reports "matrix test failed," an individually named test reports "shared EDIT can manage shares," which is the difference between noticing a regression in code review and noticing it in production.

**Do not add a `canReshare` or any variant that treats `EDIT` shares as partially trusted for share management.** `docs/security.md` §3.4 is unambiguous: owner-only, no exceptions.

**Do not skip verifying `canView`/`canEdit` because "Phase 2 already tested them."** This task is the one place the full matrix — old predicates and new — is asserted together, and it is the dependency task 09 relies on being correct.

---

## References

- `docs/design.md` §5.3 — the permission matrix this task fully implements and tests
- `docs/security.md` §3.4 — owner-only share management, no exception for shared `EDIT`
- `docs/testing-strategy.md` §3.1 — the exact matrix and the bolded denial cases
- `docs/testing-strategy.md` §10 — 100% branch coverage requirement for this file
- `docs/architecture.md` §2, AD-2 — why this logic is pure and lives outside the service layer
