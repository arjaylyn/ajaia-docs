# Task 11 — Loading, Empty, and Error States

**Phase:** 2 — Documents
**Depends on:** 07, 08, 09, 10
**Blocks:** 12

---

## Objective

Complete the four required UI states (`docs/design.md` §9.3 — loading, empty, error, loaded) across every view this phase introduced: the dashboard list, `/documents/new`, and `/documents/:id`.

---

## Context

`docs/design.md` §9.3 requires all four states explicitly for every data-backed view. Tasks 07–10 built the loaded and (for the dashboard) empty states as they went; this task is the audit-and-complete pass that stops those states from being retrofitted piecemeal onto views that shipped without them — the same discipline Phase 1 task 11 applied to the empty dashboard, now extended to three real, data-dependent routes.

This task is implemented and manually verified rather than unit-tested, in line with `docs/testing-strategy.md` §6's explicit exclusion of individual UI components from the test plan; task 12's E2E suite is what exercises these states as part of real flows.

---

## Implementation

### 1. `src/app/(dashboard)/documents/loading.tsx`

Next.js route-segment loading convention (the same mechanism Phase 1 chose for `error.tsx`/`not-found.tsx`). Renders a skeleton grid matching `document-card.tsx`'s layout while the server component resolves `documentService.listDocuments`.

### 2. `src/app/(dashboard)/documents/[id]/loading.tsx`

A skeleton for the title bar and textarea area while the document page resolves.

### 3. `src/app/(dashboard)/documents/[id]/error.tsx`

Segment-level error boundary. Catches whatever `ForbiddenError` (or any unexpected error) task 09's page lets propagate and renders a fixed, safe message — "You don't have access to this document." for the expected case, a generic failure message otherwise. It must never render the thrown error's raw `.message` for an *unexpected* error, per `docs/security.md` §10 — only the known, safe `ForbiddenError` message is ever shown verbatim, because that message was already written to be safe in task 04.

### 4. `src/app/(dashboard)/documents/[id]/not-found.tsx`

Rendered via `notFound()` from task 09's page for a missing document. Text and styling must be visibly distinct from `error.tsx`'s content — "This document doesn't exist" vs. "You don't have access" — mirroring the distinction `docs/api-design.md` §6.2 draws between the two statuses at the API level.

### 5. `src/app/(dashboard)/documents/new/loading.tsx`

A brief "Creating your document…" view shown while task 08's server component performs the create-and-redirect. Without this, a slow request leaves the browser on a blank tab with no feedback.

### 6. Empty State — Verification, Not a New File

Confirm `document-list.tsx` (task 07) already renders the Phase 1 empty-state copy when `owned.length === 0`. No new file; this step is a check.

### 7. Client-Side Error Surfaces — Verification and Gap-Filling

Confirm task 09's Save button and task 10's rename both show a visible inline failure (not a silent console log) on a non-2xx response. If either task shipped without one, add it here — this is the natural place to close that gap since it is explicitly about the "error" state requirement.

---

## Files Created

```
src/app/(dashboard)/documents/loading.tsx
src/app/(dashboard)/documents/[id]/loading.tsx
src/app/(dashboard)/documents/[id]/error.tsx
src/app/(dashboard)/documents/[id]/not-found.tsx
src/app/(dashboard)/documents/new/loading.tsx
```

---

## How to Test

### Manual

```
Throttle the network (DevTools) → visiting /documents shows the skeleton before the list
Visit /documents/<not-owned-id> as Charlie  → distinct "no access" message, no content
Visit /documents/<nonexistent-id>            → distinct "not found" message
Stop the dev server mid-save                 → Save button shows an error, text is retained
Click "+ New Document" on a throttled network → "Creating your document…" appears briefly
```

| View | Loading | Empty | Error | Loaded |
|---|---|---|---|---|
| `/documents` | Skeleton grid | Phase 1 empty-state copy | Segment `error.tsx` (inherited from Phase 1) | Real cards |
| `/documents/new` | "Creating your document…" | N/A — always redirects | Segment `error.tsx` (inherited from Phase 1) | N/A — redirects before rendering |
| `/documents/:id` | Title/textarea skeleton | N/A — a document always has content, even if empty | Distinct 403 (`error.tsx`) vs 404 (`not-found.tsx`) | Editable textarea + title |

---

## Acceptance Criteria

- [ ] `/documents` shows a loading skeleton distinct from its loaded and empty states
- [ ] `/documents/:id`'s 403 and 404 states are visually and textually distinguishable
- [ ] `error.tsx` never renders an unexpected error's raw message — only the pre-written safe message for `ForbiddenError`
- [ ] `/documents/new` shows a loading state during the create-and-redirect
- [ ] Save (task 09) and rename (task 10) both surface a visible error on failure, confirmed or fixed in this task
- [ ] All loading states are server-rendered Suspense fallbacks, not client-mounted spinners
- [ ] `npm run build`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not let `error.tsx` echo an unexpected error's raw message.** `docs/security.md` §10 forbids leaking internal detail; only the safe, pre-written `ForbiddenError` message is ever shown as-is.

**Do not conflate the 403 and 404 pages.** They must read differently to the user, exactly as `docs/api-design.md` §6.2 keeps them differently coded at the API layer — collapsing them into one generic "Something went wrong" page erases information the API deliberately preserves.

**Do not implement loading states as client-mounted spinners that flash after hydration.** Use the Next.js route-segment `loading.tsx` convention so the fallback is part of the server-rendered response, not a second render pass.

---

## References

- `docs/design.md` §9.3 — the four required states
- `docs/api-design.md` §6.2 — the 403-vs-404 distinction this task makes visible in the UI
- `docs/security.md` §10 — no leaking unexpected error detail
- `docs/testing-strategy.md` §6 — why this task is manually verified, not unit-tested
- Phase 1 task 11 — the `error.tsx`/`not-found.tsx` precedent for the dashboard segment
