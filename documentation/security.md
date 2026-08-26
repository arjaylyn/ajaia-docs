# Security

**Parent document:** `design.md` §8
**Scope:** threat model, controls, and the reasoning behind each. Where a control is deliberately weaker than production-grade, that is stated explicitly rather than omitted.

---

## 1. Threat Model

The application stores private user documents and lets users grant access to specific other users. The assets and the realistic attacks against them:

| Asset | Threat | Primary control |
|---|---|---|
| Document contents | Unauthorized read via a guessed or leaked ID | Server-side access check on every read (§3) |
| Document contents | Unauthorized modification | Server-side access check on every write (§3) |
| User accounts | Credential brute force | Hashed passwords + login rate limiting (§2, §7) |
| User accounts | Session theft | HTTP-only, `Secure`, `SameSite` cookie (§2) |
| Other users' identities | Acting as another user | Identity always resolved from the session, never from input (§3.1) |
| The browser session | XSS via document or imported content | No HTML rendering path; schema-validated JSON only (§5) |
| Server availability | Resource exhaustion via uploads | Size cap, type allowlist, rate limiting (§6, §7) |
| Registered emails | Enumeration | Uniform login errors; rate-limited share endpoint (§7) |
| Database | Injection | Prisma parameterized queries only (§8) |

### Explicitly Out of Scope

Accepted for an exercise of this size, and listed so the omissions are visible rather than accidental:

- **CSRF tokens** — mitigated by `SameSite=Lax` plus a JSON-only API, not by per-request tokens
- **Multi-factor authentication** — no registration flow exists to enrol a factor
- **Account lockout** — rate limiting only; lockout introduces a denial-of-service vector against known users
- **Audit logging** — no tamper-evident record of access or share changes
- **Secret rotation / KMS** — environment variables only
- **Content Security Policy tuning beyond defaults**

---

## 2. Authentication

### 2.1 Credentials

- Passwords hashed with **Argon2id** (bcrypt acceptable), with per-user salts handled by the algorithm
- Plaintext passwords are never stored, logged, or included in any error path
- Comparison uses the library's constant-time verify — never string equality
- Test credentials live in `README.md` under **Test Accounts**, never rendered in the UI

Seeded users only; no registration, password reset, or OAuth (`architecture.md` AD-6). The reduced *scope* does not mean reduced *rigour* — the credential handling that does exist is correct.

### 2.2 Sessions

| Attribute | Value | Reason |
|---|---|---|
| `HttpOnly` | `true` | JavaScript cannot read the cookie, so an XSS foothold cannot exfiltrate the session |
| `Secure` | `true` in production | Never transmitted over plaintext HTTP |
| `SameSite` | `Lax` | Blocks cross-site POSTs, which is the CSRF vector that matters here |
| `Path` | `/` | Single application scope |
| Signing | `SESSION_SECRET` from env | Detects tampering with the cookie value |

Logout clears the cookie server-side. The session identifier is opaque and carries no user data — no client-readable claims to tamper with.

### 2.3 Login Responses

An unknown email and a wrong password return the identical `401` and identical message. Distinguishing them turns login into an oracle for which addresses are registered. See `api-design.md` §5.1.

---

## 3. Authorization

This is the highest-risk area in the application and receives the most attention.

### 3.1 The Rule

> The acting user is resolved **server-side from the session** on every request. No endpoint accepts a user ID, owner ID, or email that identifies the caller.

A request body containing `ownerId` is discarded, not honoured. Client-supplied identity is treated as attacker-controlled input in all cases.

### 3.2 Enforcement Point

Access checks live in the **service layer**, backed by pure predicates in `lib/permissions.ts`. Route handlers cannot reach the database without passing through a service, so a new endpoint cannot silently skip the check (`architecture.md` AD-2).

```
authenticate()
      ↓
getCurrentUser()
      ↓
checkDocumentAccess()
      ↓
perform operation
```

### 3.3 Resolution Order

```
Is authenticated?          NO → 401
       ↓ YES
Does document exist?       NO → 404
       ↓ YES
Is caller the owner?       YES → allow
       ↓ NO
Has a DocumentShare row?   NO  → 403
       ↓ YES
Permission sufficient?     NO  → 403
       ↓ YES
                           allow
```

### 3.4 Permission Matrix

| Operation | Owner | Shared EDIT | Shared VIEW | Unrelated |
|---|---|---|---|---|
| Read document | ✅ | ✅ | ✅ | ❌ 403 |
| Update content / title | ✅ | ✅ | ❌ 403 | ❌ 403 |
| Delete document | ✅ | ❌ 403 | ❌ 403 | ❌ 403 |
| List shares | ✅ | ❌ 403 | ❌ 403 | ❌ 403 |
| Add / remove share | ✅ | ❌ 403 | ❌ 403 | ❌ 403 |

**Share management is owner-only.** This closes re-share privilege escalation structurally: a shared editor cannot widen access, so there is no transitive-permission graph to reason about.

**Delete is owner-only, separate from edit.** Modifying content and destroying the document are different levels of trust.

### 3.5 The Mistake This Avoids

The common failure is:

```
GET /api/documents/:id  →  fetch by ID  →  return it
```

That treats the ID as a bearer capability. Anyone who obtains an ID — from a shared link, a log, a browser history, a screenshot — gains permanent access, and un-sharing does nothing.

Here, **every read and every write re-runs the full check**. Access is derived from current database state, so revoking a share takes effect on the recipient's very next request.

### 3.6 Client-Side Permission Is UI Only

`GET /api/documents/:id` returns a `permission` field so the client can render a read-only editor for `VIEW` users. This is presentation only. The server re-checks independently on every write, so tampering with the client value yields a `403` rather than an unauthorized edit.

---

## 4. Input Validation

Every request body is validated with Zod **at the route boundary, before any service is called**. Schemas are in `api-design.md` §7.

Specific limits:

| Input | Limit |
|---|---|
| `title` | 1–200 characters |
| `content` | Must parse as a valid Tiptap document; node and mark types restricted to the supported set |
| `content` serialized size | Hard cap enforced in the service layer; over → `422` |
| `email` | Valid format required before any database lookup |
| `permission` | Enum — `VIEW` or `EDIT` only |

The content size cap matters for more than tidiness: without it a single request can force a multi-megabyte JSON parse plus an equally large row write, which is a cheap denial-of-service against an endpoint that is called continuously by auto-save.

---

## 5. Cross-Site Scripting

The design removes the XSS class rather than filtering it.

1. **No HTML is stored.** `Document.content` is ProseMirror JSON, never markup (`data-model.md` §4).
2. **No HTML is rendered.** There is no `dangerouslySetInnerHTML` anywhere in the application. Content reaches the screen only by Tiptap rendering schema-validated nodes.
3. **Imported Markdown is converted to schema nodes**, never to an HTML string. Raw HTML blocks in a `.md` file are degraded to plain text (`file-storage.md` §3).
4. **Unknown node types are rejected** on write and stripped on read, so even a manually crafted database row cannot introduce a novel render path.

The structural point: because no code path renders arbitrary HTML, adding a sanitizer would be defence for a door that does not exist. The correct control was choosing a content format that has no markup in it.

---

## 6. Upload Security

Full pipeline in `file-storage.md`. Controls summarised:

| Control | Value | Rationale |
|---|---|---|
| Extension allowlist | `.txt`, `.md` | Allowlist, never a denylist |
| MIME validation | Required | The extension is attacker-controlled and proves nothing |
| Size cap | 5 MB, enforced server-side | Client-side limits are advisory only |
| Filename sanitisation | Path separators and traversal sequences rejected | Prevents `../` escaping any path construction |
| Filesystem | Files are never written to disk | Nothing to traverse to, nothing to execute |
| Execution | Uploads are never executed or interpreted | — |
| Content | Parsed to schema nodes, never to HTML | Closes the stored-XSS path |

Both extension **and** MIME type are checked because either alone is trivially spoofed. Size is enforced by the server as the stream is read, not after buffering the whole file — otherwise the cap does not actually protect memory.

The MVP holds file bytes in memory only for the duration of parsing and never persists them, which removes an entire category of file-handling vulnerabilities (path traversal, symlink attacks, stale-file disclosure).

---

## 7. Rate Limiting

Applied where abuse is cheapest and most damaging:

| Endpoint | Threat | Reason |
|---|---|---|
| `POST /api/auth/login` | Credential stuffing / brute force | The only unauthenticated endpoint that touches password verification |
| `POST /api/documents/:id/shares` | Email enumeration | Returns `404` for unknown addresses, so unbounded calls would map registered users |
| `POST /api/documents/import` | Resource exhaustion | Parsing is the most CPU- and memory-intensive operation in the app |

Limits are per-IP and per-account where an account is known. Exceeding a limit returns `429`.

Auto-save is deliberately **not** rate-limited at the API — it is bounded client-side by the 800 ms debounce, and throttling it server-side would surface as data loss to a legitimate fast typist. The content size cap is the relevant protection on that endpoint.

---

## 8. Database

- All access goes through Prisma, which parameterizes queries by construction
- No raw SQL string interpolation; `$queryRaw` is not used
- No credentials in source control — `DATABASE_URL` comes from the environment
- Cascade deletes prevent orphaned `DocumentShare` rows granting access to nothing (or, worse, to a recycled ID)

Prisma's generated client means SQL injection is not reachable through the normal data path. The residual risk would come from a future raw query, which is why raw queries are excluded by convention.

---

## 9. Secrets

```
DATABASE_URL=
SESSION_SECRET=
STORAGE_BUCKET=
STORAGE_ACCESS_KEY=
STORAGE_SECRET_KEY=
STORAGE_ENDPOINT=
```

- Never committed. `.env` is git-ignored; `.env.example` documents the names with empty values
- Injected via the deployment platform's environment configuration in production
- `SESSION_SECRET` is a high-entropy random value, distinct per environment
- Secrets are never logged, never returned in error responses, and never exposed to the client bundle (no `NEXT_PUBLIC_` prefix on any of them)

---

## 10. Error Handling and Information Disclosure

Errors return a fixed shape with a stable code and a safe message (`api-design.md` §6). Never included:

- Stack traces
- SQL or Prisma error text
- Filesystem paths
- Whether a given email is registered (outside the deliberate, rate-limited, owner-only share case)

Unexpected exceptions are logged server-side with detail and returned to the client as a bare `500`.

### The 403 vs. 404 Trade-off

A user without access to an existing document receives `403`; a nonexistent document returns `404`. This confirms existence to someone holding a valid ID.

This is accepted deliberately: cuid IDs are not enumerable, and the realistic failure mode is a legitimate user opening a link that was never shared with them — where "you don't have access" is actionable and "not found" is misleading. If IDs ever became guessable or were exposed in a public surface, this should change to a uniform `404`.

---

## 11. Verification

Security properties are asserted by tests, not by inspection (`testing-strategy.md`):

- **Unit** — the full permission matrix in §3.4, including every denial case
- **Integration** — the API returns `403` for an unrelated user on both read and write
- **E2E** — Charlie requesting Alice's document ID directly receives `403`, proving IDs are not capabilities
- **E2E** — a revoked share denies access on the next request

The negative cases are the point. A test suite that only proves sharing works cannot distinguish a correct implementation from one where everyone can see everything.

---

## 12. Related Documents

- `design.md` §5, §8 — authorization and security summary
- `architecture.md` — AD-2, enforcement point rationale
- `api-design.md` — error contract and validation schemas
- `file-storage.md` — upload validation detail
- `testing-strategy.md` — how these controls are verified
