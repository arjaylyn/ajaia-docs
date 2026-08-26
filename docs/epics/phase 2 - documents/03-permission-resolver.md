# Task 03 — Permission Resolver

**Phase:** 2 — Documents
**Depends on:** 01
**Blocks:** 04

---

## Objective

Implement `src/lib/permissions.ts` as a pure module resolving owner/share access per `docs/design.md` §5.2, plus its full unit test suite reproducing the matrix in `docs/testing-strategy.md` §3.1 at 100% branch coverage.

---

## Context

This is, by the design documents' own repeated statement, the single highest-value test target in the codebase (`docs/design.md` §13.1, `docs/testing-strategy.md` §3, §10). A bug here does not crash anything — it silently exposes or blocks a private document, and nothing short of a targeted test would ever surface it.

`docs/architecture.md` §2's layer table draws the boundary precisely: `lib/permissions.ts` holds "pure permission predicates" and must contain "I/O of any kind" — meaning none. No Prisma import, no `getCurrentUser` call, nothing async. That purity is what makes 100% branch coverage cheap: every test in this file constructs a plain object and calls a function, with no database, no server, and no fixtures (`docs/architecture.md` §2, `docs/testing-strategy.md` §3).

Phase 2 has no UI path that creates a `DocumentShare` row — sharing is Phase 4. That does not weaken this task: the `DocumentShare` table has existed since Phase 1's full-schema migration, so the EDIT/VIEW/unrelated-user branches are tested here by constructing share objects directly, exactly as `docs/testing-strategy.md` §3.1 prescribes. Phase 4 then only has to make `POST /api/documents/:id/shares` write real rows — it does not touch this file's resolution logic at all.

---

## Implementation

### 1. Input shape

This module accepts a minimal shape, not a full Prisma type, so it stays decoupled from the ORM and importable with zero dependencies:

```ts
export type DocumentAccessContext = {
  ownerId: string;
  shares: { userId: string; permission: "VIEW" | "EDIT" }[];
};
```

### 2. Resolution — `resolveAccess`

```
resolveAccess(document: DocumentAccessContext, userId: string): "OWNER" | "EDIT" | "VIEW" | null

Is userId === document.ownerId?      YES → "OWNER"
       ↓ NO
Find a share where share.userId === userId
       ↓ found
Return share.permission              ("EDIT" or "VIEW")
       ↓ not found
Return null
```

This implements the resolution order from `docs/security.md` §3.3 exactly, minus the existence check — `resolveAccess` assumes the document exists; task 04's service handles the `404` case before calling it.

### 3. Predicates built on `resolveAccess`

```ts
canRead(document, userId): boolean    // OWNER, EDIT, or VIEW
canEdit(document, userId): boolean    // OWNER or EDIT only
canDelete(document, userId): boolean  // OWNER only
canManageShares(document, userId): boolean // OWNER only
```

`canDelete` and `canManageShares` are defined now, unused by any Phase 2 route, because they are part of the same predicate family and the phase brief requires "resolution complete." Phase 4's share-management endpoints and Phase 2's delete endpoint (task 06) both call into predicates that already exist and are already tested.

### 4. Why a Separate Predicate Per Operation

A single `hasAccess(document, userId, level)` function would work, but `docs/security.md` §3.4's permission matrix has four independent columns (read, edit, delete, manage shares) with different owner-only cutoffs. Four named functions make every call site self-documenting — `canDelete(doc, userId)` reads correctly at the call site in a route handler; `hasAccess(doc, userId, "DELETE")` does not.

---

## Files Created

```
src/lib/permissions.ts
tests/unit/permissions.test.ts
```

---

## How to Test

Every row is `docs/testing-strategy.md` §3.1's matrix, reproduced here as the acceptance table:

| Case | `canRead` | `canEdit` | `canDelete` | `canManageShares` |
|---|---|---|---|---|
| Owner | allow | allow | allow | allow |
| Shared EDIT | allow | allow | **deny** | **deny** |
| Shared VIEW | allow | **deny** | **deny** | **deny** |
| Unrelated user (no share row) | **deny** | **deny** | **deny** | **deny** |

Construct the unrelated-user case with an empty `shares` array and the shared cases with a `shares` array containing a row for a *different* `userId` as well as the caller's, to prove the resolver matches on `userId` and not merely on "any share exists."

Run with coverage:

```bash
npx vitest run tests/unit/permissions.test.ts --coverage
```

and confirm `src/lib/permissions.ts` shows 100% branch coverage — `docs/testing-strategy.md` §10 makes this non-negotiable.

---

## Acceptance Criteria

- [ ] `src/lib/permissions.ts` has zero imports of Prisma, `lib/auth.ts`, or any async function
- [ ] `resolveAccess` returns `"OWNER"`, `"EDIT"`, `"VIEW"`, or `null` per the resolution order in `docs/security.md` §3.3
- [ ] `canRead`, `canEdit`, `canDelete`, `canManageShares` are each exported and independently correct against the full matrix
- [ ] A shared `EDIT` user fails `canDelete` and `canManageShares`
- [ ] A shared `VIEW` user fails `canEdit`, `canDelete`, and `canManageShares`
- [ ] An unrelated user (empty or non-matching `shares`) fails every predicate
- [ ] `lib/permissions.ts` has 100% branch coverage
- [ ] `npm run test:unit`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not import Prisma or perform any I/O in this module.** The moment this file touches the database it stops being unit-testable without one, and the whole reason it is the cheapest, highest-value test suite in the codebase disappears.

**Do not let a shared `EDIT` user pass `canDelete` or `canManageShares`.** This is the specific, named distinction `docs/security.md` §3.4 draws between editing content and destroying or re-permissioning a document — collapsing it is the single most likely regression in this file.

**Do not treat "no shares exist yet" as a reason to skip testing the shared-user branches.** Construct `DocumentAccessContext` objects with share rows by hand; the resolver must be correct for real rows the moment Phase 4 starts writing them, and that correctness has to be proven before Phase 4 exists, not after.

**Do not add caching or memoization to any predicate.** `docs/security.md` §3.5 requires access to be derived from current state on every call; a cached "yes" would survive a revoked share.

---

## References

- `docs/design.md` §5.2 — access resolution order
- `docs/design.md` §13.1 — why this module is the highest-value test target
- `docs/security.md` §3.3, §3.4, §3.5 — resolution order, permission matrix, no caching
- `docs/architecture.md` §2 — `lib/permissions.ts` layer responsibility ("pure ... no I/O")
- `docs/testing-strategy.md` §3.1, §10 — the test matrix and the 100%-branch-coverage requirement
