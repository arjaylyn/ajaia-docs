# Architecture

**Parent document:** `design.md` §3
**Scope:** system structure, layering, request lifecycle, and the reasoning behind each structural decision.

---

## 1. System Context

Ajaia Docs is a single Next.js application serving both the UI and the JSON API, backed by PostgreSQL and (optionally) S3-compatible object storage.

```
                         ┌─────────────────────┐
                         │       Browser       │
                         │                     │
                         │ Next.js / React     │
                         │ Tiptap Editor       │
                         └──────────┬──────────┘
                                    │
                         HTTPS / JSON API
                         (session cookie)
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

### Why a Single Deployable

A separate API service would introduce cross-origin configuration, a second deployment target, token exchange between services, and duplicated type definitions — none of which demonstrate anything about the document lifecycle, the authorization model, or the data design.

Colocating them means:

- The session cookie is same-origin, so there is no CORS or token-forwarding surface
- Request/response types are shared between client and server as ordinary TypeScript
- One deploy, one set of environment variables, one place to reason about failure

The internal layering (§2) is where separation of concerns is enforced. That is a code-organization problem, not a deployment problem, and conflating the two is a common source of accidental complexity.

---

## 2. Layered Backend

Business logic does not live in route handlers. Every request traverses four layers with distinct responsibilities.

```
Route Handler        HTTP: parse body, validate (Zod), map results → status codes
     ↓
Service              Business rules: authorization, orchestration, invariants
     ↓
Repository           Data access: queries and shaping. No business rules.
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

### Layer Responsibilities

| Layer | Owns | Must NOT contain |
|---|---|---|
| Route handler | Parsing, Zod validation, HTTP status mapping, cookie reading | Business rules, direct Prisma calls |
| Service | Authorization checks, orchestration, domain invariants | HTTP objects (`Request`/`Response`), raw SQL |
| Repository | Prisma queries, result shaping, index-aware access patterns | Permission decisions, HTTP concerns |
| `lib/permissions.ts` | Pure permission predicates | I/O of any kind |

### Why This Matters Here

The single most important correctness property in this application is that **no document is ever returned or mutated without an access check**. Putting that check in the service layer gives three concrete benefits:

1. **One enforcement point per operation.** A route handler physically cannot reach the database without going through the service, so a new endpoint cannot accidentally skip the check.
2. **Testable without HTTP.** `lib/permissions.ts` is pure, so the highest-risk logic in the codebase is unit-tested with no database, no server, and no fixtures.
3. **The check is visible in review.** Authorization inline in a route handler tends to drift as handlers grow; isolated in a service it stays legible.

This is separation of concerns proportional to the problem — not a hexagonal-architecture ceremony that would be overengineering at this size.

---

## 3. Request Lifecycle

### 3.1 Authenticated Read

```
GET /api/documents/:id
   ↓
middleware.ts            session cookie present?  NO → redirect / 401
   ↓
Route handler            parse params
   ↓
document.service         getCurrentUser()
                         document = repository.findById(id)
                         exists?      NO  → 404
                         canView()?   NO  → 403
   ↓
Repository → Prisma → PostgreSQL
   ↓
Route handler            200 + document JSON
```

### 3.2 Auto-Save Write

```
Editor (debounced 800ms)
   ↓
PATCH /api/documents/:id  { title?, content? }
   ↓
Route handler            Zod: updateDocumentSchema
   ↓
document.service         getCurrentUser()
                         canEdit()?   NO → 403
                         enforce content size cap
   ↓
Repository               prisma.document.update
   ↓
Route handler            200 + { updatedAt }
   ↓
Editor                   "Saved ✓"
```

### 3.3 Import

```
POST /api/documents/import   (multipart)
   ↓
Route handler            extract file
   ↓
upload.service           validate filename / extension / MIME / size
                         read text
                         parse → Tiptap JSON  (see file-storage.md)
                         sanitize
   ↓
document.service         create document owned by current user
   ↓
Route handler            201 + { documentId }
   ↓
Client                   navigate → /documents/:id
```

---

## 4. Frontend Architecture

### 4.1 Route Groups

Next.js route groups separate the unauthenticated and authenticated shells without affecting URLs:

```
app/
├── (auth)/         no chrome; login only
│   └── login/
└── (dashboard)/    requires session; app shell with header
    └── documents/
```

`middleware.ts` guards the `(dashboard)` group. This is a **convenience redirect, not the security boundary** — every API route re-checks the session server-side. Middleware that gates only page navigation is trivially bypassed by calling the API directly, so it is never the sole control.

### 4.2 Server vs. Client Components

| Concern | Rendering |
|---|---|
| Document list | Server component — data fetched server-side, no client fetch waterfall |
| Editor | Client component — Tiptap requires browser APIs and local state |
| Share dialog | Client component — interactive, mutates via the API |
| App shell / header | Server component |

The editor is the only genuinely stateful surface, which keeps the client bundle small and confines hydration concerns to one subtree.

### 4.3 Editor State Ownership

Tiptap owns in-memory document state. The application owns persistence timing. The editor never writes to the network directly — it emits change events that the auto-save controller debounces (see `design.md` §10). Keeping these separate means save policy can change (interval, flush-on-blur, retry) without touching editor configuration.

---

## 5. Cross-Cutting Concerns

| Concern | Location | Notes |
|---|---|---|
| Authentication | `lib/auth.ts` + `middleware.ts` | Session read server-side on every request |
| Authorization | `lib/permissions.ts`, applied in services | Pure predicates; the one thing unit tests must cover |
| Validation | `lib/validation.ts` (Zod) | At the route boundary, before any service call |
| DB client | `lib/db.ts` | Single Prisma instance; avoids connection exhaustion in dev HMR |
| Storage | `lib/storage.ts` | Abstraction so the MVP can run with S3 disabled |
| Error mapping | Route handlers | Domain errors → status codes in one place per route |

### Error Propagation

Services throw typed domain errors (`NotFoundError`, `ForbiddenError`, `ValidationError`). Route handlers translate them to the status codes in `api-design.md`. Services never construct HTTP responses — that keeps them callable from tests, scripts, and server components alike.

---

## 6. Technology Choices

| Area | Technology | Rationale |
|---|---|---|
| Frontend | Next.js + React + TypeScript | Full-stack in one codebase; types shared across the boundary |
| Styling | Tailwind CSS | Consistent UI without building a design system |
| Editor | Tiptap (ProseMirror) | Mature, schema-driven, emits structured JSON |
| Backend | Next.js Route Handlers | No second service to deploy or secure |
| ORM | Prisma | Type-safe, parameterized by construction, first-class migrations |
| Database | PostgreSQL | Relational model fits ownership + sharing; native JSON column |
| File storage | S3-compatible | Blobs do not belong in a relational database |
| Auth | Session cookie + hashed passwords | Secure without overbuilding |
| Validation | Zod | Runtime validation with inferred static types |
| Unit/component | Vitest + Testing Library | Fast, native TypeScript |
| E2E | Playwright | Verifies persistence and sharing flows for real |
| Deployment | Vercel | First-class Next.js support |
| DB hosting | Neon / Supabase | Managed PostgreSQL |
| CI | GitHub Actions | Typecheck, lint, test, build on every push |

---

## 7. Decision Log

Recorded in ADR-style: the decision, the alternatives considered, and the consequence accepted.

### AD-1 — Store content as Tiptap JSON, not HTML

**Decision:** `Document.content` is a PostgreSQL `Json` column holding the ProseMirror document.
**Alternatives:** HTML string; Markdown string.
**Rationale:** HTML round-tripping is lossy for node/mark fidelity, and storing an HTML blob creates a permanent temptation to render it unsafely. Markdown cannot represent the full editor schema.
**Consequence:** Any non-editor consumer (export, search indexing) must walk the JSON tree rather than reading text directly. Accepted — see `data-model.md` §4.

### AD-2 — Authorization in the service layer

**Decision:** Every access check runs in a service, backed by pure predicates in `lib/permissions.ts`.
**Alternatives:** Inline in route handlers; Prisma middleware; row-level security in PostgreSQL.
**Rationale:** Inline checks drift and are easy to omit on a new endpoint. Prisma middleware and RLS are both harder to read and harder to unit-test at this scale.
**Consequence:** Repositories are "unsafe by default" and must never be called from a route handler directly. Enforced by convention and review.

### AD-3 — Sharing as a join table, not an array column

**Decision:** `DocumentShare` is a first-class table with `unique(documentId, userId)`.
**Alternatives:** `sharedWithUserIds String[]` on `Document`.
**Rationale:** An array cannot carry a per-user permission or timestamp, cannot be indexed usefully for "shared with me," and cannot enforce uniqueness in the database.
**Consequence:** One extra join on the dashboard query. Negligible, and indexed.

### AD-4 — No real-time collaboration

**Decision:** Excluded from scope.
**Alternatives:** Yjs/CRDT; operational transform; naive polling.
**Rationale:** Reliable multi-user editing needs conflict resolution, a persistent transport, and presence state. It would dominate the budget while demonstrating little about the document lifecycle, authorization, or data design.
**Consequence:** Concurrent edits resolve last-write-wins. Documented as a known limitation. Storing ProseMirror JSON keeps a later Yjs layer additive rather than a rewrite.

### AD-5 — Object storage optional for the MVP

**Decision:** Imported TXT/MD is absorbed entirely into `Document.content`; retaining the original blob is a P1 feature behind `lib/storage.ts`.
**Alternatives:** Mandatory S3 write on every import; store the original in PostgreSQL.
**Rationale:** For text formats the parsed document *is* the content — the original file carries no additional information. Blobs in the database is an anti-pattern regardless.
**Consequence:** The exact original bytes are not recoverable in the MVP. Acceptable for text; the abstraction exists to enable it without restructuring.

### AD-6 — Seeded users, no registration

**Decision:** Three users seeded with correctly hashed passwords; no signup, reset, or OAuth.
**Alternatives:** Full auth stack; a third-party auth provider.
**Rationale:** Registration and recovery flows are well-understood and demonstrate little. Passwords are still hashed and sessions still handled correctly, so the security posture is real rather than stubbed.
**Consequence:** Sharing is limited to known users — an unknown email is a `404`, not an invitation.

### AD-7 — Constrained editor schema

**Decision:** Bold, italic, underline, H1/H2, bullet and ordered lists, undo/redo. Nothing else.
**Alternatives:** Full Tiptap StarterKit with tables, images, code blocks.
**Rationale:** Every node type added to the schema must also be handled by the Markdown importer, the JSON validator, and any future export path. A small schema keeps all four in sync cheaply.
**Consequence:** Markdown import degrades unsupported constructs to plain text. Documented in `file-storage.md` §3.

---

## 8. Scaling Notes

Not required at this scope, but the structure anticipates:

- **Read volume** — the dashboard query is index-covered on `Document.ownerId` and `DocumentShare.userId`.
- **Content size** — a serialized size cap on `content` bounds both request memory and row width; large documents would eventually warrant TOAST tuning or chunking.
- **Auto-save write rate** — debouncing bounds writes per user per document. Under real load the next step would be coalescing writes or moving to an append-only revision log (which also yields version history).
- **Extraction** — because services do not depend on HTTP objects, lifting them into a separate process later is mechanical rather than a rewrite.

---

## 9. Related Documents

- `design.md` — consolidated design
- `data-model.md` — schema, constraints, query patterns
- `api-design.md` — endpoint reference
- `security.md` — threat model and controls
- `file-storage.md` — upload and parsing pipeline
- `testing-strategy.md` — test plan
