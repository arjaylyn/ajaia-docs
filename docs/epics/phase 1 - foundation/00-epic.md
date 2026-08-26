# Epic — Phase 1: Foundation

**Source:** `docs/design.md` §15
**Deliverable:** `login → dashboard → database` works end to end.

---

## 1. Goal

Establish the full vertical slice that every later phase builds on: a running Next.js application, a real PostgreSQL database with the complete schema, seeded users, working authentication, and a protected dashboard.

The phase is built **vertically on purpose**. At the end of Phase 1 there is a working, demonstrable application — not a pile of configured tools. A reviewer can log in as Alice and land on a dashboard backed by a real database query.

Nothing about documents is built here. The dashboard renders an empty state. That is correct and expected — documents are Phase 2.

---

## 2. Why This Order

The editor is the most visible feature and the most tempting starting point. It is deliberately last of the core three.

An editor with no persistence demonstrates nothing: it cannot be reloaded, shared, or tested. Authentication and the database, by contrast, are prerequisites for *every* subsequent feature. Getting the schema and the session model right first means Phases 2–5 are additive rather than corrective.

---

## 3. Task Index

| # | Task | Depends on |
|---|---|---|
| 01 | Project scaffolding | — |
| 02 | Tooling and code quality | 01 |
| 03 | Testing infrastructure | 01, 02 |
| 04 | Database and Prisma schema | 01 |
| 05 | Prisma client and seed script | 04 |
| 06 | Error handling and validation primitives | 02, 03 |
| 07 | Password hashing and session management | 05, 06 |
| 08 | Auth API endpoints | 06, 07 |
| 09 | Login page | 08 |
| 10 | Route protection middleware | 07 |
| 11 | Dashboard shell | 09, 10 |
| 12 | CI pipeline | 03, 05 |

### Dependency Graph

```mermaid
flowchart LR
  T01["01 Scaffolding"] --> T02["02 Tooling"]
  T01 --> T04["04 DB + Schema"]
  T02 --> T03["03 Test infra"]
  T04 --> T05["05 Client + Seed"]
  T02 --> T06["06 Errors + Validation"]
  T03 --> T06
  T05 --> T07["07 Hashing + Session"]
  T06 --> T07
  T06 --> T08["08 Auth API"]
  T07 --> T08
  T07 --> T10["10 Middleware"]
  T08 --> T09["09 Login page"]
  T09 --> T11["11 Dashboard shell"]
  T10 --> T11
  T03 --> T12["12 CI"]
  T05 --> T12
  T11 --> DONE([Phase 1 complete])
  T12 --> DONE
```

### Parallelisable Work

Tasks 04–05 (database) are independent of 02–03 (tooling and tests) once 01 is done. If splitting work, that is the natural seam.

---

## 4. Scope

### In Scope

- Next.js App Router project with TypeScript and Tailwind
- ESLint, Prettier, strict `tsconfig`
- Vitest, Testing Library, Playwright configured with passing smoke tests
- PostgreSQL running locally via Docker
- The **complete** Prisma schema — all three models, the `Permission` enum, both indexes, both unique constraints
- Seed script creating Alice, Bob, and Charlie with hashed passwords
- Password hashing and encrypted session cookies
- `POST /api/auth/login` and `POST /api/auth/logout`
- Login page with error handling
- Middleware redirecting unauthenticated users
- Authenticated dashboard shell with header, user name, and logout
- GitHub Actions running typecheck, lint, tests, and build

### Out of Scope

Deferred deliberately, with the phase that owns each:

| Deferred | Owner |
|---|---|
| Document CRUD, list, editor | Phase 2–3 |
| `lib/permissions.ts` and document authorization | Phase 2 |
| Sharing | Phase 4 |
| Import and `lib/storage.ts` | Phase 5 |
| Rate limiting on login | Phase 6 |
| Production deployment and managed Postgres | Phase 7 |

**The full schema is created in Phase 1 even though only `User` is used.** Migrating three tables at once is cheaper than three separate migrations, and it forces the data model to be settled before any feature depends on it.

---

## 5. Definition of Done

The phase is complete when all of the following hold:

1. `npm run dev` starts the application with no errors or warnings
2. `npm run typecheck` and `npm run lint` both pass clean
3. `npm run test` passes
4. `npx prisma migrate dev` applies cleanly to an empty database and creates all three tables with both indexes and both unique constraints
5. `npx prisma db seed` creates three users and is safely re-runnable
6. Visiting `/documents` while logged out redirects to `/login`
7. Logging in as `alice@example.com` sets a session cookie and redirects to `/documents`
8. The dashboard header shows "Alice" — read from the database via the session, not hardcoded
9. Logging out clears the session and redirects to `/login`
10. An invalid password and an unknown email produce the **same** error message
11. The session cookie is `HttpOnly` and its value is opaque in DevTools
12. CI passes on a pushed branch

Criterion 8 is the one that proves the phase's purpose: it requires session, database, and rendering all working together.

---

## 6. Key Decisions Made in This Phase

Two choices are settled here and constrain everything after. Both are explained in full in their task files.

### Encrypted Session Cookies, Not JWTs

`docs/security.md` §2.2 requires the session to be "opaque and carries no user data," and `docs/data-model.md` defines no `Session` table. A signed JWT satisfies the second constraint but not the first — its claims are base64-readable by anyone holding the cookie.

The resolution is an **encrypted** cookie (`iron-session`): opaque to the client, requires no extra table, and works in both the Node and Edge runtimes. See task 07.

### Middleware Is Not the Security Boundary

Middleware redirects unauthenticated users away from dashboard pages. It is a **convenience**, not a control — it can be bypassed by calling the API directly, and it runs on the Edge runtime where database access is unavailable.

Every API route re-verifies the session server-side. See task 10 and `docs/architecture.md` §4.1.

---

## 7. Reference Documents

| Document | Relevance |
|---|---|
| `docs/design.md` §11 | Target folder structure |
| `docs/design.md` §15 | Implementation order |
| `docs/architecture.md` §2 | Layering rules |
| `docs/data-model.md` §5, §8 | Prisma schema and seed data |
| `docs/api-design.md` §5, §6 | Auth endpoints and error contract |
| `docs/security.md` §2 | Authentication and session requirements |
| `docs/testing-strategy.md` §8 | CI pipeline definition |
