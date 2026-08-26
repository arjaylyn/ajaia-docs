# Task 07 — Share Dialog UI

**Phase:** 4 — Sharing
**Depends on:** 04, 05
**Blocks:** 10

---

## Objective

Build `src/components/documents/share-dialog.tsx`: add a collaborator by email with a permission choice, list current grants, and revoke access — the owner-facing half of the sharing feature.

---

## Context

This is the first genuinely interactive, mutating client component built on top of the sharing API (`docs/architecture.md` §4.2 already classifies the share dialog as client-rendered, alongside the editor). Everything it does is a thin layer over tasks 04 and 05 — this component holds no authorization logic of its own, because the server has already decided what is and is not allowed; the dialog's job is to call the right endpoint and render the response.

The dialog is reachable only from the document owner's own view of a document they own — `docs/security.md` §3.4 makes share management owner-only, so the entry point to open this dialog (a "Share" button in the editor header) must itself only render for the owner. A shared `EDIT` collaborator who somehow triggers the dialog would have every action inside it rejected with `403` by the API regardless, but not rendering the entry point at all is the correct first line of defense — it keeps a confusing dead end out of the UI for a user who can never use it (`docs/design.md` §9.3's "every data-backed view handles four states explicitly" applies here too: a non-owner's view is simply the "empty" case of no `Share` control at all).

---

## Implementation

### 1. Component shape — `src/components/documents/share-dialog.tsx`

A client component (`"use client"`), opened from the document editor's header once the owner check has been made server-side (see §2).

```
ShareDialog (documentId)
   ↓ on open
GET /api/documents/:id/shares
   ↓
render current grants list
   ↓
[email input] [permission select: EDIT | VIEW] [Share button]
```

### 2. Rendering the entry point only for the owner

`docs/api-design.md` §2.3 returns a `permission` field on `GET /api/documents/:id` — one of `OWNER`, `EDIT`, `VIEW`. The editor page (Phase 3, modified here) uses this field, already resolved server-side, to decide whether to render the "Share" button that opens this dialog:

```
permission === "OWNER"  → render Share button
otherwise                → no Share button, no dialog reachable
```

This reuses a value the page already fetches — it does not add a second round trip or duplicate the ownership check on the client.

### 3. Add flow

```
submit
   ↓
client-side: valid email format? (basic check only — server is authoritative)
   ↓
POST /api/documents/:id/shares { email, permission }
   ↓
201 → append/update the row in the local grants list, clear the input
404 (USER_NOT_FOUND) → inline error: "No account found for that email."
422 (CANNOT_SHARE_WITH_SELF) → inline error: "You already have access to this document."
403 → should not be reachable given §2, but render a generic error if it occurs
```

Re-sharing an already-listed email is not specially handled on the client — it is the same `POST` call, and the server upserts (task 03). The UI simply re-renders that row with the new permission after a `201`.

### 4. List and revoke

```
render each grant: name, email, permission badge
   ↓ on "Revoke" click
confirm (native confirm() or a small inline confirmation — no server-side confirmation step, see task 05)
   ↓
DELETE /api/documents/:id/shares/:userId
   ↓
204 → remove the row from the local list immediately
```

Removing the row on `204` rather than re-fetching the whole list is a deliberate, small optimization — the delete response has already told the client the outcome; there's no new information a re-fetch would provide, and it avoids the list flickering.

### 5. Required UI states

Per `docs/design.md` §9.3, this is a data-backed view and needs loading, empty, error, and loaded states:

| State | Treatment |
|---|---|
| Loading | Grants list shows a lightweight placeholder while `GET .../shares` resolves |
| Empty | "Not shared with anyone yet." beneath the add-collaborator form |
| Error | The `GET` failing (e.g. network error) shows a retry affordance rather than an empty list — an empty list on fetch failure would look identical to "genuinely not shared" and mislead the owner |
| Loaded | The grants list as described above |

A fuller state-handling pass (skeletons, retries with backoff) is Phase 6 polish — implement the four states functionally now, refine the visuals later.

---

## Files Created

```
src/components/documents/share-dialog.tsx
src/app/(dashboard)/documents/[id]/page.tsx      modified — Share button, gated on permission === "OWNER"
tests/unit/share-dialog.test.tsx
```

---

## How to Test

### Manual

```
Open a document you own          → "Share" button visible
Open a document shared with you  → no "Share" button
Click Share                      → dialog opens, current grants (if any) listed
Enter bob@example.com, EDIT      → submit → Bob appears in the list
Enter bob@example.com again, VIEW → submit → Bob's row updates to VIEW, no duplicate row
Enter nobody@example.com         → inline "No account found" error
Enter your own email             → inline "You already have access" error
Click Revoke on Bob's row        → confirm → row disappears
```

### Component tests

| Case | Expected |
|---|---|
| Dialog renders existing grants on open | Matches the `GET` response |
| Submitting a valid email | Calls `POST` with the entered email and selected permission |
| `404 USER_NOT_FOUND` response | Renders the "no account found" message, does not add a row |
| `422 CANNOT_SHARE_WITH_SELF` response | Renders the self-share message |
| Revoke button | Calls `DELETE` with the correct `userId`; removes the row on `204` |
| Empty grants list | Renders the empty-state copy, not a blank area |
| `GET` failure on open | Renders an error state with retry, not an empty list |

---

## Acceptance Criteria

- [ ] The "Share" button/entry point renders only when `permission === "OWNER"` on the document page
- [ ] The dialog fetches current grants on open and renders loading/empty/error/loaded states
- [ ] Adding a share calls `POST` and reflects `201`, `404`, and `422` responses distinctly in the UI
- [ ] Revoking calls `DELETE` and removes the row from the local list on `204` without a full re-fetch
- [ ] Re-sharing an existing recipient updates their row in place rather than duplicating it
- [ ] The component contains no authorization logic — every decision comes from an API response
- [ ] `npm run test`, `typecheck`, `lint`, and `build` pass

---

## Pitfalls

**Do not infer owner-only access purely by hiding the button with CSS.** Gate rendering in the component tree (conditional render, not `display: none`) — the earlier task files' server-side checks are the actual security boundary regardless, but a hidden-yet-present control invites confusion during review about where the real check lives.

**Do not re-fetch the entire share list after every add or revoke.** The mutation responses already carry the information needed to update local state; re-fetching adds latency and a visible flicker for no correctness benefit.

**Do not treat a `403` from this dialog's calls as a normal error path to design around.** If the entry point is gated correctly per §2, a `403` here should not occur in ordinary use — if it does in testing, that is a signal the gating logic (or the underlying permission data) is wrong, not that the dialog needs a nicer `403` message.

**Do not build a bulk-share or multi-email input.** `docs/design.md`'s scope is one email at a time; a bulk flow is unrequested complexity.

---

## References

- `docs/api-design.md` §3 — the three endpoints this dialog calls
- `docs/api-design.md` §2.3 — the `permission` field used to gate the entry point
- `docs/design.md` §9.3 — required UI states
- `docs/security.md` §3.4, §3.6 — owner-only enforcement and "client-side permission is UI only"
- `docs/architecture.md` §4.2 — share dialog as a client component
- Tasks 04, 05 — the endpoints this component is a thin layer over
