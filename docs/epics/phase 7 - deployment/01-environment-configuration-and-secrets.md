# Task 01 — Environment Configuration and Secret Management

**Phase:** 7 — Deployment
**Depends on:** —
**Blocks:** 02, 03, 04

---

## Objective

Finalize the complete production environment variable list, update `.env.example` to match, and add fail-fast startup validation so a misconfigured deployment fails loudly at boot instead of surfacing as an unexplained 500 to the first reviewer who hits it.

---

## Context

`docs/design.md` §14 lists the baseline variables (`DATABASE_URL`, `SESSION_SECRET`, `STORAGE_*`), committed nowhere in source control. Phase 1 task 01 already created a `.env.example` covering `DATABASE_URL` and `SESSION_SECRET` for local development; `STORAGE_*` was deliberately omitted there because object storage is optional (`docs/file-storage.md` §6). This task extends that list for production and adds the one thing local development never needed: validation that runs before the application accepts its first request.

Two problems this guards against, both real failure modes in serverless deployments specifically:

1. **A missing variable fails at request time, in production, for the first real user.** Locally, a missing `SESSION_SECRET` fails on the first login attempt during development, immediately visible to the developer. In a serverless deployment, the same gap can fail silently for one cold-started instance while others (started before the misconfiguration) keep working — a confusing, hard-to-reproduce failure.
2. **Serverless connection pooling requires a second connection string** that `docs/design.md` §14 does not anticipate. This is addressed here because everything downstream — provisioning (task 02), the Prisma schema's `datasource` block, Vercel's environment configuration (task 03) — depends on the variable existing and being named consistently from the start.

---

## Implementation

### 1. Finalized variable list

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | Yes | Pooled (PgBouncer-style) connection string. Used by the running application via `lib/db.ts`. |
| `DIRECT_URL` | Yes | Unpooled connection string to the same database. Used only by the Prisma CLI for `migrate deploy` (task 02). |
| `SESSION_SECRET` | Yes | High-entropy random value signing/encrypting the session cookie (`docs/security.md` §2.2). Distinct per environment — dev, preview, and production must never share a value. |
| `STORAGE_BUCKET` | No | Object storage bucket name. Absent → `NoopStorage` is selected (`docs/file-storage.md` §6). |
| `STORAGE_ACCESS_KEY` | No | Paired with the above; all three storage variables are present together or not at all. |
| `STORAGE_SECRET_KEY` | No | — |
| `STORAGE_ENDPOINT` | No | — |

`DATABASE_URL` and `DIRECT_URL` are an addition to the literal list in `docs/design.md` §14 — see the epic's Key Decisions section for why. Everything else matches the design document exactly.

### 2. Validation module — `src/lib/env.ts`

A Zod schema, parsed once at module load:

```ts
const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  DIRECT_URL: z.string().url(),
  SESSION_SECRET: z.string().min(32),
  STORAGE_BUCKET: z.string().optional(),
  STORAGE_ACCESS_KEY: z.string().optional(),
  STORAGE_SECRET_KEY: z.string().optional(),
  STORAGE_ENDPOINT: z.string().optional(),
}).refine(
  (env) => {
    const storageVars = [env.STORAGE_BUCKET, env.STORAGE_ACCESS_KEY, env.STORAGE_SECRET_KEY, env.STORAGE_ENDPOINT];
    const present = storageVars.filter(Boolean).length;
    return present === 0 || present === storageVars.length;
  },
  { message: "STORAGE_* variables must be set together or not at all." }
);

export const env = envSchema.parse(process.env);
```

`envSchema.parse` throws on failure — deliberately. A `.safeParse` that logs and continues would keep a misconfigured instance alive, which is worse than crashing on boot.

### 3. Wire validation into the boot path

Import `src/lib/env.ts` from a [Next.js `instrumentation.ts`](https://nextjs.org/docs/app/building-your-application/optimizing/instrumentation) `register()` hook at the project root, not from `lib/db.ts` alone. `instrumentation.ts` runs once per server instance before any request is handled, on both Vercel's Node runtime and locally — this is the correct place for a fail-fast check, rather than waiting for the first module that happens to import `env.ts` to be reached.

```
Cold start
   ↓
instrumentation.ts → register()
   ↓
import "@/lib/env"     — throws immediately if invalid
   ↓
Instance accepts requests
```

### 4. Update `.env.example`

Add `DIRECT_URL` alongside the existing entries, and document the storage group with a comment rather than leaving four ungrouped blank lines:

```
DATABASE_URL=
DIRECT_URL=
SESSION_SECRET=

# Optional — all four required together, or omit all four (see docs/file-storage.md §6)
STORAGE_BUCKET=
STORAGE_ACCESS_KEY=
STORAGE_SECRET_KEY=
STORAGE_ENDPOINT=
```

### 5. The "nothing is committed" rule

- `.env` stays git-ignored (already true from Phase 1 task 01); `.env.example` stays committed with empty values.
- `SESSION_SECRET` is generated per environment with `openssl rand -base64 32`, never reused between local, preview, and production.
- No variable in this list is ever prefixed `NEXT_PUBLIC_` — that prefix ships the value into the client bundle, which `docs/security.md` §9 explicitly rules out for every secret in this list.
- Real values live only in the deployment platform's environment configuration (Vercel, task 03) and in each developer's local `.env`. They are never pasted into a PR description, an issue, a commit message, or a Slack message as a workaround for "sharing the value."

---

## Files Created

```
src/lib/env.ts
instrumentation.ts
.env.example              modified — add DIRECT_URL, group STORAGE_*
tests/unit/env.test.ts
```

---

## How to Test

### Manual

```bash
# Missing required variable — must crash immediately, not on first request
SESSION_SECRET= npm run dev
# expect: process exits with a clear Zod error naming SESSION_SECRET

# Partial storage config — must be rejected
STORAGE_BUCKET=x npm run dev
# expect: process exits citing the storage-group refinement
```

### Unit tests

| Case | Expected |
|---|---|
| All required variables present, no storage variables | Parses successfully |
| All required + all four storage variables present | Parses successfully |
| Missing `DATABASE_URL` | Throws, error names the missing field |
| `SESSION_SECRET` under 32 characters | Throws |
| Only two of four `STORAGE_*` variables present | Throws via the `.refine` |
| `STORAGE_*` fully absent | Parses successfully; storage fields are `undefined` |

---

## Acceptance Criteria

- [ ] `src/lib/env.ts` validates every variable in the finalized list with Zod
- [ ] Validation throws (not warns) on any missing required variable
- [ ] The storage-variable group is validated as all-or-nothing
- [ ] `instrumentation.ts` imports the env module so validation runs at cold start, before any request is served
- [ ] `.env.example` lists all seven variables with empty values and no other content
- [ ] No variable is prefixed `NEXT_PUBLIC_`
- [ ] `git log -p` on `.env.example` and every other tracked file contains no real secret value
- [ ] Unit tests cover every case in the table above
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not validate lazily on first use.** A module that calls `envSchema.parse` only when `lib/db.ts` is first imported can let an instance serve some requests successfully (any route that never touches the database) before crashing on the first one that does. Validate once, at boot, for everything.

**Do not give `SESSION_SECRET` a default value in code.** A fallback like `SESSION_SECRET ?? "dev-secret"` is exactly the kind of thing that survives into production if the real variable is ever misconfigured on the platform side, silently downgrading every session's security to a publicly known value.

**Do not skip `DIRECT_URL` because "the pooled URL works fine locally."** Local development against a single Postgres instance with no pooler in front of it does not exercise the failure mode this variable exists for. It must be present and validated now so task 02 is not the first place its absence is noticed.

**Do not commit a populated `.env` "just for this one deploy."** Even a single commit puts the secret in git history permanently; rotating it after the fact does not undo the exposure.

---

## References

- `docs/design.md` §14 — baseline environment variable list
- `docs/security.md` §9 — secret handling rules, including the `NEXT_PUBLIC_` prohibition
- `docs/file-storage.md` §6 — storage abstraction and the all-or-nothing `STORAGE_*` group
- Phase 1, Task 01 — original `.env.example` and `.gitignore` setup
- Task 02 — consumes `DIRECT_URL` for `prisma migrate deploy`
