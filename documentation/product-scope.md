# Product Scope

**Parent document:** `design.md` §2
**Scope:** what is being built, what is not, and the reasoning behind each boundary.

---

## 1. The Central Decision

**Build depth, not breadth.**

The obvious failure mode for a document-editor exercise is attempting to approximate Google Docs and delivering a thin layer of half-working features: an editor that loses content, sharing that does not enforce permissions, real-time sync that desynchronises.

The alternative — and the one taken here — is to deliver **one complete document lifecycle that works reliably**:

```
Login → Create → Edit → Auto-save → Reopen → Share → Collaborator edits
```

Every step in that chain is finished: it persists correctly, enforces authorization, handles errors, and is covered by tests.

This is the most important product decision in the project. Everything in §3 and §4 follows from it.

---

## 2. Core User Journeys

### 2.1 Primary — Create, Edit, Persist

```
Login
  ↓
Documents
  ↓
Create document
  ↓
Edit document
  ↓
Auto-save
  ↓
Return to documents
  ↓
Re-open document
  ↓
Content is exactly as left
```

### 2.2 Sharing

```
Alice shares with Bob
  ↓
Bob sees it under "Shared with me"
  ↓
Bob opens the document
  ↓
Bob edits it
  ↓
Alice sees Bob's changes on her next open
```

Note the last step: changes are visible on **reopen**, not live. That is the honest description of a system without real-time sync, and the UI does not imply otherwise.

### 2.3 Import

```
Documents
  ↓
Upload .txt or .md file
  ↓
Parse
  ↓
Editable document created
  ↓
Opens in the editor
```

---

## 3. Priorities

### P0 — Must Have

Without any one of these, the exercise is incomplete.

| Capability | Definition of done |
|---|---|
| Login | Seeded users authenticate; session persists across reloads |
| Create document | New empty document, owned by the creator |
| Rename document | Title editable inline, persisted |
| Rich text editing | Bold, italic, underline, H1/H2, bullet and numbered lists, undo/redo |
| Save and reopen | Content and formatting survive a full reload |
| Auto-save | Debounced, with a visible save state |
| Document list | Owned and shared documents, visually separated |
| Sharing | Share by email; recipient gains access immediately |
| Shared document access | Enforced server-side on every read and write |
| TXT/MD import | Upload → parse → editable document |
| Persistence | PostgreSQL; nothing held only in memory |
| Basic error handling | 401/403/404/422 surfaced as usable messages |

### P1 — Nice to Have

Real value, but the submission stands without them.

| Capability | Why deferred |
|---|---|
| Delete document | Additive; no other feature depends on it |
| VIEW vs EDIT UI treatment | Enum exists in the schema from day one; only the read-only rendering is deferred |
| Search | Only valuable at a document count the demo will not reach |
| Last-edited timestamps | Small polish, already available in the data |
| Retain original uploads in S3 | Abstraction exists; the MVP does not need the bytes |
| Improved mobile layout | Reviewers will use a desktop browser |

### P2 — Explicitly Not Building

| Excluded | Reason |
|---|---|
| Real-time collaborative editing | See §4.1 |
| Cursor presence | Meaningless without real-time editing |
| Comments | An entire second feature with its own data model and permissions |
| Version history | Needs an append-only revision model; a schema change, not a UI addition |
| Google Drive integration | Third-party OAuth and API surface; demonstrates integration plumbing, not design |
| DOCX conversion | See §4.2 |
| Offline editing | Needs local persistence and a sync/reconciliation layer |
| Complex permissions | Groups, roles, inheritance — no requirement calls for them |
| Enterprise SSO | Auth is deliberately minimal (`architecture.md` AD-6) |
| Notifications | Requires email infrastructure or a polling channel |

---

## 4. Scope Cuts in Detail

### 4.1 Real-Time Collaboration

**The most important cut.**

> Real-time collaborative editing was intentionally excluded from the initial scope. Implementing reliable multi-user editing requires conflict resolution and synchronization mechanisms such as CRDT or OT, which would significantly increase complexity without improving the demonstration of the core document lifecycle.

The full cost is not "add a WebSocket." It is conflict resolution, a persistent transport with reconnection, presence state, awareness protocols, and a substantially harder testing problem — concurrency bugs are non-deterministic and slow to diagnose.

Against that, consider what it would demonstrate that the current scope does not: mostly, the ability to integrate a CRDT library. The authorization model, the data design, the persistence guarantees, and the product judgement are all better demonstrated by the chosen scope.

**Accepted consequence:** concurrent edits resolve last-write-wins. Documented in `design.md` §17 rather than hidden.

**Not foreclosed:** storing content as ProseMirror JSON, isolating persistence behind services, and keeping the editor schema small all mean a later Yjs layer is additive rather than a rewrite.

### 4.2 DOCX Import

> DOCX import was intentionally deprioritized because reliable document conversion introduces additional complexity. The initial implementation supports TXT and Markdown, which demonstrates the complete upload → parse → document creation workflow.

The key insight: **TXT and Markdown exercise the identical pipeline.** Upload, validate, parse, convert to the editor schema, create a document, redirect. Adding DOCX would exercise no new architecture — only a much larger fidelity problem (styles, tables, embedded media, revision marks, and a long tail of malformed real-world files).

The workflow is fully demonstrated at a fraction of the cost.

### 4.3 Object Storage in the MVP

For text formats, the parsed document *is* the content — the original bytes carry nothing extra. So the MVP stores no files at all, which also eliminates a whole class of file-handling vulnerabilities (`file-storage.md` §1).

The `lib/storage.ts` abstraction exists so enabling S3 later is a configuration change, not a redesign.

### 4.4 Registration and Password Reset

Three seeded users with correctly hashed passwords. Registration, verification, and reset flows are well-understood, add no design interest, and would consume time better spent on authorization.

The distinction that matters: the *scope* is reduced, the *rigour* is not. Passwords are properly hashed and sessions properly handled.

---

## 5. Prioritization Rationale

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

**Sharing, editor, and persistence rank highest** because they are the three things the exercise is actually about. A document editor that cannot reliably save is not a document editor.

**Security ranks just below** because authorization is the highest-risk logic in the system and the easiest place to be silently wrong. A sharing feature without enforcement is worse than no sharing feature — it actively misleads.

**Upload and testing rank mid** — both are required, neither needs to be exhaustive. Two formats and a focused test suite are sufficient.

**Real-time, comments, and versioning rank lowest** not because they lack value, but because each would consume more time than everything above it combined.

---

## 6. Success Criteria

A reviewer should complete this in **under three minutes**, without instruction:

```
Login as Alice
  → create a document
  → format it
  → refresh and verify persistence
  → share with Bob
  → login as Bob
  → edit the document
```

If that flow is smooth, the submission has demonstrated:

| Demonstrated | Via |
|---|---|
| Authentication works | Login as two distinct users |
| The editor works | Formatting applies and renders |
| Persistence works | Content survives a refresh |
| Authorization works | Bob sees the document only after it is shared |
| The data model works | Ownership and sharing are correctly distinguished |
| Product judgement | The flow is short, obvious, and complete |

Conversely, the fastest way to fail is a flow that *almost* works — content that saves inconsistently, or a shared document that the recipient cannot open.

---

## 7. Non-Goals

Stated so they are not mistaken for oversights:

- **Not a Google Docs clone.** No real-time editing, comments, or suggestions.
- **Not a file manager.** Import creates documents; it does not manage files.
- **Not multi-tenant.** No organisations, teams, or workspaces.
- **Not internationalised.** English only, no locale handling.
- **Not accessibility-audited.** Semantic HTML and keyboard operation in the editor, but no formal WCAG conformance claim.

---

## 8. What I'd Build Next

In priority order, given another 2–4 hours:

1. **Real-time collaboration via Yjs** — the highest-value addition, and the reason content is stored as structured JSON
2. **DOCX import** — via a dedicated conversion step behind the existing pipeline
3. **Version history** — an append-only revision table replacing the mutable `content` column
4. **Richer sharing** — link sharing, expiry, per-share audit trail
5. **Search** — across owned and shared documents

The ordering mirrors §5: the excluded items are excluded on cost, not on value, and this is the sequence in which that cost becomes worth paying.

---

## 9. Related Documents

- `design.md` §2, §17, §18 — scope summary and limitations
- `architecture.md` §7 — decision log with the same cuts as ADRs
- `file-storage.md` §1 — why object storage is deferred
- `testing-strategy.md` — how P0 capabilities are verified
