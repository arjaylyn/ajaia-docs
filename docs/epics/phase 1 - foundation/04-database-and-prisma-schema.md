# Task 04 — Database and Prisma Schema

**Phase:** 1 — Foundation
**Depends on:** 01
**Blocks:** 05

---

## Objective

Run PostgreSQL locally, define the complete Prisma schema from `docs/data-model.md` §5, and apply the initial migration.

---

## Context

**The full schema is created now, even though Phase 1 only uses `User`.**

This is deliberate. `Document` and `DocumentShare` are not needed until Phases 2 and 4, but defining all three together means:

- One migration instead of three, with the constraints and indexes correct from the start
- The data model is settled before any feature depends on it — later phases add behaviour, not schema churn
- The composite unique constraint and cascade rules, which are the parts most easily forgotten and most consequential, are in place before anything relies on them

The constraints carry real weight. `unique(documentId, userId)` prevents the "I revoked their access but they can still edit" bug described in `docs/data-model.md` §3.2, and it is what makes the share upsert in Phase 4 possible.

---

## Implementation

### 1. Local PostgreSQL

`docker-compose.yml` at the repository root:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: ajaia-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: ajaia
      POSTGRES_PASSWORD: ajaia_dev_password
      POSTGRES_DB: ajaia_docs
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ajaia -d ajaia_docs"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

The healthcheck matters for CI and for scripted startup — without it, a migration can fire before Postgres is accepting connections.

Start it:

```bash
docker compose up -d
docker compose ps      # confirm "healthy"
```

### 2. Environment

Add to `.env`:

```
DATABASE_URL="postgresql://ajaia:ajaia_dev_password@localhost:5432/ajaia_docs?schema=public"
```

Add the key (empty) to `.env.example`. The dev password is intentionally weak and local-only; production uses a managed instance (Phase 7).

### 3. Install Prisma

```bash
npm install -D prisma
npm install @prisma/client
npx prisma init --datasource-provider postgresql
```

`@prisma/client` is a runtime dependency; `prisma` (the CLI) is dev-only.

### 4. Define the schema

Write `prisma/schema.prisma` exactly as specified in `docs/data-model.md` §5 — all three models, the `Permission` enum, both `@@index` declarations, and the `@@unique([documentId, userId])` composite.

Do not abbreviate or defer any part of it. Each element has a stated purpose in `docs/data-model.md` §3.2.

Points that are easy to get wrong:

| Element | Requirement |
|---|---|
| `Document.content` | Type `Json` — maps to `jsonb`. Not `String` |
| `DocumentShare` FKs | Both need `onDelete: Cascade` |
| `Document.owner` relation | **No** cascade — deleting a user with documents should fail loudly, not silently destroy their work |
| `@@unique([documentId, userId])` | Composite, not two separate uniques |
| `Permission` default | `EDIT` |
| IDs | `@default(cuid())` — not autoincrement; IDs appear in URLs and must not be enumerable |

### 5. Apply the migration

```bash
npx prisma migrate dev --name init
```

This generates SQL in `prisma/migrations/`, applies it, and regenerates the client. **Commit the migration directory** — it is the source of truth for schema history.

### 6. Verify against the database

Do not trust that the schema file is correct; confirm what actually landed:

```bash
docker compose exec postgres psql -U ajaia -d ajaia_docs -c "\d+ \"DocumentShare\""
docker compose exec postgres psql -U ajaia -d ajaia_docs -c "\di"
```

Confirm the composite unique index, both single-column indexes, and both cascade rules exist.

Alternatively `npx prisma studio` for a visual check.

---

## Files Created

```
docker-compose.yml
prisma/schema.prisma
prisma/migrations/<timestamp>_init/migration.sql
.env                      modified (git-ignored)
.env.example              modified
package.json              modified
```

---

## How to Test

1. **Migration applies to an empty database**

```bash
docker compose down -v && docker compose up -d
# wait for healthy
npx prisma migrate deploy
```

Must succeed with no manual intervention. This is what CI and Phase 7 will do.

2. **Constraints are enforced.** Via `prisma studio` or `psql`, insert a user and a document, then insert the same `(documentId, userId)` share twice. The second must fail with a unique violation.

3. **Cascade works.** Delete a document that has shares; its share rows must disappear.

4. **Client generates**

```bash
npx prisma generate
npm run typecheck
```

`PrismaClient` should expose `user`, `document`, and `documentShare` with correct types.

---

## Acceptance Criteria

- [ ] `docker compose up -d` starts Postgres and reports healthy
- [ ] `DATABASE_URL` is in `.env`; the key is in `.env.example` with no value
- [ ] `prisma/schema.prisma` matches `docs/data-model.md` §5 exactly
- [ ] All three models plus the `Permission` enum exist
- [ ] `@@unique([documentId, userId])` is present and enforced
- [ ] `@@index([ownerId])` and `@@index([userId])` are present
- [ ] Both `DocumentShare` foreign keys cascade on delete
- [ ] `Document.owner` does **not** cascade
- [ ] `Document.content` is `Json`
- [ ] All IDs use `cuid()`
- [ ] Migration applies cleanly to an empty database
- [ ] The migration directory is committed
- [ ] `npm run typecheck` passes with the generated client

---

## Pitfalls

**Do not use `prisma db push`.** It skips migration history. It is acceptable for throwaway local experiments only; the committed history is what Phase 7 deploys.

**Do not edit an applied migration.** Create a new one. Editing history breaks every environment that already applied it.

**Verify cascade direction.** Cascading from `User` to `Document` would mean deleting a user silently destroys their documents. The design intends that to fail instead.

**`Json` is not `String`.** Storing the Tiptap document as a string loses queryability and the `jsonb` type entirely, and quietly defeats the reasoning in `docs/data-model.md` §4.

---

## References

- `docs/data-model.md` §5 — the authoritative schema
- `docs/data-model.md` §3.2 — constraint rationale
- `docs/data-model.md` §7 — migration policy
- `docs/data-model.md` §4 — why `content` is JSON
