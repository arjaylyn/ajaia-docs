# Task 04 — `GET`/`POST /api/documents/:id/shares`

**Phase:** 4 — Sharing
**Depends on:** 03
**Blocks:** 07, 10

---

## Objective

Implement the two route handlers in `src/app/api/documents/[id]/shares/route.ts`: list current grants and grant access by email, per `docs/api-design.md` §3.1–§3.2.

---

## Context

This is the first HTTP surface for sharing. Like task 08 in Phase 1 set the pattern for auth routes, this task sets the pattern every sharing route (including task 05) follows: **parse and validate here, delegate everything else to `sharing.service.ts`** (`docs/architecture.md` §2). The route handler's only jobs are pulling `id` from the params, validating the body with Zod, calling the service, and mapping the result or thrown error to a status code.

The dynamic segment name matters. `docs/design.md` §11 places this file at `app/api/documents/[id]/shares/route.ts` — inside the same `[id]` segment as the document's own `route.ts` — so both files resolve the same `params.id` without introducing a second ID parameter name to keep in sync.

---

## Implementation

### 1. `GET` — `src/app/api/documents/[id]/shares/route.ts`

```
GET
 ↓
getCurrentUser()             no session → 401
 ↓
sharingService.listShares(user.id, params.id)
      NotFoundError   → 404
      ForbiddenError  → 403
 ↓
return 200 { shares: [...] }
```

Response shape matches `docs/api-design.md` §3.1 exactly — `userId`, `email`, `name`, `permission`, `createdAt` per grant. The service (task 03) already returns this shape via `sharing.repository.findByDocumentId`; the route does not reshape it.

### 2. `POST` — same file

```
POST
 ↓
parse JSON body
 ↓
createShareSchema.parse()         ZodError → 422
 ↓
sharingService.addShare(user.id, params.id, email, permission)
      NotFoundError (document)      → 404
      NotFoundError (USER_NOT_FOUND)→ 404
      ValidationError (self-share)  → 422
      ForbiddenError                → 403
 ↓
return 201 { userId, email, permission }
```

`createShareSchema` is the one already defined in `docs/api-design.md` §7:

```ts
export const createShareSchema = z.object({
  email:      z.string().email(),
  permission: z.enum(["VIEW", "EDIT"]).default("EDIT")
});
```

Import it from `lib/validation.ts` rather than redefining it inline — this schema is shared with any future client-side form validation.

### 3. Error mapping

Both handlers reuse the `handleApiError` helper from Phase 1 (`docs/epics/phase 1 - foundation/06-error-handling-and-validation.md`). `NotFoundError` always maps to `404` regardless of which "not found" it represents — the distinct `code` values (`DOCUMENT_NOT_FOUND` vs `USER_NOT_FOUND`) live in the error payload, not in the status code branching.

### 4. Rate limiting — deferred

`docs/security.md` §7 requires rate limiting on `POST /api/documents/:id/shares` specifically, because an unbounded caller could map every registered email via the `USER_NOT_FOUND` response. Leave a `TODO` comment referencing Phase 6 directly above the `POST` handler, following the same pattern as Phase 1's login route. Do not build a stopgap limiter — the reasoning in `docs/epics/phase 1 - foundation/08-auth-api-endpoints.md` (serverless cold starts defeat in-memory limiters) applies identically here.

### 5. Why `GET` is owner-only too

Unlike document read access, listing shares is not "owner or has a share" — it is owner only (`docs/design.md` §5.3). A shared `EDIT` collaborator calling `GET .../shares` gets `403`, the same as an unrelated user. Do not special-case `EDIT` callers to see a read-only view of the share list; the design closes this off entirely.

---

## Files Created

```
src/app/api/documents/[id]/shares/route.ts
tests/integration/shares-api.test.ts
```

---

## How to Test

### Manual

```bash
# Alice lists shares on her own document
curl -i http://localhost:3000/api/documents/<doc-id>/shares \
  -H "Cookie: <alice-session-cookie>"

# Alice shares with Bob
curl -i -X POST http://localhost:3000/api/documents/<doc-id>/shares \
  -H "Content-Type: application/json" \
  -H "Cookie: <alice-session-cookie>" \
  -d '{"email":"bob@example.com","permission":"EDIT"}'

# Bob (shared EDIT) tries to list shares — must be 403
curl -i http://localhost:3000/api/documents/<doc-id>/shares \
  -H "Cookie: <bob-session-cookie>"

# Unknown email
curl -i -X POST http://localhost:3000/api/documents/<doc-id>/shares \
  -H "Content-Type: application/json" \
  -H "Cookie: <alice-session-cookie>" \
  -d '{"email":"nobody@example.com","permission":"EDIT"}'

# Self-share
curl -i -X POST http://localhost:3000/api/documents/<doc-id>/shares \
  -H "Content-Type: application/json" \
  -H "Cookie: <alice-session-cookie>" \
  -d '{"email":"alice@example.com","permission":"EDIT"}'
```

### Integration tests

| Case | Expected |
|---|---|
| Owner lists shares | `200`, array shape matches `docs/api-design.md` §3.1 |
| Owner adds a valid share | `201`, row exists in the database afterward |
| Owner re-adds the same recipient with a new permission | `201` (or `200`, per implementation), row updated, no duplicate |
| Owner shares with unknown email | `404`, `USER_NOT_FOUND` |
| Owner shares with self | `422`, `CANNOT_SHARE_WITH_SELF` |
| Shared `EDIT` user calls `GET` | `403` |
| Shared `EDIT` user calls `POST` | `403` |
| Unrelated user calls either | `403` |
| No session | `401` |
| Malformed email in body | `422` via Zod, before the service is called |
| Missing `permission` in body | `201` with `permission: "EDIT"` — the schema default applies |

---

## Acceptance Criteria

- [ ] `GET` returns the full share list only to the document's owner
- [ ] `POST` validates the body with `createShareSchema` before calling the service
- [ ] `POST` returns `201` with `{ userId, email, permission }` on success
- [ ] Unknown email, self-share, non-owner, and no-session cases all return the status codes in `docs/api-design.md` §6.1
- [ ] Neither handler calls `sharing.repository` or `document.repository` directly — only `sharing.service`
- [ ] A `TODO` above the `POST` handler references Phase 6 rate limiting
- [ ] Integration tests cover every row in the table above
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not let a shared `EDIT` user read the share list "since they can already see the document."** Seeing document content and seeing who else has access are different disclosures — the latter is owner-only with no exceptions (`docs/security.md` §3.4).

**Do not inline a new Zod schema for the share body.** Use the one in `docs/api-design.md` §7 via `lib/validation.ts`, so the create-share contract has one definition, not one per call site.

**Do not swallow the distinction between the two 404 causes when logging.** Document-not-found and user-not-found are both `404` to the client but should remain distinguishable in server logs for debugging.

**Do not implement rate limiting here.** It is Phase 6, and the reasoning against a partial serverless-incompatible limiter is identical to the login route's.

---

## References

- `docs/api-design.md` §3.1–§3.2, §7 — endpoint contracts and the `createShareSchema`
- `docs/security.md` §3.4, §7 — owner-only enforcement and the rate-limiting rationale (Phase 6)
- `docs/architecture.md` §2 — layering: this route contains no business logic
- Task 03 — the service this route calls exclusively
- `docs/epics/phase 1 - foundation/08-auth-api-endpoints.md` — the route-handler pattern this task follows
