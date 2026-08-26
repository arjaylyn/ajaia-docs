# Task 02 — Document Repository

**Phase:** 2 — Documents
**Depends on:** 01
**Blocks:** 04

---

## Objective

Implement `src/repositories/document.repository.ts`: the Prisma-backed data-access functions for documents — create, find-by-id (with the caller's own share row), find-owned, find-shared, update, and delete. No business rules, no authorization.

---

## Context

`docs/architecture.md` §2's layer table is explicit about what a repository is for: "queries and shaping. No business rules." A repository that decides *who* can see a document has quietly become a second, undocumented enforcement point — the opposite of `docs/architecture.md` AD-2's single-enforcement-point design. Every function in this file returns data unconditionally; task 04's service is the only caller, and it is the only place that asks "is this allowed?"

The query patterns are already specified — this task implements `docs/data-model.md` §6.1–§6.4 verbatim rather than inventing new ones:

- §6.1's owned-list query deliberately **excludes `content`** from the projection. Fetching every owned document's body to render a list of titles is, in the document's own words, "the single worst performance mistake available in this schema."
- §6.3's `findById` pattern includes `shares: { where: { userId } }` — one round trip returns both the document and the caller's own grant (if any), so the service that consumes it never needs a second query or an in-memory scan of every share on the document.
- §6.2's shared-list query is wired in now, even though no `DocumentShare` row can exist until Phase 4, so the `GET /api/documents` endpoint's `shared` array (task 05) is real code today, not a stub swapped in later.

---

## Implementation

### 1. Create — `src/repositories/document.repository.ts`

```ts
createDocument(ownerId: string, title: string, content: TiptapDoc): Promise<Document>
```

A direct `prisma.document.create`. `ownerId` is a required parameter with no default — there is no code path in this file that can create a document without one.

### 2. Find by ID with the caller's share — `findDocumentById`

```ts
findDocumentById(id: string, userId: string) {
  return prisma.document.findUnique({
    where: { id },
    include: { shares: { where: { userId } } },
  });
}
```

Exactly `docs/data-model.md` §6.3. Returns `null` if the document does not exist; returns the document with `shares: []` if it exists but the caller has no grant. The service (task 04) is what turns "no grant and not the owner" into a `403`.

### 3. Find owned — `findOwnedDocuments`

```ts
findOwnedDocuments(userId: string) {
  return prisma.document.findMany({
    where: { ownerId: userId },
    select: { id: true, title: true, updatedAt: true },
    orderBy: { updatedAt: "desc" },
  });
}
```

Exactly `docs/data-model.md` §6.1. Uses `index(Document.ownerId)`.

### 4. Find shared — `findSharedDocuments`

```ts
findSharedDocuments(userId: string) {
  return prisma.documentShare.findMany({
    where: { userId },
    select: {
      permission: true,
      document: { select: { id: true, title: true, updatedAt: true, owner: { select: { name: true } } } },
    },
    orderBy: { document: { updatedAt: "desc" } },
  });
}
```

Exactly `docs/data-model.md` §6.2. `// TODO(Phase 4): this returns [] until POST /api/documents/:id/shares exists — no change needed here when it does.` Wiring this now means task 05's list endpoint never has to change its shape or its call site in Phase 4, only its output.

### 5. Update — `updateDocument`

```ts
updateDocument(id: string, data: { title?: string; content?: TiptapDoc }): Promise<Document>
```

The parameter type has no `ownerId` field at all — not optional, not present. This is deliberate: a service bug that tried to pass one through would fail to compile, rather than silently succeeding against Prisma's permissive object shape.

### 6. Delete — `deleteDocument`

```ts
deleteDocument(id: string): Promise<Document>
```

A hard delete. `DocumentShare` rows cascade per `docs/data-model.md` §3.2 — this function does not need to (and must not) delete shares itself.

---

## Files Created

```
src/repositories/document.repository.ts
tests/integration/document-repository.test.ts
```

---

## How to Test

Requires the ephemeral PostgreSQL instance from Phase 1 (`docs/testing-strategy.md` §2).

| Case | Expected |
|---|---|
| `createDocument` | Returns a row with a generated `id`, matching `title`/`content`, and both timestamps set |
| `findOwnedDocuments(alice.id)` | Returns only Alice's documents, sorted by `updatedAt` desc |
| `findOwnedDocuments` result | Does not include a `content` key at all |
| `findDocumentById` on an unshared document, called by a non-owner | Returns the document with `shares: []` |
| `findDocumentById` on a nonexistent ID | Returns `null` |
| `findSharedDocuments(bob.id)` with no share rows in the database | Returns `[]` |
| `updateDocument(id, { title })` | Only `title` and `updatedAt` change; `content` and `ownerId` untouched |
| `deleteDocument(id)` on a document with shares (seeded directly for the test) | Document and its shares are both gone afterward |

---

## Acceptance Criteria

- [ ] `createDocument` requires `ownerId` as a parameter, not part of an object that could omit it
- [ ] `findDocumentById` includes only the requesting user's own share row, per `docs/data-model.md` §6.3
- [ ] `findOwnedDocuments` excludes `content` from its projection
- [ ] `findSharedDocuments` is implemented now and returns `[]` against an empty `DocumentShare` table
- [ ] `updateDocument`'s data parameter type has no `ownerId` field
- [ ] `deleteDocument` relies on cascade for `DocumentShare` cleanup rather than deleting shares manually
- [ ] No function in this file references `getCurrentUser`, checks a permission, or imports `lib/permissions.ts`
- [ ] Integration tests cover every row in the table above
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not accept `ownerId` as an updatable field.** Giving `updateDocument` a data type that includes it, even as optional, is the exact shape a future "just spread the body" refactor would exploit. Leave it out of the type entirely.

**Do not add a permission check here "just to be safe."** A defensive check in the repository duplicates the service's logic, and duplicated logic drifts. `docs/architecture.md` AD-2 is explicit that the service is the one enforcement point; the repository trusts its caller.

**Do not fetch `content` in either list query.** It is unnecessary I/O on the hottest read path in the app (the dashboard) and the document itself already calls this out as the single worst mistake available in this schema.

**Do not defer `findSharedDocuments` to Phase 4.** Writing it now against real query semantics — even with an empty table — is what lets task 05 ship the final response shape today.

---

## References

- `docs/data-model.md` §6.1–§6.4 — the exact query patterns implemented here
- `docs/data-model.md` §3.2 — cascade delete behavior for `DocumentShare`
- `docs/architecture.md` §2 — repository layer responsibilities, "no business rules"
- `docs/architecture.md` §7 (AD-2) — single enforcement point rationale
- Task 04 — the only caller of this repository
