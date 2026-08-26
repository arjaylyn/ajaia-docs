# Task 09 — Document Page With Textarea Editing and Explicit Save

**Phase:** 2 — Documents
**Depends on:** 06, 08
**Blocks:** 10, 11

---

## Objective

Build `/documents/:id` so a user can view a document's content in a plain `<textarea>` and save changes explicitly via a Save button — no debounce, no auto-save.

---

## Context

This is the task that proves the phase's deliverable end to end: create → save → list → open. `docs/design.md` §15 states Phase 2's scope plainly — "plain textarea content" — and §10's 800ms-debounce auto-save is explicitly scoped to Phase 3 ("Swap in Tiptap ... then add debounced auto-save"). **This task must not implement a debounce.** Saving happens only when the user clicks Save; there is no timer, no keystroke listener triggering a network call.

**Design decision:** the editing surface lives at `src/components/editor/document-editor.tsx` — the same file path `docs/design.md` §11 assigns to the *Tiptap* editor. This is intentional, not a naming collision: Phase 3 is described as "swap in Tiptap" (§15), which reads most literally as swapping the implementation behind an existing seam, not replacing a file. Building the seam now — a component that takes `{ documentId, title, initialContent, permission }` and owns save behavior — means `documents/[id]/page.tsx` does not change when Phase 3 lands; only `document-editor.tsx`'s internals do. This is a judgment call: `docs/design.md` §11 does not spell out a Phase-2-specific filename, and this reading was chosen to make the Phase 3 transition additive, consistent with `docs/architecture.md` §4.3's framing of editor state ownership as a stable seam.

The content stored server-side is still the Tiptap-shaped JSON from task 01 — the textarea edits a plain string that is converted at the component boundary via `toTiptapDoc`/`fromTiptapDoc`, never persisted as a bare string.

---

## Implementation

### 1. `src/app/(dashboard)/documents/[id]/page.tsx`

```
page (server component)
  ↓
getCurrentUser()                → null → redirect("/login")
  ↓
documentService.getDocument(id, user.id)
  NotFoundError   → notFound()          (Next.js — renders not-found.tsx, task 11)
  ForbiddenError  → rethrow             (renders error.tsx, task 11)
  ↓
render <DocumentEditor documentId title initialText={fromTiptapDoc(content)} permission />
```

A `403`/`404` here is a page failure, not inline UI — it must not be caught and rendered as "empty document." `NotFoundError` is translated to Next's `notFound()` explicitly (so the dedicated `not-found.tsx` renders); `ForbiddenError` is left to propagate into the segment's `error.tsx` boundary, since Next.js's error boundary cannot reliably distinguish thrown custom error classes across the server/client boundary — the practical split is "known missing → `notFound()`, anything else thrown → `error.tsx`."

Title is rendered as static text in this task; task 10 makes it editable.

### 2. `src/components/editor/document-editor.tsx`

Client component. Props: `{ documentId: string; initialText: string; permission: "OWNER" | "EDIT" | "VIEW" }`.

```
local state: text = initialText, status = "idle" | "saving" | "saved" | "error"
   ↓
onClick Save (disabled while status === "saving"):
   PATCH /api/documents/:id  { content: toTiptapDoc(text) }
      200 → status = "saved" (with updatedAt)
      4xx → status = "error", show message, keep local text intact
```

If `permission === "VIEW"`, render the textarea `disabled` and hide the Save button — dead code in Phase 2 since only `OWNER` is reachable without sharing, but the branch already matches the shape `docs/api-design.md` §2.3 returns, so Phase 4 needs no changes here.

Status text next to the title mirrors the mockup's "Saved ✓" language from `docs/design.md` §9.2, without the debounce behavior that mockup otherwise implies — an explicit click is what triggers the transition to "Saving…".

---

## Files Created

```
src/app/(dashboard)/documents/[id]/page.tsx
src/components/editor/document-editor.tsx
```

---

## How to Test

### Manual

```bash
curl -i -X PATCH http://localhost:3000/api/documents/<id> \
  -H "Content-Type: application/json" -H "Cookie: ajaia_session=<alice>" \
  -d '{"content":{"type":"doc","content":[{"type":"paragraph","content":[{"type":"text","text":"Hello"}]}]}}'
```

```
Open /documents/:id as the owner
Type into the textarea
Click Save                → status shows "Saved"
Reload the page            → the typed text is still there
```

| Case | Expected |
|---|---|
| Owner opens and saves | `200`, content persists across reload |
| Unrelated user navigates directly to the URL | `403` boundary renders, no textarea, no content visible |
| Nonexistent ID | `404` boundary renders |
| Save request fails (e.g. server stopped) | Status shows an error, typed text is not lost |
| Multi-line input | Each line round-trips as its own paragraph after reload |

---

## Acceptance Criteria

- [ ] No debounce, timer, or keystroke-triggered network call exists anywhere in `document-editor.tsx`
- [ ] Save is triggered only by an explicit user action (button click)
- [ ] Content round-trips through `toTiptapDoc`/`fromTiptapDoc` from task 01 — no second, divergent conversion is written here
- [ ] A `403` from the service renders the error boundary, not a blank or broken editor
- [ ] A `404` from the service calls `notFound()` and renders the not-found boundary
- [ ] A failed save shows a visible error state and does not discard the user's typed text
- [ ] `VIEW` permission disables the textarea and hides Save (even though unreachable in Phase 2)
- [ ] `npm run build`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not implement a debounced auto-save here.** `docs/design.md` §10 scopes it to Phase 3 explicitly; adding it now means Phase 3 has to remove and redo behavior instead of adding it.

**Do not let a `403`/`404` render as an empty or broken editor.** Let the thrown error reach the segment boundary (task 11) rather than catching it in the page and rendering a fallback inline — the distinction between "no document" and "no access" must stay visible per `docs/api-design.md` §6.2.

**Do not write a second plain-text/Tiptap conversion in this component.** Reuse `toTiptapDoc`/`fromTiptapDoc` from task 01 exactly; a local reimplementation here would drift from the rule Phase 5's importer also depends on.

---

## References

- `docs/design.md` §10, §15 — auto-save scoped to Phase 3; Phase 2 scope is "plain textarea content"
- `docs/design.md` §9.2 — editor status-text mockup (borrowed for wording, not for debounce behavior)
- `docs/api-design.md` §2.3, §2.4 — `GET`/`PATCH` contracts this component calls
- `docs/architecture.md` §4.2, §4.3 — client component for interactive editors; editor state ownership as a stable seam
- `docs/security.md` §3.6 — `permission` is a UI hint only, never trusted for enforcement
- Task 01 — content conversion helpers
