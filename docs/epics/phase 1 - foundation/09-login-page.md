# Task 09 — Login Page

**Phase:** 1 — Foundation
**Depends on:** 08
**Blocks:** 11

---

## Objective

Build the login page at `/login` matching the layout in `docs/design.md` §5.1, with all four required UI states.

---

## Context

This is the first UI in the application and the first place `docs/design.md` §9.3 applies: **every data-backed view handles loading, empty, error, and loaded explicitly.** For a form, "empty" is the initial state and "loading" is the in-flight submission.

Getting this right here matters because it is the pattern the dashboard and editor copy. A login form that silently does nothing while a request is in flight is the exact class of unfinished-feeling UI the phase is meant to avoid.

---

## Implementation

### 1. Page — `src/app/(auth)/login/page.tsx`

Target layout:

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

A centred card on a plain background. This is deliberately unremarkable — effort belongs in the editor and sharing flows.

The route group `(auth)` means the URL is `/login`, not `/auth/login`.

### 2. Client component

The form is a client component (`"use client"`) — it needs local state for inputs, submission status, and errors.

State to track:

| State | Purpose |
|---|---|
| `email`, `password` | Controlled inputs |
| `isSubmitting` | Disables the button, shows in-flight text |
| `error` | Message from a failed attempt |

### 3. Submit behaviour

```
onSubmit
  ↓
preventDefault
  ↓
clear previous error, set isSubmitting
  ↓
POST /api/auth/login
  ↓
ok?     → router.push("/documents"); router.refresh()
  ↓
not ok? → read error.message from the response body, display it
  ↓
finally → clear isSubmitting
```

`router.refresh()` after the push matters: the dashboard is a server component, and without a refresh it may render from a cache produced before the session cookie existed.

### 4. Error display

Show the server's `error.message` verbatim. For bad credentials that is "Invalid email or password." — deliberately identical for unknown email and wrong password (`docs/security.md` §2.3).

**Do not** add client-side logic that tries to be more helpful, such as checking whether the email "looks registered." That would reintroduce the enumeration oracle the API carefully avoids.

Handle the network-failure case separately with a generic "Something went wrong. Please try again." — a fetch rejection has no server message to display.

### 5. Required states

| State | Treatment |
|---|---|
| Initial | Empty fields, button enabled |
| Submitting | Button disabled, label "Signing in…", inputs disabled |
| Error | Message above the form, fields retained, button re-enabled |
| Success | Redirect to `/documents` |

Retaining the entered email on error is a small thing that materially affects how finished the app feels.

### 6. Accessibility and browser behaviour

- `<label>` elements properly associated with inputs — not placeholder-only fields
- `type="email"` and `type="password"` so browsers offer autofill and mask correctly
- `autoComplete="email"` and `autoComplete="current-password"`
- A real `<form>` with `onSubmit`, so Enter submits
- Error container with `role="alert"` so screen readers announce it
- Autofocus the email field

### 7. Credentials are not shown in the UI

`docs/design.md` §5.1 is explicit: test credentials live in `README.md` under **Test Accounts**, never rendered on the page. Do not add a "demo login" button or pre-fill the password.

---

## Files Created

```
src/app/(auth)/login/page.tsx
src/app/(auth)/layout.tsx            optional — centring shell
src/components/ui/button.tsx         optional
src/components/ui/input.tsx          optional
tests/unit/login-form.test.tsx
tests/e2e/login.spec.ts
```

---

## How to Test

### Manual

1. `/login` renders the form
2. Valid credentials → redirect to `/documents`
3. Wrong password → error shown, email retained, no redirect
4. Unknown email → **the same message**
5. Malformed email → the request is rejected and the error surfaces
6. Enter key submits
7. Button is disabled and labelled "Signing in…" during submission
8. Tab order is email → password → button

### Component tests

- Renders labelled email and password inputs
- Submitting calls the endpoint with the entered values
- An error response renders the message
- The button is disabled while in flight
- The password input has `type="password"`

### E2E

```
Navigate to /login
 ↓
Fill alice@example.com / Password123!
 ↓
Submit
 ↓
Land on /documents with a session cookie set
```

Plus the negative path: wrong password stays on `/login` with a visible error.

---

## Acceptance Criteria

- [ ] `/login` renders the layout from `docs/design.md` §5.1
- [ ] Valid credentials redirect to `/documents`
- [ ] `router.refresh()` is called so the server component sees the new session
- [ ] Invalid credentials show the server message and do not redirect
- [ ] Unknown email and wrong password are indistinguishable in the UI
- [ ] Network failure shows a generic message
- [ ] All four UI states are implemented
- [ ] Email is retained after a failed attempt
- [ ] Inputs have associated `<label>` elements
- [ ] Correct `type` and `autoComplete` attributes
- [ ] Enter submits the form
- [ ] Errors are announced via `role="alert"`
- [ ] **No credentials appear anywhere in the UI**
- [ ] Component and E2E tests pass
- [ ] `typecheck` and `lint` pass

---

## Pitfalls

**Do not pre-fill credentials or add a demo-login button.** It is convenient and it is explicitly excluded by the design.

**Do not skip `router.refresh()`.** The redirect will appear to work and then the dashboard will render as though logged out — a confusing bug to trace.

**Do not disambiguate login errors client-side.** The API is careful not to reveal whether an email is registered; do not undo that in the UI.

**Do not use placeholders instead of labels.** Placeholders vanish on input and are not reliably announced by screen readers.

**Do not forget to re-enable the button in a `finally`.** On an unhandled error the form would otherwise stay permanently disabled.

---

## References

- `docs/design.md` §5.1 — login layout and the no-credentials rule
- `docs/design.md` §9.3 — required UI states
- `docs/api-design.md` §5.1 — login endpoint contract
- `docs/security.md` §2.3 — uniform error messaging
