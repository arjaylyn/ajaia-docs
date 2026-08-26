# Task 01 — Validation Audit

**Phase:** 6 — Quality
**Depends on:** —
**Blocks:** 02

---

## Objective

Verify every route handler validates its body, query string, and path parameters with Zod before calling a service, and close every boundary gap found in the process — especially title length and serialized content size.

---

## Context

`docs/api-design.md` §1 states validation precedes logic and happens at the route boundary, before any service call; §7 defines the canonical schemas (`createDocumentSchema`, `updateDocumentSchema`, `createShareSchema`, `loginSchema`). Phases 2–5 each added routes against those schemas as they were written, but nothing since Phase 1 re-checked the complete, now-11-endpoint surface (`docs/api-design.md` §8) against that standard in one pass. This task is that pass.

`docs/security.md` §4 states the content size cap is not cosmetic: an unbounded `PATCH` body forces a multi-megabyte JSON parse and an equally large write on the endpoint auto-save calls continuously, which is a cheap denial-of-service if the cap was never wired up. `docs/data-model.md` §4.3 requires that cap to live in the service layer since it depends on the serialized payload, not the parsed shape — a detail easy to miss if a route only validates the parsed Tiptap tree via `tiptapDocSchema` and forgets the byte-length check on top.

---

## Implementation

### 1. Build the endpoint inventory — `tests/integration/validation-audit.test.ts`
Enumerate all 11 endpoints from `docs/api-design.md` §8. For each, confirm a Zod schema exists in `src/lib/validation.ts`, the route handler calls `.parse()` (not a silently-ignored `.safeParse()`) before any service call, and query/path params (`:id`, `:userId`) are validated as well-formed identifiers rather than passed through unchecked. Record findings as test cases in this file — an audit that isn't encoded as a test regresses silently the next time a route is added.

### 2. Path and query parameter validation — `src/lib/validation.ts`
Add a `cuidParamSchema` and apply it in every dynamic route segment: `src/app/api/documents/[id]/route.ts`, `src/app/api/documents/[id]/shares/route.ts`, `src/app/api/documents/[id]/shares/[userId]/route.ts` (this last file follows directly from the `DELETE` endpoint in `docs/api-design.md` §3.3, even though `docs/design.md` §11's folder diagram elides the `[userId]` segment for brevity). None of these were required to validate ID shape by any earlier task; a malformed ID currently reaches Prisma unchecked and can fail there, which risks a leak unless task 05 already closed that path. Validating in Zod first turns a malformed ID into a clean `400`.

### 3. Title and content boundaries — `src/lib/validation.ts`
Confirm `createDocumentSchema` and `updateDocumentSchema` enforce `title: z.string().min(1).max(200)` exactly as specified, and fix any route that diverged during Phase 2 or 3 development. Add explicit boundary tests at 0, 1, 200, and 201 characters.

### 4. Content serialized-size cap — `src/services/document.service.ts`
Per `docs/data-model.md` §4.3 this cap belongs in the service, not the Zod schema, because Zod validates parsed shape, not byte length. Add a constant (e.g. `MAX_CONTENT_BYTES`) and check `JSON.stringify(content).length` against it on every create and update, throwing `ValidationError` (→ `422`) on overflow. If Phase 3's auto-save task never added this, it lands here.

### 5. Import upload validation — `src/services/upload.service.ts`
Cross-check against `docs/file-storage.md` §2.1's seven-gate table (filename, extension, MIME, size, encoding, parse, schema). Confirm every gate throws the status in that table rather than falling through to a generic `500`.

### 6. Share schema — `src/lib/validation.ts`
Confirm `createShareSchema` defaults a missing `permission` to `EDIT` rather than erroring (`docs/api-design.md` §7), and that email format is checked before any database lookup — an unvalidated email reaching `findByEmail` performs an avoidable query on every malformed request.

### 7. Auth schema — `src/lib/validation.ts`
Confirm `loginSchema` rejects an empty password before `authService.login` is called, so a blank-password request never reaches Argon2 verification.

---

## Files Created

```
tests/integration/validation-audit.test.ts
src/lib/validation.ts                                 modified — cuidParamSchema, boundary fixes
src/services/document.service.ts                      modified — content size cap enforcement
src/services/upload.service.ts                        modified — gate-by-gate status code audit
src/app/api/documents/[id]/route.ts                   modified — parse id with cuidParamSchema
src/app/api/documents/[id]/shares/route.ts             modified — parse id with cuidParamSchema
src/app/api/documents/[id]/shares/[userId]/route.ts   modified — parse id + userId
```

---

## How to Test

### Manual

```bash
# title at the boundary
curl -i -X POST http://localhost:3000/api/documents \
  -H "Content-Type: application/json" \
  -d '{"title":"","content":{"type":"doc","content":[]}}'
# expect 422

# content over the size cap (generate a large content blob first)
curl -i -X PATCH http://localhost:3000/api/documents/<id> \
  -H "Content-Type: application/json" \
  -d @oversized-content.json
# expect 422

# malformed id
curl -i http://localhost:3000/api/documents/not-a-cuid
# expect 400, not 500
```

### Test cases

| Case | Expected |
|---|---|
| `title = ""` | `422` |
| `title` = 200 chars | Accepted |
| `title` = 201 chars | `422` |
| `content` over size cap | `422` |
| Malformed `:id` | `400` |
| Malformed `:userId` on revoke | `400` |
| `createShareSchema` missing `permission` | Defaults to `EDIT`, `201` |
| `loginSchema` empty password | `422`, no Argon2 call |
| Upload with mismatched MIME | `415`, not `500` |

---

## Acceptance Criteria

- [ ] Every route in `docs/api-design.md` §8 has a corresponding Zod schema applied before its service call
- [ ] Every dynamic segment validates its ID as a well-formed identifier before querying the database
- [ ] `title` enforces 1–200 characters on both create and update
- [ ] `content` serialized size is capped in the service layer and returns `422` over the limit
- [ ] Every upload validation gate in `docs/file-storage.md` §2.1 returns its documented status code, never a generic `500`
- [ ] `createShareSchema` defaults `permission` to `EDIT` and validates email format before any database call
- [ ] `loginSchema` rejects an empty password before Argon2 is invoked
- [ ] `tests/integration/validation-audit.test.ts` encodes every case in the table above
- [ ] `npm run test`, `typecheck`, `lint`, and `build` all pass

---

## Pitfalls

**Do not validate content shape without also capping its serialized size.** A Zod schema that accepts any valid Tiptap tree says nothing about how large that tree is — the two checks protect different things and neither substitutes for the other.

**Do not let a malformed ID reach Prisma.** A Prisma error on an invalid ID can surface as a raw `500` with database-shaped internals in the body, which is exactly what task 05 audits against; catching it in Zod first is cheaper than catching it later.

**Do not add a new endpoint to fix a validation gap.** If a gap exists, the fix is in the existing route's schema or service — the API surface in `docs/api-design.md` §8 is closed by design.

**Do not encode the audit as a comment or a doc.** A checklist that isn't a test will not fail CI the next time someone adds a route without a schema.

---

## References

- `docs/api-design.md` §1, §7, §8 — validation ordering, schemas, full endpoint surface
- `docs/security.md` §4 — content size cap rationale
- `docs/data-model.md` §4.3 — why the size cap lives in the service layer
- `docs/file-storage.md` §2.1 — upload validation gates and their status codes
- Task 02 — the authorization audit assumes this task's schemas are already in place before it tests access control
