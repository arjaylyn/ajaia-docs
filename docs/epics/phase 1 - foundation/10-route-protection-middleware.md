# Task 10 — Route Protection Middleware

**Phase:** 1 — Foundation
**Depends on:** 07
**Blocks:** 11

---

## Objective

Add `src/middleware.ts` redirecting unauthenticated users away from dashboard pages, and redirecting authenticated users away from `/login`.

---

## Context — Read This First

`docs/architecture.md` §4.1 is explicit:

> `middleware.ts` guards the `(dashboard)` group. This is a **convenience redirect, not the security boundary** — every API route re-checks the session server-side.

Middleware improves the experience: a logged-out user gets sent to `/login` instead of seeing a broken page. It is **not** a security control, for two reasons:

1. **It only guards page navigation.** Anyone can call `/api/documents/...` directly and never touch middleware.
2. **It runs on the Edge runtime**, where Prisma is unavailable. It can confirm a session cookie decrypts, but it cannot verify the user still exists, or evaluate any permission.

Treating middleware as the security boundary is a common and serious mistake. The real enforcement is the per-request check in each service (`docs/security.md` §3.2), which Phase 2 builds for documents.

---

## Implementation

### 1. Middleware — `src/middleware.ts`

Two redirect rules:

| Condition | Action |
|---|---|
| No valid session, requesting a protected page | Redirect to `/login` |
| Valid session, requesting `/login` | Redirect to `/documents` |

The second rule prevents the mildly confusing state of a logged-in user staring at a login form.

Use **only** `getSession()` from task 07 — never `getCurrentUser()`, which queries the database.

### 2. Matcher configuration

Scope middleware to page routes only:

```ts
export const config = {
  matcher: ["/documents/:path*", "/login"],
};
```

**Do not include `/api/:path*`.** API routes perform their own session checks and return `401` JSON. Redirecting an API call to an HTML login page produces a confusing failure for any client.

Also exclude static assets and `_next` — an over-broad matcher runs middleware on every image request and adds latency for nothing.

### 3. Preserve the intended destination (optional)

When redirecting to `/login`, append the original path as a query parameter so the user can be returned there after signing in:

```
/documents/abc123  →  /login?from=/documents/abc123
```

If implemented, **validate it on use**: only redirect to a path starting with a single `/` and not `//`. Accepting an arbitrary value creates an open-redirect vulnerability, where a crafted link sends a user to an attacker's site immediately after they authenticate.

If you are not going to validate it, do not implement it. A plain redirect to `/documents` is perfectly acceptable for Phase 1.

### 4. Runtime constraints

Middleware always runs on the Edge runtime. Available and unavailable:

| Usable | Not usable |
|---|---|
| `getSession()` — `iron-session` supports Edge | `getCurrentUser()` — needs Prisma |
| Cookie reading, URL rewriting, redirects | `hashPassword` / `verifyPassword` — native bindings |
| | Anything importing `@/lib/db` |

Importing a Prisma-dependent module into middleware — even transitively — produces a build or runtime error that is not always obvious. If you hit one, check the full import chain, not just the direct imports.

---

## Files Created

```
src/middleware.ts
tests/e2e/route-protection.spec.ts
```

---

## How to Test

### Manual

| Action | Expected |
|---|---|
| Visit `/documents` logged out | Redirect to `/login` |
| Visit `/login` logged out | Login page renders |
| Log in, then visit `/login` | Redirect to `/documents` |
| Visit `/documents` logged in | Dashboard renders |
| Log out, then visit `/documents` | Redirect to `/login` |
| Delete the session cookie in DevTools, reload `/documents` | Redirect to `/login` |
| `curl` an API route with no cookie | JSON `401`, **not** an HTML redirect |

The last row is the one that proves the matcher is scoped correctly.

### E2E

```
Unauthenticated → /documents → lands on /login
Authenticated   → /login     → lands on /documents
Log out         → /documents → lands on /login
```

### Tampering check

Manually corrupt the session cookie value in DevTools and reload. Decryption must fail and the user must be redirected to `/login` — not shown an error page or, worse, treated as authenticated.

---

## Acceptance Criteria

- [ ] Unauthenticated access to `/documents/*` redirects to `/login`
- [ ] Authenticated access to `/login` redirects to `/documents`
- [ ] The matcher covers page routes only — **not** `/api/*`
- [ ] Static assets and `_next` are excluded
- [ ] Middleware uses `getSession()` only, never `getCurrentUser()`
- [ ] No Prisma import reaches middleware, directly or transitively
- [ ] A tampered cookie results in a redirect, not an error or a false authentication
- [ ] API routes still return JSON `401` rather than redirecting
- [ ] If `?from=` is implemented, it is validated against open redirect
- [ ] E2E tests cover all three flows
- [ ] `npm run build` succeeds — Edge incompatibilities surface at build time
- [ ] `typecheck` and `lint` pass

---

## Pitfalls

**Do not treat middleware as the security boundary.** It is the most consequential misunderstanding available in this task. Every API route must independently verify the session.

**Do not include `/api/:path*` in the matcher.** API clients need JSON errors, not HTML redirects.

**Do not call the database from middleware.** Edge runtime cannot run Prisma. Watch for transitive imports.

**Do not implement `?from=` without validation.** An unvalidated redirect target is an open-redirect vulnerability that lands the user on an attacker-controlled page at the moment they are most likely to trust it.

**Do not use an over-broad matcher.** `/(.*)` runs middleware on every asset request and measurably slows the app.

---

## References

- `docs/architecture.md` §4.1 — middleware is not the security boundary
- `docs/security.md` §3.2 — where authorization is actually enforced
- Task 07 — session functions and their runtime constraints
