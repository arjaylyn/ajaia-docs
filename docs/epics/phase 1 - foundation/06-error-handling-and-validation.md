# Task 06 — Error Handling and Validation Primitives

**Phase:** 1 — Foundation
**Depends on:** 02, 03
**Blocks:** 07, 08

---

## Objective

Build the typed domain errors, the HTTP error mapping helper, and the Zod validation setup that every API route in every phase will use.

---

## Context

`docs/architecture.md` §5 states the rule: **services throw typed domain errors; route handlers translate them to status codes. Services never construct HTTP responses.**

That separation is what keeps services callable from tests, scripts, and server components. It also means the error contract in `docs/api-design.md` §6 is implemented in exactly one place instead of being re-derived in each handler.

Building this now, before the first endpoint exists, means task 08 and every later endpoint inherit correct error handling rather than inventing their own. Retrofitting consistent errors across a dozen handlers later is significantly more work and reliably gets done unevenly.

---

## Implementation

### 1. Domain errors — `src/lib/errors.ts`

Define a base `AppError` carrying a stable `code` and a safe, user-displayable `message`, then subclass it:

| Error | Status | Default code |
|---|---|---|
| `ValidationError` | 422 | `VALIDATION_FAILED` |
| `UnauthorizedError` | 401 | `UNAUTHORIZED` |
| `ForbiddenError` | 403 | `FORBIDDEN` |
| `NotFoundError` | 404 | `NOT_FOUND` |
| `ConflictError` | 409 | `CONFLICT` |
| `PayloadTooLargeError` | 413 | `PAYLOAD_TOO_LARGE` |
| `UnsupportedMediaTypeError` | 415 | `UNSUPPORTED_MEDIA_TYPE` |
| `RateLimitError` | 429 | `RATE_LIMITED` |

The full set is defined now even though Phase 1 only throws `UnauthorizedError` and `ValidationError`. Later phases should reach for an existing error rather than inventing an ad-hoc one — that is how error contracts drift.

Each error carries `statusCode`, `code`, and `message`. The `message` is always safe to show a user; nothing internal goes in it.

### 2. HTTP mapping — `src/lib/api-response.ts`

One helper converts anything thrown into a `Response` matching the contract in `docs/api-design.md` §6:

```json
{ "error": { "code": "FORBIDDEN", "message": "You do not have access to this document." } }
```

Behaviour by input:

| Thrown | Result |
|---|---|
| `AppError` subclass | Its `statusCode`, `code`, and `message` |
| `ZodError` | `422` `VALIDATION_FAILED`, with field-level detail |
| Anything else | `500` `INTERNAL_ERROR`, generic message |

The unknown-error branch is the important one. It must:

- Log the real error server-side with full detail
- Return **only** a generic message to the client

`docs/security.md` §10 forbids leaking stack traces, SQL, Prisma error text, or filesystem paths. A default branch that spreads `error.message` into the response violates this the first time Prisma throws.

Add a matching `success` helper for consistent success responses.

### 3. Zod schemas — `src/lib/validation.ts`

Install and add the Phase 1 schema:

```bash
npm install zod
```

```ts
export const loginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(1),
});
```

Note `min(1)` rather than a length or complexity rule. Enforcing password policy at *login* is wrong — the stored password already exists, and a stricter rule would reject a valid credential while telling an attacker something about the password format. Complexity rules belong at registration, which this application does not have.

Schemas for documents and shares are added by their own phases. `docs/api-design.md` §7 holds the full set.

### 4. Route handler pattern

Establish the shape every handler follows:

```
try {
  parse body → schema.parse()   // throws ZodError
  call service                   // throws AppError
  return success(data)
} catch (error) {
  return handleApiError(error)
}
```

Validation happens **before** any service call, per `docs/api-design.md` §1. A request failing Zod must never reach business logic.

---

## Files Created

```
src/lib/errors.ts
src/lib/api-response.ts
src/lib/validation.ts
tests/unit/errors.test.ts
tests/unit/validation.test.ts
```

---

## How to Test

These are pure functions with no I/O — unit tests, no database.

**Error mapping:**

- Each `AppError` subclass maps to its documented status and code
- A `ZodError` maps to `422` with field detail
- An unknown `Error` maps to `500`
- An unknown error's message does **not** appear in the response body
- Every response matches the `{ error: { code, message } }` shape

**Validation:**

- Valid credentials pass
- Malformed email fails
- Empty password fails
- Missing fields fail

The "unknown error message is not leaked" test is the one that matters most here. Write it explicitly — throw `new Error("Prisma: connection string postgres://user:secret@host")` and assert that neither `secret` nor `postgres://` appears anywhere in the serialized response.

---

## Acceptance Criteria

- [ ] `src/lib/errors.ts` defines all eight error types with correct status codes
- [ ] Every error carries `statusCode`, `code`, and a safe `message`
- [ ] `handleApiError` maps `AppError`, `ZodError`, and unknown errors correctly
- [ ] Unknown errors return a generic `500` and log the real error server-side
- [ ] No stack trace, SQL, Prisma text, or path can reach a response body
- [ ] All responses match `{ error: { code, message } }`
- [ ] `loginSchema` validates email format and non-empty password
- [ ] `loginSchema` does **not** enforce password complexity
- [ ] Unit tests cover every mapping branch, including the leak test
- [ ] `npm run test:unit`, `typecheck`, and `lint` all pass

---

## Pitfalls

**Do not spread unknown errors into the response.** `{ message: error.message }` in the fallback branch is the exact leak `docs/security.md` §10 prohibits.

**Do not let services return `Response` objects.** It couples business logic to HTTP and makes services untestable without a request context. Throw; let the handler translate.

**Do not enforce password rules on login.** It cannot improve security for an already-stored credential and can only reject valid ones.

**Do not use `409 Conflict` for re-sharing later.** `docs/api-design.md` §3.2 specifies an upsert returning `200`. `ConflictError` exists for genuine conflicts, not for an idempotent operation.

---

## References

- `docs/api-design.md` §6 — error contract and status codes
- `docs/api-design.md` §7 — validation schemas
- `docs/api-design.md` §1 — validation precedes logic
- `docs/architecture.md` §5 — error propagation rule
- `docs/security.md` §10 — information disclosure limits
