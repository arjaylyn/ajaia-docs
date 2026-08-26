# Task 02 — Tooling and Code Quality

**Phase:** 1 — Foundation
**Depends on:** 01
**Blocks:** 03, 06

---

## Objective

Configure strict TypeScript, ESLint, and Prettier, and expose the npm scripts that CI (task 12) and every later task will run.

---

## Context

`docs/testing-strategy.md` §8 puts typecheck first in the CI pipeline because it is the fastest way to catch the largest class of errors. That only works if TypeScript is configured strictly — a loose `tsconfig` turns the fastest CI stage into a stage that catches almost nothing.

The layering rules in `docs/architecture.md` §2 are also partially enforceable here: a lint rule can prevent route handlers importing Prisma directly, which is the specific violation that would let an endpoint skip its authorization check.

---

## Implementation

### 1. Strict TypeScript

In `tsconfig.json`, ensure `compilerOptions` includes:

```json
{
  "strict": true,
  "noUncheckedIndexedAccess": true,
  "noUnusedLocals": true,
  "noUnusedParameters": true,
  "noFallthroughCasesInSwitch": true,
  "forceConsistentCasingInFileNames": true
}
```

`noUncheckedIndexedAccess` is the highest-value addition beyond `strict`. It forces array and record access to be treated as possibly `undefined`, which is exactly the class of bug that appears when handling optional query results.

`forceConsistentCasingInFileNames` matters specifically on macOS: the filesystem is case-insensitive, so an import of `@/lib/Auth` resolving locally would break in CI on Linux.

### 2. Prettier

```bash
npm install -D prettier eslint-config-prettier prettier-plugin-tailwindcss
```

`.prettierrc`:

```json
{
  "semi": true,
  "singleQuote": false,
  "trailingComma": "es5",
  "printWidth": 100,
  "tabWidth": 2,
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

`prettier-plugin-tailwindcss` sorts Tailwind classes deterministically, which removes a recurring source of noisy diffs.

`.prettierignore`:

```
.next
node_modules
prisma/migrations
coverage
```

### 3. ESLint

Extend the Next.js config with `eslint-config-prettier` last, so Prettier wins any formatting conflict.

Add rules enforcing the architecture:

```js
{
  rules: {
    "@typescript-eslint/no-unused-vars": ["error", { argsIgnorePattern: "^_" }],
    "@typescript-eslint/no-explicit-any": "warn",
    "no-restricted-imports": ["error", {
      paths: [{
        name: "@prisma/client",
        message: "Import Prisma only in repositories. Route handlers and services must go through a repository — see docs/architecture.md §2."
      }]
    }]
  }
}
```

The `no-restricted-imports` rule needs an override allowing `src/repositories/**` and `src/lib/db.ts` to import Prisma. Configure that as an `overrides` entry rather than weakening the base rule.

This rule is doing real work: it makes the layering violation that would bypass authorization a **build failure** rather than something caught only in review.

### 4. npm scripts

In `package.json`:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "typecheck": "tsc --noEmit"
  }
}
```

Script names are referenced directly by task 12 and by `docs/testing-strategy.md` §9. Keep them exactly as written.

### 5. Editor consistency (optional)

`.editorconfig` with UTF-8, LF endings, 2-space indent, and trailing-newline enforcement keeps contributors on non-macOS platforms consistent.

---

## Files Created / Modified

```
tsconfig.json          modified
.prettierrc            created
.prettierignore        created
eslint.config.mjs      modified
package.json           modified
.editorconfig          created (optional)
```

---

## How to Test

```bash
npm run typecheck      # passes
npm run lint           # passes
npm run format:check   # passes after npm run format
```

Then verify the guard rails actually fire:

1. **Strictness** — add `const x: string = null;` to any file. `npm run typecheck` must fail. Remove it.
2. **Layering rule** — add `import { PrismaClient } from "@prisma/client";` to a file under `src/app/api/`. `npm run lint` must fail with the custom message. Remove it.
3. **Unused vars** — declare an unused variable. Lint must fail. Prefixing it `_unused` must pass.

Test 2 is the important one. A lint rule that is configured but does not fire provides false confidence.

---

## Acceptance Criteria

- [ ] `npm run typecheck` passes and `strict` is enabled
- [ ] `noUncheckedIndexedAccess` and `forceConsistentCasingInFileNames` are set
- [ ] `npm run lint` passes
- [ ] `npm run format:check` passes
- [ ] Importing `@prisma/client` outside a repository fails lint with the explanatory message
- [ ] Repositories and `lib/db.ts` may import Prisma without error
- [ ] All scripts in step 4 exist with those exact names
- [ ] ESLint and Prettier do not fight — `eslint-config-prettier` is last

---

## Pitfalls

**`eslint-config-prettier` must come last.** Otherwise ESLint formatting rules conflict with Prettier and produce unfixable errors.

**`noUncheckedIndexedAccess` will surface real errors in generated code paths.** Fix them properly rather than disabling the flag — they are the errors it exists to catch.

**Do not add a pre-commit hook in this task.** Hooks that run the full suite make commits slow and get bypassed with `--no-verify`. CI is the enforcement point.

---

## References

- `docs/architecture.md` §2 — the layering this lint rule enforces
- `docs/testing-strategy.md` §8 — CI stage order
- `docs/testing-strategy.md` §9 — expected script names
