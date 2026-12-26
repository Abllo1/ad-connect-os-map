# Core Intelligence workspace parity — pass 1

**Date:** 2026-12-04
**Branch:** `lwh/core-intelligence`, fast-forwarded into `main` at `89892de3` on 2026-12-04
**Standard:** the Personal/Business parity passes — every person action enumerated, every action either governed by a capability with the same gate as the route or deliberately human-only, destructive actions approval-gated, live database proofs, one canonical service behind both paths.
**Audit:** `docs/audits/core-intelligence-parity-2026-12-04.md`

## 1. What exists now

Core Intelligence had almost no assistant surface: Memory, Conversations, Graph, Relationships, Prompts and Reasoning had **zero** capabilities, and 93 route files (150 handlers) answered without re-authenticating. This pass closes the security hole and gives five nav groups a governed, verified surface.

| Nav | Before | After |
|---|---|---|
| Memory | no capability | `memory_read` (5), `memory_write` (3, delete approval) |
| Conversations | no capability | `conversations_read` (3), `conversations_write` (export, idempotent) |
| Graph | no capability | `graph_read` (3, bounded) |
| Relationships | no capability | `relationships_read` (3) |
| Prompts | no capability | `prompts_read` (2), `prompts_write` (3, delete approval), `prompts_run` (paid, approval) |
| Reasoning | no capability | `reasoning_read` (3), `reasoning_run` (approval), `reasoning_write` (delete approval) |
| Knowledge imports | no capability | `knowledge_import` (note, URL, retry; jobs read) |
| Knowledge revisions | no capability | `knowledge_revision` (restore approval), revision list in `knowledge_read` |
| Skills / Tools | read-only / none | read covered; authoring and enablement deliberately **human-only** |
| Overview / Analytics / Reports / Archive / Activity / Canvas / Learning | — | already covered by earlier passes |

**31 new operations, 14 new groups.** Registry **431 contracts / 73 groups / 302 operations**; operator grant **406**; manifest **284 operations**; route manifest **738 classified / 567 exposed**.

The one canonical service per domain now backs both paths:

- `src/core/memory/memory-service.ts` (the route was the only implementation)
- `src/core/conversation/conversation-service.ts` (+ `src/lib/conversation-transcript.ts`)
- `src/core/graph/graph-service.ts`, `src/core/relationships/relationship-service.ts`
- `src/core/prompts/prompt-service.ts`, `prompt-run.ts` (+ `src/lib/fill-prompt-template.ts`)
- `src/core/reasoning/reasoning-service.ts`
- `src/core/knowledge/ingestion-service.ts`, `knowledge-revision-service.ts`

## 2. Defects found and fixed

1. **The Graph silently lost every task.** The entity read selected a `status` column `KanbanTask` does not have; the per-model `catch` swallowed the error, so tasks never appeared. The read now selects per model, falls back through narrower shapes, and a live check asserts tasks contribute nodes when any exist.
2. **Conversation history promised a delete it refused.** `DELETE /api/conversations[/:id]` answered 405 while the manifest and the route adapter advertised an approval-gated destructive operation. The refused verbs are now `prohibited` with the reason, so no adapter can offer an operation that cannot happen.
3. **The ingestion route family was outside the auth sweep.** Ten more route files (note, url, upload, file, video, n8n, jobs, process, retry, approve) answered unauthenticated. All now call `requireRouteAuth` first.
4. **The memory route lost its error contract.** A bad store type used to fall through silently or produce a generic 500; an unknown store is now a 400 with the valid list, and a missing row is a 404.

## 3. Security posture

- Every Core Intelligence route file re-authenticates in-handler: **93 files / 150 handlers**, proven by a test that imports each module and asserts 401 before any handler logic.
- Deliberate exclusions, recorded as policy: skill authoring (self-modification), tool enablement (self-granting), LLM credentials/roles (prohibited), conversation delete (read-only audit trail).
- New approval gates: `memory_delete`, `prompt_delete`, `prompt_run`, `reasoning_start`, `reasoning_delete`, `knowledge_revision_restore`. Everything else writes with independent read-back verification.

## 4. Verification

| Check | Result |
|---|---|
| `npx tsc --noEmit` | clean |
| `npx eslint` (touched paths) | 0 errors, warnings pre-existing. Full-tree `npm run lint` still reports 80 errors, all in untracked scratch/vendor files (`.tmp`, `.fast`, `.work/scratch`, `vendor/videohub`), none in touched source |
| Capability group parity | **PASS** — 431 contracts, 73 groups, 302 operations, operator 406, no gate loosened |
| Operation manifest | **OK** — 284 operations; route read/classification parity enforced |
| Route auth gate | 93 files / 150 handlers reject unauthenticated requests |
| Memory live proof | **22/22** (`scripts/verify-memory-parity.ts`) |
| Conversations live proof | **11/11** (`scripts/verify-conversations-parity.ts`) |
| Graph + relationships live proof | **18/18** (`scripts/verify-graph-parity.ts`) |
| Prompts + reasoning live proof | **16/16** (`scripts/verify-prompts-reasoning-parity.ts`) — one real paid prompt run; a reasoning run persisted honestly as failed with no Kernel |
| Knowledge import/revision live proof | **15/15** (`scripts/verify-knowledge-import-parity.ts`) — real URL import; append-only restore |
| Focused unit suites | memory 5, conversations 6, graph 4, prompts/reasoning 4, knowledge import 4, route auth 1, decision 54 — all green |
| Full unit suite | **879 / 883 files, 8,376 / 8,405 tests** — the 3 failures are the pre-existing provider-dependent embeddings tests; 1 live ingestion test is flaky under parallel load and passes 4/4 alone |
| Browser (Chromium) | **PASS** — `node scripts/core-intelligence-browser-check.mjs`: Memory four tabs, Conversations export → ✓ Kept, Graph 53 nodes (tasks present), Prompts, Reasoning, Knowledge Imports, no console errors; the exported document was removed afterwards |

Every live script removes its fixtures; the dev database was checked afterwards.

## 5. Not verified / residuals

- **Firefox/WebKit** were not run; the Chromium pass covered every changed page and reported no console errors.
- **No live approval card** for the new approval-gated capabilities (gates proven by contract and parity, not by clicking Approve in OmniChat).
- **Semantic indexing** was blocked during the knowledge proof by a ruvector "Database already open" lock (D-726), so fresh knowledge rows were not vector-indexed in that run.
- **The RDE candidate cap** displaced `video_studio` when memory/conversation names were added to the knowledge family; the additions were reverted. Memory is in the capability floor; conversations rely on lexical exposure.

Backlog: **DEF-259** (knowledge suggestions/quality), **DEF-260** (skill authoring human-only), **DEF-261** (overview read), **DEF-262** (machine-checked CI surface contract), **D-725** (ingestion artifact/job atomicity), **D-726** (ruvector lock), **D-727** (reasoning route classification).

## 6. How to try it

```
cd C:\Users\Hashi\ad-connect-os
npm run dev
```

Open `http://localhost:3000/v2`, choose **Core Intelligence**:

- **Memory** — the working/episodic/semantic/session pages read through the new service; ask OmniChat "what's in my working memory?" or "search my memory for <topic>".
- **Conversations** — open a conversation and press **Keep**; the transcript is exported to knowledge through `POST /api/conversations/:id` and a second press reuses the same document.
- **Graph** — tasks now appear in the entity graph; ask "what is connected to <client>".
- **Prompts** — create a prompt, then ask OmniChat to run it (it will park for approval).
- **Reasoning** — start a run from the page or ask OmniChat to reason about a task (approval-gated).

## 7. Commits

- `500a4fb3` feat(security): handler-level auth on every Core Intelligence route family
- `14efcb6f` feat(memory): governed memory_read/memory_write parity
- `66d0d794` feat(conversations): history reads + idempotent transcript export
- `6355f2bc` feat(graph): bounded graph and relationship reads
- `85bb0f1d` feat(prompts): prompt library, one-shot run and reasoning runs
- `fa35d2d1` fix(security): authenticate the ingestion route family
- `21c1fa2b` feat(knowledge): ingestion and append-only revision parity
- plus this report, the audit, DEBT and DEFERRED entries
