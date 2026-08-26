# Task 07 — Password Hashing and Session Management

**Phase:** 1 — Foundation
**Depends on:** 05, 06
**Blocks:** 08, 10

---

## Objective

Implement `src/lib/auth.ts`: password hashing and verification, and encrypted session cookies satisfying the requirements in `docs/security.md` §2.

---

## Context — A Design Constraint Worth Reading Before Coding

`docs/security.md` §2.2 requires the session identifier to be **"opaque and carries no user data — no client-readable claims to tamper with."**

`docs/data-model.md` defines **three tables**. There is no `Session` table.

These two constraints eliminate the two most common approaches:

| Approach | Fails because |
|---|---|
| **Signed JWT** | Claims are base64-encoded, not encrypted. Anyone holding the cookie can read the user ID. Violates "opaque." |
| **Opaque ID + `Session` table** | Satisfies opacity but requires a fourth table the data model does not have. |

**Resolution: an encrypted cookie.** `iron-session` encrypts the payload with AES-GCM, so the cookie is genuinely opaque to the client while still being stateless — no table needed. It also runs in both the Node and Edge runtimes, which task 10 requires.

This satisfies both constraints without amending the data model. If you substitute a different library, verify it **encrypts** rather than merely signs.

---

## Implementation

### 1. Install

```bash
npm install iron-session
```

`@node-rs/argon2` should already be installed from task 05.

### 2. Session secret

`SESSION_SECRET` must be at least 32 characters — `iron-session` rejects anything shorter.

```bash
openssl rand -base64 32
```

Add the value to `.env` and the empty key to `.env.example`. Never commit the value. Use a **different** secret per environment (`docs/security.md` §9).

### 3. Password functions

Two functions wrapping Argon2id:

| Function | Notes |
|---|---|
| `hashPassword(plain)` | Argon2id defaults are fine; do not hand-tune parameters without reason |
| `verifyPassword(hash, plain)` | Must use the library's `verify` — never string comparison |

Two rules:

- **Never use `===` on hashes.** The library's verify is constant-time; string equality leaks timing information.
- **Never log the plaintext**, including in error paths.

Task 05's seed should call `hashPassword` from here rather than duplicating hash parameters.

### 4. Session configuration

```ts
export const sessionOptions = {
  password: process.env.SESSION_SECRET!,
  cookieName: "ajaia_session",
  cookieOptions: {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax" as const,
    path: "/",
    maxAge: 60 * 60 * 24 * 7,
  },
};
```

Each option maps to a requirement in `docs/security.md` §2.2:

| Option | Requirement |
|---|---|
| `httpOnly` | JavaScript cannot read it — an XSS foothold cannot exfiltrate the session |
| `secure` in production | Never sent over plaintext HTTP |
| `sameSite: "lax"` | The CSRF control, in place of per-request tokens |
| `path: "/"` | Single application scope |

**The session payload holds only `userId`.** Not the name, not the email, not a permission set. Anything cached in the cookie is stale the moment the database changes, and permissions in particular must always be read fresh — that is the whole point of `docs/security.md` §3.5.

### 5. Session functions

| Function | Purpose |
|---|---|
| `getSession()` | Read the session from cookies |
| `createSession(userId)` | Write and save a new session |
| `destroySession()` | Clear it on logout |
| `getCurrentUser()` | Resolve session → full user via `findById`, or `null` |

`getCurrentUser()` is the one that hits the database. Keep it separate from `getSession()` so middleware — which cannot query the database on Edge — can check for a session without triggering a lookup.

### 6. Runtime boundary

This is the constraint most likely to cause a confusing failure:

| Function | Runtime | Reason |
|---|---|---|
| `hashPassword` / `verifyPassword` | **Node only** | Native Argon2 bindings are unavailable on Edge |
| `getSession` | Node or Edge | `iron-session` supports both |
| `getCurrentUser` | **Node only** | Requires a Prisma query |

Route handlers default to the Node runtime, so login works without configuration. Middleware runs on Edge — task 10 must use `getSession` only, never `getCurrentUser` or the password functions.

---

## Files Created

```
src/lib/auth.ts
src/types/session.ts
tests/unit/auth.test.ts
.env                    modified (git-ignored)
.env.example            modified
```

---

## How to Test

**Unit (no database):**

- `hashPassword` output starts with `$argon2id$` and is not the plaintext
- Hashing the same password twice yields **different** hashes — salting works
- `verifyPassword` returns `true` for the correct password
- `verifyPassword` returns `false` for an incorrect password
- `verifyPassword` on a malformed hash returns `false` or throws — it must not crash the process

**Integration:**

- `createSession` → `getSession` round-trips the `userId`
- `destroySession` clears it
- `getCurrentUser` returns the user for a valid session and `null` for none
- `getCurrentUser` never returns `passwordHash`

**Manual, once login exists (task 08):** in DevTools → Application → Cookies, confirm `ajaia_session` is `HttpOnly`, and that its value is unreadable ciphertext — not base64 that decodes to JSON. If you can read a user ID out of it, the session is signed rather than encrypted and the requirement is not met.

---

## Acceptance Criteria

- [ ] `hashPassword` uses Argon2id (or bcrypt) and never stores plaintext
- [ ] Identical passwords produce different hashes
- [ ] `verifyPassword` uses constant-time verification, not `===`
- [ ] Passwords never appear in logs, including error paths
- [ ] `SESSION_SECRET` is ≥ 32 characters, in `.env`, and git-ignored
- [ ] The cookie is `HttpOnly`, `SameSite=Lax`, and `Secure` in production
- [ ] The cookie value is **encrypted** and unreadable by the client
- [ ] The session payload contains only `userId`
- [ ] `getSession` works without a database query
- [ ] `getCurrentUser` resolves the user and excludes `passwordHash`
- [ ] Unit and integration tests cover all of the above
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not substitute a signed-only JWT.** It is the natural reach and it violates the opacity requirement. If you change libraries, confirm it encrypts.

**Do not store user data in the session.** A cached `name` goes stale; a cached permission set becomes a security bug the moment a share is revoked.

**Do not call `getCurrentUser` from middleware.** Prisma cannot run on the Edge runtime, and the failure message is not obvious.

**Do not compare hashes with `===`.** Timing-unsafe, and it will pass every functional test you write.

**Do not reuse `SESSION_SECRET` across environments.** A leaked development secret would forge production sessions.

---

## References

- `docs/security.md` §2.1 — password hashing
- `docs/security.md` §2.2 — session cookie attributes
- `docs/security.md` §3.5 — why permissions are never cached
- `docs/security.md` §9 — secret management
- `docs/architecture.md` §4.1 — middleware runtime limits
