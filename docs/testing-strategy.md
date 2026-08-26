# Testing Strategy

**Parent document:** `design.md` §13
**Scope:** what is tested, at which level, and why those cases were chosen over others.

---

## 1. Philosophy

The goal is **a small number of tests that each protect something that would actually break**, not a coverage percentage.

Two principles drive the selection:

1. **Test where a bug would be worst.** In this application that is authorization. A rendering bug is visible immediately; a permission bug silently exposes private documents and may never be noticed.
2. **Negative cases carry the information.** A suite that only proves "Alice can share with Bob" cannot distinguish a correct implementation from one where everyone can read everything. Every access rule is tested from both directions.

Chasing coverage across UI components would produce a large suite that verifies almost nothing about correctness. That trade is made deliberately.

---

## 2. Test Levels

```
                    ┌─────────────┐
                    │     E2E     │   2 flows + 1 negative
                    │  Playwright │   Real browser, real DB
                    └─────────────┘
                 ┌───────────────────┐
                 │    Integration    │   API + database
                 │      Vitest       │   Persistence, access, import
                 └───────────────────┘
            ┌─────────────────────────────┐
            │            Unit             │   Permissions, parsing
            │           Vitest            │   Pure functions, no I/O
            └─────────────────────────────┘
```

| Level | Tool | Environment | Speed |
|---|---|---|---|
| Unit | Vitest | None — pure functions | Milliseconds |
| Integration | Vitest | Ephemeral PostgreSQL | Seconds |
| E2E | Playwright | Full app + browser + DB | Tens of seconds |

---

## 3. Unit Tests — Permission Logic

**The highest-value tests in the codebase.** Sharing is the core requirement and authorization is the highest-risk logic, so it is tested exhaustively and in isolation.

`lib/permissions.ts` is pure by design (`architecture.md` §2), so these run with no database, no HTTP, and no fixtures.

### 3.1 The Matrix

Every cell in `security.md` §3.4 is a test case:

| Case | Expected |
|---|---|
| Owner reads | allow |
| Owner edits | allow |
| Owner deletes | allow |
| Owner manages shares | allow |
| Shared EDIT reads | allow |
| Shared EDIT edits | allow |
| **Shared EDIT deletes** | **deny** |
| **Shared EDIT manages shares** | **deny** |
| Shared VIEW reads | allow |
| **Shared VIEW edits** | **deny** |
| **Shared VIEW deletes** | **deny** |
| **Unrelated user reads** | **deny** |
| **Unrelated user edits** | **deny** |

The bolded denials are the point of the suite. They encode decisions that are easy to regress:

- A shared editor cannot delete — editing content and destroying a document are different levels of trust
- A shared editor cannot re-share — this is what structurally prevents privilege escalation
- A `VIEW` user is genuinely read-only, not merely read-only in the UI

### 3.2 Also Unit-Tested

| Target | Cases |
|---|---|
| Markdown parser | Headings, bold, italic, both list types → correct nodes and marks |
| Markdown parser | Unsupported constructs degrade to text; **raw HTML never becomes markup** |
| Title derivation | Filename fallback; leading-H1 override removes the node; empty → "Untitled document" |
| Text parser | Line/blank-line handling; Markdown syntax stays literal |
| Zod schemas | Title bounds; empty `PATCH` rejected; invalid permission rejected |

---

## 4. Integration Tests — API and Database

Run against an ephemeral PostgreSQL instance, exercising route handler → service → repository → database. The database is reset between tests.

### 4.1 Persistence

The primary requirement: content must survive a round trip without degradation.

```
Create document
 ↓
Save content with formatting
 ↓
Retrieve
 ↓
Verify content matches exactly — including heading levels, marks, and list structure
```

Asserting on the full JSON structure rather than extracted text is deliberate: a bug that strips marks or flattens headings would pass a text-only assertion while losing the user's formatting.

### 4.2 Authorization at the API Boundary

The unit tests prove the predicates are correct. These prove the predicates are actually *called*.

| Test | Expected |
|---|---|
| Unrelated user `GET`s another user's document | `403` |
| Unrelated user `PATCH`es another user's document | `403` |
| Shared VIEW user `PATCH`es | `403` |
| Shared EDIT user `PATCH`es | `200` |
| Non-owner `DELETE`s | `403` |
| Non-owner lists shares | `403` |
| Request with no session | `401` |
| `POST /api/documents` with an `ownerId` in the body | Ignored; owner is the session user |

That last case is worth its own test. It is the specific attack the design forbids, and it is the kind of thing a well-meaning refactor ("just spread the body into the create call") reintroduces silently.

### 4.3 Sharing Behaviour

| Test | Expected |
|---|---|
| Share with a registered user | `201`, row created |
| Re-share with the same user at a new permission | Upsert, no duplicate row, permission updated |
| Share with an unknown email | `404` |
| Share with self | `422` |
| Revoke, then recipient requests the document | `403` on the very next request |
| Delete a document | Its shares are removed by cascade |

The revoke test verifies that access is derived from current database state rather than from anything cached at share time.

### 4.4 Import

| Test | Expected |
|---|---|
| `.md` upload | Document created; structure matches source |
| `.txt` upload | Paragraphs match line structure |
| Leading H1 | Becomes the title, absent from the body |
| `.exe` renamed to `.md` | Rejected |
| Valid extension, mismatched MIME | Rejected |
| Over 5 MB | `413` |
| Raw HTML in Markdown | Stored as literal text, not markup |

---

## 5. E2E Tests — Playwright

Two positive flows and one negative check. These are the tests that prove the *product* works, not just the units.

### 5.1 Flow 1 — Persistence

```
Login as Alice
 ↓
Create document
 ↓
Enter content
 ↓
Apply formatting (bold, heading, list)
 ↓
Wait for "Saved ✓"
 ↓
Reload the page
 ↓
Content and formatting remain
```

This is the single most important user-facing guarantee: **work is not lost**. It exercises the editor, the debounce, the API, the database, and rehydration in one path.

### 5.2 Flow 2 — Sharing

The strongest demonstration in the suite, and the flow a reviewer will run manually.

```
Alice logs in
 ↓
Creates a document
 ↓
Shares with bob@example.com
 ↓
Alice logs out
 ↓
Bob logs in
 ↓
Document appears under "Shared with me", labelled "Shared by Alice"
 ↓
Bob opens it
 ↓
Bob edits it
 ↓
Change persists
```

Two browser contexts are used so both sessions are genuinely independent — a single context with sequential logins can mask session-handling bugs.

### 5.3 Negative — IDs Are Not Capabilities

```
Alice creates a document, note its ID
 ↓
Charlie logs in
 ↓
Charlie navigates directly to /documents/<alice-id>
 ↓
403 — access denied, no content rendered
```

This is why the seed includes a third user (`data-model.md` §8). With only Alice and Bob, there is no way to test the unrelated-user case at all — and that is precisely the case that distinguishes a working authorization model from an absent one.

---

## 6. What Is Not Tested

Stated explicitly so the gaps are visible decisions rather than oversights:

| Not tested | Reasoning |
|---|---|
| Individual UI components | Low bug-cost, high maintenance; E2E covers the paths that matter |
| Tiptap's own behaviour | Third-party library with its own suite |
| Prisma query generation | Library responsibility |
| Styling / visual regression | Out of proportion to the exercise |
| Load and performance | No stated requirements to verify against |
| Rate limiter timing | Awkward to test reliably; the wiring is verified manually |

---

## 7. Test Data

- Integration and E2E run against the same three seeded users (`data-model.md` §8)
- Each integration test creates its own documents and cleans up; no cross-test dependencies
- No test depends on execution order
- Fixture files for import tests live in `tests/fixtures/` — one per case, including deliberately malformed inputs

---

## 8. CI Pipeline

GitHub Actions, on every push and pull request:

```
1. Install dependencies
2. Typecheck        (tsc --noEmit)
3. Lint             (eslint)
4. Unit tests       (vitest run)
5. Integration      (vitest run, ephemeral Postgres service)
6. Build            (next build)
```

E2E runs on the main branch and on pull requests targeting it — it is the slowest stage and does not need to gate every intermediate push.

Any failure blocks the merge. Typecheck runs first because it is the fastest way to catch the largest class of errors.

---

## 9. Running Locally

| Command | Purpose |
|---|---|
| `npm run test` | Unit + integration |
| `npm run test:unit` | Unit only — fast feedback loop |
| `npm run test:e2e` | Playwright (requires the app running) |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | ESLint |

---

## 10. Coverage Targets

No global percentage target — a number would incentivise testing trivial code to raise it.

Instead, two hard requirements:

1. **`lib/permissions.ts` is at 100% branch coverage.** Every allow and every deny path is exercised. This is non-negotiable; it is the module where an untested branch is a security hole.
2. **Every API endpoint has at least one authorization test.** A new endpoint without one is an incomplete endpoint.

Everything else is tested where a test would have caught a real bug.

---

## 11. Related Documents

- `design.md` §13 — summary
- `security.md` §11 — the security properties these tests assert
- `api-design.md` — endpoint contracts under test
- `file-storage.md` §8 — import test cases
