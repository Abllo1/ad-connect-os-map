# Knowledge quality, skill proposals and the Core Intelligence residuals

**Date:** 2026-12-04
**Scope:** the seven items left open by the Core Intelligence parity pass (`DEF-259`–`DEF-262`, `D-725`–`D-727`), the two Personal residuals (`D-723`, `D-724`), and the two verification gaps that pass recorded (Firefox/WebKit, a live approval card).
**Standard:** the same parity standard as Business and Personal — every person action either has a capability with the same gate, is presentation-only, is recorded debt, or is **human-only by policy with a machine-checked proof**.

## 1. The finding that mattered most

The previous report said skill authoring was "human-only by policy". It was not.

`src/lib/tools/create-agent-skill.ts` wrote `.os/skills/<name>.md` directly, accepted `overwrite: true`, and was granted to the operator and grouped into `skills_write`. A skill is an instruction document the assistant loads into its own context, so the assistant already had a self-modification path — with no approval, no review and no record. The policy statement was describing an intention the code did not enforce.

That is now fixed at the root, and the fix is structural rather than a promise:

- `create_agent_skill` is deleted (tool, pointer, group member, grant).
- A new `SkillProposal` model holds drafts. The assistant can `skill_proposal_create` and `skill_proposal_withdraw`, nothing else.
- Publication is `POST /api/skills/proposals/:id/publish` — a human action with **no capability**, and the route is `prohibited` to `route_write`, as are `POST/PATCH/DELETE /api/skills`.
- Publishing refuses if the target file changed after the draft (`baseChecksum`), archives the previous body under `.os/skills/.archive/`, and writes with temp-file + rename.
- The surface contract marks authoring and publication `human-only` with a regex that no capability may match, so a future `skill_publish` fails the test even though no action names it.

## 2. What shipped

| Item | What it is |
|---|---|
| **DEF-259** | `knowledge_quality` (8 reads: health, audit, duplicates, governance, AI operations, suggestion queue, index health, orphaned imports) and `knowledge_suggestion` (7 writes: accept, reject, reject-all, enrich, extract, orphan adopt/delete). Accept is high-risk with durable approval, optional `expectedUpdatedAt` (a stale review is refused, not applied), and a read-back that proves the document holds the accepted value. Enrich/extract spend model tokens and need approval. |
| **DEF-260** | The skill proposal model above, plus the Skills review panel (draft body, target drift, Publish/Reject). |
| **DEF-261** | `overview-service.ts` is the canonical read for the page and `core_intelligence_overview` for the assistant. Section statuses replace `.catch(() => 0)`, so an unavailable store reads "unavailable", never zero. |
| **DEF-262** | 116 person actions across the 15 navs with a zero-finding audit. The shared rule engine gained `human-only` (with a forbidden-capability pattern checked against the registry and manifest), multiple `writeGroups`, `standaloneCapabilities` and `writeGroupExemptions`. |
| **D-725** | `queueJob` writes the artifact and the job in one transaction. Orphans from before the fix are listable, adoptable (non-destructive) or deletable (approval). |
| **D-726** | `index-outbox.ts`: a write that cannot acquire ruvector is queued durably, drained on open and every five minutes by the owning process, guarded by a cross-process lock, with attempt counts and health (`knowledge_index_health`, Knowledge → Health). |
| **D-723** | `POST /api/personal-media` accepts multipart and calls one `uploadMediaFromBytes`: asset + row as one unit, with the artifact removed if the row fails. `media_upload` exposes the same path to the assistant. |
| **D-724** | `ownerId` on `Habit`, `JournalEntry`, `LearningItem`, `PersonalMedia` (migration + backfill). `owner.ts` resolves and applies the scope; the canonical owner also sees pre-migration rows, any other user sees only their own. |
| **Firefox/WebKit** | The residual browser check now runs in all three engines and passes in all three. |
| **Live approval card** | `scripts/verify-approval-card.ts`: a real chat turn parks `knowledge_suggestion accept`, the card list shows it, the approval route resolves it, the continuation replays the parked action, both writes land, and the approval is `CONSUMED`. |

Registry **453 contracts / 75 groups / 321 operations**, operator grant **428**, operation manifest **300**, route manifest **743 classified / 568 exposed**.

## 3. Verification

| Check | Result |
|---|---|
| `npx tsc --noEmit` | clean |
| `npx eslint` (55 changed files) | **0 errors** (17 warnings, all pre-existing patterns) |
| Capability group parity | **PASS** — 453 / 75 / 321, operator 428, no gate loosened |
| Operation manifest | **OK** — 300 operations |
| Surface parity (Core Intelligence) | **PASS** — 116 actions, 0 findings, 11 failure fixtures |
| Route policy | manifest regenerated; `/api/skills` writes and proposal publish are `prohibited`; `/api/reasoning` carries its governed-capability reason |
| Live DB proof | `scripts/verify-residual-closure.ts` **29/29** |
| Live approval card | `scripts/verify-approval-card.ts` **PASS** (chat → park → approve → continuation → consumed) |
| Browser acceptance | `scripts/residual-closure-browser-check.mjs --browser=all` **PASS in Chromium, Firefox and WebKit**, zero console errors |
| Full unit suite | **839 files passed + 1 skipped (840)**, **7,662 tests passed + 20 skipped**, **0 failures** (343 s) |

## 4. Decisions

1. **A stale review is refused, not applied.** Accept compares the knowledge item's `updatedAt` with the value the reviewer read. Silently overwriting a newer edit is worse than asking for a re-read.
2. **Orphan repair has two outcomes, not one sweep.** Adopting an artifact back into the queue is non-destructive and needs no approval; deleting it is destructive and does. A blind sweep would guess which one the person wanted.
3. **The index queue is a first-class state, not a retry.** "Not indexed" now has an explanation and a visible backlog; nothing silently disappears from semantic search.
4. **A human-only action is a recorded disposition.** It needs a policy id and a pattern that no capability may match, so the exclusion is enforced by the registry rather than by prose.
5. **The knowledge review surface is not in the knowledge family.** Adding two groups there displaced `video_studio` from the media candidate list — the same cap that forced the `knowledge_brief` decision. `knowledge_quality` is in the always-on floor instead; `knowledge_suggestion` is reached lexically and through `capability_status`.
6. **Ownership is nullable, with a strict scope.** Existing rows were backfilled; the canonical owner also sees `ownerId = null` rows (single-user install), any other user does not. Making the column required would have broken every unowned write path in one pass without adding safety.
7. **Personal media keeps its asset when the media row is deleted.** The asset is the canonical file in Assets; the media row is a library entry. `D-723` fixed the *creation* window, not the deletion semantics.

## 5. Defects found while verifying

1. **The policy was false** (§1) — `create_agent_skill` was a real self-modification path.
2. **A client bundle pulled `child_process`.** The first `getGovernance` implementation in the Prisma fallback provider imported the server quality service, which reached `boot-layer` from a client component and broke `/v2`. The fallback now reads counts from Prisma and omits `index` (the API provider supplies it); the field is optional and the page guards it.
3. **A provider lock drained nothing.** The earlier supervisor-style assumption did not apply: a drain needs the database handle, so the outbox drains on open and on a timer in the process that owns it — not on a timer in a process that cannot open the file.
4. **The continuation requires a chat-originated action.** A synthetic approval (gate + approve, no conversation) fails with "Approved action is no longer pending execution". The live card test therefore drives a real chat turn; the synthetic attempt is recorded here because it explains why a gate-only test is not enough.
5. **Dev server wedge (D-683) recurred** during the pass and was cleared by restarting the process tree; `/api/health` is green after.

## 6. Residuals

- `D-723`/`D-724` are resolved; the media-delete-keeps-asset semantics above are deliberate and documented.
- **New `D-728`:** a skill proposal has no UI to *create* a draft; drafting is assistant-only by design, so an operator who wants to author from the UI still uses the existing create form. Revisit only if the operator asks for draft-from-UI.
- **New `D-729`:** `skill_proposal_get` has no UI control (the panel shows the body inline), so the capability exists for the assistant and tests; fine while the panel stays small.
- Firefox/WebKit now pass for the changed surfaces; the wider workspace matrix from earlier passes is unchanged.
- A live approval card is proven for `knowledge_suggestion_accept`. The same gate is shared by every approval-required capability, but the other new ones (`knowledge_enrich`, `knowledge_extract`, `knowledge_ingestion_orphan_delete`) were not individually card-tested.

## 7. Files worth knowing

- `src/core/knowledge/knowledge-quality-service.ts` — the review reads
- `src/core/knowledge/knowledge-quality-verification.ts` — read-back strategies
- `src/core/knowledge/ingestion-service.ts` — transactional import + orphan repair
- `src/lib/semantic/index-outbox.ts` — durable index queue
- `src/core/core-intelligence/overview-service.ts` — one overview read
- `src/core/skills/skill-proposal-service.ts` — the review boundary
- `src/core/personal/owner.ts` — row ownership
- `src/core/core-intelligence/core-intelligence-surface-actions.ts` — the checked contract
- `scripts/verify-residual-closure.ts`, `scripts/verify-approval-card.ts`, `scripts/residual-closure-browser-check.mjs`
