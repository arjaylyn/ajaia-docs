# Epic — Phase 7: Deployment
**Source:** `docs/design.md` §15
**Deliverable:** `GitHub → Vercel → managed Postgres → verify the full flow in production.`
---
## 1. Goal
Take the application built in Phases 1–6 and put a real, reachable copy of it in front of a reviewer: a Next.js deployment on Vercel, a managed PostgreSQL database with the production schema applied and the three seeded users created, and documented proof that the full success-criteria flow from `docs/design.md` §1 works end to end on the live URL.
Nothing about the application's features changes here. No new document capability, no new endpoint, no new UI state. Phase 7 is entirely about making the already-correct application reachable, correctly configured, and verifiably working outside a developer's laptop. If a control (authorization, cookie flags, validation) was correct locally but breaks under production configuration — wrong `NODE_ENV`, an exhausted connection pool, a missing environment variable — that is a Phase 7 bug, and this phase exists to catch it before a reviewer does.
---
## 2. Why This Order
Deployment is last because everything it verifies must already exist and already be correct. Phase 6 leaves the application feature-complete, validated, and tested; Phase 7's job is narrower and mechanical by comparison — provision infrastructure, wire configuration, and *prove* the result rather than build anything new.
Within the phase, configuration comes before infrastructure, infrastructure before the platform, and the platform before verification: environment variables must be named and validated (01) before a database can be provisioned against them (02), the database must exist before Vercel can be pointed at it (03), and the CI/CD pipeline that gates schema changes only makes sense once there is a real production target to gate (04). Verification (05) is deliberately not folded into any earlier task — it is the one task whose entire purpose is to distrust the previous four and check the live result directly, over HTTPS, against the real database. Documentation (06) and operational notes (07) come last because they describe a system that must already be running to be described accurately; writing the Test Accounts section or a rollback procedure before the deployment exists would be guesswork.
---
## 3. Task Index
| # | Task | Depends on |
|---|---|---|
| 01 | Environment configuration and secret management | — |
| 02 | Managed PostgreSQL provisioning | 01 |
| 03 | Vercel project setup | 01, 02 |
| 04 | CI/CD extension | 01, 02, 03 |
| 05 | Production verification | 02, 03, 04 |
| 06 | README.md and SUBMISSION.md | 05 |
| 07 | Operational readiness | 03, 05 |
### Dependency Graph
```mermaid
flowchart LR
  T01["01 Env config + secrets"] --> T02["02 Managed Postgres"]
  T01 --> T03["03 Vercel setup"]
  T02 --> T03
  T01 --> T04["04 CI/CD extension"]
  T02 --> T04
  T03 --> T04
  T02 --> T05["05 Production verification"]
  T03 --> T05
  T04 --> T05
  T05 --> T06["06 README + SUBMISSION"]
  T03 --> T07["07 Operational readiness"]
  T05 --> T07
  T06 --> DONE([Phase 7 complete])
  T07 --> DONE
```
### Parallelisable Work
Tasks 06 and 07 both depend only on 05 (and, for 07, on 03) and have no dependency on each other. Once production verification passes, documentation and operational notes can be written in parallel.
---
## 4. Scope
### In Scope
- The full production environment variable list, `.env.example`, and fail-fast startup validation
- A managed PostgreSQL instance (Neon or Supabase) with pooled and direct connection strings, `prisma migrate deploy` applied, and the seed run once against production
- A Vercel project wired to the GitHub repository, with `prisma generate` in the build step, the Node runtime pinned for the Argon2 code paths, and distinct Preview/Production environments and secrets
- CI/CD extended so E2E runs on the `main` branch, production migrations run only in a gated step, and preview deployments happen per pull request
- A scripted, repeatable verification of the five success-criteria steps from `docs/design.md` §1 against the live URL, including cookie-flag inspection over HTTPS and the Charlie negative-403 check run against production
- `README.md` (setup, Test Accounts, live URL, architecture summary) and `SUBMISSION.md` (scope decisions, trade-offs, known limitations)
- Minimal, proportionate operational readiness: error visibility, a rollback procedure, and a backup note
### Out of Scope
Deferred deliberately, with the phase or document that owns each:
| Deferred | Owner |
|---|---|
| Any new application feature or endpoint | Phases 2–6 (already complete) |
| Real-time collaboration, DOCX import, version history | Explicitly out of scope — `docs/design.md` §12, §17, §18 |
| Audit logging, secret rotation/KMS, CSP tuning beyond defaults | Explicitly out of scope — `docs/security.md` §1 |
| A custom observability/logging pipeline | Not warranted at this scope — Vercel's built-in runtime logs are sufficient (task 07) |
| Multi-region or high-availability database topology | Not warranted at this scope — a single managed Postgres instance is sufficient |
**The full P0 feature set is already built and tested before this phase begins.** Phase 7 provisions infrastructure and proves the existing application works there — it does not change what the application does.
---
## 5. Definition of Done
The phase is complete when all of the following hold:
1. The application is reachable at a public HTTPS URL served by Vercel
2. `prisma migrate deploy` has been applied to the managed Postgres instance and the resulting schema matches `prisma/schema.prisma` exactly
3. `prisma db seed` has been run once against production, creating Alice, Bob, and Charlie with correctly hashed passwords
4. A reviewer can complete the five-step flow from `docs/design.md` §1 (log in as Alice → create and format a document → refresh and confirm persistence → share with Bob → log in as Bob and edit) against the live URL in under three minutes
5. The session cookie on the live URL carries `Secure`, `HttpOnly`, and `SameSite=Lax` — verified by inspecting response headers over HTTPS, not assumed from local behavior
6. Charlie requesting Alice's document ID directly against the production URL receives `403`
7. `prisma migrate deploy` never runs automatically on a cold start or inside the Next.js build/runtime — it runs only from a gated CI step or a controlled manual invocation
8. `README.md` documents the Test Accounts, setup instructions, and the live URL; `SUBMISSION.md` documents scope decisions, trade-offs, and known limitations
9. No secret value appears anywhere in the git history of the repository
Criterion 4 is the one that proves the phase's purpose: everything else in this phase — provisioning, configuration, CI gating — exists only to make that flow true on a URL nobody had to set up locally.
---
## 6. Key Decisions Made in This Phase
### Pooled Connections for Runtime, Direct Connection for Migrations
Vercel's serverless functions can scale to many concurrent instances, each opening its own database connection; a managed Postgres instance has a small fixed connection limit, so an unpooled `DATABASE_URL` used at runtime will exhaust it under completely ordinary traffic. The fix — routing runtime queries through the provider's pooled (PgBouncer-style) endpoint — creates a second problem: Prisma Migrate needs session-level features (prepared statements, advisory locks) that a transaction-mode pooler does not support.
The resolution is two connection strings: `DATABASE_URL` (pooled, used by the running application) and `DIRECT_URL` (unpooled, used only by the Prisma CLI for `migrate deploy`). This is an addition to the environment variable list in `docs/design.md` §14, which predates the serverless-pooling concern; it is documented as a judgment call in task 01 rather than a silent deviation.
### Migrations Are Gated in CI, Never Run at Application Boot
The tempting shortcut — running `prisma migrate deploy` from application startup code — fails specifically in a serverless environment, where "startup" happens on every cold start across many concurrent instances, turning a single schema change into a race between several simultaneous migration attempts. It also means a schema change ships with no distinct review or approval step; it just happens whenever traffic causes a new instance to boot.
The resolution is a dedicated CI job, gated to the `main` branch and (where configured) a protected GitHub Environment, that is the only place `migrate deploy` runs against production. Application code never touches migration state. See task 04.
---
## 7. Reference Documents
| Document | Relevance |
|---|---|
| `docs/design.md` §1 | Success criteria the production flow must satisfy |
| `docs/design.md` §14 | Deployment topology and baseline environment variable list |
| `docs/design.md` §15 | Phase order and this phase's deliverable |
| `docs/design.md` §17, §18 | Known limitations and future work, carried into `SUBMISSION.md` |
| `docs/architecture.md` §6 | Vercel / Neon-Supabase technology choices |
| `docs/security.md` §1, §2.2, §9 | Threat model scope boundaries, cookie attributes, secret handling |
| `docs/data-model.md` §7, §8 | Migration commands per environment; seed data and idempotency |
| `docs/testing-strategy.md` §8 | CI pipeline definition extended in task 04 |
| `docs/product-scope.md` §6 | Success-criteria demonstration table |
