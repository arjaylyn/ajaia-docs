# Epic — Phase 6: Quality
**Source:** `docs/design.md` §15
**Deliverable:** Validation, authorization hardening, error handling, tests, loading and empty states.
---
## 1. Goal
Phase 6 is a hardening and completeness pass over the application Phases 2–5 built, not a feature phase. At the end of it, every route's input is validated against a documented boundary, every read and write on every document-related endpoint is verified against a written endpoint × role × status matrix, the three endpoints named in `docs/security.md` §7 are rate limited by a store that survives a serverless cold start, the login enumeration oracle Phase 1 deliberately left open is closed, every error anywhere in the app returns the same `{ error: { code, message } }` shape with nothing internal leaked, every data-backed view implements all four states from `docs/design.md` §9.3, the test suite matches the complete plan in `docs/testing-strategy.md`, the toolbar and share dialog are keyboard-operable with the P1 mobile layout in place, and secrets/headers/dependencies have been swept for production readiness.
Nothing new is built here. No delete document, no search, no richer sharing, no additional editor capability. Every task in this phase either closes a gap against a standard `docs/design.md` already set, or discharges a `TODO` an earlier phase deliberately left behind — most visibly the rate limiting and login-timing deferrals Phase 1 task 08 named explicitly.
---
## 2. Why This Order
Auditing requires a complete surface to audit. Phases 2–5 each added routes, views, and tests scoped to their own feature; none of them was positioned to verify the *complete*, five-phases-later API surface (11 endpoints, per `docs/api-design.md` §8) against the standards `docs/security.md` and `docs/design.md` set at the start. Running this phase earlier would mean auditing an incomplete application and redoing the work as each subsequent phase landed.
Within the phase, the nine tasks form a hardening pipeline rather than nine independent checklists. Validation (01) must be settled before authorization (02) is audited, so a `422` never masks what would otherwise be a `403`. Authorization (02) precedes rate limiting (03), since both touch the same route handlers and sequencing avoids conflicting edits. Rate limiting (03) precedes login timing (04) because `docs/security.md` §7 and Phase 1 task 08 both treat uniform timing as a refinement layered onto the rate-limiting work on the same login route. Error handling (05) comes after all of the above because it audits the errors *they* throw. UI states (06) depends on the error contract (05) being final, since error states in the UI must reflect real error shapes. Test suite completion (07) and the security/secrets sweep (09) are convergence tasks that verify everything before them; accessibility (08) is the one task that can run fully in parallel with 07 and 09 once 06 lands, since it touches disjoint files.
---
## 3. Task Index
| # | Task | Depends on |
|---|---|---|
| 01 | Validation audit | — |
| 02 | Authorization hardening audit | 01 |
| 03 | Rate limiting | 02 |
| 04 | Login timing equalization | 03 |
| 05 | Error handling and boundaries | 04 |
| 06 | UI states audit | 05 |
| 07 | Test suite completion | 02, 05, 06 |
| 08 | Accessibility and responsive pass | 06 |
| 09 | Security headers, secret hygiene, dependency audit | 04, 05 |
### Dependency Graph
```mermaid
flowchart LR
  T01["01 Validation audit"] --> T02["02 Authorization audit"]
  T02 --> T03["03 Rate limiting"]
  T02 --> T07["07 Test suite completion"]
  T03 --> T04["04 Login timing"]
  T04 --> T05["05 Error handling"]
  T04 --> T09["09 Headers + secrets + audit"]
  T05 --> T06["06 UI states audit"]
  T05 --> T07
  T05 --> T09
  T06 --> T07
  T06 --> T08["08 Accessibility + responsive"]
  T07 --> DONE([Phase 6 complete])
  T08 --> DONE
  T09 --> DONE
```
### Parallelisable Work
Once task 06 lands, tasks 07 (automated test completion) and 08 (component markup and keyboard handling) touch disjoint files and can run in parallel. Task 09 depends only on 04 and 05 (login path, error/logging path) and can run in parallel with 06, 07, and 08 once those two land, since it touches headers config, `.env.example`, and CI, not any file the other three modify.
---
## 4. Scope
### In Scope
- A validation audit of every route body, query string, and path param, with explicit title-length and content-size boundary tests
- A written endpoint × role × expected-status authorization matrix, encoded as tests, covering every one of the 11 endpoints in `docs/api-design.md` §8
- Rate limiting on `POST /api/auth/login`, `POST /api/documents/:id/shares`, and `POST /api/documents/import`, backed by a store that survives a serverless cold start
- Dummy-hash timing equalization on the unknown-email login path
- A uniform `{ error: { code, message } }` contract verified end-to-end, route-segment `error.tsx` boundaries for every segment added since Phase 1, and a sweep for leaked internals or secrets in responses and logs
- Loading / empty / error / loaded states on every data-backed view, including optimistic-update rollback
- Completion of the test suite to the full plan in `docs/testing-strategy.md`
- Keyboard operability, focus management, labels, and contrast on the toolbar and share dialog, plus the P1 mobile layout
- Security response headers, a secret-hygiene sweep, production-mode cookie-flag verification, and `npm audit`
### Out of Scope
Deferred deliberately, with the phase or backlog that owns each:
| Deferred | Owner |
|---|---|
| Delete document, search | P1 backlog — not scheduled to a phase (`docs/product-scope.md` §3) |
| Formal WCAG conformance audit | Not scheduled — `docs/product-scope.md` §7 explicitly disclaims a formal audit; this phase delivers a practical keyboard/label/contrast baseline, not certification |
| Production deployment, managed Postgres cutover, production verification | Phase 7 |
| Real-time collaboration, version history, DOCX import, richer sharing | P2 — `docs/design.md` §18, not scheduled |
No new product-facing capability is added in this phase.
---
## 5. Definition of Done
1. Every route handler's input is enumerated and passes through a Zod schema before its service call, and `title`/content-size boundaries are enforced and tested
2. The endpoint × role × expected-status matrix is written as executable tests and every cell has a passing test, including every denial case in `docs/testing-strategy.md` §3.1
3. `POST /api/auth/login`, `POST /api/documents/:id/shares`, and `POST /api/documents/import` return `429` once their limit is exceeded, and the counter survives a process restart
4. The unknown-email and wrong-password login branches perform comparable work, verified structurally in a test and manually by timing spot-check
5. No response or log anywhere in the application contains a stack trace, SQL/Prisma text, a filesystem path, or a plaintext credential
6. Every data-backed view demonstrates loading, empty, error, and loaded states, and a failed optimistic update rolls back
7. `npm run test`, `npm run test:e2e`, `typecheck`, `lint`, and `build` all pass, and `lib/permissions.ts` remains at 100% branch coverage
8. The editor toolbar and share dialog are fully operable by keyboard, with correct focus management in the dialog
9. `npm audit` reports no unresolved high/critical findings, and no credential appears anywhere in the tree or git history
Criterion 2 is the one that proves the phase's purpose: authorization is the highest-risk logic in the system (`docs/security.md` §3), and a fully tested matrix is the only objective evidence that every endpoint enforces it, rather than most of them.
---
## 6. Key Decisions Made in This Phase
### A Persistent Rate-Limit Store, Not In-Memory
`docs/security.md` §7 requires rate limiting on three endpoints, and Phase 1 task 08 warned specifically against an in-memory counter: it "would not survive serverless cold starts and would give false confidence." The tension is that an in-memory `Map` is the simplest thing to write and looks correct in local development, where the process never restarts mid-session. The resolution is a dedicated `RateLimit` table in the existing PostgreSQL database rather than introducing Redis/Upstash as a new managed dependency: the project already provisions Postgres (`docs/design.md` §14), and Postgres — not any single function instance — is the durable component every Vercel invocation shares. See task 03.
### Timing Equalization via a Fixed Precomputed Hash, Not a Phantom User
Closing the login timing oracle (Phase 1 task 08's deferred item) requires the unknown-email path to perform comparable work to a real password verification. The tension is that the obvious way to get a "real" hash to verify against — creating a fake user row — would pollute the three-user seed set `docs/data-model.md` §8 defines and require every future query to exclude it. The resolution is a hardcoded, precomputed Argon2 hash constant, verified against on every unknown-email attempt and never derived from any real credential or seeded user. See task 04.
---
## 7. Reference Documents
| Document | Relevance |
|---|---|
| `docs/design.md` §15, §17 | Phase order; known limitations this phase closes or documents |
| `docs/security.md` §3, §7, §10 | Authorization enforcement, rate limiting, error-disclosure requirements |
| `docs/api-design.md` §6, §8 | Error contract; the full endpoint surface to audit |
| `docs/testing-strategy.md` | The complete test plan this phase implements |
| `docs/product-scope.md` §3, §7 | P1 mobile layout; the explicit accessibility non-goal boundary |
| Phase 1 task 06, 07, 08, 11 | The primitives (errors, sessions, auth, UI states) this phase audits and extends |
