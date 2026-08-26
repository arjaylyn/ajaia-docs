# Task 11 — Dashboard Shell

**Phase:** 1 — Foundation
**Depends on:** 09, 10
**Blocks:** —

---

## Objective

Build the authenticated application shell — layout, header with the signed-in user's name, logout — and the `/documents` page rendering its empty state.

---

## Context

This task closes the phase. It is the one that proves the deliverable, because rendering the user's name requires **session + database + server rendering** all working together. Everything before this can pass its own tests while the pieces remain disconnected; this is where they meet.

The name must come from a database query resolved through the session. Hardcoding "Alice", or reading a name cached in the cookie, defeats the entire point of the task — and the cookie cannot contain a name anyway, since task 07 restricts the payload to `userId`.

No documents are built here. The empty state is the correct and complete Phase 1 result.

---

## Implementation

### 1. Layout — `src/app/(dashboard)/layout.tsx`

A **server component**. It resolves the current user once and passes it to the header.

```
layout
  ↓
getCurrentUser()
  ↓
null? → redirect("/login")
  ↓
render header + children
```

The `redirect` here is a defence-in-depth backstop behind middleware, and it covers a case middleware cannot: a session that decrypts correctly but references a user who no longer exists in the database. Middleware runs on Edge and cannot check that.

### 2. Header — `src/components/ui/header.tsx`

Per `docs/design.md` §9.1:

```
┌──────────────────────────────────────────────────────────────┐
│  Ajaia Docs                              Alice ▼             │
├──────────────────────────────────────────────────────────────┤
```

- Left: application name, linking to `/documents`
- Right: the signed-in user's name and a logout control

The name is passed in as a prop from the layout — the header does not query for it. One resolution per request.

### 3. Logout — `src/components/ui/logout-button.tsx`

A small client component:

```
onClick
  ↓
POST /api/auth/logout
  ↓
router.push("/login")
  ↓
router.refresh()
```

`router.refresh()` clears the cached server-component render. Without it, a back-navigation can briefly display the previous user's shell.

Use a `<button>`, not a link — logout mutates state and must be a `POST` (task 08).

### 4. Documents page — `src/app/(dashboard)/documents/page.tsx`

A server component. For Phase 1 it renders only the heading and the empty state:

```
┌──────────────────────────────────────────────────────────────┐
│  Ajaia Docs                              Alice ▼             │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  My Documents                              [+ New Document]  │
│                                                              │
│         You don't have any documents yet.                    │
│         Create one to get started.                           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

The "New Document" button may be rendered disabled or non-functional — Phase 2 wires it up. Do not build document creation here.

Do **not** render a "Shared with me" section yet. An empty section for a feature that does not exist is noise; Phase 4 adds it.

### 5. UI states

`docs/design.md` §9.3 requires four states on every data-backed view. For Phase 1's documents page:

| State | Phase 1 treatment |
|---|---|
| Loading | Not applicable — server-rendered with no client fetch |
| Empty | **Implemented now.** The default Phase 1 state |
| Error | Route-level `error.tsx` boundary |
| Loaded | Phase 2 |

Add `error.tsx` and `not-found.tsx` boundaries for the dashboard segment now, so failures render inside the shell rather than as an unstyled crash.

### 6. Root redirect

Make `/` redirect to `/documents`. Middleware then sends unauthenticated visitors on to `/login`, so the entry point behaves sensibly either way.

---

## Files Created

```
src/app/(dashboard)/layout.tsx
src/app/(dashboard)/documents/page.tsx
src/app/(dashboard)/error.tsx
src/app/(dashboard)/not-found.tsx
src/components/ui/header.tsx
src/components/ui/logout-button.tsx
src/app/page.tsx                        modified — redirect to /documents
tests/e2e/dashboard.spec.ts
```

---

## How to Test

### Manual — the full phase deliverable

```
Visit /            → redirected to /login
Log in as Alice    → land on /documents
Header shows       → "Alice"
Page shows         → empty state
Log in as Bob      → header shows "Bob"
Click logout       → back to /login
Visit /documents   → redirected to /login
```

Logging in as Bob and seeing "Bob" is the assertion that matters. If both users show the same name, the value is hardcoded or cached somewhere it should not be.

### E2E

```
Login as Alice → /documents → header contains "Alice"
Logout → /login → /documents redirects back to /login
Login as Bob → header contains "Bob"
```

### Edge case worth testing

Log in, then delete the user row from the database while the session is still valid, then reload. The layout's `getCurrentUser()` returns `null` and must redirect to `/login` rather than throwing. This is the case middleware structurally cannot catch.

---

## Acceptance Criteria

- [ ] `/documents` renders only for authenticated users
- [ ] The header displays the signed-in user's name **from the database**
- [ ] Logging in as different users shows different names
- [ ] The layout is a server component and resolves the user once per request
- [ ] The layout redirects to `/login` when `getCurrentUser()` returns `null`
- [ ] A valid session for a deleted user redirects rather than crashing
- [ ] Logout posts to the API, clears the session, and redirects
- [ ] `router.refresh()` is called after logout
- [ ] The empty state renders with helpful copy
- [ ] No "Shared with me" section is rendered
- [ ] `error.tsx` and `not-found.tsx` exist for the dashboard segment
- [ ] `/` redirects to `/documents`
- [ ] E2E tests pass
- [ ] `npm run build`, `typecheck`, and `lint` pass

---

## Pitfalls

**Do not hardcode the user name.** It is the one thing this task exists to prove.

**Do not put the name in the session cookie.** Task 07 restricts the payload to `userId` deliberately — cached user data goes stale and, for permissions, becomes a security bug.

**Do not skip the layout's redirect** on the assumption middleware covers it. Middleware cannot detect a deleted user.

**Do not fetch the user in both the layout and the page.** Resolve once in the layout and pass it down; duplicate queries on every render add up.

**Do not build document features here.** The empty state is the deliverable. Phase 2 owns creation and listing.

**Do not forget `router.refresh()` after logout.** Cached server output can briefly show the previous session's shell.

---

## References

- `docs/design.md` §9.1 — dashboard layout
- `docs/design.md` §9.3 — required UI states
- `docs/architecture.md` §4.2 — server vs. client components
- Task 07 — `getCurrentUser` and session payload constraints
