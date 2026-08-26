# Task 01 — Storage Abstraction

**Phase:** 5 — Import
**Depends on:** —
**Blocks:** 06

---

## Objective

Build `src/lib/storage.ts`: a narrow `FileStorage` interface with a `NoopStorage` default and an `S3Storage` implementation selected only when storage environment variables are present.

---

## Context

`docs/file-storage.md` §1 establishes the core decision of this phase: for `.txt`/`.md`, the parsed document *is* the content, so the MVP needs no object storage at all. But `docs/architecture.md` AD-5 and §6 of `file-storage.md` are explicit that the abstraction still ships — disabled — so that retaining the original file later is a configuration flip, not a redesign under time pressure.

This task exists to prevent two opposite mistakes: building a real S3 integration nobody asked for in the MVP, and skipping the interface entirely so a future "just add storage" request turns into restructuring the import pipeline. Task 06's upload service depends on this module's shape, not its implementation — it calls `storage.put(...)` unconditionally, and whether that call does anything is decided entirely by which class is constructed here.

---

## Implementation

### 1. Interface — `src/lib/storage.ts`

```ts
export interface FileStorage {
  put(key: string, body: Buffer, contentType: string): Promise<string>;
  get(key: string): Promise<Buffer>;
  delete(key: string): Promise<void>;
}
```

This is the exact shape from `docs/file-storage.md` §6 — do not extend it with retry policies, presigned-URL helpers, or listing methods. Nothing in this phase needs them, and speculative surface area on an interface with one real consumer is a maintenance cost with no matching benefit.

### 2. `NoopStorage` — the default

```
put(key, body, contentType)
   ↓
return a synthetic key, discard body
get(key)
   ↓
throw StorageNotConfiguredError
delete(key)
   ↓
no-op
```

`put` must not silently pretend to succeed in a way that could be mistaken for a real write — return the key so callers have a consistent return type, but the fact that nothing was persisted must be visible if anyone later calls `get`. `NoopStorage.get` throwing rather than returning an empty buffer is what makes a future bug ("why is this document's archived file empty?") fail loudly instead of returning garbage.

### 3. `S3Storage` — the P1 implementation

Implements the same interface against an S3-compatible bucket using the `STORAGE_*` environment variables from `docs/security.md` §9 (`STORAGE_BUCKET`, `STORAGE_ACCESS_KEY`, `STORAGE_SECRET_KEY`, `STORAGE_ENDPOINT`). Per `docs/file-storage.md` §6.1:

- Objects are keyed by **document ID**, never by the user-supplied filename
- The original filename is retained as object metadata only — it is never used to construct a storage path
- No public-read ACLs; buckets are private
- This task does not need to implement pre-signed URL retrieval — there is no caller for `get()` yet. Implement it correctly, but do not build a download endpoint; that has no consumer until a later phase decides to expose archived originals.

### 4. Factory — selecting the implementation

```
getStorage()
   ↓
STORAGE_BUCKET set?     NO  → return NoopStorage instance
   ↓ YES
return S3Storage instance (constructed once, module-level singleton)
```

Mirror the pattern in `src/lib/db.ts` (a single Prisma instance to avoid connection exhaustion in dev HMR) — `getStorage()` should return the same instance across calls within a process, not construct a fresh client per request.

**The absence of `STORAGE_BUCKET` must not throw.** A missing bucket configuration degrades a P1 feature; it must never break the P0 import flow. If `S3Storage`'s constructor would throw on a missing credential, the factory's job is to never call that constructor when the bucket variable is absent.

### 5. Not called from the import pipeline yet

This task only builds and exports `getStorage()`. Task 06 is the first real caller, and even there the call is a fire-and-forget archival step that never blocks or fails the document creation — the import must succeed even if the storage write fails. Do not wire it up here; keep this task's surface limited to the module itself plus its own tests.

---

## Files Created

```
src/lib/storage.ts
tests/unit/storage.test.ts
```

---

## How to Test

### Manual

```bash
# Without STORAGE_BUCKET set, confirm the factory returns NoopStorage
node -e "
  const { getStorage } = require('./src/lib/storage');
  getStorage().put('doc-1', Buffer.from('hi'), 'text/plain').then(console.log);
"
```

### Unit tests

| Case | Expected |
|---|---|
| `getStorage()` with no `STORAGE_*` env vars | Returns a `NoopStorage` instance |
| `getStorage()` with `STORAGE_BUCKET` set | Returns an `S3Storage` instance |
| `getStorage()` called twice | Returns the same instance both times |
| `NoopStorage.put(...)` | Resolves with a key; does not throw |
| `NoopStorage.get(...)` | Rejects with `StorageNotConfiguredError` |
| `NoopStorage.delete(...)` | Resolves without error |
| `S3Storage` key construction | Uses the document ID passed in, never the original filename |

---

## Acceptance Criteria

- [ ] `FileStorage` interface matches `docs/file-storage.md` §6 exactly — `put`, `get`, `delete`, no additional methods
- [ ] `NoopStorage` is selected when `STORAGE_BUCKET` is unset
- [ ] `NoopStorage.get` throws rather than returning empty or fabricated data
- [ ] `S3Storage` keys objects by document ID, never by user-supplied filename
- [ ] `getStorage()` returns a stable singleton per process
- [ ] No code path in this task writes to the application filesystem
- [ ] Nothing in this module is called from a route handler yet — it has no consumer until task 06
- [ ] `npm run test`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not make `NoopStorage.put` throw.** The import pipeline must succeed with storage disabled — that is the entire point of the abstraction. Only `get`, which has no data to return, should throw.

**Do not key S3 objects by filename.** A user-controlled filename in a storage key reintroduces exactly the injection surface `docs/file-storage.md` §6.1 rules out — use the document's cuid.

**Do not build a presigned-URL download endpoint in this task.** There is no feature that consumes it yet; building it now is speculative work against a future requirement that may never specify the same shape.

**Do not let a missing `STORAGE_BUCKET` throw during app startup.** The application must run with zero storage configuration — that is the default, P0 path.

---

## References

- `docs/file-storage.md` §6 — the storage abstraction, interface shape, and implementation table
- `docs/file-storage.md` §6.1 — S3 key naming and metadata rules
- `docs/architecture.md` AD-5 — object storage optional for the MVP, rationale and consequence
- `docs/security.md` §9 — `STORAGE_*` environment variable names
- Task 06 — the first and only caller of `getStorage()` in this phase
