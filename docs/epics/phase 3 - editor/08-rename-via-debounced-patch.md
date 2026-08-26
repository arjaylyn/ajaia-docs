# Task 08 — Rename via the Same Debounced PATCH Path

**Phase:** 3 — Editor
**Depends on:** 06
**Blocks:** 10

---

## Objective

Move title editing onto `use-autosave.ts`'s debounce and status machinery, so renaming and content edits share one save path and one status indicator, per `docs/design.md` §10's "rename shares the same path."

---

## Context

Phase 2 already built inline title editing against `PATCH /api/documents/:id` — `docs/api-design.md` §2.4 explicitly designs the endpoint so "either field may be sent alone." What Phase 2 could not build yet is the *shared* debounce this task requires, because `use-autosave.ts` did not exist until task 06. This task is a deliberate refactor: unify title saves onto the same 800ms debounce, the same sequence guard, and the same `SaveStatus` component that content edits now use, rather than maintaining two independent save mechanisms with two different failure behaviors.

The risk this guards against is a title save and a content save racing each other. Both fields go through the same endpoint and the same document row; if they used separate debounce timers, a fast title edit and a fast content edit made moments apart could produce two overlapping in-flight `PATCH` requests whose responses arrive out of order, each unaware of the other's field — exactly the class of bug task 06's sequence guard was built to prevent, reintroduced by accident through two request pipelines instead of one.

---

## Implementation

### 1. Extend `use-autosave.ts` to accept a title source

```ts
export function useAutosave(documentId: string, editor: Editor | null) {
  // ...unchanged debounce/sequence-guard core from task 06...
  const pendingRef = useRef<{ title?: string; content?: TiptapDoc }>({});

  const scheduleTitleSave = useCallback((newTitle: string) => {
    pendingRef.current = { ...pendingRef.current, title: newTitle };
    save(pendingRef.current);
  }, [save]);

  const scheduleContentSave = useCallback((content: TiptapDoc) => {
    pendingRef.current = { ...pendingRef.current, content };
    save(pendingRef.current);
  }, [save]);

  return { status, scheduleTitleSave, scheduleContentSave, flush: save.flush };
}
```

`pendingRef` accumulates whichever fields changed since the last flush, so a title edit and a content edit landing inside the same 800ms window coalesce into a **single** `PATCH` carrying both — rather than two separate requests that could still race each other under one debounce timer if triggered independently.

### 2. Title input in the editor header

Add the title `<input>` to `document-editor.tsx`'s header (established in task 07), calling `scheduleTitleSave` on change:

```tsx
<input
  className="document-editor__title"
  defaultValue={initialTitle}
  onChange={(e) => scheduleTitleSave(e.target.value)}
  aria-label="Document title"
/>
```

This replaces whatever standalone rename mechanism Phase 2 built for the document route. Audit `[id]/page.tsx` and any Phase 2 title component for an independent save call (e.g., an on-blur `PATCH`) and remove it — two live save paths writing to the same field is strictly worse than one.

### 3. Validation stays server-side and unchanged

Title length validation (1–200 characters, `docs/api-design.md` §7) is unaffected by this task — the Zod schema at the route boundary is Phase 2's, and this task only changes *when* and *through what mechanism* the client sends the request, not what the server accepts. An empty title should still be rejected with `422`, surfaced through the same `SaveStatus` error state content edits use.

### 4. Empty-body guard still applies

`docs/api-design.md` §7 notes the update schema `.refine`s against an entirely empty `PATCH` body. Because `pendingRef` only ever contains fields that actually changed, this task's `save` call can never accidentally produce an empty body — but confirm it in a test, since a coalescing bug that clears `pendingRef` too early could reintroduce exactly that request.

### 5. Locating the original rename implementation

The exact Phase 2 file that implemented the original rename control is not guessed here — locate it via `docs/design.md` §11's `components/documents/` listing, and grep for the existing title `PATCH` call before removing it, so the audit in Implementation §2 is against the real file rather than an assumption.

---

## Files Created

```
src/hooks/use-autosave.ts                       modified — scheduleTitleSave, scheduleContentSave, field coalescing
src/components/editor/document-editor.tsx       modified — title input in the header, wired to scheduleTitleSave
tests/unit/use-autosave.test.ts                 modified — coalesced title+content cases
```

---

## How to Test

### Manual

```
Rename a document, wait 800ms                → title saves, "Saved ✓" appears
Rename, then immediately edit content         → both changes land in a single PATCH request (check the Network tab body)
Rename to an empty string                     → error state renders; previous title is not lost visually until corrected
Reload after a successful rename              → new title persists
```

### Unit tests

| Case | Expected |
|---|---|
| Title change only | Single `PATCH` with `{ title }`, no `content` key |
| Content change only | Single `PATCH` with `{ content }`, no `title` key |
| Title and content changed within the same 800ms window | Single `PATCH` with both fields |
| Title changed, then title changed again before 800ms elapses | One `PATCH`, final title value |
| Empty title | Client allows the request (server is the source of truth); `422` response surfaces via `SaveStatus` |

---

## Acceptance Criteria

- [ ] Title edits go through `use-autosave.ts`, not a separate save mechanism
- [ ] Title and content edits inside the same debounce window coalesce into one `PATCH`
- [ ] The `SaveStatus` indicator reflects title save failures identically to content save failures
- [ ] Any Phase 2 standalone rename save path is removed, not left running alongside this one
- [ ] Title validation (1–200 characters) remains enforced server-side, unchanged
- [ ] The empty-body `.refine` guard is never triggered by this hook's request construction
- [ ] `npm run test`, `npm run typecheck`, and `npm run lint` pass

---

## Pitfalls

**Do not give title its own debounce timer.** A second timer reintroduces the exact request-ordering race task 06's sequence guard was built to close — the fix belongs in one shared debounce with field coalescing, not two independent ones.

**Do not leave Phase 2's original rename save path running.** Two live writers to `title` racing each other is a strictly worse bug than the one this task fixes.

**Do not send an empty `PATCH` body if all pending fields turn out unchanged.** Confirm `pendingRef` is only populated by fields that actually changed, not merely touched.

**Do not add client-side title validation that duplicates or diverges from the server's.** The server's Zod schema (`docs/api-design.md` §7) is authoritative; client-side length hints are fine, client-side rejection that disagrees with the server is not.

---

## References

- `docs/design.md` §10 — "rename shares the same path"
- `docs/api-design.md` §2.4 — `PATCH` accepts either field independently
- `docs/api-design.md` §7 — title bounds and the empty-body `.refine`
- Task 06 — the debounce and sequence-guard core this task extends
- Task 07 — the header and `SaveStatus` component this task's title input shares
