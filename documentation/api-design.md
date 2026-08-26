# API Design

**Parent document:** `design.md` §6
**Scope:** complete endpoint reference, request/response shapes, validation schemas, and the error contract.

---

## 1. Conventions

| Aspect | Convention |
|---|---|
| Base path | `/api` |
| Format | JSON request and response bodies (except import, which is multipart) |
| Authentication | Session cookie, sent automatically same-origin |
| Authorization | Enforced server-side on **every** endpoint, in the service layer |
| Validation | Zod at the route boundary, before any service call |
| Timestamps | ISO 8601 UTC strings |
| IDs | cuid strings |

### Standing Rules

1. **The acting user is always derived from the session.** No endpoint accepts a user ID, owner ID, or email identifying the caller. A body containing `ownerId` is ignored, not honoured.
2. **Knowing an ID grants nothing.** Every document endpoint re-runs the access check. IDs are identifiers, not capabilities.
3. **Validation precedes logic.** A request that fails Zod never reaches a service.
4. **Services never build HTTP responses.** They throw typed domain errors; route handlers map them to status codes (§6).

---

## 2. Documents

### 2.1 `GET /api/documents`

Returns everything the current user can reach, partitioned by relationship so the dashboard can render its two sections without client-side filtering.

**Auth:** any authenticated user
**Response `200`**

```json
{
  "owned": [
    { "id": "clx1", "title": "Project Notes", "updatedAt": "2026-08-26T14:02:11Z" }
  ],
  "shared": [
    {
      "id": "clx9",
      "title": "Product Requirements",
      "updatedAt": "2026-08-25T09:14:00Z",
      "sharedBy": "Bob",
      "permission": "EDIT"
    }
  ]
}
```

Notes:
- `content` is **not** included. The list needs metadata only; returning document bodies for every card would be needlessly expensive.
- Both arrays are sorted by `updatedAt` descending.
- Empty arrays are returned rather than omitted keys, so the client has no undefined-handling branch.

---

### 2.2 `POST /api/documents`

**Auth:** any authenticated user. The new document is owned by the caller.

**Request**

```json
{
  "title": "My Document",
  "content": { "type": "doc", "content": [] }
}
```

**Response `201`**

```json
{
  "id": "clx1",
  "title": "My Document",
  "createdAt": "2026-08-26T14:00:00Z",
  "updatedAt": "2026-08-26T14:00:00Z"
}
```

`ownerId` is taken from the session. If the body contains one, it is discarded.

---

### 2.3 `GET /api/documents/:id`

**Auth:** owner, or any user with a share (VIEW or EDIT).

**Response `200`**

```json
{
  "id": "clx1",
  "title": "Project Notes",
  "content": { "type": "doc", "content": [] },
  "permission": "OWNER",
  "updatedAt": "2026-08-26T14:02:11Z"
}
```

`permission` is one of `OWNER`, `EDIT`, `VIEW` and tells the client whether to render an editable or read-only editor. The client uses it for UI state only — the server independently re-checks on every write, so a tampered client gains nothing.

**Errors:** `401` no session · `403` no access · `404` no such document

---

### 2.4 `PATCH /api/documents/:id`

Partial update. Serves both auto-save and rename; either field may be sent alone.

**Auth:** owner or shared `EDIT`. Shared `VIEW` receives `403`.

**Request**

```json
{ "title": "Updated title", "content": { "type": "doc", "content": [] } }
```

**Response `200`**

```json
{ "id": "clx1", "updatedAt": "2026-08-26T14:05:42Z" }
```

The response is intentionally minimal — the client already holds the content it just sent, and echoing the full document back on every keystroke-batch would waste bandwidth on the hottest endpoint in the app. `updatedAt` is returned because the UI displays it.

**Errors:** `401` · `403` insufficient permission · `404` · `422` validation failure or content over the size cap

---

### 2.5 `DELETE /api/documents/:id`

**Auth:** owner only. A shared `EDIT` user cannot delete — editing content and destroying the document are different levels of trust.

**Response `204`** (no body)

Associated `DocumentShare` rows are removed by cascade.

**Errors:** `401` · `403` non-owner · `404`

---

## 3. Sharing

All sharing endpoints are **owner-only**. A shared user — even with `EDIT` — cannot view, add, or remove grants. This closes the re-share privilege-escalation question by construction rather than by policy.

### 3.1 `GET /api/documents/:id/shares`

**Response `200`**

```json
{
  "shares": [
    {
      "userId": "clu2",
      "email": "bob@example.com",
      "name": "Bob",
      "permission": "EDIT",
      "createdAt": "2026-08-26T12:00:00Z"
    }
  ]
}
```

---

### 3.2 `POST /api/documents/:id/shares`

Grants access by email.

**Request**

```json
{ "email": "bob@example.com", "permission": "EDIT" }
```

**Response `201`**

```json
{ "userId": "clu2", "email": "bob@example.com", "permission": "EDIT" }
```

**Behavioural rules**

| Case | Result | Reasoning |
|---|---|---|
| Email not registered | `404` `USER_NOT_FOUND` | Users are seeded; there is no invitation flow, so silently succeeding would be misleading |
| Sharing with yourself | `422` `CANNOT_SHARE_WITH_SELF` | The owner already has full access; a self-grant is a no-op that would clutter the share list |
| Already shared | `200` with the updated permission | Upserts on `unique(documentId, userId)` — re-sharing is idempotent, and changing the permission is the obvious intent |
| Caller is not the owner | `403` | Share management is owner-only |

The upsert matters: without it, the composite unique constraint would surface as a raw database conflict on a perfectly reasonable user action (changing someone's permission).

**Rate limited** — see `security.md` §7. Repeated calls with guessed addresses would otherwise reveal which emails are registered.

---

### 3.3 `DELETE /api/documents/:id/shares/:userId`

Revokes access. Idempotent — removing a grant that does not exist returns `204` rather than `404`, since the caller's desired end state is already true.

**Response `204`**

Access ends on the recipient's next request. There is no session invalidation for the revoked user; a page they already have open will fail on its next save with `403`, which the editor surfaces as a save error.

---

## 4. Import

### 4.1 `POST /api/documents/import`

Creates a document from an uploaded `.txt` or `.md` file. Full pipeline in `file-storage.md`.

**Request:** `multipart/form-data`, single field `file`

**Response `201`**

```json
{ "documentId": "abc123" }
```

The client then navigates to `/documents/abc123`.

**Errors**

| Status | Condition |
|---|---|
| `400` | No file field present |
| `413` | File exceeds 5 MB |
| `415` | Extension or MIME type not in `{.txt, .md}` |
| `422` | File decoded but produced no usable content |
| `429` | Rate limited |

Returning only the ID keeps the response small and makes the client flow a single redirect. The parsed content is fetched by the editor's normal `GET` on the next page load, so there is one code path for loading a document rather than two.

---

## 5. Authentication

### 5.1 `POST /api/auth/login`

**Request**

```json
{ "email": "alice@example.com", "password": "..." }
```

**Response `200`** — sets the session cookie

```json
{ "user": { "id": "clu1", "name": "Alice", "email": "alice@example.com" } }
```

**Failure `401`**

```json
{ "error": { "code": "INVALID_CREDENTIALS", "message": "Invalid email or password." } }
```

The same message and status are returned whether the email is unknown or the password is wrong. Distinguishing them would turn the login endpoint into a registered-user oracle.

**Rate limited** — see `security.md` §7.

### 5.2 `POST /api/auth/logout`

Clears the session cookie. **Response `204`**.

---

## 6. Error Contract

Every error response uses one shape:

```json
{ "error": { "code": "FORBIDDEN", "message": "You do not have access to this document." } }
```

`code` is a stable machine-readable identifier; `message` is human-readable and safe to display.

### 6.1 Status Codes

| Status | Meaning | Typical cause |
|---|---|---|
| `400` | Malformed request | Unparseable JSON, missing multipart field |
| `401` | Not authenticated | No session cookie, or an expired session |
| `403` | Authenticated but not permitted | No share; or `VIEW` attempting a write; or non-owner managing shares |
| `404` | Not found | No such document, or an unknown email on share |
| `413` | Payload too large | Upload over 5 MB |
| `415` | Unsupported media type | Not `.txt` or `.md` |
| `422` | Semantically invalid | Zod failure, self-share, content over the size cap |
| `429` | Rate limited | Login, share, or import throttle exceeded |
| `500` | Server error | Unexpected — details logged, never returned |

### 6.2 On 403 vs. 404

For documents, a user without access receives `403` when the document exists and `404` when it does not.

This is a deliberate, narrow trade-off. Strict information-hiding would return `404` in both cases so an attacker cannot confirm a document's existence. Here the IDs are cuids — not enumerable — and the honest `403` produces a clearly better experience for the actual failure mode in this app: a user opening a link to a real document that was never shared with them, or was un-shared. "You don't have access" is actionable; "not found" sends them looking for a bug.

If document IDs ever became guessable or externally enumerable, this should be revisited.

### 6.3 Never Leaked

Error responses never include stack traces, SQL, Prisma error text, file paths, or whether an email exists (outside the deliberate share-endpoint case, which is itself rate-limited and owner-only).

---

## 7. Validation Schemas

Defined in `lib/validation.ts` and applied in route handlers before any service call.

```ts
export const createDocumentSchema = z.object({
  title:   z.string().min(1).max(200),
  content: tiptapDocSchema
});

export const updateDocumentSchema = z.object({
  title:   z.string().min(1).max(200).optional(),
  content: tiptapDocSchema.optional()
}).refine(
  (data) => data.title !== undefined || data.content !== undefined,
  { message: "At least one of title or content must be provided." }
);

export const createShareSchema = z.object({
  email:      z.string().email(),
  permission: z.enum(["VIEW", "EDIT"]).default("EDIT")
});

export const loginSchema = z.object({
  email:    z.string().email(),
  password: z.string().min(1)
});
```

`tiptapDocSchema` validates the document root and constrains node and mark types to the supported set (`data-model.md` §4.2). Serialized size is checked separately in the service layer, since it depends on the encoded payload rather than the parsed shape.

The `.refine` on update exists because an empty `PATCH` body would otherwise pass validation and perform a pointless write that bumps `updatedAt` — making a document look edited when nothing changed.

---

## 8. Endpoint Summary

| Method | Path | Auth | Success |
|---|---|---|---|
| `POST` | `/api/auth/login` | public | `200` |
| `POST` | `/api/auth/logout` | session | `204` |
| `GET` | `/api/documents` | session | `200` |
| `POST` | `/api/documents` | session | `201` |
| `GET` | `/api/documents/:id` | owner / VIEW / EDIT | `200` |
| `PATCH` | `/api/documents/:id` | owner / EDIT | `200` |
| `DELETE` | `/api/documents/:id` | owner | `204` |
| `GET` | `/api/documents/:id/shares` | owner | `200` |
| `POST` | `/api/documents/:id/shares` | owner | `201` |
| `DELETE` | `/api/documents/:id/shares/:userId` | owner | `204` |
| `POST` | `/api/documents/import` | session | `201` |

Eleven endpoints. Anything not listed here does not exist — the surface is closed by design, and each addition would need its own access check.

---

## 9. Related Documents

- `design.md` §6 — summary and permission matrix
- `security.md` — authorization enforcement and rate limiting
- `data-model.md` — entities behind these responses
- `file-storage.md` — the import pipeline
