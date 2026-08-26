# Task 05 — Prisma Client and Seed Script

**Phase:** 1 — Foundation
**Depends on:** 04
**Blocks:** 07, 12

---

## Objective

Create the shared Prisma client singleton, the first repository, and an idempotent seed script producing the three test users with hashed passwords.

---

## Context

Two things are established here that everything later depends on.

**The client singleton.** Next.js dev mode hot-reloads modules on every edit. A `new PrismaClient()` at module scope creates a fresh connection pool on each reload, and within minutes the database refuses new connections. The standard fix — caching the instance on `globalThis` in development — is not optional.

**The repository layer.** `docs/architecture.md` §2 requires that only repositories touch Prisma, and task 02 enforces that with a lint rule. `user.repository.ts` is the first instance of that pattern; the shape it establishes gets copied in Phases 2 and 4.

---

## Implementation

### 1. Client singleton — `src/lib/db.ts`

```ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === "development" ? ["query", "error", "warn"] : ["error"],
  });

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = prisma;
}
```

The `globalThis` cache is skipped in production, where there is no hot reload and a single instance per process is correct.

`src/lib/db.ts` needs the ESLint override from task 02 permitting the `@prisma/client` import.

### 2. Password hashing helper

The seed needs to hash passwords, and so does login (task 07). Install the hashing library now:

```bash
npm install @node-rs/argon2
```

`@node-rs/argon2` is chosen over the `argon2` package because it ships prebuilt binaries that work on Vercel's Node runtime without a native build step. `bcryptjs` is an acceptable pure-JS fallback if native modules cause trouble in your environment — `docs/security.md` §2.1 permits bcrypt.

Task 07 owns the `lib/auth.ts` wrapper. For this task the seed may call the library directly, or you may create the `hashPassword` helper early and have task 07 build on it. Prefer the latter to avoid duplicating hash parameters in two places.

**Hashing must not run in Edge runtime.** It is used in the seed (plain Node) and in the login route handler (Node runtime by default). Never in middleware — see task 10.

### 3. User repository — `src/repositories/user.repository.ts`

Two functions are needed in Phase 1:

| Function | Purpose | Notes |
|---|---|---|
| `findByEmail(email)` | Login lookup | Must return `passwordHash` — it is needed for verification |
| `findById(id)` | Session → user resolution | Must **not** return `passwordHash` |

The distinction matters. `findById` is called on every authenticated request to render the header; there is no reason for the hash to travel with it. Select fields explicitly rather than returning the whole row.

Repositories contain no authorization logic — they are "unsafe by default" per `docs/architecture.md` AD-2. Access decisions belong in services.

### 4. Seed script — `prisma/seed.ts`

Create the three users from `docs/data-model.md` §8:

| Email | Name | Purpose |
|---|---|---|
| `alice@example.com` | Alice | Primary user; owns and shares documents |
| `bob@example.com` | Bob | Share recipient |
| `charlie@example.com` | Charlie | Unrelated third party — proves the `403` case |

All three use the password `Password123!` as documented in `README.md` under **Test Accounts**.

Requirements:

- **Idempotent.** Use `upsert` keyed on `email` so re-running neither fails nor duplicates. CI and Phase 7 both re-run it.
- **Hash properly.** Argon2id via the shared helper. Never store plaintext.
- **Do not seed documents.** Phase 1 has no `Document` code; an empty dashboard is the correct Phase 1 state and proves the empty state renders.
- Disconnect the client in a `finally` block so the script exits cleanly.

Charlie is not optional. `docs/testing-strategy.md` §5.3 requires a user with no relationship to Alice's documents; with only two users the unrelated-user denial cannot be tested at all.

### 5. Wire up the seed command

In `package.json`:

```json
{
  "prisma": { "seed": "tsx prisma/seed.ts" },
  "scripts": { "db:seed": "prisma db seed", "db:reset": "prisma migrate reset --force" }
}
```

```bash
npm install -D tsx
```

`tsx` runs TypeScript directly with no build step.

### 6. Integration test database helper

Create a helper under `tests/` that truncates all tables between integration tests, so the smoke test from task 03 can be replaced with real database assertions. Truncating is faster and more reliable than deleting per-model in dependency order.

---

## Files Created

```
src/lib/db.ts
src/repositories/user.repository.ts
prisma/seed.ts
tests/helpers/db.ts
package.json                 modified
```

---

## How to Test

```bash
npm run db:seed        # succeeds
npm run db:seed        # succeeds again — proves idempotency
```

Then:

1. `npx prisma studio` — exactly three users, each with a populated `passwordHash`
2. **No plaintext passwords.** Confirm every `passwordHash` starts with `$argon2id$` (or `$2b$` for bcrypt) and does not equal `Password123!`
3. **Hashes are unique.** All three users share a password but must have different hashes — salting is working
4. **Reset path works** — `npm run db:reset` drops, re-migrates, and re-seeds without error

Write an integration test asserting `findByEmail` returns Alice with a `passwordHash`, and that `findById` returns her **without** one.

---

## Acceptance Criteria

- [ ] `src/lib/db.ts` exports a singleton that survives hot reload without exhausting connections
- [ ] `globalThis` caching is applied in development only
- [ ] `user.repository.ts` exposes `findByEmail` and `findById`
- [ ] `findByEmail` includes `passwordHash`; `findById` excludes it
- [ ] The repository contains no authorization logic
- [ ] Seed creates Alice, Bob, and Charlie
- [ ] Seed is idempotent — runs twice cleanly
- [ ] All passwords are Argon2id (or bcrypt) hashed
- [ ] Identical passwords produce different hashes
- [ ] No documents are seeded
- [ ] `npm run db:seed` and `npm run db:reset` work
- [ ] An integration test covers both repository functions
- [ ] `npm run typecheck` and `npm run lint` pass

---

## Pitfalls

**Do not instantiate `PrismaClient` anywhere except `lib/db.ts`.** Multiple instances mean multiple pools. The lint rule from task 02 should catch attempts.

**Do not use `create` in the seed.** It throws on the second run because of the unique email constraint. `upsert` is what makes the script re-runnable.

**Do not skip Charlie.** He looks redundant until Phase 4, when he is the only way to test the denial case.

**Do not let `passwordHash` leak.** `findById` feeds the dashboard header; returning the hash on every page render is careless even though it is hashed.

**Do not seed documents "to make the dashboard look better."** The empty state is a required UI state per `docs/design.md` §9.3 and needs to be visible.

---

## References

- `docs/data-model.md` §8 — seed users and idempotency
- `docs/architecture.md` §2 — repository responsibilities
- `docs/architecture.md` §5 — `lib/db.ts` and the HMR problem
- `docs/security.md` §2.1 — password hashing requirements
- `docs/testing-strategy.md` §5.3 — why Charlie exists
