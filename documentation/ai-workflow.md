# AI Workflow

**Parent document:** `design.md` §19
**Scope:** how AI tooling was used, what was changed or rejected, and how output was verified.

> **Status note.** Sections 1–4 describe the design phase, which is complete. Sections 5–7 cover implementation and are marked where they must be filled in with what actually happens during the build. Do not submit this document with placeholder text still in it — a generic AI note is worse than none, because it reads as filler.

---

## 1. Tools Used

| Tool | Used for |
|---|---|
| Claude / ChatGPT | Design exploration, trade-off discussion, document drafting |
| GitHub Copilot | Inline completion during implementation |
| Claude Code / agentic CLI | Scaffolding, boilerplate, repetitive refactors |

---

## 2. Where AI Helped — Design Phase

The design documents in this folder were drafted with AI assistance. What that actually consisted of:

| Activity | Value |
|---|---|
| Enumerating options | Producing the candidate set for content storage (HTML vs. Markdown vs. ProseMirror JSON) quickly, so the comparison could be made explicitly rather than by default |
| Surfacing edge cases | Self-share, re-share against the unique constraint, revoke-then-request, MIME/extension mismatch — cases that are easy to miss when writing a happy-path spec |
| Structural drafting | Turning decisions into consistently formatted documents, tables, and diagrams |
| Adversarial review | Asking "what breaks this?" against the authorization model surfaced the 403-vs-404 disclosure question |

What AI did **not** do: make the decisions. Every trade-off in these documents — depth over breadth, JSON over HTML, owner-only sharing, no real-time — was decided on stated reasoning and then written down. The reasoning is in the documents so it can be argued with.

---

## 3. What Was Changed — Design Phase

AI output was not accepted as drafted. Specific corrections made:

| Change | Reason |
|---|---|
| **Added the permission matrix** | The initial material described access as a flowchart but never enumerated who can do what. The gap hid an unanswered question: can a shared editor re-share? Answered explicitly — no. |
| **Made share management owner-only** | The default suggestion allowed shared editors to manage shares. That creates a transitive privilege-escalation graph for no product benefit. |
| **Separated delete from edit** | Grouping them under "EDIT" conflates modifying content with destroying the document. |
| **Specified Markdown degradation** | The draft said unsupported constructs were "not supported," which is ambiguous between dropping (data loss) and passing through (XSS). Neither is acceptable; degradation to text was specified instead. |
| **Added the empty-`PATCH` refinement** | An empty update body would otherwise pass validation and bump `updatedAt`, making a document look edited when nothing changed. |
| **Documented 403-vs-404 as a trade-off** | The draft asserted `403` without acknowledging that it confirms a document's existence. Recorded as a deliberate decision with the conditions under which it should be revisited. |
| **Moved VIEW/EDIT UI to P1, kept the enum in P0** | The source material suggested cutting VIEW entirely if time was short, but the schema and P0 list both assumed it existed. Keeping the enum avoids a later migration; deferring only the UI treatment is the coherent version of that cut. |
| **Enforced upload size during the read** | The draft validated size, unspecified as to when. After buffering, the cap protects nothing. |

---

## 4. What Was Rejected — Design Phase

Suggestions declined, and why:

| Rejected | Reason |
|---|---|
| Real-time collaboration | Outside the timebox; would dominate effort while demonstrating little about the core lifecycle (`product-scope.md` §4.1) |
| DOCX support in v1 | Same pipeline as TXT/MD, far larger fidelity problem |
| Additional abstraction layers (DTO mappers, a use-case layer, DI container) | Overengineering at three tables and eleven endpoints; the service/repository split is already the right amount |
| A full auth library | More configuration surface than the seeded-user requirement justifies |
| Storing HTML for "simpler rendering" | Lossy, and reintroduces the XSS vector the JSON format eliminates |
| Sanitizing HTML on import | Solving the wrong problem — the fix is not producing HTML at all |
| A global coverage percentage target | Incentivises testing trivial code; replaced with two specific hard requirements (`testing-strategy.md` §10) |
| Soft deletes and audit tables | No requirement calls for them; unused schema is a maintenance cost |

---

## 5. Where AI Helped — Implementation

> **Fill in during the build.** Replace these with what actually occurred; delete any row that did not happen.

Expected areas, to be confirmed or corrected:

- Project scaffolding — Next.js, TypeScript, Tailwind, Prisma configuration
- Boilerplate — route handler skeletons, repeated CRUD shapes, type definitions
- Tiptap configuration — extension setup and toolbar wiring
- Test case generation, particularly the permission matrix enumeration
- Reviewing Zod schemas for gaps
- Identifying edge cases in the Markdown parser

---

## 6. What Was Changed — Implementation

> **Fill in during the build.** This is the section a reviewer reads most carefully; it distinguishes "I used AI as a tool" from "AI wrote my application."

Record concrete corrections. Areas where AI-generated code most often needs it:

| Area | What to watch for |
|---|---|
| Authorization | Generated handlers routinely fetch-then-return without an access check, or trust an `ownerId` from the body |
| Persistence | Save-on-every-keystroke instead of debounced; no flush before navigation |
| Upload validation | Extension checked but not MIME; size checked after buffering |
| Error handling | Raw exceptions returned to the client, leaking Prisma or stack detail |
| UI states | Loading and empty states omitted entirely |
| Database relationships | Cascade behaviour and the composite unique constraint left off |

For each, record what was generated, what was wrong, and what replaced it.

---

## 7. Verification

> **Fill in with actual results during the build.**

AI-generated code is not trusted on inspection. Verification is:

| Method | Checks |
|---|---|
| TypeScript compilation | `tsc --noEmit` clean |
| Unit tests | Full permission matrix, including every denial |
| Integration tests | Persistence round-trip; API-level authorization |
| E2E tests | Login → create → format → reload → share → second user edits |
| Manual browser testing | Loading, empty, and error states |
| Unauthorized access testing | Charlie requesting Alice's document ID → `403` |
| Shared access testing | Bob's access begins on share and ends on revoke |
| Upload validation testing | Renamed binary, MIME mismatch, over-size file all rejected |

The security-relevant tests are the ones that matter here. Generated authorization code frequently looks correct and is not — the failure is silent, and only a negative test catches it.

---

## 8. Assessment

AI was most valuable for **breadth**: enumerating options, surfacing edge cases, and drafting structure quickly. It was least reliable for **judgement**: it defaults to permissive authorization, omits negative cases, and adds abstraction that is not warranted.

The division that worked: AI proposes the option space and the boilerplate; the decisions, the security model, and the scope boundaries are made deliberately and written down with their reasoning, so they can be reviewed and disagreed with.

---

## 9. Related Documents

- `design.md` — the consolidated design these decisions produced
- `architecture.md` §7 — decision log
- `product-scope.md` §4 — scope cuts in detail
- `testing-strategy.md` — verification approach
