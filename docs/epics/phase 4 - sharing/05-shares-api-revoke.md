# Task 05 — `DELETE /api/documents/:id/shares/:userId`

**Phase:** 4 — Sharing
**Depends on:** 03
**Blocks:** 07, 10

---

## Objective

Implement `src/app/api/documents/[id]/shares/[userId]/route.ts`: revoke a user's access to a document, owner-only, idempotent.

---

## Context

This route is small, but it carries the requirement the whole phase's Definition of Done hinges on: revoking access must take effect on the recipient's **very next request**, not just in the owner's UI. `docs/data-model.md` §9 states it directly — "Share revoked → `DocumentShare` row deleted — access ends immediately on the next request." There is no session to invalidate and no cache to bust; deleting the row is the entire mechanism, because every document read and write re-runs the access check from current database state (`docs/security.md` §3.5).

The idempotency requirement in `docs/api-design.md` §3.3 is a deliberate, small design choice worth getting right: calling this endpoint twice, or calling it when the grant was already gone, still returns `204`. The caller's desired end state — "this user has no access" — is already true either way, so there is nothing exceptional to report.

---

## Implementation

### 1. Route — `src/app/api/documents/[id]/shares/[userId]/route.ts`

```
DELETE
 ↓
getCurrentUser()                       no session → 401
 ↓
sharingService.removeShare(user.id, params.id, params.userId)
      NotFoundError (document)  → 404
      ForbiddenError            → 403
 ↓
return 204  (no body)
```

There is no `USER_NOT_FOUND` branch here — `params.userId` identifies whose grant to remove, not an email to resolve, so an unknown or already-revoked `userId` simply results in `deleteMany` affecting zero rows, and the handler still returns `204` (task 03).

### 2. Why revocation has no confirmation step

The UI (task 07) should confirm before calling this endpoint — but that is a client-side courtesy, not a server contract. The API itself performs the revocation unconditionally once the owner check passes. Building a server-side "pending revocation" or two-step confirmation flow would be scope the design does not call for and would complicate the exact guarantee this task exists to provide: the row is gone, immediately.

### 3. Interaction with an open editor session

`docs/api-design.md` §3.3 notes there is no way to push a signal to a browser tab the revoked user already has open. If Bob is mid-edit when Alice revokes his access, his tab keeps working locally until his next `PATCH` (auto-save) fires, at which point that request returns `403`. Task 09 covers how the editor surfaces that failure; this task's job is only to make sure the `403` actually happens.

---

## Files Created

```
src/app/api/documents/[id]/shares/[userId]/route.ts
tests/integration/shares-revoke-api.test.ts
```

---

## How to Test

### Manual

```bash
# Alice revokes Bob's access
curl -i -X DELETE http://localhost:3000/api/documents/<doc-id>/shares/<bob-id> \
  -H "Cookie: <alice-session-cookie>"

# Immediately after, Bob's own GET on the same document
curl -i http://localhost:3000/api/documents/<doc-id> \
  -H "Cookie: <bob-session-cookie>"
# must be 403

# Repeating the same DELETE call
curl -i -X DELETE http://localhost:3000/api/documents/<doc-id>/shares/<bob-id> \
  -H "Cookie: <alice-session-cookie>"
# must still be 204, not 404
```

### Integration tests

| Case | Expected |
|---|---|
| Owner revokes an existing share | `204`, row removed from the database |
| Owner revokes a share that never existed | `204`, no error |
| Owner revokes the same share twice in a row | `204` both times |
| Non-owner (shared `EDIT`) attempts to revoke | `403`, row untouched |
| Unrelated user attempts to revoke | `403` |
| No session | `401` |
| Caller for a nonexistent document | `404` |
| Revoked user's next `GET` on the document | `403` |
| Revoked user's next `PATCH` on the document | `403` |

The last two rows are integration tests, not unit tests on this route — they exercise the *other* endpoints after this one runs, which is the actual proof that revocation works.

---

## Acceptance Criteria

- [ ] `DELETE` returns `204` on both a successful revoke and a no-op revoke
- [ ] `DELETE` returns `403` for any caller who is not the document's owner
- [ ] `DELETE` returns `404` only when the document itself does not exist, never for a missing share
- [ ] The revoked user's next `GET`/`PATCH` against the same document returns `403`
- [ ] The route delegates entirely to `sharing.service.removeShare` — no direct repository or Prisma calls
- [ ] Integration tests cover every row in the table above
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not return `404` when the share does not exist.** `docs/api-design.md` §3.3 requires `204` — treating a no-op as an error breaks the idempotency the endpoint promises and gives the UI (task 07) a spurious failure to handle on a double-click.

**Do not attempt to notify or invalidate a session for the revoked user.** There is no session-side mechanism for this in the design (`docs/architecture.md` — sessions carry only `userId`), and building one would be solving a problem the access-check-on-every-request model already solves structurally.

**Do not skip the "next request returns 403" integration test because "the unit tests for `removeShare` already proved the row is deleted."** The row being deleted and the *next endpoint* re-checking correctly are two different facts; both must be proven, and the second is the one that matters to a user.

---

## References

- `docs/api-design.md` §3.3 — idempotent revoke contract
- `docs/data-model.md` §9 — "access ends immediately on the next request"
- `docs/security.md` §3.5 — why re-running the check on every request is what makes revocation work
- Task 03 — `removeShare`, which this route calls exclusively
- Task 09 — how a mid-session revoke surfaces in the editor
