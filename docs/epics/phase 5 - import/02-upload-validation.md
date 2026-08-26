# Task 02 — Upload Validation

**Phase:** 5 — Import
**Depends on:** —
**Blocks:** 06

---

## Objective

Build `src/lib/upload-validation.ts`: pure functions that reject a disallowed filename, extension, MIME type, or oversized upload before any file content is decoded or parsed.

---

## Context

`docs/file-storage.md` §2 sequences validation as seven gates, cheapest first, and is explicit about why: "rejecting a 200 MB `.exe` should not require reading or decoding it." This task builds gates 1–4 (filename, extension, MIME, size); gates 5–7 (decode, parse, schema) belong to the parsers (tasks 03–04) because they are inseparable from parsing itself — you cannot know a file decodes as UTF-8 without decoding it.

The risk this guards against is concrete, not theoretical: `docs/file-storage.md` §2.2 states plainly that extension and MIME type are each "trivially spoofed" alone — a file named `notes.md` can contain anything, and a `Content-Type` header is client-supplied and asserts nothing. Checking both, and enforcing size during the read rather than after buffering, is what makes the size cap and the type allowlist real controls instead of decorative ones.

---

## Implementation

### 1. Filename sanitization — `sanitizeFilename(filename: string)`

```
non-empty?                    NO  → reject
contains "/" or "\\"?         YES → reject
contains ".." segment?        YES → reject
length > 255?                 YES → reject
   ↓
return the filename unchanged
```

This function does not modify the filename into a "safe" version — it is a gate, not a sanitizer that mangles input. `docs/file-storage.md` §2.1 gate 1 fails closed: a suspicious filename is rejected outright, not silently rewritten. Rewriting would let an attacker learn what transformation is applied and craft around it.

Note that files are never written to disk in this pipeline (`docs/file-storage.md` §1), so there is no literal path-traversal target — but the filename still flows into title derivation (task 05) and potentially into S3 object metadata (task 01), so a filename carrying control characters or absurd length is rejected on principle, not because a specific downstream exploit is known today.

### 2. Extension check — `validateExtension(filename: string)`

Allowlist only, per `docs/file-storage.md` §2.1 gate 2 and `docs/security.md` §6: `.txt`, `.md`. Case-insensitive match on the suffix after the last `.`. No extension, or anything outside the allowlist, fails this gate.

**This is an allowlist, never a denylist.** `docs/security.md` §6 states this explicitly — a denylist of "known-bad" extensions is an unbounded, always-incomplete list. An allowlist of two extensions is closed and reviewable at a glance.

### 3. MIME check — `validateMimeType(mimeType: string)`

Allowlist per `docs/file-storage.md` §2.1 gate 3: `text/plain`, `text/markdown`, `text/x-markdown`. This is checked against the `Content-Type` reported by the multipart form field, independent of the extension check — both must pass.

Document in a code comment (not just in this task file) that this check is a **cheap filter, not a security boundary on its own**: the real validation is the successful UTF-8 decode and schema-valid parse in tasks 03–04. A forged MIME type on an actual binary payload still gets caught downstream when it fails to decode.

### 4. Size enforcement — `enforceSizeLimit(stream, maxBytes: number)`

```
read chunk
   ↓
running total + chunk.length > maxBytes?   YES → abort read, reject
   ↓ NO
accumulate, continue
   ↓
stream exhausted → return the full buffer
```

The cap is 5 MB (`docs/file-storage.md` §2.1 gate 4, §7). This must be enforced **while consuming the request body**, not by checking `buffer.length` after the entire file has already been read into memory — `docs/file-storage.md` §2.3 is explicit that a check applied after buffering "does not protect memory — the damage is already done." If the runtime's multipart parser buffers the whole file before handing it to application code, wrap or configure it so the limit is enforced during the read, not as a post-hoc assertion.

### 5. Composition — `validateUpload(file)`

A single entry point that runs all four gates in order and returns a discriminated result rather than throwing raw exceptions across the module boundary:

```ts
type ValidationResult =
  | { ok: true }
  | { ok: false; status: 413 | 415 | 422; code: string; message: string };
```

Task 06's route handler maps `status` directly to the HTTP response. Keeping the status code decision inside this pure module (rather than in the route handler) means the mapping is unit-tested without HTTP, consistent with `docs/architecture.md` §2's rule that a route handler should not contain business rules — "what makes an upload valid" is a business rule, however small.

---

## Files Created

```
src/lib/upload-validation.ts
tests/unit/upload-validation.test.ts
```

---

## How to Test

### Manual

```bash
# Wrong extension
curl -i -X POST http://localhost:3000/api/documents/import \
  -F "file=@malware.exe;type=application/octet-stream"

# Right extension, forged MIME on a binary payload
curl -i -X POST http://localhost:3000/api/documents/import \
  -F "file=@image.png;filename=notes.md;type=text/markdown"

# Path traversal in filename
curl -i -X POST http://localhost:3000/api/documents/import \
  -F "file=@notes.md;filename=../../etc/passwd"

# Oversized file
dd if=/dev/urandom of=/tmp/big.txt bs=1M count=6
curl -i -X POST http://localhost:3000/api/documents/import \
  -F "file=@/tmp/big.txt;type=text/plain"
```

(These exercise the full endpoint from task 06 — this task's own tests call the validation functions directly.)

### Unit tests

| Case | Expected |
|---|---|
| `notes.txt`, `text/plain`, 1 KB | Passes all four gates |
| `notes.exe` | Rejected at extension gate — `415` |
| `notes.md`, `Content-Type: application/octet-stream` | Rejected at MIME gate — `415` |
| Filename `../../etc/passwd` | Rejected at filename gate |
| Filename containing `/` | Rejected at filename gate |
| Filename 300 characters long | Rejected at filename gate |
| Empty filename | Rejected at filename gate |
| File exactly 5 MB | Passes the size gate |
| File 5 MB + 1 byte | Rejected — `413` |
| Extension `.TXT` (uppercase) | Passes — case-insensitive |
| Size check on a streamed upload larger than the cap | Aborts before the full file is buffered |

---

## Acceptance Criteria

- [ ] `sanitizeFilename` rejects path separators, `..` segments, empty strings, and filenames over 255 characters
- [ ] `validateExtension` allowlists only `.txt` and `.md`, case-insensitively
- [ ] `validateMimeType` allowlists only `text/plain`, `text/markdown`, `text/x-markdown`
- [ ] The 5 MB size cap is enforced during the read, not after full buffering
- [ ] `validateUpload` returns a typed result with the correct status (`413`/`415`/`422`) rather than throwing an untyped error
- [ ] All four gates are pure functions with no HTTP or database dependency
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not trust the extension alone, or the MIME type alone.** `docs/file-storage.md` §2.2 is explicit that either one alone is spoofed trivially. Both gates must run, and both must pass.

**Do not buffer the entire file before checking its size.** That defeats the purpose of the cap — the memory exhaustion the cap exists to prevent has already happened by the time the check runs.

**Do not "fix" a bad filename by stripping the dangerous characters and continuing.** Reject it. A sanitizer that silently rewrites input teaches an attacker the transformation and invites a bypass; a validator that rejects gives no such feedback loop.

**Do not put HTTP status codes only in the route handler.** Keep the status decision in this module's return type so it is exercised by unit tests, not just by an integration test hitting the endpoint.

---

## References

- `docs/file-storage.md` §2 — the full seven-gate validation pipeline and the ordering rationale
- `docs/file-storage.md` §2.2 — why both extension and MIME are required
- `docs/file-storage.md` §2.3 — why size must be enforced during the read
- `docs/security.md` §6 — upload security control summary, allowlist-not-denylist rule
- `docs/api-design.md` §4.1 — `413`/`415` status codes for the import endpoint
- Task 06 — the route handler that maps this module's result to an HTTP response
