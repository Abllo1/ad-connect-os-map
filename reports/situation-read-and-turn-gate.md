# One read for the whole situation, and a gate that notices regressions

**Date:** 2026-11-29
**Scope:** chat pipeline, capability surface, measurement
**Commits:** `0fa5269f` (situation_read), this report's commit (briefing pre-read + gate)

## 1. The measurement that started it

The same dev server, the same provider, one prompt:

```
"Give me today's briefings."
  tools: goals_read, notes_read, scheduler_read, knowledge_read,
         request_capability, request_capability
  iterations: 4
  prompt tokens: 39,263
  first content: 19,424 ms
```

The bundle was present and ignored. Two `request_capability` calls meant the
model could not recognise a briefing source in the offered index and went
looking. That is a **capability-discovery** failure, not a transport one: no
amount of buffering or provider tuning fixes a surface that makes the model hunt.

## 2. `situation_read`

`src/lib/tools/situation-read.ts` is one bounded read that answers the question:

| Section | Source (the same executor the dedicated tool uses) |
|---|---|
| tasks | `getKanbanTasks` — both Task and KanbanTask surfaces, Today's Focus |
| attention | `listAttention` |
| goals | `listGoalOperation` — at-risk, overdue and watch |
| calendar | `getCalendarAvailability` — only with a viewer time zone |

It is registered as a read pointer, in the always-on capability floor (so a
briefing turn does not need `request_capability`) and in the operator grant.

Rules it follows:

- **No second data path.** Every section delegates to the executor behind the
  dedicated tool, so the briefing cannot drift from the page.
- **No silent partial.** `sources[]` carries `{ section, status, ms, returned,
  reason }`. A failed section is `failed`; a skipped one is `omitted` with a
  reason. A consumer must never read a missing section as "nothing is there".
- **No timezone guess.** Calendar needs an IANA zone. Without one the section is
  `omitted` with `timeZone is required: the day boundary belongs to the viewer
  zone (D-616)`. The zone-free counts (`overdue`, `dueWithin24h`) still answer
  the question; `dueToday` is deliberately not computed.
- **Bounded.** 60 task rows feed the counts, 10 focus, 8 attention, 100 goals
  for the risk filter, 6 calendar items. Nothing unbounded reaches the prompt.

### 2.1 The viewer's zone is request metadata

The model cannot know the user's IANA zone, and a server-local guess is the
D-616 mistake. The zone now travels as metadata and is never a model argument:

1. the browser sends `context.timeZone`;
2. `extractBrowserContext` validates it with `Intl.DateTimeFormat` and drops an
   unknown zone rather than guessing;
3. `resolveChatContext` copies it onto the conversation context;
4. `processToolCalls` **injects and overwrites** `timeZone` for `situation_read`,
   or deletes it when the client sent none.

A tool argument can therefore never choose the day. Tests: `context-timezone`
(5).

## 3. Briefing turns get the snapshot, not the board

`selectTurnDataBundle` gains a `briefingIntent` option, and
`isBriefingRequest(prompt)` is a narrow deterministic matcher (brief/brief me/
catch me up/status update/what's on my plate/what needs me/what happened/how are
we doing). For those turns the bundle is one `situation_read` instead of the
three board sections — the briefing *is* the whole situation, and sending the
board as well would duplicate what it reads first.

The projection (`compactBundleSection('situation_read', …)`) keeps counts, focus,
in-progress, attention items, at-risk goals, the day's busy/free shape and the
section statuses. It drops ids, foreign keys and per-section timings. An omitted
calendar carries its reason into the prompt.

## 4. What changed, measured

Same server, same provider, `Europe/London` supplied as the viewer zone:

| | Before | After |
|---|---|---|
| Tool calls | 6 | **1** (`situation_read`) |
| Provider iterations | 4 | **2** |
| Prompt tokens | 39,263 | **20,026** |
| First content | 19,424 ms | **5,084–5,804 ms** |
| Total | ~21,600 ms | **7,155–7,936 ms** |
| Prefix-cache hit | — | 47–66% |
| Calendar | fetched separately | included, zone-correct |

The answer is real, not a summary of a snapshot: it named nine open tasks, four
in Today's Focus, two blocked, four attention items with their ages, "no goals
registered", and a free calendar day. That turn's own numbers are in §5.

## 5. The behaviour gate

`scripts/turn-behaviour-gate.ts` (`npm run gate:turn-behaviour`) runs four fixed
prompts against a live server and fails on structural regressions:

| Case | Invariant |
|---|---|
| work question | bundle is `situation_read`, ≤1 tool call, ≤2 iterations |
| briefing | bundle is `situation_read`, ≤1 tool call, ≤2 iterations |
| non-briefing board question | bundle is the three board sections, ≤1 call, ≤2 iterations |
| named client | no bundle, at least one scoped read |

Plus a hard ceiling of 15 s first content, a single retry for a failed turn, and
an **advisory** line for zero-tool compliance.

Why ≤1 and not 0: on this host the same prompt is sometimes answered straight from
the block (0 calls, ~2 s) and sometimes double-checks one value (1 call, ~5 s).
The model chooses; the pipeline does not. A zero-call gate would fail on a coin
flip and teach nothing. "≤1 call, ≤2 iterations" still catches the six-call hunt
that motivated the work, deterministically.

Latest run:

```
PASS   2459 ms  work question is pre-read
PASS   5578 ms  briefing is one snapshot
PASS   2023 ms  non-briefing board question keeps the board
PASS   3344 ms  named client is never answered from the global snapshot

first content: median 3344 ms, p95 5578 ms (n=4)
pre-read obeyed with zero tool calls: 2/4 (advisory)
```

Timing is reported, not gated, because the same class swings 1.7–8.9 s with host
load; `--strict` enables a 2.5 s median failure for a quiet machine or CI.

## 6. Verification

- `tsc` clean on `src`, `scripts` and the new tests (project tsconfig excludes
  `.next` generated types).
- New/changed tests: `situation-read` 6, `context-timezone` 5,
  `turn-data-bundle` 36 (+5: briefing selection, briefing recognition,
  projection, omitted-calendar reason), `system-prompt` 11 (stronger already-read
  rule), handler 9 (briefing pre-reads `situation_read`; non-briefing keeps the
  board).
- Capability parity: `npm run check:capability-groups` — 205 contracts, 86
  visible, operator grant 180 declared, PASS.
- Live: §4 and §5 above, on the real database through `/api/chat`.

## 7. Not verified, and the gaps

- **Zero-call compliance is probabilistic** (2/4 in the latest gate run; 6/7 for
  the older board bundle). The prompt now says "do not call a tool to confirm or
  refresh a value that is already present" in both the tool list and the block,
  but the model still double-checks sometimes. This is the main residual: with
  compliance the class lands near 2 s, without it 5–6 s. Recorded as D-657.
- **Production bundle** still not measurable on this host (`next build` OOMs);
  every number here is a dev server.
- **Notes and knowledge are not in `situation_read`.** Entity notes are
  scope-owned, and a global "recent notes" read does not exist without inventing
  one; knowledge is a different retrieval path. Both stay separate tools.
- **Firefox/WebKit** untouched by this pass.
- The dev server still wedges after hot reloads under memory pressure and needs a
  restart (D-653 covers the DB half; the process half is environmental).

## 8. Gaps

| ID | Gap |
|---|---|
| D-656 | Briefing-class turns exploded into six tool calls, 39k tokens and 19.4 s. **Resolved** by `situation_read` + briefing pre-read: 1 call, 20k tokens, 5.1–5.8 s. |
| D-657 | The model still calls a capability whose result is already in the prompt on roughly half of measured pre-read turns. Structural budget is gated; zero-call behaviour is advisory until a deterministic guard or a better instruction is proven. |
| DEF-237 | Implemented (rung 1): one composite read replacing the hunt. Further sections (notes, knowledge) remain deferred with their reasons in §7. |
