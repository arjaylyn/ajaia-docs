# Task 08 — Auth API Endpoints

**Phase:** 1 — Foundation
**Depends on:** 06, 07
**Blocks:** 09

---

## Objective

Implement `POST /api/auth/login` and `POST /api/auth/logout` per `docs/api-design.md` §5, together with the auth service that holds the credential logic.

---

## Context

These are the first endpoints in the codebase, so they set the pattern every later route copies: **route handler does HTTP, service does logic, errors are thrown and mapped centrally** (`docs/architecture.md` §2).

The security-critical requirement is the uniform error. An unknown email and a wrong password must be indistinguishable in status, body, and — as far as practical — timing. Distinguishing them turns login into an oracle for which addresses are registered (`docs/security.md` §2.3).

---

## Implementation

### 1. Auth service — `src/services/auth.service.ts`

`login(email, password)`:

```
findByEmail(email)
   ↓
not found?  → throw UnauthorizedError("Invalid email or password.")
   ↓
verifyPassword(user.passwordHash, password)
   ↓
mismatch?   → throw UnauthorizedError("Invalid email or password.")
   ↓
createSession(user.id)
   ↓
return { id, name, email }
```

Both failure branches throw the **same error with the same message**. Do not add a `USER_NOT_FOUND` code, and do not log the distinction in a way that would surface to the client.

`logout()` simply calls `destroySession()`.

The service returns a plain object, never a `Response`. It never touches Prisma directly — it goes through `user.repository.ts`.

### 2. Login route — `src/app/api/auth/login/route.ts`

```
POST
 ↓
parse JSON body
 ↓
loginSchema.parse()          → ZodError → 422
 ↓
authService.login()          → UnauthorizedError → 401
 ↓
return 200 { user: { id, name, email } }
```

Wrap in the try/catch pattern from task 06 and return `handleApiError(error)` on failure.

**Never return `passwordHash`** — `findById` already excludes it, but the response shape should be explicit rather than spreading the user object.

### 3. Logout route — `src/app/api/auth/logout/route.ts`

`POST` → `destroySession()` → `204` with no body.

`POST` rather than `GET`: a `GET` logout can be triggered by any image tag or link prefetch pointing at the URL.

### 4. Timing consideration

When the email is unknown there is no hash to verify, so the endpoint returns measurably faster than for a real user with a wrong password. That timing difference is itself an enumeration oracle.

The mitigation is to perform a dummy hash verification against a fixed, precomputed hash when the user is not found, so both paths do comparable work.

This is a refinement, not a Phase 1 blocker — record it as a follow-up for Phase 6 if you defer it. The uniform *response* is required now; uniform *timing* can come with the rate-limiting work.

### 5. Rate limiting — deferred

`docs/security.md` §7 requires rate limiting on `POST /api/auth/login`. That belongs to **Phase 6**.

Leave a `TODO` comment referencing Phase 6 at the handler. Do not build a half-implementation now — an in-memory limiter would not survive serverless cold starts and would give false confidence.

---

## Files Created

```
src/services/auth.service.ts
src/app/api/auth/login/route.ts
src/app/api/auth/logout/route.ts
tests/integration/auth-api.test.ts
```

---

## How to Test

### Manual

```bash
# success
curl -i -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"Password123!"}'

# wrong password
curl -i -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"wrong"}'

# unknown email — must be byte-identical to the previous response
curl -i -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"nobody@example.com","password":"whatever"}'

# malformed
curl -i -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"not-an-email","password":""}'
```

On success, inspect the `Set-Cookie` header: `HttpOnly`, `SameSite=Lax`, `Path=/`, and an opaque value.

### Integration tests

| Case | Expected |
|---|---|
| Valid credentials | `200`, user returned, session cookie set |
| Wrong password | `401`, `INVALID_CREDENTIALS` |
| Unknown email | `401`, **identical body** to wrong password |
| Malformed email | `422` |
| Empty password | `422` |
| Missing body | `400` or `422` |
| Response body | Never contains `passwordHash` |
| Logout | `204`, cookie cleared |

The identical-body assertion should compare the two responses directly rather than checking each against a literal — that way it fails if either drifts.

---

## Acceptance Criteria

- [ ] `POST /api/auth/login` returns `200` and sets an encrypted session cookie on valid credentials
- [ ] Unknown email and wrong password return **identical** status, code, and message
- [ ] Neither response reveals whether the email exists
- [ ] Malformed input returns `422` via the Zod path
- [ ] `passwordHash` never appears in any response
- [ ] `POST /api/auth/logout` returns `204` and clears the cookie
- [ ] Logout is `POST`, not `GET`
- [ ] The service throws domain errors and never builds a `Response`
- [ ] The service reaches the database only through `user.repository.ts`
- [ ] A `TODO` references Phase 6 rate limiting
- [ ] Integration tests cover every case in the table
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not return different errors for unknown email vs. wrong password.** This is the single most common auth mistake and it is a genuine enumeration vulnerability, not a theoretical one.

**Do not spread the user object into the response.** Explicitly pick `id`, `name`, and `email`. A future schema addition would otherwise leak automatically.

**Do not set the runtime to Edge on the login route.** Argon2 needs Node. Route handlers default to Node — just do not override it.

**Do not implement rate limiting here.** It is Phase 6, and a serverless-incompatible stopgap is worse than nothing because it looks like protection.

---

## References

- `docs/api-design.md` §5 — auth endpoint contracts
- `docs/api-design.md` §6 — error contract
- `docs/security.md` §2.3 — uniform login responses
- `docs/security.md` §7 — rate limiting (Phase 6)
- `docs/architecture.md` §2 — layering
