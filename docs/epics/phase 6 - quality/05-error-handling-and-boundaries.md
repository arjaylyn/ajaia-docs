# Task 05 — Error Handling and Boundaries

**Phase:** 6 — Quality
**Depends on:** 04
**Blocks:** 06, 07, 09

---

## Objective

Audit every error path in the application against the single `{ error: { code, message } }` contract, add route-segment `error.tsx` boundaries wherever they're missing, and verify no stack trace, internal message, or secret ever reaches a client response or a log line that shouldn't have it.

---

## Context

`docs/api-design.md` §6 defines one error shape for the entire API and a fixed status-code table; `docs/security.md` §10 lists exactly what must never be included in an error response — stack traces, SQL or Prisma error text, filesystem paths, or whether an email is registered outside the deliberate, rate-limited share-endpoint case. Phase 1 task 06 established the primitives (`src/lib/errors.ts` for typed domain errors, `src/lib/api-response.ts` for `handleApiError`) and task 11 added `error.tsx`/`not-found.tsx` for the `(dashboard)` segment — but that was before documents, the editor, sharing, and import existed. Each of those features (Phases 2–5) added its own routes and pages without a task scoped to re-verify the pattern held across the growing App Router tree. This task is that re-verification, plus closing the specific gap of missing segment-level error boundaries added since Phase 1.

---

## Implementation

### 1. Audit every route handler
Grep `src/app/api/**/route.ts` for `catch` blocks. Confirm every one funnels into `handleApiError(error)` (`src/lib/api-response.ts`) rather than constructing its own `Response` or `NextResponse.json` on the error path. A handler that catches and formats its own error is the most common place a stray `error.message` or `error.stack` leaks into a body.

### 2. Confirm unexpected exceptions degrade safely — `src/lib/api-response.ts`
Any error not matching a known `AppError` subclass (`ValidationError`, `UnauthorizedError`, `ForbiddenError`, `NotFoundError`, `ConflictError`, `PayloadTooLargeError`, `UnsupportedMediaTypeError`, `RateLimitError` — the full set Phase 1 task 06 pre-defined) must map to a bare `500` with the fixed generic `INTERNAL_ERROR` message, while the full error, including stack, is logged server-side only.

### 3. Add missing route-segment boundaries — `src/app/(dashboard)/documents/[id]/error.tsx`, `src/app/(dashboard)/documents/new/error.tsx`
The editor and document-creation routes did not exist at Phase 1 task 11 and have no boundary of their own; without one, an unhandled render error in the Tiptap editor crashes to the nearest ancestor boundary (or the root) rather than rendering inline recovery UI for that specific page.

### 4. Client-side fetch error handling — `src/components/documents/document-list.tsx`, `share-dialog.tsx`, `src/components/upload/file-upload.tsx`
Confirm every client-side `fetch` to the API parses the `{ error: { code, message } }` shape and surfaces `message` — never the raw response body, and never a generic "something went wrong" that discards the server's actual reason.

### 5. Log audit for secrets
Grep the codebase for `console.log`, `console.error`, and any logging call, cross-referenced against every value that touches a password, hash, or session secret. Per `docs/security.md` §2.1 and §9, plaintext passwords, `passwordHash`, `SESSION_SECRET`, and decrypted session payloads must never appear in a log line — including inside a caught error's serialized context object (a common leak: `logger.error("login failed", { email, password })`).

### 6. Confirm the 500 path never echoes Prisma
Deliberately trigger a database-level failure in a test (e.g. a constraint violation) and assert the client-visible response contains no Prisma error text, table name, or constraint name.

---

## Files Created

```
src/lib/api-response.ts                        verified — modified only if a gap is found
src/app/(dashboard)/documents/[id]/error.tsx
src/app/(dashboard)/documents/new/error.tsx
src/components/documents/document-list.tsx     modified — surface error.message
src/components/documents/share-dialog.tsx      modified — surface error.message
src/components/upload/file-upload.tsx          modified — surface error.message
tests/integration/error-contract.test.ts
```

---

## How to Test

### Manual

```bash
# self-share should return a client-safe 422, no Prisma constraint text
curl -i -X POST http://localhost:3000/api/documents/<id>/shares \
  -H "Content-Type: application/json" -H "Cookie: session=<alice>" \
  -d '{"email":"alice@example.com","permission":"EDIT"}'
```

| Case | Expected |
|---|---|
| Any thrown domain error | `{ error: { code, message } }`, matching status from `docs/api-design.md` §6.1 |
| Unclassified exception | `500`, generic message, no stack in the body |
| Server log for the same exception | Full stack and context present |
| Constraint violation (self-share, duplicate) | Client-safe message, no SQL/Prisma text |
| Editor render crash on `/documents/[id]` | Local `error.tsx` renders, not the root boundary |
| Login failure log line | Contains email, never password or hash |
| Client component on fetch failure | Displays the server's `message`, not a generic fallback |

---

## Acceptance Criteria

- [ ] Every route handler funnels errors through `handleApiError`
- [ ] Unclassified exceptions return a generic `500` with no stack trace or internal detail in the body
- [ ] Full error detail is logged server-side for every `500`
- [ ] `error.tsx` exists for every route segment under `(dashboard)`, including ones added after Phase 1
- [ ] No log line anywhere in the codebase includes a plaintext password, password hash, or session secret
- [ ] A deliberately triggered database-level failure produces no Prisma/SQL text in the client response
- [ ] Client components display the server's `message` field on fetch failure, not a hardcoded fallback
- [ ] `npm run test`, `typecheck`, `lint`, and `build` all pass

---

## Pitfalls

**Do not add a new error code for every new failure mode.** The contract is deliberately small (`docs/api-design.md` §6.1); reuse an existing code and status where the semantics match, and only add a new one when none does.

**Do not log the full request body on error.** It's a natural debugging instinct and it's exactly how a password or content blob ends up in a log aggregator; log identifiers (user ID, document ID, request path) instead.

**Do not let a client component fall back to a generic error message when the server already sent a specific, safe one.** Discarding `error.message` in favor of "Something went wrong" throws away information the server went to the trouble of shaping safely.

**Do not treat `error.tsx` as optional for routes with little content.** The document-creation and editor routes are exactly where an unhandled Tiptap or fetch exception is most likely, and the root boundary is the worst place for it to land.

---

## References

- `docs/api-design.md` §6 — the error contract and status table
- `docs/security.md` §10 — what must never be included in an error response, and the 403-vs-404 trade-off
- `docs/architecture.md` §5 — error propagation through typed domain errors
- Phase 1 task 06, task 11 — the original error primitives and dashboard-segment boundary this task extends
- Task 03 — the `RateLimitError`/`429` path this contract must also cover
