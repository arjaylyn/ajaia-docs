# Task 06 — Populate the `shared` Array in `GET /api/documents`

**Phase:** 4 — Sharing
**Depends on:** 01
**Blocks:** 08

---

## Objective

Extend `document.service.ts`'s list method so `GET /api/documents` returns both `owned` and `shared` arrays, the latter carrying `sharedBy` and `permission`, per `docs/api-design.md` §2.1.

---

## Context

Phase 2 built `GET /api/documents` returning only `owned` — there was nothing to share yet. This task is the read-side half of sharing becoming visible; task 07 and 08 (the dialog and the dashboard section) are UI on top of a payload this task must produce correctly first.

`docs/api-design.md` §2.1 is specific about the shape and about what is deliberately absent: `content` is never included in either array, because the list only needs metadata and fetching every document body for a dashboard card "would be the single worst performance mistake available in this schema" (`docs/data-model.md` §6.1). Both arrays are returned even when empty — never an omitted key — so the client has no `undefined`-handling branch (`docs/api-design.md` §2.1).

---

## Implementation

### 1. `src/services/document.service.ts` (modified)

The existing `listForUser(userId)` method currently does:

```
listForUser(userId)
   ↓
document.repository.findOwnedByUser(userId)
   ↓
return { owned }
```

Extend it to:

```
listForUser(userId)
   ↓
[owned, sharedRows] = Promise.all([
  document.repository.findOwnedByUser(userId),
  sharing.repository.findSharedWithUser(userId)
])
   ↓
shared = sharedRows.map(row => ({
  id:         row.document.id,
  title:      row.document.title,
  updatedAt:  row.document.updatedAt,
  sharedBy:   row.document.owner.name,
  permission: row.permission
}))
   ↓
return { owned, shared }
```

Run the two queries with `Promise.all`, not sequentially — they are independent reads against different indexes (`docs/data-model.md` §3.2: `Document.ownerId` and `DocumentShare.userId`) and there is no reason to pay their latency serially.

### 2. Sort order

Both arrays are sorted by `updatedAt` descending, per `docs/api-design.md` §2.1. `findOwnedByUser` (Phase 2) and `findSharedWithUser` (task 01) already apply this ordering at the query level — do not re-sort in the service, and do not merge the two arrays into one sorted list. They are deliberately separate sections (`docs/design.md` §9.1), not a single feed.

### 3. Route — no change expected

`src/app/api/documents/route.ts`'s `GET` handler (Phase 2) already calls `document.service.listForUser` and returns its result directly. If the route currently destructures only `{ owned }` from the service's return value, update it to pass through `{ owned, shared }` unchanged — the route still does no shaping of its own.

### 4. Types

Add or extend the list-item types in `src/types/document.ts` (or `src/types/sharing.ts`, whichever already holds the `Permission` type) so `shared` items are a distinct type from `owned` items — `sharedBy` and `permission` do not exist on an owned document, and a shared type union prevents the dashboard component (task 08) from having to guard against a missing field at render time.

---

## Files Created

```
src/services/document.service.ts      modified — shared array added to listForUser
src/types/document.ts                 modified — SharedDocumentListItem type (or equivalent)
tests/integration/document-list-api.test.ts   modified — shared array assertions
```

---

## How to Test

### Manual

```bash
# Alice has no shares from anyone — shared should be []
curl -s http://localhost:3000/api/documents -H "Cookie: <alice-session-cookie>" | jq .shared

# After Alice shares a document with Bob, Bob's list should show it
curl -s http://localhost:3000/api/documents -H "Cookie: <bob-session-cookie>" | jq .shared
```

### Integration tests

| Case | Expected |
|---|---|
| User with no shares | `shared: []`, not omitted, not `null` |
| User with one share | `shared` contains one entry with correct `id`, `title`, `updatedAt`, `sharedBy`, `permission` |
| `sharedBy` value | Matches the **owner's** `name`, not the recipient's |
| `permission` value | Matches the exact `DocumentShare.permission` — `VIEW` or `EDIT` |
| A document shared with the user but also independently owned by them (edge case, if seed data allows) | Appears once in `owned`, not duplicated into `shared` |
| Response never includes `content` | Assert the key is absent from every item in both arrays |
| Multiple shared documents | Ordered by `updatedAt` descending |

---

## Acceptance Criteria

- [ ] `GET /api/documents` returns both `owned` and `shared`, always as arrays, never omitted or `null`
- [ ] `shared` items include `sharedBy` (owner's name) and `permission`
- [ ] Neither array includes `content`
- [ ] The two underlying queries run concurrently via `Promise.all`
- [ ] Sorting is applied at the query level, not re-sorted or merged in the service
- [ ] A dedicated type distinguishes shared list items from owned list items
- [ ] Integration tests cover every row in the table above
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not fetch `content` "just in case the dashboard needs it later."** `docs/data-model.md` §6.1 calls this out as the worst available mistake in this schema — every card render would pull a full document body it never uses.

**Do not merge `owned` and `shared` into one array with a `relationship` flag.** The API contract in `docs/api-design.md` §2.1 is two arrays specifically so the client needs no filtering logic, matching the two visually separate dashboard sections in `docs/design.md` §9.1.

**Do not run the two queries sequentially with `await` on separate lines.** They touch different tables via different indexes and have no data dependency on each other — sequential awaits only add latency.

**Do not let `permission` leak as `OWNER`, `EDIT`, or `VIEW` inconsistently between this endpoint and `GET /api/documents/:id`.** This endpoint's `permission` is always `VIEW` or `EDIT` (it is only ever present on `shared` items, which by definition are not owned); the three-value `OWNER`/`EDIT`/`VIEW` enum is specific to the single-document endpoint (`docs/api-design.md` §2.3) and must not be confused with this one.

---

## References

- `docs/api-design.md` §2.1 — exact response shape, including the empty-array rule
- `docs/data-model.md` §6.1–§6.2 — the two underlying queries and why `content` is excluded
- `docs/design.md` §9.1 — the two-section dashboard this payload feeds
- Task 01 — `findSharedWithUser`, the repository method this task consumes
- Task 08 — the dashboard section rendering this data
