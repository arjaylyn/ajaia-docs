# Task 03 — Rate Limiting

**Phase:** 6 — Quality
**Depends on:** 02
**Blocks:** 04

---

## Objective

Add rate limiting to `POST /api/auth/login`, `POST /api/documents/:id/shares`, and `POST /api/documents/import`, backed by a store that survives serverless cold starts, returning `429` per the error contract when exceeded.

---

## Context

`docs/security.md` §7 names these three endpoints together because each is the cheapest place for a specific abuse: login is the only unauthenticated endpoint that touches password verification (credential stuffing), the share endpoint returns `404` for unknown emails so unbounded calls would map registered users (enumeration), and import is the most CPU/memory-intensive operation in the app (resource exhaustion). Phase 1 task 08 explicitly deferred this with a `TODO: Phase 6` comment at the login route and warned against a half-implementation: "an in-memory limiter would not survive serverless cold starts and would give false confidence." That warning is why this task is not a five-minute add. `docs/design.md` §14 targets Vercel, where each invocation may run in a fresh, isolated function instance — a `Map` or module-level counter resets on cold start and is not shared across concurrent instances at all, so an attacker distributed across a handful of requests defeats it completely while the code *looks* protected.

---

## Implementation

### 1. Choose the store — `src/lib/rate-limit.ts`
Use a `RateLimit` table in the existing PostgreSQL database rather than introducing Redis/Upstash as a new managed dependency. Schema: `key` (string, e.g. `login:203.0.113.4` or `import:<userId>`), `count` (int), `windowStart` (DateTime). An atomic upsert (`prisma.$transaction` or a parameterized upsert) increments the counter and resets it once the window has elapsed. This reuses infrastructure the project already pays for and keeps the limiter correct across every Vercel region and cold start, since Postgres — not the function instance — is the durable component.

### 2. Add the migration — `prisma/schema.prisma`
Add the `RateLimit` model with an index on `key`, and delete rows older than the largest configured window on each write to avoid unbounded table growth without a separate cron job.

### 3. Login route — `src/app/api/auth/login/route.ts`
Replace the `TODO: Phase 6` comment left by task 08 with a call to `checkRateLimit(\`login:${ip}\`, { limit: 5, windowSeconds: 60 })` before calling `authService.login`. Key by IP, not by email — keying by the submitted email would let an attacker rotate emails to bypass the limit while still probing for valid accounts.

### 4. Share route — `src/app/api/documents/[id]/shares/route.ts`
Rate limit `POST` by the *caller's* session user ID, not IP — sharing is only reachable by an authenticated owner, so the identity is already known and more precise than IP.

### 5. Import route — `src/app/api/documents/import/route.ts`
Rate limit by session user ID for the same reason, with a lower limit given the CPU cost per request (e.g. 10/hour vs. login's 5/minute).

### 6. 429 response
On limit exceeded, throw the existing `RateLimitError` from `src/lib/errors.ts` (defined in Phase 1 task 06 with status `429` and code `RATE_LIMITED`) — this is precisely the error type Phase 1 pre-defined for this task to use; do not invent a parallel one. `handleApiError` (`src/lib/api-response.ts`) already maps it to the standard `{ error: { code, message } }` shape.

### 7. Do not rate-limit auto-save
Confirm `PATCH /api/documents/:id` is untouched. `docs/security.md` §7 is explicit that auto-save is bounded client-side by the 800ms debounce (`docs/design.md` §10) and that server-side throttling there would surface as data loss to a fast typist; the content size cap from task 01 is the relevant protection on that endpoint, not a rate limit.

---

## Files Created

```
src/lib/rate-limit.ts
prisma/schema.prisma                          modified — RateLimit model
prisma/migrations/<timestamp>_add_rate_limit/migration.sql
src/app/api/auth/login/route.ts               modified — remove TODO, add check
src/app/api/documents/[id]/shares/route.ts    modified — add check on POST
src/app/api/documents/import/route.ts         modified — add check
tests/integration/rate-limit.test.ts
```

---

## How to Test

### Manual

```bash
# exceed the login limit
for i in $(seq 1 6); do
  curl -s -o /dev/null -w "%{http_code}\n" -X POST http://localhost:3000/api/auth/login \
    -H "Content-Type: application/json" \
    -d '{"email":"alice@example.com","password":"wrong"}'
done
# first 5 -> 401, 6th -> 429

# simulate a cold start: restart the dev server between two rounds of requests
# and confirm the counter is NOT reset — this is the property an in-memory
# limiter cannot provide
```

| Case | Expected |
|---|---|
| 6th login attempt within the window | `429`, `RATE_LIMITED` |
| Login attempt after the window elapses | `200`/`401` as normal — limit resets |
| Process restart mid-window | Counter persists — still `429` on the 6th call |
| Share attempts beyond the per-user limit | `429` |
| Import attempts beyond the per-user limit | `429` |
| `PATCH /api/documents/:id` at high frequency | Never `429` — not rate limited |
| 429 response body | `{ error: { code: "RATE_LIMITED", message } }` |

---

## Acceptance Criteria

- [ ] `POST /api/auth/login`, `POST /api/documents/:id/shares`, and `POST /api/documents/import` all return `429` once their limit is exceeded
- [ ] The rate-limit store is PostgreSQL-backed, not an in-memory `Map` or module-level variable
- [ ] The counter survives a process restart (verified manually or in an integration test that reconnects)
- [ ] Login is limited by IP; shares and import are limited by session user ID
- [ ] `PATCH /api/documents/:id` is not rate limited
- [ ] `429` responses use the existing `RateLimitError` and the standard error shape
- [ ] The Phase 1 task 08 `TODO` comment is removed
- [ ] `npm run test`, `typecheck`, `lint`, and `build` all pass

---

## Pitfalls

**Do not implement this with a `Map` or a module-scoped counter.** It will pass every local test — the dev server never cold-starts mid-session — and fail silently in production the first time Vercel spins up a second instance. This is precisely the false confidence Phase 1 task 08 warned against.

**Do not key the login limiter by email.** Keying by a value the attacker controls lets them defeat the limit by rotating it; key by IP, which costs more to rotate.

**Do not rate-limit auto-save.** It is explicitly excluded in `docs/security.md` §7 — the content size cap from task 01 is the correct control there, and a rate limit would cause real data loss for legitimate fast typists.

**Do not let the `RateLimit` table grow unbounded.** Without cleanup, a busy login endpoint accumulates one row per unique IP forever; expire or delete rows past the window on write.

---

## References

- `docs/security.md` §7 — which endpoints, why, and the auto-save exception
- `docs/design.md` §8.6, §14 — rate-limited endpoints; Vercel deployment target
- `docs/api-design.md` §6 — the 429 error shape
- Phase 1 task 06 — where `RateLimitError` was pre-defined for this task to use
- Phase 1 task 08 — the original `TODO` and the in-memory-limiter warning this task resolves
- Task 04 — reuses this task's IP/session-identification plumbing for the login route
