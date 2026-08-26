# Task 03 — The Editor Component

**Phase:** 3 — Editor
**Depends on:** 01, 02
**Blocks:** 04, 06, 09

---

## Objective

Replace the Phase 2 `<textarea>` with `src/components/editor/document-editor.tsx`, a client component wrapping Tiptap's `useEditor`, wired into the existing `[id]/page.tsx` document route.

---

## Context

`docs/architecture.md` §4.2 already designates the editor as the one genuinely stateful client component in the app — everything else in `(dashboard)` is server-rendered. This task is where that boundary becomes real: the page stays a server component that fetches the document and resolves the session, and only the editor subtree crosses into client-side rendering.

The specific risk this guards against is Next.js server-side rendering Tiptap. `useEditor` touches the DOM during initialization; rendered on the server, its first paint would either crash or produce output that mismatches the client's real first render, producing a hydration error on every document open. `immediatelyRender: false` is not a style preference — it is what stops the editor from attempting to render before the client has mounted.

---

## Implementation

### 1. `src/components/editor/document-editor.tsx`

```tsx
"use client";
import { useEditor, EditorContent } from "@tiptap/react";
import { editorExtensions } from "@/editor/extensions";
import { normalizeLegacyContent } from "@/editor/serializers";
import { EditorToolbar } from "./editor-toolbar";

export function DocumentEditor({ documentId, initialContent, editable = true }: DocumentEditorProps) {
  const editor = useEditor({
    extensions: editorExtensions,
    content: normalizeLegacyContent(initialContent),
    editable,
    immediatelyRender: false,
  });

  if (!editor) return null; // not yet mounted client-side

  return (
    <div className="document-editor">
      <EditorToolbar editor={editor} />
      <EditorContent editor={editor} className="document-editor__content" />
    </div>
  );
}
```

`initialContent` is passed as a prop from the server-fetched document, not fetched again client-side — one `GET /api/documents/:id`, resolved in the page, applying `docs/file-storage.md` §5's "one document-loading code path" principle to the editor as well as to import.

### 2. Wire into the route — `src/app/(dashboard)/documents/[id]/page.tsx`

```
page.tsx (server component)
  ↓
getCurrentUser()
  ↓
documentService.get(id, user)     → 403/404 handled by existing Phase 2 error boundaries
  ↓
<DocumentEditor documentId content editable />
```

Replace the Phase 2 `<textarea defaultValue={document.content} />` with `<DocumentEditor documentId={document.id} initialContent={document.content} editable={document.permission !== "VIEW"} />`. The `editable` expression is written now even though `permission` can only ever be `OWNER` until Phase 4 exists — see task 09.

### 3. `editor` return value: `null` while unmounted

`useEditor` returns `null` synchronously on first client render, before Tiptap finishes constructing the ProseMirror view. Guard every consumer — the toolbar (task 04) and the autosave hook (task 06) — against a `null` editor rather than assuming it is ready by the time `document-editor.tsx` renders its children.

### 4. No `dangerouslySetInnerHTML`, anywhere

`EditorContent` renders the editor's live DOM through Tiptap/ProseMirror's own view layer — never through an HTML string the component constructs. This is the concrete mechanism behind `docs/design.md` §4.4's XSS posture: grep the entire `components/editor/` and `editor/` directories for `dangerouslySetInnerHTML` as part of review; it must return nothing.

### 5. Content is JSON in, JSON out

`editor.getJSON()` is the only representation ever sent back to the API (used starting in task 06). Do not call `editor.getHTML()` anywhere in the persistence path — it exists on the Tiptap API and is tempting for debugging, but a value that touches `getHTML()` and flows anywhere near storage or another render path defeats `docs/data-model.md` §4's entire rationale.

---

## Files Created

```
src/components/editor/document-editor.tsx
src/app/(dashboard)/documents/[id]/page.tsx    modified — swap textarea for <DocumentEditor>
tests/unit/document-editor.test.tsx
```

---

## How to Test

### Manual

```
Open /documents/<id> for an owned document
  → Tiptap editor renders in place of the old textarea
  → typing produces visible formatting when toolbar commands are used (task 04)
  → the browser console shows no hydration warning
```

### Component tests

| Case | Expected |
|---|---|
| Render with a Phase 2-shaped document (paragraphs, no marks) | Renders without throwing |
| Render with `{ type: "doc", content: [] }` | Renders with an empty, focusable paragraph |
| Render with `editable={false}` | Editor mounts in read-only mode (see task 09) |
| Server-side render (Node test harness, no DOM) | Does not throw; `immediatelyRender: false` prevents a server paint attempt |
| Search component tree for `dangerouslySetInnerHTML` | Zero matches |

---

## Acceptance Criteria

- [ ] `document-editor.tsx` is a client component (`"use client"`) rendering Tiptap via `useEditor`/`EditorContent`
- [ ] `immediatelyRender: false` is set
- [ ] `[id]/page.tsx` remains a server component; only the editor subtree is client-rendered
- [ ] `initialContent` is passed as a prop from the server fetch; the client does not issue its own `GET` on mount
- [ ] `normalizeLegacyContent` is applied to `initialContent` before it reaches `useEditor`
- [ ] The component guards against `editor` being `null` on first render
- [ ] No `dangerouslySetInnerHTML` exists anywhere in `components/editor/` or `editor/`
- [ ] `editor.getHTML()` is not called anywhere in the persistence path
- [ ] `npm run test`, `npm run typecheck`, `npm run lint`, and `npm run build` pass

---

## Pitfalls

**Do not omit `immediatelyRender: false`.** Without it, Next.js's server render of the page attempts to mount Tiptap on the server, which either throws or produces a hydration mismatch on every document open.

**Do not fetch the document a second time inside `document-editor.tsx`.** The server component already did the access-checked fetch; a second client-side `GET` duplicates the request and risks racing a stale response against the props the page already resolved.

**Do not reach for `editor.getHTML()` "just to log it."** Any code path that produces an HTML string from the document is a standing invitation to eventually render it — precisely the vulnerability class `docs/security.md` §5 says the JSON format removes structurally.

**Do not assume `useEditor` returns a live editor synchronously.** Every consumer downstream must handle the one-render window where it is `null`.

---

## References

- `docs/design.md` §4.4 — why content is JSON and never HTML
- `docs/architecture.md` §4.2 — editor as the one client component
- `docs/architecture.md` §4.3 — editor owns state, application owns persistence timing
- `docs/security.md` §5 — no HTML rendering path anywhere in the app
- `docs/file-storage.md` §5 — one document-loading code path principle
- Task 02 — `normalizeLegacyContent`
- Task 04 — toolbar consumes the `editor` instance this component constructs
- Task 09 — wires `editable` fully
