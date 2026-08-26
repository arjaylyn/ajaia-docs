# Task 01 — Sharing Repository and User-by-Email Lookup

**Phase:** 4 — Sharing
**Depends on:** —
**Blocks:** 03, 06

---

## Objective

Create `src/repositories/sharing.repository.ts` for all `DocumentShare` data access, and add a public, password-hash-free user-by-email lookup that the sharing service can call without ever touching a credential.

---

## Context

Every later task in this phase sits on top of this one. `docs/architecture.md` §2 is explicit that repositories own "queries and shaping, no business rules" — the upsert-on-share, the 404-on-unknown-email, and the owner-only check all belong in the service (task 03), not here.

The user-by-email lookup deserves its own attention rather than reuse. `src/repositories/user.repository.ts` already exports a lookup by email from Phase 1 (`docs/epics/phase 1 - foundation/08-auth-api-endpoints.md`), but that method exists to return the full row — **including `passwordHash`** — so `auth.service.ts` can verify a password. Calling that same method from the sharing path would mean a hash sits in memory on a code path that has no reason to see one. This task adds a second, narrower method that projects only `{ id, name, email }`.

`docs/data-model.md` §6.2 and §6.4 give the two query shapes this repository must support: the "shared with me" projection (needed by task 06) and the upsert keyed on the composite unique constraint (needed by task 03).

---

## Implementation

### 1. `src/repositories/user.repository.ts` (modified)

Add `findPublicByEmail(email: string)`:

```
findPublicByEmail(email)
   ↓
prisma.user.findUnique({ where: { email }, select: { id, name, email } })
   ↓
returns User | null   — never passwordHash
```

Do not change the existing `findByEmail` used by `auth.service.ts`. The two methods exist for two different trust levels of caller.

### 2. `src/repositories/sharing.repository.ts`

```
upsertShare(documentId, userId, permission)
   ↓
prisma.documentShare.upsert({
  where:  { documentId_userId: { documentId, userId } },
  create: { documentId, userId, permission },
  update: { permission }
})
```

```
findByDocumentId(documentId)
   ↓
prisma.documentShare.findMany({
  where: { documentId },
  select: { userId, permission, createdAt, user: { select: { name, email } } },
  orderBy: { createdAt: "asc" }
})
```

Used by task 04's `GET /shares` — shapes the row exactly as `docs/api-design.md` §3.1 documents it, so the service does no reshaping.

```
findByDocumentAndUser(documentId, userId)
   ↓
prisma.documentShare.findUnique({ where: { documentId_userId: { documentId, userId } } })
```

Used to resolve a single caller's grant during document access checks (already partially built in Phase 2's document access path — this method formalizes it for the sharing layer's own use, e.g. self-share detection).

```
deleteShare(documentId, userId)
   ↓
prisma.documentShare.deleteMany({ where: { documentId, userId } })
```

`deleteMany`, not `delete` — a `delete` on a non-existent composite key throws; `deleteMany` returns a zero count, which lets task 05 be idempotent without a try/catch around a Prisma "record not found" error.

```
findSharedWithUser(userId)
   ↓
prisma.documentShare.findMany({
  where: { userId },
  select: {
    permission: true,
    document: { select: { id: true, title: true, updatedAt: true, owner: { select: { name: true } } } }
  },
  orderBy: { document: { updatedAt: "desc" } }
})
```

This is the exact query in `docs/data-model.md` §6.2, using `index(DocumentShare.userId)`. Task 06 maps its result into the `shared` array shape.

### 3. Why this repository does not decide anything

None of these methods check who is calling. A route handler could theoretically import this repository directly and call `deleteShare` with any two IDs it likes — which is exactly why `docs/architecture.md` §2 calls repositories "unsafe by default" and forbids calling them anywhere but from a service.

---

## Files Created

```
src/repositories/sharing.repository.ts
src/repositories/user.repository.ts       modified — add findPublicByEmail
tests/unit/sharing-repository.test.ts
```

---

## How to Test

### Unit / integration (against the ephemeral test database)

| Case | Expected |
|---|---|
| `upsertShare` on a new pair | Row created with the given permission |
| `upsertShare` on an existing pair | Row count unchanged, `permission` updated |
| `findByDocumentId` | Returns all grants for that document, each with `user.name`/`user.email`, ordered oldest first |
| `findByDocumentAndUser` — no grant | Returns `null` |
| `deleteShare` — existing grant | Row removed |
| `deleteShare` — no matching grant | No error, resolves normally |
| `findSharedWithUser` | Returns only documents shared with that user, each including `permission` and `document.owner.name` |
| `findPublicByEmail` — registered email | Returns `{ id, name, email }` only |
| `findPublicByEmail` — unregistered email | Returns `null` |
| `findPublicByEmail` result | Never contains `passwordHash` — assert the key is absent, not just falsy |

```bash
npm run test -- sharing-repository
```

---

## Acceptance Criteria

- [ ] `sharing.repository.ts` exports `upsertShare`, `findByDocumentId`, `findByDocumentAndUser`, `deleteShare`, `findSharedWithUser`
- [ ] `upsertShare` relies on the `documentId_userId` composite key, not a find-then-create/update round trip
- [ ] `deleteShare` uses `deleteMany` and never throws when no row matches
- [ ] `findPublicByEmail` is a new method on `user.repository.ts`, distinct from the auth-path `findByEmail`
- [ ] `findPublicByEmail`'s Prisma `select` excludes `passwordHash` at the query level, not by post-filtering the object
- [ ] No method in `sharing.repository.ts` takes or checks a "requesting user" — authorization is not this file's job
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not reuse `auth.service.ts`'s `findByEmail` for the share flow.** It returns `passwordHash`. Even if the sharing service never reads that field, having it in scope is an unforced risk — a future log statement or object spread could leak it.

**Do not implement `upsertShare` as a manual find-then-write.** That reintroduces a race between the check and the write, and defeats the entire reason the composite unique constraint exists (`docs/data-model.md` §3.2).

**Do not put the self-share or unknown-email checks in this file.** Those are business rules and belong in `sharing.service.ts` (task 03). This repository returns `null` for "not found" and lets the caller decide what that means.

**Do not select `content` in `findSharedWithUser`.** The dashboard list needs metadata only — the same reasoning as `docs/data-model.md` §6.1 for owned documents applies identically here.

---

## References

- `docs/data-model.md` §6.2 — the "shared with me" query this repository implements verbatim
- `docs/data-model.md` §6.4 — the share upsert query
- `docs/data-model.md` §3.2 — why the composite unique constraint makes upsert correct
- `docs/architecture.md` §2 — repository layer responsibilities
- Phase 1, Task 08 (`08-auth-api-endpoints.md`) — the existing `user.repository.ts` `findByEmail` this task deliberately does not reuse
