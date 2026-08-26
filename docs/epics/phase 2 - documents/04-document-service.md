# Task 04 — Document Service

**Phase:** 2 — Documents
**Depends on:** 01, 02, 03
**Blocks:** 05, 06

---

## Objective

Implement `src/services/document.service.ts`: the orchestration layer that resolves the acting user, enforces access via `lib/permissions.ts`, enforces the content size cap, and maps failures to typed domain errors — sitting between the routes (tasks 05, 06) and the repository (task 02).

---

## Context

`docs/architecture.md` §2's layer table assigns the service "authorization checks, orchestration, domain invariants" and forbids it from touching `Request`/`Response` objects. This file is where `docs/architecture.md` AD-2's single-enforcement-point decision becomes concrete for documents: a route handler cannot reach the repository without going through this service, so a future endpoint cannot accidentally skip an access check.

Two rules from earlier documents become code here, not comments:

- `docs/design.md` §5.2's "critical rule" — `GET /api/documents/:id` must never return a document merely because the ID was known — is what `getDocument` implements by calling `findDocumentById` and then `resolveAccess`/`canRead` before returning anything.
- `docs/security.md` §3.1 — "`document.ownerId` arriving from the client is always ignored" — is what `createDocument`'s signature enforces structurally: it takes `userId` as its own parameter, never as part of the input object, so there is no field to ignore in the first place.

---

## Implementation

### 1. List — `listDocuments(userId)`

```
repository.findOwnedDocuments(userId)
repository.findSharedDocuments(userId)
   ↓
shape into { owned, shared } per docs/api-design.md §2.1
```

`shared` is `[]` today because task 02's `findSharedDocuments` queries an empty table — the shaping logic itself is complete and untouched by Phase 4.

### 2. Create — `createDocument(userId, input: { title: string; content: TiptapDoc })`

```
enforce content size cap (see §5 below)
   ↓
repository.createDocument(userId, input.title, input.content)
   ↓
return { id, title, createdAt, updatedAt }
```

The input type has no `ownerId` field — `userId` is a separate, required parameter sourced only from the session in the route handler. There is no code path through which a request body can influence ownership.

### 3. Read — `getDocument(id, userId)`

```
document = repository.findDocumentById(id, userId)
   ↓
document === null?          → throw NotFoundError
   ↓
resolveAccess(document, userId) === null?  → throw ForbiddenError
   ↓
return { id, title, content, permission: resolveAccess(...), updatedAt }
```

Existence is checked **before** permission, matching the order in `docs/security.md` §3.3. This is what makes the 403-vs-404 split in §6 below correct instead of arbitrary.

### 4. Update — `updateDocument(id, userId, input: { title?: string; content?: TiptapDoc })`

```
document = repository.findDocumentById(id, userId)
   ↓
document === null?          → throw NotFoundError
   ↓
canEdit(document, userId) === false?  → throw ForbiddenError
   ↓
input.content provided?     → enforce content size cap
   ↓
repository.updateDocument(id, { title: input.title, content: input.content })
   ↓
return { id, updatedAt }
```

`updateDocument`'s repository call is built from `input.title`/`input.content` only — never `id`, `userId`, or anything resembling `ownerId`, matching task 02's repository signature exactly.

### 5. Content Size Cap

`docs/data-model.md` §4.3 and `docs/security.md` §4 place a hard cap on the serialized size of `content` here, in the service, because it depends on the encoded byte length rather than the parsed shape Zod already validated in task 01. Compute `JSON.stringify(content).length` (or byte length via `Buffer.byteLength`) against a fixed constant and throw `ValidationError` if it is exceeded. Apply the same check in both `createDocument` and `updateDocument`.

### 6. Delete — `deleteDocument(id, userId)`

```
document = repository.findDocumentById(id, userId)
   ↓
document === null?          → throw NotFoundError
   ↓
canDelete(document, userId) === false?  → throw ForbiddenError
   ↓
repository.deleteDocument(id)
```

Owner-only, per `docs/security.md` §3.4 — a shared `EDIT` user can modify content but not destroy the document.

### 7. Last-Write-Wins Is a Deliberate Non-Feature

This service performs a plain overwrite on every `updateDocument` call — no version field, no optimistic-concurrency check, no conflict detection. That is not an oversight: `docs/design.md` §10 and §17 document last-write-wins as the accepted consequence of excluding real-time collaboration, and adding a version check here would be building half of a feature (conflict *detection* without resolution) that the design explicitly defers. Do not add one.

---

## Files Created

```
src/services/document.service.ts
tests/unit/document-service.test.ts
```

---

## How to Test

Unit-testable with a fake/mocked repository — no database required for this layer's own tests (integration coverage against the real database is task 12's responsibility).

| Scenario | Expected |
|---|---|
| `createDocument` called with a `title`/`content` only | Repository receives the session's `userId`, never a client-supplied one — there is no field to smuggle one through |
| `getDocument` on a nonexistent ID | Throws `NotFoundError` |
| `getDocument` on an existing document, caller not owner and not shared | Throws `ForbiddenError` |
| `getDocument` on an owned document | Returns `permission: "OWNER"` |
| `updateDocument` by a shared `VIEW` user | Throws `ForbiddenError` |
| `updateDocument` by a shared `EDIT` user | Succeeds |
| `updateDocument` with content over the size cap | Throws `ValidationError` |
| `deleteDocument` by a shared `EDIT` user | Throws `ForbiddenError` |
| `deleteDocument` by the owner | Succeeds |

---

## Acceptance Criteria

- [ ] `createDocument`'s input type has no `ownerId` field
- [ ] `getDocument` throws `NotFoundError` before ever calling a permission predicate
- [ ] `getDocument`/`updateDocument`/`deleteDocument` all call into `lib/permissions.ts` rather than comparing `ownerId` inline
- [ ] The content size cap is enforced in both `createDocument` and `updateDocument`, not in Zod
- [ ] `deleteDocument` uses `canDelete`, not `canEdit`
- [ ] No function in this file constructs a `Response` or imports anything from `next/server`
- [ ] Unit tests cover every row in the table above
- [ ] `npm run test:unit`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not accept `ownerId` anywhere in `createDocument`'s input type.** Session-derived `userId` must be the only source of ownership; a field that could theoretically hold a different value is the bug, even if every current caller happens to pass the right one.

**Do not check `document.ownerId === userId` inline instead of calling `lib/permissions.ts`.** It duplicates logic that is already tested exhaustively in task 03 and reintroduces exactly the drift `docs/architecture.md` AD-2 exists to prevent.

**Do not swap the existence-then-permission order.** Checking permission before existence would make an unrelated user's request to a nonexistent ID indistinguishable from a request to a real one they can't see, which breaks the 403-vs-404 policy this task implements.

**Do not implement optimistic concurrency or a version check.** Last-write-wins is the documented, accepted Phase 2 (and later) behavior — see `docs/design.md` §10, §17.

---

## References

- `docs/architecture.md` §2, §7 (AD-2) — service responsibilities and the single-enforcement-point rule
- `docs/design.md` §5.2 — the critical rule that IDs are not capabilities
- `docs/design.md` §10, §17 — last-write-wins as an accepted limitation
- `docs/security.md` §3.1, §3.3, §3.4 — ownerId ignored, resolution order, permission matrix
- `docs/api-design.md` §6.2 — the 403-vs-404 trade-off this service implements
- `docs/data-model.md` §4.3, `docs/security.md` §4 — content size cap placement
