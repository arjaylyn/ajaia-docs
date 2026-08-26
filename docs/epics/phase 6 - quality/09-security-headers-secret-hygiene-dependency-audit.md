# Task 09 — Security Headers, Secret Hygiene, and a Dependency Audit

**Phase:** 6 — Quality
**Depends on:** 04, 05
**Blocks:** —

---

## Objective

Verify no credentials exist in source control, confirm session cookie flags are correct in a production build, add standard security response headers, and run a dependency audit — the production-readiness checks that have no home in any earlier phase and must be settled before Phase 7 deployment.

---

## Context

`docs/security.md` §9 defines the six environment variables that must never be committed, and §2.2 defines the cookie attributes (`HttpOnly`, `Secure` in production, `SameSite=Lax`) that Phase 1 task 07 implemented — but `Secure` specifically only takes effect under `NODE_ENV=production`, and nothing since Phase 1 has verified that by actually running a production build locally rather than trusting the conditional in the session library's config. `docs/security.md` §1's threat model also lists database injection and resource exhaustion as risks whose primary mitigations (Prisma parameterization, the upload/content size caps) are already in place per §8 and task 01 — this task adds the remaining, easily-forgotten layer: HTTP response headers and supply-chain hygiene, neither of which is a document-lifecycle feature and so had no natural home in Phases 2–5.

---

## Implementation

### 1. Secret scan — repository root
Grep the full git history (not just the working tree) for the six variable names in `docs/security.md` §9 followed by `=` and a non-empty value, and for common credential patterns (API keys, connection strings with embedded passwords). Confirm `.env` is git-ignored and `.env.example` lists the names with empty values only, per §9's requirement.

### 2. Cookie flags in production
Run `npm run build && NODE_ENV=production npm run start` locally and inspect the `Set-Cookie` header after login in DevTools or via `curl -i`. Confirm `Secure` is present (it is correctly absent in local `npm run dev` over plain HTTP — that's expected, not a bug) and that `HttpOnly` and `SameSite=Lax` hold in both modes.

### 3. Security headers — `next.config.js` `headers()` or `src/middleware.ts`
Add, at minimum: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` (or `Content-Security-Policy: frame-ancestors 'none'`), and `Referrer-Policy: strict-origin-when-cross-origin`. `docs/security.md` §1 explicitly excludes CSP *tuning* beyond defaults from scope — this baseline set is consistent with that boundary, not a bespoke policy.

### 4. Confirm no `NEXT_PUBLIC_` secret leakage
Grep for `NEXT_PUBLIC_` across the codebase and confirm none of the six variables in `docs/security.md` §9 (or any derivative of them) is ever assigned to a `NEXT_PUBLIC_`-prefixed variable, which would bundle it into client-side JavaScript.

### 5. Dependency audit
Run `npm audit`. Triage every high/critical finding: upgrade where a non-breaking fix exists, document and accept with reasoning where it doesn't (e.g. a dev-only dependency with no production exposure), following the same "state the gap explicitly" convention `docs/security.md` §1 uses for out-of-scope threats.

### 6. Confirm raw SQL usage
Grep for `$queryRaw` and `$executeRaw` across `src/`. Per `docs/security.md` §8, these should not appear at all; if either does, verify it's parameterized and justify why a repository method needed to bypass the Prisma query builder.

---

## Files Created

```
next.config.js                              modified — security headers
.env.example                                verified — no populated secrets
tests/integration/security-headers.test.ts
```

---

## How to Test

### Manual

```bash
# production cookie flags
npm run build && NODE_ENV=production npm run start
curl -i -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"Password123!"}'
# inspect Set-Cookie for Secure; HttpOnly and SameSite=Lax should already be present

# security headers on any response
curl -sI http://localhost:3000/documents

# secret scan across history
git log -p | grep -E "SESSION_SECRET=.+|DATABASE_URL=postgres://.+:.+@"

# dependency audit
npm audit
```

| Check | Expected |
|---|---|
| `Set-Cookie` in production mode | `Secure`, `HttpOnly`, `SameSite=Lax` all present |
| `Set-Cookie` in dev mode | `HttpOnly`, `SameSite=Lax` present; `Secure` absent (expected) |
| Response headers | `X-Content-Type-Options`, a frame-ancestors control, `Referrer-Policy` present |
| `git log -p` secret grep | No matches |
| `NEXT_PUBLIC_` grep | No `docs/security.md` §9 variable or derivative |
| `npm audit` | No unresolved high/critical findings |
| `$queryRaw` / `$executeRaw` grep | No matches, or a documented, parameterized exception |

---

## Acceptance Criteria

- [ ] No credential value appears anywhere in the current tree or git history
- [ ] `.env.example` lists variable names only, with empty values
- [ ] The session cookie carries `Secure` in a production build and `HttpOnly`/`SameSite=Lax` in both modes
- [ ] `X-Content-Type-Options`, a frame-ancestors control, and `Referrer-Policy` are present on responses
- [ ] No environment variable from `docs/security.md` §9 is exposed via a `NEXT_PUBLIC_` prefix
- [ ] `npm audit` reports no unresolved high/critical vulnerabilities, or each is explicitly documented and accepted with reasoning
- [ ] No unparameterized raw SQL exists in the codebase
- [ ] `npm run test`, `typecheck`, `lint`, and `build` all pass

---

## Pitfalls

**Do not check only the working tree for secrets.** A credential committed once and later removed still exists in git history and is retrievable by anyone with clone access; `git log -p` (or a proper secret-scanning tool) is necessary, not optional.

**Do not test cookie flags only in `npm run dev`.** `Secure` is conditional on `NODE_ENV`, and dev mode will never show it regardless of whether the production code path is correct — the only real test is an actual production build.

**Do not silently ignore an `npm audit` finding.** If a fix genuinely isn't available or isn't warranted, write down why rather than leaving an unresolved high/critical finding unaddressed and unexplained.

**Do not add a Content-Security-Policy beyond the frame-ancestors baseline.** `docs/security.md` §1 explicitly scopes CSP tuning out of this project; a hand-tuned policy is easy to get subtly wrong (breaking Tiptap or Tailwind's inline styles) and isn't the control this task is asked to add.

---

## References

- `docs/security.md` §1, §2.2, §8, §9 — threat model exclusions, cookie attributes, database rules, secrets
- `docs/design.md` §14 — the environment variables this task verifies are never committed
- Phase 1 task 07 — where the cookie attributes were originally implemented
- Task 04, Task 05 — the login and error-handling paths this task's header and logging checks build on
