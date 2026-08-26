# Epic — Phase 3: Editor
**Source:** docs/design.md §15
**Deliverable:** Tiptap replaces the Phase 2 textarea (bold, italic, underline, H1/H2, lists, undo/redo), and edits auto-save on an 800ms debounce with a visible status.
---
## 1. Goal
At the end of Phase 3, `/documents/:id` renders a real rich-text editor in place of Phase 2's `<textarea>`. The toolbar toggles bold, italic, underline, H1/H2, bullet and ordered lists, and undo/redo. Content round-trips as Tiptap/ProseMirror JSON through the exact same `PATCH /api/documents/:id` contract Phase 2 built and validated — this phase changes the editing surface, not the persistence contract. Edits auto-save 800ms after the user stops typing, with a header status that cycles `Saving… → Saved ✓`, a distinct failure state with retry, and a guarantee that a pending save is flushed before navigation or unload. Renaming the title goes through the same debounced path as content.
What deliberately does not exist yet: no VIEW-vs-EDIT enforcement, because sharing does not exist until Phase 4 — every document a user can open in Phase 3 is one they own. The editor gains a genuine read-only rendering mode as a capability, but nothing wires it to a real permission. Import (Phase 5) does not exist, so typing is the only way content enters a document.
---
## 2. Why This Order
Phase 2 already proved persistence, ownership, and the `PATCH` contract with a `<textarea>`. Phase 3's job is narrower than it looks: swap the content *editing surface* without touching the *persistence contract* Phase 2 validated. That is why the deliverable explicitly separates "swap in Tiptap" from "add debounced auto-save" — the editor-construction risk and the save-timing risk are different problems, and tasks 01–05 (editor, schema, toolbar) are sequenced before 06–08 (save timing) so a bug in one is never confused for a bug in the other.
Editor before sharing: Phase 4 needs something worth sharing, and VIEW-mode enforcement needs an editor already capable of being read-only. Building that capability now — unused, but tested — means Phase 4 only has to supply the right boolean, not modify the editor.
Editor before import: Phase 5's importer produces Tiptap JSON as its output. Validating that output requires the schema this phase defines to already exist.
---
## 3. Task Index
| # | Task | Depends on |
|---|---|---|
| 01 | Tiptap installation and the constrained extension set | — |
| 02 | Tiptap JSON validation and serialization helpers | 01 |
| 03 | The editor component | 01, 02 |
| 04 | The toolbar | 03 |
| 05 | Undo/redo and keyboard shortcuts | 04 |
| 06 | Debounced auto-save hook | 02, 03 |
| 07 | Save status indicator and flush-on-navigate | 06 |
| 08 | Rename via the same debounced PATCH path | 06 |
| 09 | Read-only editor mode | 03, 04 |
| 10 | Editor component tests and the E2E formatting-persistence flow | 05, 07, 08, 09 |
### Dependency Graph
```mermaid
flowchart LR
  T01["01 Extensions"] --> T02["02 Validation + Serialization"]
  T01 --> T03["03 Editor component"]
  T02 --> T03
  T03 --> T04["04 Toolbar"]
  T04 --> T05["05 Undo/redo + shortcuts"]
  T02 --> T06["06 Auto-save hook"]
  T03 --> T06
  T06 --> T07["07 Save status + flush"]
  T06 --> T08["08 Rename via PATCH"]
  T03 --> T09["09 Read-only mode"]
  T04 --> T09
  T05 --> T10["10 Tests + E2E"]
  T07 --> T10
  T08 --> T10
  T09 --> T10
  T10 --> DONE([Phase 3 complete])
```
### Parallelisable Work
Once task 03 lands, three branches can proceed independently: the toolbar chain (04 → 05), the save-timing chain (06 → 07, 06 → 08), and the read-only mode (09, needs only 03 and 04). All four converge only at task 10.
---
## 4. Scope
### In Scope
- Tiptap installed with a `StarterKit`-derived extension set trimmed to exactly: bold, italic, underline, heading (levels 1–2), bulletList, orderedList, undo/redo
- A pure ProseMirror schema derived from that extension set (`getSchema`), usable server-side with no DOM or React dependency
- `document-editor.tsx` as a client component, swapped into the existing `[id]/page.tsx` in place of the Phase 2 textarea, with `immediatelyRender: false`
- A toolbar with active-state and disabled-state reflection for every formatting command
- Undo/redo buttons and verified keyboard shortcuts
- `use-autosave.ts`: 800ms debounce, an in-flight/stale-response sequence guard, flush-on-unmount and flush-on-`beforeunload`
- A save status indicator with a distinct failure state and manual retry
- Title rename unified onto the same debounced path as content
- An `editable` prop on the editor and toolbar (read-only capability, unwired to any real permission)
- Component tests for the editor/toolbar/hook, and the Playwright formatting-persistence flow (`docs/testing-strategy.md` §5.1)
### Out of Scope
| Deferred | Owner |
|---|---|
| Wiring `editable` to a real `permission !== "VIEW"` check | Phase 4 |
| Sharing UI, share dialog, non-owner document access | Phase 4 |
| TXT/MD import and `lib/storage.ts` | Phase 5 |
| Rate limiting and a broader validation audit | Phase 6 |
| Production verification | Phase 7 |
The read-only *capability* is built now because the editor is the wrong place to retrofit it later; the read-only *decision* is deferred because it has nothing to decide against until `DocumentShare` exists.
---
## 5. Definition of Done
1. `/documents/:id` renders a Tiptap editor, not a textarea
2. Bold, italic, underline, H1, H2, bullet list, and ordered list each toggle via toolbar button and standard keyboard shortcut
3. Undo/redo work via toolbar and `Mod-z`/`Mod-Shift-z`, and disable correctly at the boundaries of the history stack
4. A pause in typing triggers exactly one `PATCH /api/documents/:id` after 800ms; continuous typing does not save per keystroke
5. Reloading after "Saved ✓" reproduces content and formatting exactly — heading levels, marks, and list structure intact
6. A failed save renders a distinct error state with a retry control that re-sends the failed payload
7. Navigating away or closing the tab while a save is pending flushes it first
8. Renaming the title uses the same debounce and status machinery as content edits
9. A Phase 2-era document (plain paragraphs, no marks) loads into the new editor without error
10. Content containing an unsupported node or mark type is rejected server-side, not silently rendered
11. No `dangerouslySetInnerHTML` exists anywhere in the editor subtree
12. `npm run test`, `npm run typecheck`, `npm run lint`, and `npm run build` all pass, including the new E2E formatting flow
Criterion 5 is the one that proves the phase's purpose: it requires the constrained schema, the JSON persistence format from Phase 1, and this phase's debounce timing to all work together on the exact reload path a reviewer exercises first.
---
## 6. Key Decisions Made in This Phase
### A Schema Derived From Extensions, Not Hand-Written Twice
Tension: the server must validate incoming `content` against the supported node/mark set (`data-model.md` §4.2), but it has no DOM and should not import React; a hand-maintained, parallel schema definition for the server would drift from the client's extension list the first time either changes.
Resolution: `src/editor/extensions.ts` exports a plain array of Tiptap extensions with no browser-only side effects, and `@tiptap/core`'s `getSchema()` — a pure function — builds a real ProseMirror `Schema` from that array. The same schema is used inside `useEditor` on the client and inside the service layer on the server. One list of allowed nodes and marks, two consumers, no drift.
### A Sequence Guard on Auto-Save, Not Just a Debounce
Tension: debouncing bounds *how often* a save fires but says nothing about *order* — a slow request can resolve after a faster, later one, and naively applying "whichever response arrives last" can roll the UI's save status backward or, once rename shares the path, let one field's stale response mask a newer request touching the other field.
Resolution: `use-autosave.ts` tags every outgoing `PATCH` with a monotonically increasing sequence number and only applies a response to UI state if no later request has already been handled. Superseded responses are discarded outright, never displayed.
---
## 7. Reference Documents
| Document | Relevance |
|---|---|
| docs/design.md §4.4 | Why content is Tiptap JSON, not HTML |
| docs/design.md §9.2 | The closed editor capability set and toolbar mockup |
| docs/design.md §9.3 | Required UI states, including read-only treatment |
| docs/design.md §10 | Auto-save timing, status states, flush-on-navigate, rename sharing the path |
| docs/design.md §11 | Target file locations under `src/editor/` and `src/components/editor/` |
| docs/architecture.md §2 | Route → service → repository layering; where validation and the size cap belong |
| docs/architecture.md §4.2, §4.3 | Editor as the one client component; editor state vs. save-policy separation |
| docs/architecture.md AD-1, AD-7 | Why content is JSON, not HTML; why the schema is deliberately small |
| docs/data-model.md §4.2, §4.3 | Supported node/mark set and the content size cap |
| docs/api-design.md §2.4, §7 | The `PATCH` contract and `tiptapDocSchema` this phase must satisfy |
| docs/security.md §4, §5, §7 | Content size cap, XSS posture, why auto-save has no server-side rate limit |
| docs/testing-strategy.md §5.1 | E2E Flow 1 this phase's tests implement |
