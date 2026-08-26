# Task 08 — Create-Document Flow

**Phase:** 2 — Documents
**Depends on:** 05, 07
**Blocks:** 09, 11

---

## Objective

Wire the "+ New Document" control to a working creation flow: `create-document.tsx` and `/documents/new`, ending with the user landing on their new, empty document.

---

## Context

This enables the button Phase 1 task 11 shipped disabled and task 07 re-rendered but left inert. `docs/design.md` §9.1's mockup shows no dialog or title prompt for creation — clicking "+ New Document" produces an empty document immediately, matching `docs/product-scope.md` §3's P0 definition: "New empty document, owned by the creator."

**Design decision:** `/documents/new/page.tsx` is a server component that performs the create and redirects — it is not a form or a client-side `fetch` target. Creating a document requires no user input (no title prompt in the mockup), so there is nothing a client component would meaningfully own here; a server component can call `documentService.createDocument` directly during render and call `redirect()`, the same pattern the Phase 1 dashboard layout already uses for `getCurrentUser`. This also means the operation degrades correctly with JavaScript disabled — a plain navigation to `/documents/new` still creates a document, since the browser only ever sees a redirect, never a `fetch` call it has to make.

`create-document.tsx` is the client-side wrapper around the "+ New Document" link itself — it exists to give the control a pending/loading affordance during the round trip (a plain `<Link>` gives no feedback while the server component runs), not to perform the creation itself.

---

## Implementation

### 1. `src/app/(dashboard)/documents/new/page.tsx`

```
page (server component)
  ↓
getCurrentUser()          → null → redirect("/login")
  ↓
documentService.createDocument(user.id, {
  title: "Untitled document",
  content: toTiptapDoc(""),      // from task 01 — an empty paragraph doc
})
  ↓
redirect(`/documents/${doc.id}`)
```

The `getCurrentUser()` check here is the same defence-in-depth backstop Phase 1 task 11 added to the dashboard layout — middleware alone cannot catch a session that decrypts but points at a deleted user, and this route must not crash instead of redirecting.

Because creation takes no client input, there is no request body to validate and nothing for a malicious client to tamper with — the title and content are both fixed server-side defaults.

### 2. `src/components/documents/create-document.tsx`

A small client component wrapping the dashboard's "+ New Document" control. Uses a pending-transition state (`useTransition` or equivalent) around the navigation to `/documents/new` so the button shows a "Creating…" state instead of appearing to do nothing while the server component runs and redirects.

### 3. `src/app/(dashboard)/documents/page.tsx` (modified)

Replace the disabled placeholder button from task 07 with `<CreateDocumentButton />`.

---

## Files Created

```
src/app/(dashboard)/documents/new/page.tsx
src/components/documents/create-document.tsx
src/app/(dashboard)/documents/page.tsx    modified — wires the New Document button to the create flow
```

---

## How to Test

### Manual

```
Log in as Alice
Click "+ New Document"     → brief "Creating…" state, then redirected to /documents/:id
Dashboard → new document appears under "My Documents", titled "Untitled document"
Log out; visit /documents/new directly  → redirected to /login, no document created
```

| Case | Expected |
|---|---|
| Authenticated click | New document created, owned by the session user, redirect to its page |
| Unauthenticated navigation to `/documents/new` | Redirect to `/login`; no row created |
| JavaScript disabled, direct navigation to `/documents/new` | Still creates and redirects — no client script required |
| Two rapid clicks | At most the number of documents equal to navigations that actually complete — no client-side double-submit path exists since there is no form to double-submit |

---

## Acceptance Criteria

- [ ] `/documents/new` creates a document owned by the session user and redirects to `/documents/:id`
- [ ] The created document's title and content come only from server-side defaults — no client input is accepted
- [ ] `/documents/new` calls `getCurrentUser()` itself rather than relying on middleware alone
- [ ] The "+ New Document" control shows a pending state during the round trip
- [ ] Visiting `/documents/new` unauthenticated redirects to `/login` without creating a document
- [ ] `npm run build`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not accept a client-supplied title or content for creation.** The mockup in `docs/design.md` §9.1 has no such step, and accepting one here would mean validating and sanitizing input this task does not need to handle at all.

**Do not implement creation as a client-side `fetch` when a server-component redirect does the same job with less code.** A client fetch would need its own loading state, its own error handling, and its own redirect logic — all of which `redirect()` in a server component provides for free.

**Do not skip `getCurrentUser()` inside `new/page.tsx`.** Relying on middleware alone repeats the exact gap Phase 1 task 11 identified: a session that decrypts but references a deleted user must redirect, not crash.

---

## References

- `docs/design.md` §9.1 — dashboard mockup, no creation dialog
- `docs/product-scope.md` §3 — "Create document: New empty document, owned by the creator"
- `docs/design.md` §11 — `app/(dashboard)/documents/new/page.tsx` route location
- Phase 1 task 11 — the disabled-button precedent and the layout-level `getCurrentUser()` backstop pattern
- Task 01 — `toTiptapDoc` used to build the default empty content
