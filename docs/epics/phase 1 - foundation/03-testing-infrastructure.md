# Task 03 — Testing Infrastructure

**Phase:** 1 — Foundation
**Depends on:** 01, 02
**Blocks:** 06, 12

---

## Objective

Configure Vitest (unit and integration) and Playwright (E2E) with the project structure, and prove each layer runs with a smoke test.

---

## Context

`docs/testing-strategy.md` defines three levels with different environments and speeds. The critical structural requirement: **unit tests must run with no database and no server.** `lib/permissions.ts` — the highest-value test target in the codebase (Phase 2) — is pure specifically so its tests are instant.

That only holds if unit and integration tests are separately runnable. A single test command that boots Postgres for every run destroys the fast feedback loop and, in practice, leads to tests being run less often.

Setting this up now means every later task can ship with tests instead of retrofitting them.

---

## Implementation

### 1. Install

```bash
npm install -D vitest @vitejs/plugin-react vite-tsconfig-paths \
  @testing-library/react @testing-library/jest-dom @testing-library/user-event \
  jsdom
npm install -D @playwright/test
npx playwright install --with-deps chromium
```

`vite-tsconfig-paths` makes the `@/*` alias from task 01 resolve inside tests. Without it every test import needs a relative path.

### 2. Vitest — two projects, one config

The unit/integration split is the important part of this task. Define both in `vitest.config.ts` using separate projects (or two config files, if preferred) so they can run independently:

| Project | Include | Environment | Setup |
|---|---|---|---|
| `unit` | `tests/unit/**/*.test.ts(x)` | `jsdom` | Testing Library matchers |
| `integration` | `tests/integration/**/*.test.ts` | `node` | Database reset per test |

Key configuration points:

- Register `tsconfigPaths()` and `react()` plugins
- `environment: "jsdom"` for unit only — integration tests hit a real database and need Node
- `globals: true` so `describe`/`it`/`expect` need no import
- A setup file importing `@testing-library/jest-dom` for the DOM matchers

Coverage: configure the `v8` provider, but **do not set a global threshold**. `docs/testing-strategy.md` §10 rejects a global percentage deliberately in favour of two specific requirements — 100% branch coverage on `lib/permissions.ts` (Phase 2), and an authorization test per endpoint.

### 3. Playwright

`playwright.config.ts`:

- `testDir: "./tests/e2e"`
- `baseURL: "http://localhost:3000"`
- `webServer` block starting `npm run dev`, with `reuseExistingServer: !process.env.CI`
- Chromium only — cross-browser testing is out of proportion here
- `retries: process.env.CI ? 2 : 0`
- `trace: "on-first-retry"` — traces are the fastest way to diagnose a CI-only failure

### 4. Scripts

```json
{
  "test": "vitest run",
  "test:unit": "vitest run --project unit",
  "test:integration": "vitest run --project integration",
  "test:watch": "vitest",
  "test:e2e": "playwright test"
}
```

These names are fixed by `docs/testing-strategy.md` §9 and consumed by task 12.

### 5. Smoke tests

Write one trivial test per level to prove the harness works. These are scaffolding and get replaced by real tests as features land.

- `tests/unit/smoke.test.ts` — a plain assertion plus one rendered component asserting a `jest-dom` matcher works
- `tests/integration/smoke.test.ts` — a plain assertion for now; the database helper arrives in task 05
- `tests/e2e/smoke.spec.ts` — navigate to `/` and assert the page responds

### 6. Git ignores

Append:

```
coverage
test-results
playwright-report
.playwright
```

---

## Files Created

```
vitest.config.ts
tests/setup.ts
playwright.config.ts
tests/unit/smoke.test.ts
tests/integration/smoke.test.ts
tests/e2e/smoke.spec.ts
package.json          modified
.gitignore            modified
```

---

## How to Test

```bash
npm run test:unit          # passes, completes in under ~2s
npm run test:integration   # passes
npm run test               # runs both
npm run test:e2e           # passes, starts the dev server automatically
npm run typecheck          # still clean, including test files
```

Verify specifically:

1. **The alias resolves** — import from `@/lib/...` inside a test and confirm it compiles
2. **DOM matchers work** — `expect(element).toBeInTheDocument()` in the unit smoke test
3. **Unit tests are fast** — if `test:unit` takes more than a couple of seconds, something is pulling in a server or database dependency

---

## Acceptance Criteria

- [ ] `npm run test:unit` passes and runs without a database or server
- [ ] `npm run test:integration` passes
- [ ] `npm run test` runs both projects
- [ ] `npm run test:e2e` passes and manages the dev server itself
- [ ] `@/*` alias resolves in all test types
- [ ] `@testing-library/jest-dom` matchers are available in unit tests
- [ ] Unit tests use `jsdom`; integration tests use `node`
- [ ] Coverage is configured with **no** global threshold
- [ ] Playwright retries and traces are enabled in CI only
- [ ] Test artifact directories are git-ignored
- [ ] `npm run typecheck` passes with test files included

---

## Pitfalls

**Do not put integration tests in the `jsdom` environment.** They talk to a real database over TCP; `jsdom` adds no value and can interfere with Node APIs.

**Do not set a global coverage threshold.** It will fail CI in Phase 1 when most of the app does not exist, and it incentivises testing trivial code. The two targeted requirements in `docs/testing-strategy.md` §10 replace it.

**Playwright's `webServer` must not use `reuseExistingServer` in CI.** A stale server would silently test old code.

**Keep the smoke tests trivial.** Their job is to prove the harness runs. Real assertions arrive with real features.

---

## References

- `docs/testing-strategy.md` §2 — test levels and environments
- `docs/testing-strategy.md` §9 — script names
- `docs/testing-strategy.md` §10 — why there is no global coverage target
