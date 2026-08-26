# Task 07 — Save Status Indicator, Failure State, and Flush-on-Navigate

**Phase:** 3 — Editor
**Depends on:** 06
**Blocks:** 10

---

## Objective

Render the `Saving… → Saved ✓` header status from `use-autosave.ts`'s `status`, add a distinct failure state with a retry control, and flush any pending save before route navigation or tab close.

---

## Context

`docs/design.md` §10 requires "visible status" and a "distinct failure state... with a retry affordance," and separately requires a pending save to be "flushed before route change or unload." Task 06 built the state machine and the flush primitive; this task is where a reviewer actually sees the guarantee — an auto-save system with no visible status is, from the user's seat, indistinguishable from one that silently loses work.

The risk this guards against is exactly that: silent data loss on navigation. A user who edits a document and immediately clicks back to the document list, or closes the tab, must not lose the edit inside the still-pending 800ms window. This is the one behavior in the phase that is easy to get right in the common case (stay on the page, wait, see "Saved") and easy to miss in the case that actually matters (leave immediately).

---

## Implementation

### 1. `src/components/editor/save-status.tsx`

```tsx
"use client";
export function SaveStatus({ status, onRetry }: { status: AutosaveStatus; onRetry: () => void }) {
  switch (status) {
    case "saving": return <span className="save-status save-status--saving">Saving…</span>;
    case "saved": return <span className="save-status save-status--saved">Saved ✓</span>;
    case "error": return (
      <span className="save-status save-status--error">
        Couldn't save. <button type="button" onClick={onRetry}>Retry</button>
      </span>
    );
    default: return null; // "idle" — nothing to report before the first edit
  }
}
```

Rendered in `document-editor.tsx`'s header, alongside the title (task 08), matching `docs/design.md` §9.2's mockup layout of `Untitled document ... Saved ✓`.

### 2. Retry re-sends the same payload, not a fresh debounce

```ts
const onRetry = () => save.flush(); // re-invokes with the last-known pending payload
```

Retry must not wait another 800ms — the user has already explicitly asked for the save to happen now. Extend `use-autosave.ts`'s closure to retain the last-attempted payload so retry re-issues it directly, rather than re-reading `editor.getJSON()` fresh: if the user has since made further edits, those are already queued on their own debounce and will save on their own schedule, so retry should resend specifically what failed.

### 3. Flush on unmount

```ts
useEffect(() => () => { save.flush(); }, [save]);
```

Placed in `document-editor.tsx`, this covers every navigation path away from the editor route via React's own unmount lifecycle, rather than requiring every link or button that might navigate away to remember to call flush explicitly.

### 4. Flush on tab close / reload

```ts
useEffect(() => {
  const onBeforeUnload = () => { save.flush(); };
  window.addEventListener("beforeunload", onBeforeUnload);
  return () => window.removeEventListener("beforeunload", onBeforeUnload);
}, [save]);
```

`beforeunload` cannot reliably await an in-flight async request — the browser may terminate the page before a `fetch` completes. Use `navigator.sendBeacon` (or `fetch` with `keepalive: true`) for the flushed request specifically inside this handler, since both survive page teardown in a way a normal `fetch` does not.

### 5. What "flush" does not do

Flushing sends whatever the debounce currently holds; it does not retroactively recover an edit made *after* the flush was triggered (e.g., a keystroke during the unload handler itself). This is an accepted limitation — the debounce interval is 800ms and unload handlers run synchronously, so the realistic window for this to matter is a fraction of a second, versus the alternative of blocking every navigation on a network round trip.

---

## Files Created

```
src/components/editor/save-status.tsx
src/components/editor/document-editor.tsx      modified — render SaveStatus, wire flush-on-unmount and beforeunload
src/hooks/use-autosave.ts                      modified — retain last payload for retry
tests/unit/save-status.test.tsx
```

---

## How to Test

### Manual

```
Edit a document, wait 800ms           → header shows "Saving…" then "Saved ✓"
Stop the dev server mid-edit           → header shows the error state with a Retry button
Restart the server, click Retry        → save succeeds, header returns to "Saved ✓"
Edit, then immediately navigate away   → Network tab shows the PATCH still fires
Edit, then immediately close the tab   → reopen the document; the edit persisted
```

### Component tests

| Case | Expected |
|---|---|
| `status="saving"` | Renders "Saving…" |
| `status="saved"` | Renders "Saved ✓" |
| `status="error"` | Renders the error message and a Retry button |
| Click Retry | Calls the retry handler with the previously failed payload |
| Unmount `document-editor.tsx` with a pending debounce | `save.flush()` is called |
| `beforeunload` fires with a pending debounce | The flush request uses `sendBeacon` or `keepalive: true` |

---

## Acceptance Criteria

- [ ] The header cycles `Saving… → Saved ✓` matching `docs/design.md` §9.2
- [ ] A failed save renders a visually distinct state with a working Retry control
- [ ] Retry re-sends the payload that failed, not a freshly re-read (possibly different) value
- [ ] Unmounting the editor flushes any pending debounced save
- [ ] A `beforeunload` handler flushes a pending save using a teardown-safe transport
- [ ] No edit is lost when navigating away or closing the tab within the 800ms debounce window
- [ ] `npm run test`, `npm run typecheck`, and `npm run lint` pass

---

## Pitfalls

**Do not rely on a plain `fetch` inside `beforeunload`.** Browsers do not guarantee an in-flight `fetch` completes once the page begins unloading; use `sendBeacon` or `fetch(..., { keepalive: true })`.

**Do not re-read `editor.getJSON()` on retry.** If the user made further edits after the failed save, retry should resend what actually failed — the newer content is already queued on its own debounce and will save on its own schedule.

**Do not restart the 800ms timer on retry.** A user clicking Retry is asking for an immediate resend, not another debounce window.

**Do not assume `<Link>` navigation triggers a React unmount synchronously before the browser navigates.** Prefer the `useEffect` cleanup (fires on unmount) over trying to intercept every possible navigation trigger by hand.

---

## References

- `docs/design.md` §10 — visible status, failure state with retry, flush-on-navigate
- `docs/design.md` §9.2 — header layout showing title alongside save status
- Task 06 — `status`, `save`, and `flush` this task renders and wires
- Task 08 — the header this task builds also hosts the title input
