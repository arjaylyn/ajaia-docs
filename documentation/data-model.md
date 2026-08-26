# Data Model

**Parent document:** `design.md` §4
**Scope:** entities, relationships, constraints, content format, query patterns, migrations, and seed data.

---

## 1. Overview

Three tables and one enum. The model is deliberately small; the interesting decisions are in the constraints, not the entity count.

```
User ──owns──► Document ◄──grants──► DocumentShare ◄──held by── User
```

- Ownership is a column on `Document` (`ownerId`) — exactly one owner, always present.
- Non-owner access is a row in `DocumentShare` — explicit, revocable, and permissioned.
- There is no third access path. If neither condition holds, the answer is `403`.

---

## 2. Entities

### 2.1 User

```
User
----
id            String    cuid, PK
email         String    unique
name          String
passwordHash  String
createdAt     DateTime
updatedAt     DateTime
```

| Field | Notes |
|---|---|
| `id` | cuid, not a sequential integer — IDs appear in URLs and should not be enumerable |
| `email` | Unique; serves as login identity and the lookup key when sharing |
| `passwordHash` | Argon2 (or bcrypt) output. Never a plaintext or reversibly-encrypted value |
| `name` | Display only — shown as "Shared by Bob" on the dashboard |

There is no `role` column. Authorization is per-document, derived from ownership and shares; there are no global roles to model.

### 2.2 Document

```
Document
--------
id         String    cuid, PK
ownerId    String    FK → User.id
title      String
content    Json      Tiptap/ProseMirror document
createdAt  DateTime
updatedAt  DateTime
```

| Field | Notes |
|---|---|
| `ownerId` | Set from the session at creation. **Never** accepted from a request body |
| `title` | 1–200 characters, enforced by Zod at the boundary |
| `content` | PostgreSQL `jsonb` via Prisma `Json`. See §4 |
| `updatedAt` | Maintained by Prisma `@updatedAt`; drives "Edited 2 hours ago" |

### 2.3 DocumentShare

```
DocumentShare
-------------
id          String      cuid, PK
documentId  String      FK → Document.id, ON DELETE CASCADE
userId      String      FK → User.id,     ON DELETE CASCADE
permission  Permission  VIEW | EDIT, default EDIT
createdAt   DateTime
```

A grant of access from a document's owner to another user. The row's existence *is* the access — there is no soft-revoke flag; revoking deletes the row.

### 2.4 Permission

```
enum Permission { VIEW, EDIT }
```

Default is `EDIT`, matching the primary demonstration flow (Alice shares with Bob so Bob can edit). `VIEW` exists in the schema from day one so the distinction never requires a migration, even though the read-only UI treatment is P1.

---

## 3. Relationships and Constraints

### 3.1 Entity Relationships

```
User
 │
 ├────────────── owns ──────────────► Document
 │                                       ▲
 │                                       │
 └──────────── shared access ───────► DocumentShare
```

| Relationship | Cardinality | Delete behavior |
|---|---|---|
| `User` → `Document` (owns) | 1 : N | Restrict — a user with documents cannot be deleted silently |
| `Document` → `DocumentShare` | 1 : N | Cascade — deleting a document removes its grants |
| `User` → `DocumentShare` | 1 : N | Cascade — deleting a user removes grants held by them |

### 3.2 Constraints

| Constraint | Purpose | Failure mode prevented |
|---|---|---|
| `unique(User.email)` | Login identity; share-by-email lookup | Two accounts, ambiguous login |
| `unique(DocumentShare.documentId, userId)` | One grant per user per document | Duplicate rows with conflicting permissions |
| `index(Document.ownerId)` | "My documents" query | Sequential scan on the dashboard |
| `index(DocumentShare.userId)` | "Shared with me" query | Sequential scan on the dashboard |
| `onDelete: Cascade` on both share FKs | Referential hygiene | Orphaned grants pointing at deleted rows |

**On the composite unique:** without it, re-sharing a document with the same person creates a second row, and permission resolution becomes order-dependent — the classic "I revoked their access but they can still edit" bug. The API layer upserts on this constraint rather than surfacing a conflict error (see `api-design.md` §3).

### 3.3 Why a Join Table Instead of an Array

An alternative would be `sharedWithUserIds String[]` on `Document`. Rejected because it cannot:

- carry a per-user `permission`
- carry a per-grant `createdAt`
- be indexed usefully for the "shared with me" direction
- enforce uniqueness in the database

The cost is one join on a single query. That is the right trade.

---

## 4. Content Format

`Document.content` stores the Tiptap/ProseMirror JSON document — **not** an HTML string.

```json
{
  "type": "doc",
  "content": [
    {
      "type": "heading",
      "attrs": { "level": 1 },
      "content": [{ "type": "text", "text": "My Document" }]
    },
    {
      "type": "paragraph",
      "content": [
        { "type": "text", "text": "Plain, then " },
        { "type": "text", "marks": [{ "type": "bold" }], "text": "bold" },
        { "type": "text", "text": "." }
      ]
    }
  ]
}
```

### 4.1 Rationale

1. **Lossless structure.** Round-tripping through HTML degrades node and mark fidelity; the editor's own serialization is authoritative.
2. **Schema validation is possible.** The editor schema rejects unknown node types on load, which is a natural containment boundary for anything that reached the column unexpectedly.
3. **XSS posture.** There is never a stored HTML blob that some future code path might render with `dangerouslySetInnerHTML`. Content is only ever rendered by the editor from validated JSON.
4. **Forward compatibility.** A CRDT layer, export pipeline, or diff view all need structured nodes, not markup.

### 4.2 Supported Node and Mark Types

The persisted schema is closed — see `architecture.md` AD-7.

| Kind | Types |
|---|---|
| Nodes | `doc`, `paragraph`, `heading` (levels 1–2), `bulletList`, `orderedList`, `listItem`, `text` |
| Marks | `bold`, `italic`, `underline` |

Content containing anything outside this set is rejected on write and stripped on read rather than rendered.

### 4.3 Size Limit

A serialized size cap is enforced in the service layer before write. This bounds request memory, row width, and the cost of the JSON parse on every read. Exceeding it returns `422`.

### 4.4 Consequence Accepted

Any non-editor consumer must walk the JSON tree rather than reading a text field. In practice this means plain-text extraction (for search or previews) needs a small tree-walker. That is a known, contained cost.

---

## 5. Prisma Schema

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

## 6. Query Patterns

### 6.1 Dashboard — Owned Documents

Uses `index(Document.ownerId)`. `content` is deliberately excluded from the projection: the list only needs metadata, and fetching document bodies for every card would be the single worst performance mistake available in this schema.

```ts
prisma.document.findMany({
  where:  { ownerId: userId },
  select: { id: true, title: true, updatedAt: true },
  orderBy: { updatedAt: "desc" }
});
```

### 6.2 Dashboard — Shared With Me

Uses `index(DocumentShare.userId)`. Includes the owner's name for the "Shared by Bob" label.

```ts
prisma.documentShare.findMany({
  where: { userId },
  select: {
    permission: true,
    document: {
      select: {
        id: true, title: true, updatedAt: true,
        owner: { select: { name: true } }
      }
    }
  },
  orderBy: { document: { updatedAt: "desc" } }
});
```

### 6.3 Access Resolution

A single query fetches the document plus only the requesting user's grant, so the permission decision needs no second round trip and no in-memory scan of all shares.

```ts
prisma.document.findUnique({
  where:  { id: documentId },
  include: { shares: { where: { userId } } }
});
```

Resolution then follows `design.md` §5.2: owner → allow; matching share with sufficient permission → allow; otherwise `403`.

### 6.4 Share Upsert

Relies on the composite unique constraint to make re-sharing idempotent.

```ts
prisma.documentShare.upsert({
  where:  { documentId_userId: { documentId, userId } },
  create: { documentId, userId, permission },
  update: { permission }
});
```

---

## 7. Migrations

Managed by Prisma Migrate.

| Environment | Command |
|---|---|
| Local development | `prisma migrate dev --name <description>` |
| CI | `prisma migrate deploy` against an ephemeral database |
| Production | `prisma migrate deploy` |

Rules:

- Migrations are committed to source control and never edited after being applied anywhere shared.
- `prisma db push` is not used outside local scratch work — it bypasses migration history.
- The initial migration creates all three tables, the enum, both indexes, and both unique constraints together.

---

## 8. Seed Data

`prisma/seed.ts` creates three users with properly hashed passwords. Credentials are documented in `README.md` under **Test Accounts** and are never rendered in the UI.

| Email | Name | Role in demos |
|---|---|---|
| `alice@example.com` | Alice | Primary user — owns documents, shares them |
| `bob@example.com` | Bob | Share recipient — verifies the sharing flow |
| `charlie@example.com` | Charlie | Unrelated third party — verifies `403` on unshared documents |

Charlie exists specifically so the negative authorization case is demonstrable and testable, not just asserted. A two-user seed cannot distinguish "sharing works" from "everyone can see everything."

The seed is idempotent — it upserts on `email` so re-running it does not fail or duplicate.

---

## 9. Data Lifecycle

| Event | Effect |
|---|---|
| Document created | Row with owner's `id`, supplied title, and an empty or imported `content` |
| Document edited | `content` and/or `title` updated in place; `updatedAt` refreshed |
| Document shared | `DocumentShare` row created (or permission updated on re-share) |
| Share revoked | `DocumentShare` row deleted — access ends immediately on the next request |
| Document deleted | Row deleted; grants removed by cascade |

There is no soft delete and no revision history. Both are noted as limitations in `design.md` §17; version history in particular would be the natural next schema change (an append-only `DocumentRevision` table rather than a mutable `content` column).

---

## 10. Related Documents

- `design.md` §4 — summary
- `architecture.md` — AD-1 (JSON content) and AD-3 (join table)
- `api-design.md` — how these entities are exposed
- `security.md` — authorization rules built on this model
