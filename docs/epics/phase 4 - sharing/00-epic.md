# Epic — Phase 4: Sharing

**Source:** docs/design.md §15
**Deliverable:** Alice shares a document with Bob → Bob sees it under "Shared with me" → Bob opens and edits it.

---

## 1. Goal

Turn the owner-or-share permission resolver into a user-facing feature. At the end of this phase, a document owner can grant another seeded user `VIEW` or `EDIT` access by email, the recipient sees the document on their own dashboard labelled with who shared it, and every read and write against that document is re-checked server-side on every request — not just at share time.

This is `docs/design.md` §13.3 Flow 2, "the strongest demonstration in the whole project." It is also the phase that proves the negative case: a user who is *not* the owner and has *no* share, holding a real document ID, gets `403`. Without that proof, sharing "working" and authorization being absent are indistinguishable.

What deliberately does not exist at the end of this phase: link sharing, share expiry, a share audit trail, notifications on share, or the ability for a shared user (even `EDIT`) to manage shares themselves. Rate limiting on the share endpoint is designed for but not implemented here — see §4.

---

## 2. Why This Order

Sharing cannot come before Phase 2 (document CRUD) or Phase 3 (the editor with auto-save), because there is nothing to share and nothing for Bob to meaningfully edit. It comes immediately after the editor rather than after Import because `docs/design.md` §15 and §16 rank it as "the strongest feature after the editor" — it is the feature that proves the authorization model actually works, and TXT/MD import (Phase 5) is independent plumbing that does not build on it.

Within the phase, the order follows the same layering discipline as every other phase (`docs/architecture.md` §2): data access first, then the pure authorization predicates, then the service that combines them, then the routes that expose the service, then the UI that calls the routes, and finally the end-to-end proof.

`lib/permissions.ts` and the owner-or-share resolution order for **reading and editing a document** already exist from Phase 2 — `GET /api/documents/:id` has had to reject unrelated users since the moment document access existed, per `docs/design.md` §5.2. What Phase 2 could not build is anything that *creates* a `DocumentShare` row, because there was no share-management surface yet. This phase adds that surface, plus a new predicate — `canManageShares` — that Phase 2 had no reason to write.

---

## 3. Task Index

| # | Task | Depends on |
|---|---|---|
| 01 | Sharing repository and user-by-email lookup | — |
| 02 | Share-management authorization | — |
| 03 | Sharing service | 01, 02 |
| 04 | `GET`/`POST /api/documents/:id/shares` | 03 |
| 05 | `DELETE /api/documents/:id/shares/:userId` | 03 |
| 06 | Populate the `shared` array in `GET /api/documents` | 01 |
| 07 | Share dialog UI | 04, 05 |
| 08 | "Shared with me" dashboard section | 06 |
| 09 | VIEW-permission read-only enforcement | 02 |
| 10 | E2E sharing flow and negative test | 07, 08, 09 |

### Dependency Graph

```mermaid
flowchart LR
  T01["01 Sharing repo"] --> T03["03 Sharing service"]
  T02["02 Share-mgmt auth"] --> T03
  T03 --> T04["04 GET/POST shares"]
  T03 --> T05["05 DELETE share"]
  T01 --> T06["06 Populate shared list"]
  T04 --> T07["07 Share dialog UI"]
  T05 --> T07
  T06 --> T08["08 Shared with me section"]
  T02 --> T09["09 VIEW read-only enforcement"]
  T07 --> T10["10 E2E + negative test"]
  T08 --> T10
  T09 --> T10
  T10 --> DONE([Phase 4 complete])
```

### Parallelisable Work

01 (repository) and 02 (authorization) have no dependency on each other and can proceed in parallel — one is data access, the other is a pure module. Once 03 lands, 04 and 05 are independent routes and can be built in parallel. 06, and therefore 08, can proceed in parallel with 03–05 and 07 once 01 is done, since the "shared" list read path does not depend on the write path (add/revoke) being finished.

---

## 4. Scope

### In Scope

- `src/repositories/sharing.repository.ts` — all `DocumentShare` data access
- A public, password-hash-free user-by-email lookup for the share flow
- `canManageShares` in `lib/permissions.ts`, unit-tested against the full matrix in `docs/design.md` §5.3
- `src/services/sharing.service.ts` — grant, list, revoke, with the 404/422/upsert rules from `docs/api-design.md` §3.2
- `GET`, `POST /api/documents/:id/shares` and `DELETE /api/documents/:id/shares/:userId`
- The `shared` array in `GET /api/documents`, with `sharedBy` and `permission`
- `src/components/documents/share-dialog.tsx` — add by email, list current grants, revoke
- The "Shared with me" dashboard section (`docs/design.md` §9.1)
- Server-side rejection of writes from a `VIEW` share, plus the read-only editor state and "View only" indicator
- Playwright coverage of the sharing flow and the ID-is-not-a-capability negative case

### Out of Scope

Deferred deliberately, with the phase that owns each:

| Deferred | Owner |
|---|---|
| Rate limiting on `POST /api/documents/:id/shares` | Phase 6 |
| Full loading/error UI states for the share dialog | Phase 6 |
| Timing-safe / hardened enumeration mitigation beyond the existing 404 | Phase 6 |
| Link sharing, share expiry, per-share audit trail | Not scheduled — `docs/design.md` §18 |
| Notifications when a document is shared | Permanently out of scope — `docs/design.md` §2, P2 |
| Re-sharing by a shared `EDIT` user | Permanently out of scope — structurally excluded, `docs/design.md` §5.3 |

**Delete is not touched in this phase.** `DELETE /api/documents/:id` is owner-only CRUD from Phase 2; this phase only adds the ability to revoke a *share*, which is a different operation on a different row.

---

## 5. Definition of Done

1. Alice can grant Bob `EDIT` access via the UI and the API, and a `DocumentShare` row exists in the database with that permission
2. Bob's dashboard shows the document under "Shared with me," labelled "Shared by Alice"
3. Bob opens the document and successfully saves an edit through the normal auto-save path
4. Alice revokes Bob's access; Bob's very next request against that document (`GET` or `PATCH`) returns `403`
5. A `VIEW` share renders the editor read-only with a visible indicator, and the server independently rejects a `PATCH` from that user even if the client is tampered with
6. Charlie, given Alice's document ID directly with no share and no ownership, receives `403` on `GET`
7. A non-owner — including a shared `EDIT` user — receives `403` on list/add/remove-share operations
8. Sharing with an unregistered email returns `404`; sharing with yourself returns `422`; re-sharing the same recipient upserts the permission rather than erroring
9. `lib/permissions.ts` is at 100% branch coverage across the full matrix in `docs/design.md` §5.3 (`docs/testing-strategy.md` §10)
10. `npm run test`, `npm run typecheck`, `npm run lint`, and `npm run build` all pass

Criterion 3 is the one that proves the phase's purpose: it requires the permission resolver, the share record, the dashboard query, and the editor's write path to all cooperate for a user who is not the document's owner.

---

## 6. Key Decisions Made in This Phase

### Share Management Is Owner-Only, Full Stop

**Tension:** a shared `EDIT` collaborator is trusted to change content — it would be a small step to also let them invite a third person, and forbidding it adds a rule to explain.
**Resolution:** `docs/design.md` §5.3 makes share management owner-only for every operation (list, add, remove), with no exception for `EDIT`. This closes re-share privilege escalation *structurally* — there is no transitive-permission graph to reason about, audit, or get wrong, because only one role can ever create a grant. The cost is that Alice must personally add every collaborator; at this scope that cost is negligible next to the risk it removes.

### Re-Sharing Upserts, It Does Not Conflict

**Tension:** `unique(documentId, userId)` (`docs/data-model.md` §3.2) means a second `POST` to share with an already-shared user would hit the database's unique constraint and surface as a raw conflict.
**Resolution:** the service treats `POST /api/documents/:id/shares` as "ensure this grant exists with this permission," not "create a new grant," and upserts on the composite key (`docs/data-model.md` §6.4, `docs/api-design.md` §3.2). Changing someone's permission from `VIEW` to `EDIT` is therefore just calling the same endpoint again — there is no separate "update share" route.

---

## 7. Reference Documents

| Document | Relevance |
|---|---|
| `docs/design.md` §5.2, §5.3 | Authorization resolution order and the permission matrix this phase implements end to end |
| `docs/design.md` §9.1, §9.3 | Dashboard layout and required UI states |
| `docs/design.md` §13.3 | E2E Flow 2 and the negative check this phase must pass |
| `docs/architecture.md` §2, AD-2, AD-3 | Layering rule and why sharing is a join table |
| `docs/data-model.md` §3.2, §6.2–§6.4 | Unique constraint, "shared with me" query, share upsert |
| `docs/api-design.md` §3 | Full sharing endpoint contracts and behavioural rules |
| `docs/security.md` §3.4, §3.6, §7 | Permission matrix, client-side permission is UI-only, rate limiting (deferred) |
| `docs/testing-strategy.md` §3.1, §4.3, §5.2–§5.3, §10 | Test cases this phase must implement and the coverage requirement |
