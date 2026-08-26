# Ajaia Docs — Design Document

**Project:** Ajaia Docs — a lightweight document editor with persistence and sharing
**Status:** Draft for review
**Source:** Derived from `Requirements.md`

---

## 1. Purpose and Summary

Ajaia Docs is a web application that lets an authenticated user create, edit, persist, and share rich-text documents, and import plain-text/Markdown files as editable documents.

The guiding design decision is **depth over breadth**. Rather than approximating Google Docs, the system delivers one complete, polished document lifecycle:

```
Login → Create → Edit (rich text) → Auto-save → Reopen → Share → Collaborator opens
```

Real-time collaborative editing is deliberately excluded (see §12).

### Success Criteria

A reviewer should be able to complete this flow in under three minutes without instruction:

1. Log in as Alice
2. Create a document and apply formatting
3. Refresh and confirm content persists
4. Share the document with Bob
5. Log in as Bob and edit the shared document

---

## 2. Scope

### P0 — Must Have

| Capability | Notes |
|---|---|
| Login | Seeded users, session cookie |
| Create document | Empty Tiptap document |
| Rename document | Inline title edit |
| Rich text editing | Bold, italic, underline, H1/H2, lists, undo/redo |
| Save and reopen | Content survives reload |
| Auto-save | Debounced, with visible save state |
| Document list | Owned + shared, separated |
| Sharing | Share by email with a permission |
| Shared document access | Enforced server-side |
| TXT/MD import | Upload → parse → new document |
| Persistence | PostgreSQL |
| Basic error handling | 401/403/404/422 surfaced in UI |

### P1 — Nice to Have

Delete document, VIEW vs EDIT permission distinction, search, last-edited timestamps, file attachment retention in object storage, improved mobile layout.

### P2 — Explicitly Out of Scope

Real-time collaborative editing, cursor presence, comments, version history, Google Drive integration, DOCX conversion, offline editing, complex/hierarchical permissions, enterprise SSO, notifications.

### Scope Cuts and Rationale

- **DOCX import** — Reliable DOCX→structured-content conversion is a substantial problem (styles, tables, embedded media, fidelity edge cases). TXT and Markdown demonstrate the identical `upload → parse → document creation` pipeline at a fraction of the cost.
- **Real-time collaboration** — Requires CRDT/OT conflict resolution, a persistent transport, and presence state. It would consume the majority of the budget while adding little evidence about the core document lifecycle, authorization model, or data design.
- **Object storage for MVP** — TXT/MD content is fully absorbed into the document record at import time, so retaining the original blob is optional. The storage abstraction is designed in but can be disabled.

---

## 3. Architecture

### 3.1 System Context

```
                         ┌─────────────────────┐
                         │       Browser       │
                         │                     │
                         │ Next.js / React     │
                         │ Tiptap Editor       │
                         └──────────┬──────────┘
                                    │
                         HTTPS / JSON API
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │    Next.js App      │
                         │                     │
                         │ Route Handlers      │
                         │ Auth                │
                         │ Document Service    │
                         │ Sharing Service     │
                         │ Upload Service      │
                         └──────┬───────┬──────┘
                                │       │
                    ┌───────────┘       └─────────────┐
                    ▼                                 ▼
             ┌─────────────┐                   ┌──────────────┐
             │ PostgreSQL  │                   │ Object       │
             │             │                   │ Storage      │
             │ Users       │                   │              │
             │ Documents   │                   │ Uploaded     │
             │ Shares      │                   │ files        │
             └─────────────┘                   └──────────────┘
```

A single Next.js deployment serves both the UI and the JSON API. This removes cross-service auth, CORS, and deployment coordination that would add no demonstrative value at this size.

### 3.2 Layered Backend

Business logic does not live in route handlers. Each request flows through explicit layers:

```
Route Handler        HTTP concerns: parse, validate (Zod), map errors to status codes
     ↓
Service              Business rules: authorization, orchestration, invariants
     ↓
Repository           Data access: queries, shaping, no business rules
     ↓
Prisma
     ↓
PostgreSQL
```

Concretely:

```
app/api/documents/[id]/route.ts
              ↓
services/document.service.ts
              ↓
repositories/document.repository.ts
              ↓
           Prisma → PostgreSQL
```

**Why:** authorization must be enforced in exactly one place per operation. Putting it in the service layer means a route handler cannot accidentally bypass it, and permission logic becomes unit-testable without HTTP.

### 3.3 Technology Choices

| Area | Technology | Rationale |
|---|---|---|
| Frontend | Next.js + React + TypeScript | Full-stack in one codebase; type safety across the boundary |
| Styling | Tailwind CSS | Consistent UI without a design system investment |
| Editor | Tiptap (ProseMirror) | Mature, schema-driven, structured JSON output |
| Backend | Next.js Route Handlers | No separate service to deploy or secure |
| ORM | Prisma | Type-safe queries, parameterized by construction, migrations |
| Database | PostgreSQL | Relational model fits ownership + sharing; native JSON column |
| File storage | S3-compatible | Blobs do not belong in the database |
| Auth | Session cookie + hashed passwords | Sufficient and secure; avoids overbuilding |
| Validation | Zod | Runtime validation with inferred TypeScript types |
| Unit/component tests | Vitest + Testing Library | Fast, native TS support |
| E2E | Playwright | Verifies the persistence and sharing flows end to end |
| Deployment | Vercel | First-class Next.js support |
| DB hosting | Neon / Supabase | Managed PostgreSQL |
| CI | GitHub Actions | Automated typecheck, lint, test, build |

---

## 4. Data Model

### 4.1 Entities

```
User
----
id            String  (cuid, PK)
email         String  (unique)
name          String
passwordHash  String
createdAt     DateTime
updatedAt     DateTime

Document
--------
id         String   (cuid, PK)
ownerId    String   (FK → User)
title      String
content    Json     (Tiptap document JSON)
createdAt  DateTime
updatedAt  DateTime

DocumentShare
-------------
id          String      (cuid, PK)
documentId  String      (FK → Document, cascade delete)
userId      String      (FK → User, cascade delete)
permission  Permission  (VIEW | EDIT, default EDIT)
createdAt   DateTime
```

### 4.2 Relationships

```
User
 │
 ├────────────── owns ──────────────► Document
 │
 └──────────── shared access ───────► DocumentShare
                                         │
                                         ▼
                                      Document
```

- A `Document` has exactly one owner. Ownership is not transferable in this scope.
- Access for a non-owner exists only via a `DocumentShare` row. There is no implicit or inherited access.
- `DocumentShare` is a first-class table rather than an array column so that permissions, timestamps, and per-user indexes are available, and so `unique(documentId, userId)` can be enforced by the database.

### 4.3 Constraints and Indexes

| Constraint | Purpose |
|---|---|
| `unique(User.email)` | Login identity; share-by-email lookup |
| `unique(DocumentShare.documentId, userId)` | Prevents duplicate shares to the same user |
| `index(Document.ownerId)` | "My documents" query |
| `index(DocumentShare.userId)` | "Shared with me" query |
| `onDelete: Cascade` on both share FKs | Deleting a document or user leaves no orphaned grants |

### 4.4 Why Tiptap JSON, Not HTML

`Document.content` stores the Tiptap/ProseMirror JSON document, not an HTML string.

```json
{
  "type": "doc",
  "content": [
    {
      "type": "heading",
      "attrs": { "level": 1 },
      "content": [{ "type": "text", "text": "My Document" }]
    }
  ]
}
```

Reasons:

1. **Structure is preserved losslessly** — round-tripping through HTML degrades node/mark fidelity.
2. **Schema validation** — the editor schema rejects unknown nodes on load, which is a natural containment boundary.
3. **XSS posture** — the app never has a stored HTML blob that something might one day render with `dangerouslySetInnerHTML`. Content is only ever rendered by the editor from a validated schema.
4. **Future-friendly** — structured JSON is what a later CRDT layer, export pipeline, or diff view would need anyway.

### 4.5 Prisma Schema

```prisma
model User {
  id           String          @id @default(cuid())
  email        String          @unique
  name         String
  passwordHash String
  documents    Document[]
  shares       DocumentShare[]
  createdAt    DateTime        @default(now())
  updatedAt    DateTime        @updatedAt
}

model Document {
  id        String          @id @default(cuid())
  ownerId   String
  title     String
  content   Json
  owner     User            @relation(fields: [ownerId], references: [id])
  shares    DocumentShare[]
  createdAt DateTime        @default(now())
  updatedAt DateTime        @updatedAt

  @@index([ownerId])
}

model DocumentShare {
  id         String     @id @default(cuid())
  documentId String
  userId     String
  permission Permission @default(EDIT)
  document   Document   @relation(fields: [documentId], references: [id], onDelete: Cascade)
  user       User       @relation(fields: [userId], references: [id], onDelete: Cascade)
  createdAt  DateTime   @default(now())

  @@unique([documentId, userId])
  @@index([userId])
}

enum Permission {
  VIEW
  EDIT
}
```

---

## 5. Authentication and Authorization

### 5.1 Authentication

Authentication is deliberately minimal: **no registration flow, no password reset, no OAuth.** Three users are seeded:

```
alice@example.com
bob@example.com
charlie@example.com
```

Credentials are still handled correctly — passwords are hashed with Argon2 (or bcrypt), never stored or compared in plaintext. Test credentials live in `README.md` under **Test Accounts**, never rendered in the UI.

Login screen:

```
┌─────────────────────────────┐
│        Document App         │
│                             │
│ Email                       │
│ [ alice@example.com      ]  │
│                             │
│ Password                    │
│ [ *********************** ] │
│                             │
│          [ Login ]          │
└─────────────────────────────┘
```

Session handling:

- Session identifier in an **HTTP-only** cookie (not readable by JavaScript)
- `Secure` in production
- `SameSite=Lax` to mitigate CSRF on state-changing requests
- Signed with `SESSION_SECRET` from the environment

### 5.2 Authorization Model

Every document operation resolves the acting user **server-side from the session**. Client-supplied identity is never trusted.

```
authenticate()
      ↓
getCurrentUser()
      ↓
checkDocumentAccess()
      ↓
perform operation
```

Access resolution:

```
GET / PATCH document
       ↓
Is authenticated?          NO → 401
       ↓ YES
Does document exist?       NO → 404
       ↓ YES
Is caller the owner?       YES → allow
       ↓ NO
Has a DocumentShare row?   NO  → 403
       ↓ YES
Permission sufficient for
the requested operation?   NO  → 403
       ↓ YES
                           allow
```

Reference shape:

```ts
const document = await getDocument(id);
if (!document) return notFound();
if (!canEdit(user, document)) return forbidden();
```

**Critical rule:** `GET /api/documents/:id` must never return a document merely because the ID was known. Document IDs are cuids, not capabilities. Every read and every write runs the same access check.

`document.ownerId` arriving from the client is always ignored.

### 5.3 Permission Matrix

| Operation | Owner | Shared EDIT | Shared VIEW | Unrelated user |
|---|---|---|---|---|
| Read document | ✅ | ✅ | ✅ | ❌ 403 |
| Update content/title | ✅ | ✅ | ❌ 403 | ❌ 403 |
| Delete document | ✅ | ❌ 403 | ❌ 403 | ❌ 403 |
| List shares | ✅ | ❌ 403 | ❌ 403 | ❌ 403 |
| Add/remove share | ✅ | ❌ 403 | ❌ 403 | ❌ 403 |

Share management is owner-only. This avoids privilege-escalation questions (can a shared editor re-share?) that add no value at this scope.

---

## 6. API Design

All endpoints are JSON, authenticated by session cookie, and validated with Zod. The surface is kept deliberately small.

### 6.1 Documents

**`GET /api/documents`**
Returns documents owned by *or* shared with the current user, each tagged with its relationship so the UI can section the list.

```json
{
  "owned":  [{ "id": "...", "title": "Project Notes", "updatedAt": "..." }],
  "shared": [{ "id": "...", "title": "Product Requirements",
               "updatedAt": "...", "sharedBy": "Bob", "permission": "EDIT" }]
}
```

**`POST /api/documents`** — create.

```json
{ "title": "My Document", "content": { "type": "doc", "content": [] } }
```

**`GET /api/documents/:id`** — fetch one. Access-checked per §5.2.

**`PATCH /api/documents/:id`** — partial update; used by auto-save and rename. Requires EDIT.

```json
{ "title": "Updated title", "content": { "type": "doc", "content": [] } }
```

**`DELETE /api/documents/:id`** — owner only.

### 6.2 Sharing

**`GET /api/documents/:id/shares`** — list current grants. Owner only.

**`POST /api/documents/:id/shares`** — grant access by email. Owner only.

```json
{ "email": "bob@example.com", "permission": "EDIT" }
```

Behavior:
- Unknown email → `404` with a clear message (users are seeded; there is no invite flow).
- Sharing with yourself → `422`.
- Re-sharing with an existing recipient → upsert the permission rather than erroring on the unique constraint.

**`DELETE /api/documents/:id/shares/:userId`** — revoke. Owner only.

### 6.3 Import

**`POST /api/documents/import`** — `multipart/form-data`, field `file`.

```json
{ "documentId": "abc123" }
```

The client then navigates to `/documents/abc123`.

### 6.4 Error Contract

| Status | Meaning |
|---|---|
| 400 | Malformed request body |
| 401 | No valid session |
| 403 | Authenticated but not permitted |
| 404 | Not found, or intentionally masked to a non-permitted resource |
| 413 | Upload exceeds the size limit |
| 415 | Unsupported file type |
| 422 | Semantically invalid input (Zod failure, self-share) |
| 429 | Rate limit exceeded |

All errors return `{ "error": { "code": "...", "message": "..." } }`.

---

## 7. File Import Design

### 7.1 Flow

Uploaded files are never written to the application filesystem and never stored in PostgreSQL as blobs.

```
Browser
   │ upload
   ▼
Next.js API
   │
   ├── validate filename
   ├── validate extension
   ├── validate MIME type
   ├── validate size
   ├── parse content
   ├── sanitize
   │
   ▼
Create Document (Tiptap JSON)
   │
   └── (optional) archive original → Object Storage
```

For the MVP, TXT and MD are absorbed entirely into the document record:

```
Upload README.md
       ↓
Parse Markdown
       ↓
Convert to Tiptap JSON
       ↓
Create "README" document
       ↓
Open in editor
```

Because the content is fully represented in `Document.content`, permanent object storage is **not required for the MVP**. Retaining the original blob in S3 is a P1 enhancement behind the `lib/storage.ts` abstraction.

### 7.2 Parsing Rules

- **`.txt`** — each line becomes a paragraph node; blank lines separate paragraphs. No inline formatting is inferred.
- **`.md`** — parsed to the subset of the Tiptap schema the editor supports: headings (H1/H2), paragraphs, bold, italic, bullet lists, ordered lists. Unsupported constructs (tables, images, raw HTML blocks, code fences) degrade to plain text rather than being dropped silently or passed through.
- **Title** — derived from the filename with the extension stripped; a leading H1 in a Markdown file may override it.

### 7.3 Upload Security

| Control | Value |
|---|---|
| Allowed extensions | `.txt`, `.md` |
| Maximum size | 5 MB |
| MIME validation | Required — extension alone is not trusted |
| Filename | Sanitized; path separators and traversal sequences rejected |
| Content | Sanitized before conversion; raw HTML never passed through |
| Execution | Uploaded files are never executed or written to an executable path |

Both the extension and the declared MIME type are checked, and the size is enforced by the server rather than relying on client-side limits.

---

## 8. Security Design

### 8.1 Authentication
- Passwords hashed with Argon2 or bcrypt; never logged
- Session identifier in an HTTP-only, `Secure` (production), `SameSite` cookie
- No credentials in client-side state or the UI

### 8.2 Authorization
Every document operation resolves access as **owner OR a matching `DocumentShare` grant** — evaluated server-side, in the service layer, on both reads and writes.

### 8.3 Input Validation
All request bodies pass through Zod before reaching a service:

```ts
const updateDocumentSchema = z.object({
  title: z.string().min(1).max(200),
  content: z.any()
});
```

Additional limits:
- `Document.content` has a serialized size cap to prevent a single request from exhausting memory or the row limit
- Tiptap JSON is validated against the editor schema on load; unknown node types are rejected

### 8.4 XSS
- No arbitrary HTML is injected anywhere in the app
- Content is rendered exclusively by Tiptap from schema-validated JSON
- Imported Markdown is converted to schema nodes, never to an HTML string

### 8.5 Database
- All access via Prisma, which parameterizes queries
- No raw SQL string interpolation
- No credentials committed; all secrets via environment variables

### 8.6 Rate Limiting

Applied to the endpoints where abuse is cheapest:

| Endpoint | Reason |
|---|---|
| `POST /api/auth/login` | Credential stuffing / brute force |
| `POST /api/documents/:id/shares` | Enumeration of registered emails |
| `POST /api/documents/import` | Resource exhaustion via repeated parsing |

---

## 9. Frontend Design

### 9.1 Dashboard

Owned and shared documents are visually separated so provenance is never ambiguous.

```
┌──────────────────────────────────────────────────────────────┐
│  Ajaia Docs                              Arjay ▼             │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  My Documents                              [+ New Document]  │
│                                                              │
│  ┌──────────────────────┐  ┌──────────────────────┐          │
│  │ Project Notes        │  │ Meeting Notes        │          │
│  │ Edited 2 hours ago   │  │ Edited yesterday     │          │
│  │ Owned                │  │ Owned                │          │
│  └──────────────────────┘  └──────────────────────┘          │
│                                                              │
│  Shared with me                                              │
│                                                              │
│  ┌──────────────────────┐                                    │
│  │ Product Requirements │                                    │
│  │ Shared by Bob        │                                    │
│  └──────────────────────┘                                    │
└──────────────────────────────────────────────────────────────┘
```

### 9.2 Editor

```
┌──────────────────────────────────────────────────────────────┐
│ Untitled document                                  Saved ✓   │
├──────────────────────────────────────────────────────────────┤
│ B  I  U  │ H1 H2 │ • 1. │ ↶ ↷ │ Upload                       │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│ Document content...                                          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

Editor capabilities — intentionally a closed set:

- Bold, italic, underline
- H1, H2
- Bullet list, numbered list
- Undo / redo
- Auto-save with status indicator
- Import

A constrained toolbar keeps the Tiptap schema small, which in turn keeps the Markdown parser, the JSON validation, and any future export path tractable.

### 9.3 Required UI States

Every data-backed view handles four states explicitly: **loading**, **empty**, **error**, and **loaded**. A read-only (shared VIEW) document renders with the toolbar disabled and a clear "View only" indicator rather than silently failing saves.

---

## 10. Auto-Save

```
User types
   ↓
Wait 800ms of inactivity   (debounce)
   ↓
PATCH /api/documents/:id
   ↓
Saved ✓
```

```ts
debounce(() => { saveDocument(); }, 800);
```

Design points:

- **Debounced, not per-keystroke.** Saving on every keystroke would produce a write per character.
- **Visible status.** The header cycles `Saving… → Saved ✓`, and shows a distinct failure state with a retry affordance if the request fails.
- **Flush on navigate.** A pending save is flushed before route change or unload so the last edit is never lost.
- **Last-write-wins.** With no real-time layer, concurrent edits by two users resolve to whoever saved last. This is an accepted, documented limitation of excluding collaborative editing.
- **Rename shares the same path.** Title changes are just another debounced `PATCH`.

---

## 11. Project Structure

```
src/
├── app/
│   ├── (auth)/
│   │   └── login/page.tsx
│   ├── (dashboard)/
│   │   ├── documents/
│   │   │   ├── page.tsx
│   │   │   ├── new/page.tsx
│   │   │   └── [id]/page.tsx
│   │   └── layout.tsx
│   └── api/
│       ├── auth/login/route.ts
│       ├── documents/
│       │   ├── route.ts
│       │   ├── import/route.ts
│       │   └── [id]/
│       │       ├── route.ts
│       │       └── shares/route.ts
│       └── shares/
│
├── components/
│   ├── editor/       document-editor.tsx, editor-toolbar.tsx, editor-menu.tsx
│   ├── documents/    document-card.tsx, document-list.tsx, create-document.tsx, share-dialog.tsx
│   ├── upload/       file-upload.tsx
│   └── ui/
│
├── services/         document, sharing, upload, auth
├── repositories/     document, user, sharing
├── lib/              auth.ts, db.ts, permissions.ts, validation.ts, storage.ts
├── editor/           extensions.ts, serializers.ts
├── types/            document.ts, user.ts, sharing.ts
└── middleware.ts

prisma/
├── schema.prisma
└── seed.ts

tests/
├── unit/
├── integration/
└── e2e/

docs/
├── architecture.md
├── data-model.md
├── api-design.md
├── security.md
├── file-storage.md
├── testing-strategy.md
├── product-scope.md
└── ai-workflow.md

README.md
SUBMISSION.md
package.json
```

`lib/permissions.ts` is intentionally a standalone pure module — it is the highest-value unit-test target in the codebase (see §13).

---

## 12. Real-Time Collaboration — Explicit Exclusion

> Real-time collaborative editing was intentionally excluded from the initial scope. Implementing reliable multi-user editing requires conflict resolution and synchronization mechanisms such as CRDT or OT, which would significantly increase complexity without improving the demonstration of the core document lifecycle.

The design does not foreclose it. Storing content as ProseMirror JSON, isolating persistence behind the service/repository layers, and keeping the editor schema small are all choices that make a later **Yjs** integration additive rather than a rewrite. Real-time editing is the first item on the "what I'd build next" list.

---

## 13. Testing Strategy

The goal is a small number of tests that each protect something that would actually break.

### 13.1 Unit — Permission Logic (highest value)

Sharing is the core requirement, so the permission resolver is tested directly:

- Owner can edit
- Shared EDIT user can edit
- Shared VIEW user can read but **cannot** edit
- Unrelated user cannot read or edit
- Non-owner cannot manage shares
- Non-owner cannot delete

Because `lib/permissions.ts` is pure, these run with no database or HTTP.

### 13.2 Integration — Persistence

```
Create document
 ↓
Save content
 ↓
Retrieve
 ↓
Verify content matches (including formatting nodes)
```

Also covered: import produces a document whose parsed content matches the source file.

### 13.3 E2E (Playwright)

**Flow 1 — persistence**

```
Login → Create document → Enter content → Format content
      → Reload → Content and formatting remain
```

**Flow 2 — sharing** (the strongest demonstration)

```
Alice logs in → Shares document with Bob
              → Bob logs in
              → Bob sees it under "Shared with me"
              → Bob opens and edits it
```

**Negative check:** Charlie requesting Alice's document ID directly receives 403 — asserting that IDs are not capabilities.

### 13.4 CI

GitHub Actions runs typecheck → lint → unit + integration tests → build on every push, with the E2E suite on the main branch.

---

## 14. Deployment

```
GitHub → Vercel → Next.js
              ↓
       Neon PostgreSQL
              ↓
    S3-compatible storage (optional for MVP)
```

Environment variables — none committed to source control:

```
DATABASE_URL=
SESSION_SECRET=
STORAGE_BUCKET=
STORAGE_ACCESS_KEY=
STORAGE_SECRET_KEY=
STORAGE_ENDPOINT=
```

Database setup is `prisma migrate deploy` followed by `prisma db seed` to create the three test users.

---

## 15. Implementation Order

Build **vertically** — each phase ends with something demonstrable end to end. The editor is deliberately not first; a beautiful editor with nothing behind it demonstrates the least.

**Phase 1 — Foundation**
Next.js + TypeScript + Tailwind + Prisma + PostgreSQL. Deliverable: `login → dashboard → database` works.

**Phase 2 — Documents**
Create → save → list → open → rename, with plain textarea content.

**Phase 3 — Editor**
Swap in Tiptap (bold, italic, underline, H1/H2, lists, undo/redo), then add debounced auto-save.

**Phase 4 — Sharing**
Alice shares with Bob → Bob sees it → Bob edits it. The strongest feature after the editor.

**Phase 5 — Import**
TXT/MD → parse → Tiptap JSON → document.

**Phase 6 — Quality**
Validation, authorization hardening, error handling, tests, loading and empty states.

**Phase 7 — Deployment**
GitHub → Vercel → managed Postgres → verify the full flow in production.

---

## 16. Prioritization

```
             Importance
                 ▲
                 │
        Sharing  │ █████████
        Editor   │ █████████
        Persist  │ █████████
        Security │ ████████
        UX       │ ████████
        Upload   │ ██████
        Testing  │ ██████
                 │
     Real-time   │ ██
     Comments    │ █
     Versioning  │ █
                 └──────────────────►
```

---

## 17. Known Limitations

| Limitation | Cause | Mitigation / next step |
|---|---|---|
| Concurrent edits resolve last-write-wins | No real-time sync layer | Yjs integration |
| No DOCX import | Conversion fidelity cost | Add via a conversion service |
| No version history | Single mutable `content` column | Append-only revisions table |
| No user registration | Seeded users only | Standard signup + email verification |
| Markdown import is lossy for unsupported constructs | Constrained editor schema | Expand the Tiptap schema |
| Original uploaded file not retained in MVP | Storage deferred | Enable `lib/storage.ts` S3 path |
| No soft delete | Hard delete with cascade | Add `deletedAt` |

---

## 18. What I'd Build Next

1. **Real-time collaboration** via Yjs — the highest-value addition, and the reason content is stored as structured JSON
2. **DOCX import** through a dedicated conversion step
3. **Version history** on an append-only revisions table
4. **Richer sharing** — link sharing, expiry, per-share audit trail
5. **Search** across owned and shared documents

---

## 19. Related Documents

- `architecture.md` — system architecture detail
- `data-model.md` — schema and migrations
- `api-design.md` — full endpoint reference
- `security.md` — threat model and controls
- `file-storage.md` — upload and storage design
- `testing-strategy.md` — test plan
- `product-scope.md` — scope decisions
- `ai-workflow.md` — AI tooling usage, changes, and verification
