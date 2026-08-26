# Task 12 — CI Pipeline

**Phase:** 1 — Foundation
**Depends on:** 03, 05
**Blocks:** —

---

## Objective

Set up GitHub Actions running typecheck, lint, tests, and build on every push, with E2E on the main branch.

---

## Context

`docs/testing-strategy.md` §8 defines the pipeline and its ordering:

```
1. Install dependencies
2. Typecheck        (tsc --noEmit)
3. Lint             (eslint)
4. Unit tests       (vitest run)
5. Integration      (vitest run, ephemeral Postgres service)
6. Build            (next build)
```

**Typecheck runs first because it is the fastest way to catch the largest class of errors.** Ordering stages by speed means the common failure surfaces in under a minute instead of after a full build.

Setting CI up in Phase 1 rather than Phase 7 means every later phase lands already verified. Retrofitting CI onto a codebase with accumulated failures is a much worse experience than keeping it green from the first commit.

---

## Implementation

### 1. Workflow — `.github/workflows/ci.yml`

Trigger on push to any branch and on pull requests targeting `main`.

Structure as two jobs:

| Job | Runs | When |
|---|---|---|
| `verify` | typecheck → lint → unit → integration → build | Always |
| `e2e` | Playwright | `main` and PRs into `main` |

Splitting them means the slow E2E stage does not gate every intermediate push, matching `docs/testing-strategy.md` §8.

### 2. PostgreSQL service

Integration tests need a real database. Use a service container:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    env:
      POSTGRES_USER: ajaia
      POSTGRES_PASSWORD: ajaia_test_password
      POSTGRES_DB: ajaia_docs_test
    ports:
      - 5432:5432
    options: >-
      --health-cmd pg_isready
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
```

The health options are required. Without them the job races the database and fails intermittently — the worst kind of CI failure because it looks like a flaky test rather than a configuration bug.

Match the Postgres major version to `docker-compose.yml` from task 04, so CI and local development do not diverge.

### 3. Environment variables

CI needs `DATABASE_URL` and `SESSION_SECRET`. Neither is a real secret here:

- `DATABASE_URL` points at the throwaway service container
- `SESSION_SECRET` can be any ≥ 32-character literal for tests

Set both as job-level `env` values. **Do not** use repository secrets for these — they protect nothing and make the workflow harder to reason about. Real secrets arrive in Phase 7 for deployment.

### 4. Steps

```
checkout
  ↓
setup-node (with npm cache)
  ↓
npm ci
  ↓
npx prisma generate
  ↓
npm run typecheck
  ↓
npm run lint
  ↓
npm run test:unit
  ↓
npx prisma migrate deploy      # against the service container
  ↓
npm run test:integration
  ↓
npm run build
```

Two details that are easy to get wrong:

**`prisma generate` must run before typecheck.** The generated client is not committed, so without it every Prisma type is missing and typecheck fails with confusing errors.

**Use `migrate deploy`, not `migrate dev`.** `dev` is interactive and can attempt to reset the database. `deploy` applies committed migrations exactly — which is also what Phase 7 does in production, so CI exercises the real path.

Use `npm ci` rather than `npm install`: it installs exactly what `package-lock.json` specifies and fails if the lockfile is out of sync.

### 5. E2E job

- Depends on `verify` passing
- Same Postgres service
- `npx playwright install --with-deps chromium`
- Run migrations **and the seed** — E2E tests log in as Alice and need the seeded users
- `npm run test:e2e`
- Upload the Playwright report as an artifact on failure

The report upload matters. A CI-only E2E failure with no trace is very hard to diagnose; the trace configured in task 03 is only useful if it is retrievable.

### 6. Node version

Pin an explicit LTS major (for example `20` or `22`) rather than `latest`, and keep it consistent with local development. Enable npm caching in `actions/setup-node` to keep install times down.

---

## Files Created

```
.github/workflows/ci.yml
```

---

## How to Test

1. Push a branch and confirm the `verify` job runs and passes
2. Open a PR against `main` and confirm both `verify` and `e2e` run
3. **Prove it actually fails.** Push a commit that deliberately breaks each stage, one at a time:
   - A type error → typecheck fails
   - A lint violation → lint fails
   - A failing assertion → the unit stage fails
   - A broken integration test → that stage fails

Then revert. A pipeline that has never failed is a pipeline that has not been shown to work — this is the same reasoning as verifying the lint rule fires in task 02.

4. Confirm the total `verify` runtime is reasonable (a few minutes). If it is much longer, check that npm caching is active.

---

## Acceptance Criteria

- [ ] `.github/workflows/ci.yml` exists and triggers on push and PR
- [ ] Stages run in the order defined by `docs/testing-strategy.md` §8
- [ ] `npx prisma generate` runs before typecheck
- [ ] The Postgres service has health checks configured
- [ ] The Postgres major version matches `docker-compose.yml`
- [ ] Integration tests run against the service container
- [ ] `prisma migrate deploy` is used, not `migrate dev`
- [ ] `npm ci` is used, not `npm install`
- [ ] E2E runs only on `main` and PRs into `main`
- [ ] The E2E job seeds the database before running
- [ ] The Playwright report uploads on failure
- [ ] Any stage failing fails the workflow — verified by deliberately breaking each
- [ ] npm caching is enabled
- [ ] The Node version is pinned and matches local development

---

## Pitfalls

**Do not skip `prisma generate`.** The generated client is git-ignored; typecheck cannot pass without it. This is the most common first-run CI failure on a Prisma project.

**Do not use `migrate dev` in CI.** It is interactive and may try to reset the database.

**Do not omit the service health check.** The resulting race produces intermittent failures that get misdiagnosed as flaky tests.

**Do not put throwaway CI values in repository secrets.** They protect nothing and obscure the workflow. Reserve secrets for Phase 7.

**Do not let E2E gate every push.** It is the slowest stage; `docs/testing-strategy.md` §8 deliberately scopes it to `main`.

**Do not use `continue-on-error` to get a green build.** A pipeline that cannot fail provides no signal at all.

---

## References

- `docs/testing-strategy.md` §8 — pipeline definition and stage order
- `docs/testing-strategy.md` §9 — script names
- `docs/data-model.md` §7 — migration commands per environment
- Task 03 — test scripts and Playwright configuration
- Task 05 — seed command used by the E2E job
