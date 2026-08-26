# Task 06 — Debounced Auto-Save Hook

**Phase:** 3 — Editor
**Depends on:** 02, 03
**Blocks:** 07, 08

---

## Objective

Build `src/hooks/use-autosave.ts`: an 800ms debounce from `editor` content changes to `PATCH /api/documents/:id`, with a sequence guard so a slow, superseded request cannot overwrite the result of a faster, later one.

---

## Context

`docs/design.md` §10 specifies the debounce and states the two properties this hook must not violate: it must not save on every keystroke, and the *last* edit must never be lost. Those two requirements are in tension — debouncing exists specifically to skip intermediate states, so the hook has to guarantee that skipping intermediate states never means skipping the final one.

The risk this guards against is out-of-order network responses. Auto-save fires repeatedly against the same endpoint as a user keeps typing across multiple debounce windows; nothing about HTTP guarantees the response to an earlier `PATCH` arrives before the response to a later one. Without an explicit guard, a slow first request resolving after a faster second request can flip the UI's "Saved ✓" status backward — or, once task 08 shares this hook for `title`, let one field's stale response mask a newer request touching the other field.

---

## Implementation

### 1. Debounce, keyed by the latest value

```ts
export function useAutosave(documentId: string, editor: Editor | null) {
  const [status, setStatus] = useState<"idle" | "saving" | "saved" | "error">("idle");
  const sequenceRef = useRef(0);
  const latestHandledRef = useRef(0);

  const save = useMemo(
    () =>
      debounce(async (payload: { title?: string; content?: TiptapDoc }) => {
        const mySequence = ++sequenceRef.current;
        if (payload.content) assertContentSize(payload.content);
        setStatus("saving");
        try {
          await patchDocument(documentId, payload);
          if (mySequence >= latestHandledRef.current) {
            latestHandledRef.current = mySequence;
            setStatus("saved");
          } // else: a newer request already resolved; this response is stale, discard it
        } catch {
          if (mySequence >= latestHandledRef.current) {
            latestHandledRef.current = mySequence;
            setStatus("error");
          }
        }
      }, 800),
    [documentId]
  );

  useEffect(() => {
    if (!editor) return;
    const onUpdate = () => save({ content: editor.getJSON() });
    editor.on("update", onUpdate);
    return () => editor.off("update", onUpdate);
  }, [editor, save]);

  return { status, save, flush: save.flush };
}
```

The guard is `mySequence >= latestHandledRef.current`, not simple response-arrival order — a request only updates UI state if no later request's response has already been handled. This is `docs/design.md` §10's "last-write-wins" limitation applied deliberately at the *client/UI* layer, distinct from the database-level last-write-wins `docs/architecture.md` AD-4 accepts across concurrent *users*.

### 2. Content pre-flight, not just server-side validation

`assertContentSize` (task 02) runs client-side before the request is issued. This is a UX improvement, not a security control — the server independently re-checks (`docs/security.md` §4) — but it means an oversized document fails fast with an actionable local error instead of waiting on a round trip to be told the same thing.

### 3. Why a library debounce with `.flush()`, not a hand-rolled `setTimeout`

Task 07 needs to flush a pending save synchronously before navigation; a hand-rolled debounce would need its own flush method reinvented. Use a debounce implementation (e.g. `lodash.debounce` or an equivalent small utility) that exposes `.flush()` and `.cancel()` natively.

### 4. Not rate-limited server-side, by design

Per `docs/security.md` §7, auto-save is deliberately not rate-limited at the API — the 800ms debounce is the bound, and a server-side throttle on top of it would surface as data loss to a fast typist. This hook is therefore the only place request frequency is controlled; do not add a second throttle in the route handler.

---

## Files Created

```
src/hooks/use-autosave.ts
tests/unit/use-autosave.test.ts
```

---

## How to Test

### Unit tests (fake timers)

| Case | Expected |
|---|---|
| Single edit, then 800ms elapses | Exactly one `PATCH` fires |
| Rapid edits within 800ms of each other | Exactly one `PATCH` fires, with the final content |
| Edit, wait 800ms, edit again | Two separate `PATCH` calls |
| A slow first request resolves after a faster second request | UI status reflects the second (later) request's result, not the first's |
| Request rejects | `status` becomes `"error"` |
| `flush()` called with a pending debounce | The `PATCH` fires immediately, not after 800ms |
| Content exceeding the size cap | `assertContentSize` throws before any network call is made |

### Manual

```
Type continuously for 3 seconds, watching the Network tab
  → zero PATCH requests fire until typing pauses
  → exactly one PATCH fires ~800ms after the last keystroke
```

---

## Acceptance Criteria

- [ ] Exactly one `PATCH` fires per 800ms pause in editing, regardless of keystroke count during the window
- [ ] The final edit in a burst is always the one sent — no edit is silently dropped
- [ ] A stale (superseded) response never overwrites the UI state set by a later response
- [ ] Client-side `assertContentSize` runs before the network request is issued
- [ ] `flush()` immediately sends any pending debounced save
- [ ] No additional server-side throttle is introduced on the `PATCH` route by this task
- [ ] `npm run test`, `npm run typecheck`, and `npm run lint` pass

---

## Pitfalls

**Do not use response-arrival order as the guard.** Two in-flight requests can resolve in either order regardless of which was sent first; the guard must compare against the highest sequence number *issued*, not merely "the last response I saw."

**Do not hand-roll `setTimeout`/`clearTimeout` for the debounce.** Task 07's flush-on-unload requirement needs a synchronous flush primitive; reimplementing one badly is a likely source of the exact dropped-final-edit bug §10 warns against.

**Do not skip the client-side size check "because the server checks anyway."** The server check is the actual security control; the client check exists purely so failure is fast and local rather than a round trip away.

**Do not add a server-side rate limit on `PATCH /api/documents/:id`.** `docs/security.md` §7 is explicit that this endpoint is bounded by the debounce, not by throttling, and a mismatched interval between client debounce and server throttle would manifest as intermittent, hard-to-reproduce save failures.

---

## References

- `docs/design.md` §10 — debounce timing, last-write-wins, and the "final edit is never lost" requirement
- `docs/architecture.md` §4.3 — editor owns state, application owns persistence timing
- `docs/architecture.md` AD-4 — last-write-wins as an accepted, documented limitation
- `docs/security.md` §4 — server-side size cap this hook pre-flights
- `docs/security.md` §7 — why auto-save has no server-side rate limit
- Task 02 — `assertContentSize`
- Task 03 — the `editor` instance whose `update` events drive this hook
- Task 07 — consumes `status` and `flush`
- Task 08 — reuses this hook for title changes
