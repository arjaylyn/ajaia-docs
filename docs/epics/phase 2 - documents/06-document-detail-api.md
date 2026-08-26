# Task 06 — `GET`/`PATCH`/`DELETE /api/documents/:id`

**Phase:** 2 — Documents
**Depends on:** 04
**Blocks:** 09, 10, 12

---

## Objective

Implement `src/app/api/documents/[id]/route.ts`: fetch, partially update, and delete a single document, enforcing the access resolution and the 403-vs-404 policy from task 04, per `docs/api-design.md` §2.3–§2.5.

---

## Context

This file is where `docs/design.md` §5.2's authorization model is proven at the HTTP boundary, not just in a service unit test. `docs/testing-strategy.md` §5.3's negative E2E case — Charlie requesting Alice's document ID directly and getting `403` — exercises exactly this route. Every branch below is already implemented in `document.service.ts`; this task's job is faithfully mapping what it throws to the status codes in `docs/api-design.md` §6.1, and nothing more.

---

## Implementation

### 1. `GET` — fetch one

```
GET /api/documents/:id
 ↓
getCurrentUser()                        → null → 401
 ↓
documentService.getDocument(id, user.id)
   NotFoundError   → 404
   ForbiddenError  → 403
 ↓
return 200 { id, title, content, permission, updatedAt }
```

`permission` (`"OWNER" | "EDIT" | "VIEW"`) is returned so the client can decide whether to render the textarea as editable — presentation only, per `docs/security.md` §3.6. The server re-checks independently on every write regardless of what the client sends back.

### 2. `PATCH` — partial update

```
PATCH /api/documents/:id
 ↓
getCurrentUser()                        → null → 401
 ↓
parse JSON body
 ↓
updateDocumentSchema.parse()            → ZodError → 422
 ↓
documentService.updateDocument(id, user.id, { title?, content? })
   NotFoundError        → 404
   ForbiddenError       → 403
   ValidationError      → 422  (content over the size cap)
 ↓
return 200 { id, updatedAt }
```

The `.refine` in `updateDocumentSchema` (task 01) rejects a body with neither `title` nor `content` before the service is ever called — an empty `PATCH` never reaches the database. The response is intentionally minimal (`docs/api-design.md` §2.4): the client already holds the content it just sent, so echoing the full document back would waste bandwidth on the endpoint this app calls most often once Phase 3 adds auto-save.

### 3. `DELETE` — remove

```
DELETE /api/documents/:id
 ↓
getCurrentUser()                        → null → 401
 ↓
documentService.deleteDocument(id, user.id)
   NotFoundError   → 404
   ForbiddenError  → 403  (non-owner, including shared EDIT)
 ↓
return 204 (no body)
```

### 4. Dynamic Route Params

Read the `id` from the route's dynamic segment (`[id]`) per the Next.js App Router convention already in use for other dynamic routes in the codebase. Validate that it is present before calling the service — an empty or malformed segment should fail fast rather than reach Prisma as a malformed query.

---

## Files Created

```
src/app/api/documents/[id]/route.ts
tests/integration/document-detail-api.test.ts
```

---

## How to Test

### Manual

```bash
# owner reads their own document
curl -i http://localhost:3000/api/documents/<id> -H "Cookie: ajaia_session=<alice>"

# unrelated user reads the same document
curl -i http://localhost:3000/api/documents/<id> -H "Cookie: ajaia_session=<charlie>"

# rename via PATCH
curl -i -X PATCH http://localhost:3000/api/documents/<id> \
  -H "Content-Type: application/json" -H "Cookie: ajaia_session=<alice>" \
  -d '{"title":"Renamed"}'

# empty PATCH body — must fail validation
curl -i -X PATCH http://localhost:3000/api/documents/<id> \
  -H "Content-Type: application/json" -H "Cookie: ajaia_session=<alice>" -d '{}'

# nonexistent document
curl -i http://localhost:3000/api/documents/does-not-exist -H "Cookie: ajaia_session=<alice>"

# delete
curl -i -X DELETE http://localhost:3000/api/documents/<id> -H "Cookie: ajaia_session=<alice>"
```

### Integration tests

| Case | Expected |
|---|---|
| Owner `GET`s | `200`, `permission: "OWNER"` |
| Unrelated user `GET`s an existing document | `403` |
| `GET` a nonexistent ID | `404` |
| Owner `PATCH`es title only | `200`; content unchanged |
| Owner `PATCH`es with an empty body `{}` | `422` |
| `PATCH` with an `ownerId` field in the body | `200`; the row's `ownerId` is unchanged |
| Unrelated user `PATCH`es | `403` |
| `PATCH` a nonexistent ID | `404` |
| `PATCH` content over the size cap | `422` |
| Owner `DELETE`s | `204`; a subsequent `GET` returns `404` |
| Non-owner `DELETE`s (including a seeded shared-EDIT row) | `403` |
| `DELETE` a nonexistent ID | `404` |
| Any method with no session | `401` |

---

## Acceptance Criteria

- [ ] `GET` returns `403` for an unrelated user on an existing document and `404` for a nonexistent one — never the reverse
- [ ] `PATCH` rejects an empty body with `422` before calling the service
- [ ] `PATCH` response is exactly `{ id, updatedAt }` — never the full document
- [ ] A `PATCH` body containing `ownerId` has no effect on the row
- [ ] `DELETE` returns `403` for a shared `EDIT` user, not just for a fully unrelated user
- [ ] `DELETE` succeeds returns `204` with no body
- [ ] All three methods return `401` with no session
- [ ] Integration tests cover every row in the table above
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not return `404` for an existing document just because access is denied.** `docs/api-design.md` §6.2 explicitly rejects that stricter alternative for this app; a `403` is required so the distinction between "wrong ID" and "no access" reaches the client.

**Do not let `PATCH` succeed with an empty body.** The `.refine` from task 01 exists specifically to stop a pointless write that bumps `updatedAt` on an unchanged document — verify it is wired up, not just present in the schema file.

**Do not let a shared `EDIT` user pass the `DELETE` check.** It is a distinct predicate (`canDelete`, not `canEdit`) — confirm the route calls `documentService.deleteDocument`, which uses the correct one.

**Do not echo the full document back from `PATCH`.** The minimal response is deliberate bandwidth policy for what becomes the highest-traffic endpoint in the app once Phase 3 adds auto-save.

---

## References

- `docs/api-design.md` §2.3–§2.5, §6.1, §6.2 — endpoint contracts and the 403-vs-404 policy
- `docs/design.md` §5.2 — critical rule: IDs are not capabilities
- `docs/security.md` §3.4, §3.6 — permission matrix; client-side permission is UI only
- `docs/testing-strategy.md` §4.2, §5.3 — API authorization tests and the negative E2E case this route makes possible
- Task 04 — the service this route calls exclusively
