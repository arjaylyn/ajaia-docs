# Task 05 — `GET`/`POST /api/documents`

**Phase:** 2 — Documents
**Depends on:** 04
**Blocks:** 07, 08, 12

---

## Objective

Implement `src/app/api/documents/route.ts`: list documents visible to the current user (`GET`) and create a new document owned by them (`POST`), per `docs/api-design.md` §2.1–§2.2.

---

## Context

This is the first document route, so — like `POST /api/auth/login` in Phase 1 task 08 — it sets the pattern every later document route copies: parse → validate with Zod → call the service → map the result, with all business logic already sitting in `document.service.ts` (task 04). The handler's only jobs are HTTP concerns: reading the session, invoking Zod, and translating success or a thrown `AppError` into a `Response`.

The security-relevant requirement is standing rule #1 from `docs/api-design.md` §1: "the acting user is always derived from the session... A body containing `ownerId` is ignored, not honoured." This route is where that rule first has to be demonstrated in a request body, since `POST /api/documents` is the first endpoint that creates anything owned.

---

## Implementation

### 1. `GET` — list documents

```
GET
 ↓
getCurrentUser()              → null → 401
 ↓
documentService.listDocuments(user.id)
 ↓
return 200 { owned: [...], shared: [...] }
```

Per `docs/api-design.md` §2.1, both arrays are always present — `{ owned: [], shared: [] }` on a brand-new account, never an omitted key. This is service-layer behavior already (task 04); the route just returns it unmodified.

### 2. `POST` — create a document

```
POST
 ↓
getCurrentUser()              → null → 401
 ↓
parse JSON body
 ↓
createDocumentSchema.parse()  → ZodError → 422
 ↓
documentService.createDocument(user.id, { title, content })
 ↓
return 201 { id, title, createdAt, updatedAt }
```

The response is built explicitly from the four named fields the service returns — not spread from the full document object — mirroring the same pitfall Phase 1 task 08 calls out for the login response. A later field added to `Document` should not automatically leak into this response.

If the request body includes `ownerId`, `createDocumentSchema` (task 01) has no such field, so Zod strips it silently before the service is ever called. There is no code path where it reaches `documentService.createDocument`.

### 3. Route Handler Shape

Wrap both methods in the try/catch pattern established in Phase 1 task 06:

```
try {
  ... parse, validate, call service ...
  return success(status, data);
} catch (error) {
  return handleApiError(error);
}
```

---

## Files Created

```
src/app/api/documents/route.ts
tests/integration/documents-list-create-api.test.ts
```

---

## How to Test

### Manual

```bash
# list (as Alice, with a session cookie)
curl -i http://localhost:3000/api/documents \
  -H "Cookie: ajaia_session=..."

# create
curl -i -X POST http://localhost:3000/api/documents \
  -H "Content-Type: application/json" \
  -H "Cookie: ajaia_session=..." \
  -d '{"title":"My Document","content":{"type":"doc","content":[]}}'

# ownerId in the body is ignored
curl -i -X POST http://localhost:3000/api/documents \
  -H "Content-Type: application/json" \
  -H "Cookie: ajaia_session=..." \
  -d '{"title":"Spoofed","content":{"type":"doc","content":[]},"ownerId":"someone-elses-id"}'

# unauthenticated
curl -i http://localhost:3000/api/documents
```

### Integration tests

| Case | Expected |
|---|---|
| `GET` with no session | `401` |
| `GET` for a user with no documents | `200`, `{ owned: [], shared: [] }` |
| `GET` after creating two documents | `200`, both under `owned`, sorted by `updatedAt` desc |
| List response | Never contains a `content` key on any item |
| `POST` with valid title/content | `201`, `ownerId` on the created row equals the session user's ID |
| `POST` with an `ownerId` field in the body | `201`; the created row's `ownerId` is the session user, not the supplied value |
| `POST` with an empty title | `422` |
| `POST` with malformed content (unknown node type) | `422` |
| `POST` with no session | `401` |

---

## Acceptance Criteria

- [ ] `GET /api/documents` returns `{ owned: [], shared: [] }` even for a new user — never an omitted key
- [ ] `GET /api/documents` items never include `content`
- [ ] `POST /api/documents` returns `201` with exactly `{ id, title, createdAt, updatedAt }`
- [ ] A request body containing `ownerId` has no effect on the created row's owner
- [ ] Missing/invalid `title` or `content` returns `422` via the Zod path
- [ ] Both methods return `401` with no session
- [ ] Neither handler calls `document.repository.ts` directly — only `document.service.ts`
- [ ] Integration tests cover every row in the table above
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not accept `ownerId` from the request body.** `createDocumentSchema` has no such field; do not add one, and do not read it out of the raw parsed JSON before validation as a shortcut.

**Do not spread the service's return value into the response.** Name the fields explicitly, as `docs/api-design.md` §2.2 specifies, so an unrelated field added to the service's return type later does not silently become part of the public API.

**Do not include `content` in the list response.** `docs/api-design.md` §2.1 is explicit that the list needs metadata only — the service already excludes it, so this route must not re-add it.

**Do not call `document.repository.ts` from this file.** Every operation must go through `document.service.ts`; a route that reaches the repository directly bypasses the one place authorization and validation are enforced.

---

## References

- `docs/api-design.md` §2.1, §2.2 — endpoint contracts and example payloads
- `docs/api-design.md` §1 — standing rule: acting user always from session, `ownerId` ignored
- `docs/architecture.md` §3.1 — authenticated read request lifecycle
- Phase 1 task 08 — the route-handler-does-HTTP pattern this task follows
- `docs/testing-strategy.md` §4.2 — the `ownerId`-ignored test case
