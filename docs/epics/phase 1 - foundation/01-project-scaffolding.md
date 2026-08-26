# Task 01 — Project Scaffolding

**Phase:** 1 — Foundation
**Depends on:** —
**Blocks:** 02, 04

---

## Objective

Create the Next.js application with TypeScript and Tailwind, and lay down the directory structure from `docs/design.md` §11 so later tasks have a defined home for every file.

---

## Context

The folder structure is not cosmetic. `docs/architecture.md` §2 requires a strict layering — route handler → service → repository → Prisma — and that boundary is only enforceable if the directories exist and code is placed deliberately. Creating them now means no later task has to invent a location.

---

## Implementation

### 1. Create the project

Run from the repository root. The application lives at the root, alongside the existing `docs/`.

```bash
npx create-next-app@latest . \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --src-dir \
  --import-alias "@/*" \
  --no-turbopack
```

If the CLI refuses because the directory is not empty, scaffold into a temporary directory and move the generated files in, preserving `docs/`, `README.md`, and `.git/`.

Flag rationale:

| Flag | Why |
|---|---|
| `--typescript` | Required by the design |
| `--tailwind` | Styling choice per `docs/architecture.md` §6 |
| `--app` | App Router — route groups and server components are assumed throughout |
| `--src-dir` | Structure in §11 is rooted at `src/` |
| `--import-alias "@/*"` | Absolute imports; avoids `../../../` chains across layers |

### 2. Create the directory structure

```bash
mkdir -p src/app/\(auth\)/login
mkdir -p src/app/\(dashboard\)/documents
mkdir -p src/app/api/auth/login
mkdir -p src/components/{editor,documents,upload,ui}
mkdir -p src/{services,repositories,lib,editor,types}
mkdir -p prisma
mkdir -p tests/{unit,integration,e2e}
```

Directories that will be empty until later phases (`components/editor`, `services/`, etc.) should each get a `.gitkeep` so the structure is visible in version control from the start.

### 3. Configure environment files

Create `.env.example` — committed, documents required variables with empty values:

```
DATABASE_URL=
SESSION_SECRET=
```

Create `.env` — **git-ignored**, holds real local values. Populated in tasks 04 and 07.

Confirm `.gitignore` contains `.env`. `create-next-app` includes `.env*` by default; verify it does not also exclude `.env.example`, which must be committed.

Storage variables from `docs/design.md` §14 are omitted deliberately — object storage is Phase 5 and optional (`docs/file-storage.md` §6).

### 4. Clean the default template

- Replace `src/app/page.tsx` with a minimal placeholder or a redirect to `/documents`
- Strip the boilerplate CSS from `src/app/globals.css`, keeping the Tailwind directives
- Delete unused template SVGs from `public/`
- Set the app title and description in the root layout metadata

---

## Files Created

```
src/app/layout.tsx
src/app/page.tsx
src/app/globals.css
src/ (directory tree above)
prisma/
tests/
.env.example
.env                  (git-ignored)
next.config.ts
tsconfig.json
tailwind.config.ts
package.json
```

---

## How to Test

```bash
npm run dev
```

1. `http://localhost:3000` loads with no console errors
2. Tailwind works — add `className="text-red-500"` to an element and confirm it renders red, then revert
3. `npx tsc --noEmit` passes
4. The `@/*` alias resolves — import something from `@/lib` in a page and confirm the type-check passes

---

## Acceptance Criteria

- [ ] `npm run dev` starts with no errors or warnings
- [ ] The full directory tree from `docs/design.md` §11 exists
- [ ] Empty directories contain `.gitkeep` and are tracked by git
- [ ] TypeScript compiles clean
- [ ] Tailwind classes apply
- [ ] `@/*` import alias resolves
- [ ] `.env.example` is committed; `.env` is git-ignored
- [ ] Default Next.js template content is removed
- [ ] `docs/` and `README.md` are untouched

---

## Pitfalls

**Route group parentheses need escaping in zsh.** `mkdir src/app/(auth)` fails — `(` is a shell metacharacter. Escape it or quote the path.

**Route groups do not appear in URLs.** `(auth)/login/page.tsx` serves `/login`, not `/auth/login`. This is intentional: the grouping exists to give the two shells separate layouts.

**Do not scaffold over `docs/`.** Running `create-next-app` in a non-empty directory can overwrite `README.md`. Check `git status` afterwards and restore anything unexpected.

---

## References

- `docs/design.md` §11 — folder structure
- `docs/architecture.md` §2 — layer responsibilities
- `docs/architecture.md` §4.1 — route group purpose
