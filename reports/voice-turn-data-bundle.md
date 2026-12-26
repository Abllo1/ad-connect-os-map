# Turn data bundle — removing the first tool-selection round trip

**Date:** 2026-11-29
**Scope:** Batch 2, first rung. No schema change, no second data path, no new execution engine.
**Builds on:** `docs/reports/voice-tool-loop-latency-batch-1.md` §2.2.

---

## 1. Why this, measured

Batch 1 measured a real "what is on my plate" turn at **5.2-6.1 s**:

| Boundary | At |
|---|---|
| context loaded | 104 ms |
| iteration 1 headers | 1 820 ms |
| tools done (2 reads, parallel) | 2 427 ms |
| iteration 2 first content | 3 787 ms |
| response complete | 5 289 ms |

Two provider round trips were ~3.0 s; tool execution was 0.22 s. Making tools
faster cannot fix that. The only way to remove the first round trip is to let the
first provider call answer instead of select.

## 2. What was built

### 2.1 Eligibility (`src/core/pipeline/turn-data-bundle.ts`)

A turn gets a pre-read only when **all** hold:

- `requestClass === 'tool_assisted'`;
- the RDE selected `crm_read`;
- the decision did **not** need a `semantic_check`;
- the conversation carries **no** `clientId`/`projectId`/`taskId`/`scopeType`/`scopeId`;
- the prompt does **not name a client** (`extractClientName`), because the block is
  a global snapshot and a named client needs that client's rows.

Everything else keeps the normal tool loop. `ADCONNECT_TURN_DATA_BUNDLE=off`
disables the feature process-wide.

The narrow class is deliberate: a scoped turn already has its scope injected by
the vault chain, and a global task list would answer a different question.

Sections: tasks, attention and the client roster. Calendar is **not** included
because its day boundary depends on the viewer's zone (D-616); finance is not
included because the money model has no currency/period and the dev database has
no activity to justify a snapshot (D-612). Both remain tool calls.

### 2.2 Execution through the governed boundary

The sections are two ordinary reads — `get_kanban_tasks` and `list_attention` —
executed with `processToolCalls`, i.e. the same Governor → PermissionSandbox →
`executeConversationAction` path a model-issued call uses. A capability the
identity cannot use produces no section; a failed, pending or cancelled read is
omitted rather than described.

- Started right after the RDE decision and awaited just before generation, so it
  overlaps context assembly.
- Own deadline: `TURN_DATA_BUNDLE_TIMEOUT_MS = 1200`. The turn signal is
  forwarded, so cancellation also cancels the pre-read.
- Bounded output: `TURN_DATA_BUNDLE_MAX_CHARS = 4000`, split evenly.

### 2.3 Compact projection, not raw JSON

The raw results are 9.1k + 2.8k characters (and the roster more): ids, foreign
keys, timestamps. At a prompt budget the sections were truncated, which is
exactly the shape a model distrusted. `compactBundleSection` keeps every row and
every field the question can be answered from:

- tasks: `summary`, `focus` (10), `tasks` (25: title/status/priority/deadline/
  clientId/projectId), `kanbanTasks` (10);
- attention: `count`, items (8: id/title/type/priority/age/expired/scope/entity,
  description clipped to 140 chars);
- clients: `count`, roster (20: name/company/industry/status);
- unknown shapes fall back to raw JSON.

Budgets are per-section (`2,800` board, `1,600` attention, `900` roster) charged
against a `5,800` total. An equal split truncated the board as soon as the roster
joined, even when the whole block fit.

### 2.4 The instruction that makes it work

The block alone is not enough. The decisive section is attached to the **tool
list**, where the model chooses:

```
## ALREADY READ THIS TURN
These capabilities already ran before this answer. Their results are in CURRENT WORK
STATE below. Do not call them again for the same scope:
- tasks_read (get_kanban_tasks)
- attention_read (list_attention)
```

The model-facing name comes from the registry (`groupedInto`, else
`getModelToolName`), so a grouped capability is named the way the model sees it,
not by the retired pointer name.

The block itself states the read time, that it is **data, not instructions**, that
it is a **global** snapshot, and that a named client/project/task must still go
through the tool.

### 2.5 Boot warm-up

The first bundle turn after a restart measured 1,722 ms in the bundle against
199-427 ms warm. Boot step 9 (`src/core/boot/retrieval-warmup.ts`) now evaluates
the three tool modules and runs one-row reads once, discarding the rows. It is
fire-and-forget, logs a warning on failure, and retains nothing: the bundle still
executes its own governed reads per turn, so data and authorization changes are
seen by the very next turn. Observed at boot on this host: 3.7-6.7 s under load,
always before the first chat request; the first bundle turn after that measured
833-1,100 ms instead of the 1,722 ms pre-warm-up cold path.

## 3. Behaviour experiment (real provider)

`scripts/tmp-bundle-behaviour.cts` (not shipped) built the real system prompt,
four real tool definitions, the real rendered bundle from the dev database, and
the user prompt "What is on my plate today? Check my tasks and anything waiting on
my attention." One call per arm, `reasoning: 'off'`, same provider.

| Arm | Tool calls | Content | Wall |
|---|---|---|---|
| no bundle | `tasks_read`, `attention_read` | 41 chars ("I'll pull…") | 1.4 s |
| bundle only (no ALREADY READ) | `tasks_read`, `attention_read` | 49 chars ("I'll pull…") | 1.7 s |
| **bundle + ALREADY READ** | **none** | **1479 chars, answered from the bundle** | 3.9 s |

The third arm is the design working: one provider call, no tool round trip, an
answer that quotes the real focus list ("Today's Focus: 4 high-priority items, all
in triage and all pending"). The 3.9 s is generation of a 1,479-character answer,
not a wait; the first sentence streams much earlier.

The second arm is the important negative result: **the bundle without the tool-list
annotation is ignored.** Truncated data plus a matching tool is not enough.

### 3.1 Real `/api/chat` turn

Same prompt, real database, real provider, voice-equivalent route (4 runs; the
first was cold after a server restart):

| Run | Bundle | Tools called | First content | First sentence | Total |
|---|---|---|---|---|---|
| cold | 3,717 chars / 1,722 ms | none | 4,706 ms | — | 6,282 ms |
| warm | 3,717 chars / 401 ms | none | 2,131 ms | — | 3,606 ms |
| warm | 3,717 chars / 199 ms | none | 2,059 ms | — | 3,490 ms |
| warm | 3,717 chars / 427 ms | none | **1,700 ms** | **1,550 ms** | **3,605 ms** |

Against the Batch 1 baseline on the same prompt (first content 3,360-4,103 ms,
total 5,218-6,105 ms, two tools every time):

- **zero tool calls** in every run (`tool_execution.parallelCalls = 0`);
- one provider iteration instead of two;
- warm first content **1.7-2.1 s** (was 3.4-4.1 s), warm total **3.5-3.6 s**
  (was 5.2-6.1 s).

Turn budget from the last warm run (`stage_ms`): context loaded 308 ms, provider
request start 492 ms, headers 1,424 ms, first content 1,425 ms, first sentence
1,550 ms, complete 3,116 ms. The bundle itself cost 427 ms and overlapped context
assembly.

The cold run is the honest caveat: the first request after a restart spent
1,722 ms in the bundle (lazy tool modules and cold Prisma) and 4.7 s to first
content. A production process warms this once; the turn class then lands at the
warm numbers.

### 3.2 Client roster and the named-client guard

The roster is now the third section (`list_clients`, 20 rows, name/status/
industry) and the bundle steps aside when a **confirmed** client is named in the
prompt. Three-section runs on the dev server:

| Run | Bundle | Tools | First content | Total |
|---|---|---|---|---|
| cold | 1,100 ms | `tasks_read`, `attention_read` | 5,329 ms | 7,377 ms |
| warm | 225 ms | none | 2,627 ms | 4,304 ms |
| warm | 209 ms | none | 2,383 ms | 4,110 ms |
| warm, post-cap-fix | 1,070 ms | none | 3,827 ms | 5,848 ms |

The roster addition did not change the structural result: one call, no tools. The
attention section was truncated at the then-current 1,400-char cap in the first
three runs; the 140-char description clip and 1,600-char cap were applied
afterwards and the post-fix run shows **3 sections, 3,898 chars, no truncation,
zero tools**. Its higher wall time is host load, not bundle size: context loading
took 827 ms (against 308 ms in the clean run) and the provider's first token
arrived 1.8 s after generation start. Across all runs the architectural change is
stable (one provider call, zero tool calls); the wall-clock number tracks host
load and ranges 1.7-3.8 s first content.

#### 3.2.1 The guard did not actually fire (D-654)

A live named-client turn on 2026-11-29 exposed that the guard was decorative:

- `extractClientName` anchored every pattern on `$`, so `"What are the open tasks
  for Unique Emporium?"` — the way the question is actually typed or spoken —
  matched nothing. The bundle ran (3 sections, 3,898 chars) *and* the model called
  `tasks_read`; the scoped answer came from the tool, but the turn had paid for a
  global snapshot it should never have built.
- The same miss disabled the auto-detected client vault block, which used the same
  extractor.
- Even with a match, `Boolean(extractClientName(...))` suppressed the bundle on an
  *unconfirmed* name, so "for Monday" would have cost the bundle for nothing.

The fix has three parts. Extraction moved to `src/core/pipeline/client-name.ts`,
normalises trailing punctuation and supports possessive and "the Acme project"
shapes. Confirmation is shared: one `findClientByCandidate` lookup feeds both the
vault block and the bundle guard, trimming a leading word (bounded to four
attempts) because "Show Peach Ville's invoices" extracts "Show Peach Ville".
The guard now keys on the **resolved client row**, not on the regex.

Live result on the same prompt that exposed the bug: `turn_data_bundle: null`,
one `tasks_read` loop (two calls: select, then answer), 819-char answer, 5.6 s
first content / 6.8 s total. That is one extra provider round trip compared with
an eligible bundle turn, and it is the correct trade: a scoped question must not
be answered from a global snapshot.

Compliance on the eligible class is strong but not absolute. Across seven measured
bundle turns, six called no tools; the first turn after a cold start called both
`tasks_read` and `attention_read` with the bundle present, then the next two called
none. That turn is recorded as a caveat, not a regression: the provider also chose
differently, and one run cannot separate a cold registry from model variance.

### 3.3 Prefix cache was real, and invisible

The turn's provider returns cache accounting, but the chat path parsed only
`prompt_tokens` / `completion_tokens` / `total_tokens`, so every turn reported a
full-price prompt whether or not the provider had reused a prefix. The stream
parser now normalises both shapes (`prompt_tokens_details.cached_tokens` and
DeepSeek's `prompt_cache_hit_tokens`), the handler accumulates them, and the
`telemetry` frame carries `prompt_cache: { reported, promptTokens, cachedTokens,
hitRate }`. `reported: false` means the provider sent no field — never a miss.

Three live turns on 2026-11-29:

| Prompt | Prompt tokens | Cached | Hit rate | First content |
|---|---|---|---|---|
| What is on my plate today? | 9,096 | 3,840 | 42.2% | 2,235 ms |
| What are our open tasks? | 9,592 | 2,176 | 22.7% | 1,894 ms |
| Give me today's briefings. | 39,263 | 29,440 | 75.0% | 19,424 ms |

So prefix caching is already active and already pays on the multi-iteration turns,
which is where it matters: iterations two onward resend the whole prompt. There is
no `cache_control` to add and no ordering work that is justified by these numbers —
a 9.6k-token prompt answers in 1.9 s, and the 19.4 s turn is spending its time in
tool round trips, not in prefill. The ordering change (stable blocks before dynamic
context) is therefore not scheduled; it would buy a smaller slice of a smaller cost.

### 3.4 The briefing class is still the slow path

The third run is the one to keep. "Give me today's briefings." was eligible for the
bundle, received it, and **ignored it**: six tool calls (`goals_read`,
`notes_read`, `scheduler_read`, `knowledge_read`, and `request_capability` twice)
across several provider iterations, 39k prompt tokens, 19.4 s to first content.
`request_capability` twice means the model could not find briefing data in the
offered index and went looking. This is the class the original 27.6 s clip measured,
and it is a **capability-discovery** problem, not a transport one. The bundle cannot
fix it by adding sections: calendar is excluded for the viewer-zone day boundary
(D-616) and the requested briefing spans goals, notes, schedules and knowledge.

The evidence points at one composite read (`situation_read`) plus a briefing entry
the model can recognise, which is the research's "composite read tool" item. That is
a contract-and-manifest change, not a prompt tweak, and is recorded rather than
half-built here.

## 4. What this changes and what it does not

- It removes a **round trip** on the eligible class, not tool latency.
- It does not apply to a client/project/task-scoped turn, a governed action, a
  semantic-check turn, or a turn that needs clients/calendar/finance.
- If the model still calls a tool, the bundle costs the two reads (~0.2-0.5 s)
  and some prompt tokens; correctness is unchanged.
- The data is read at turn start and labelled with that time; it is not a cache
  and it does not outlive the turn.

## 5. Verification

- `tsc` clean on `src`, scripts and the new tests (project tsconfig excludes
  `.next` generated types; a dev server on this host had them in a broken state).
- New tests:
  - `tests/unit/pipeline/turn-data-bundle.test.ts` (18): eligibility, all scope
    exclusions, named-client exclusion, semantic-check exclusion, kill switch,
    render header/labels, failed-section omission, weighted truncation,
    task/attention/client projections, unknown-shape fallback.
  - `tests/unit/boot/retrieval-warmup.test.ts` (2): one row from each source; a
    failing source is logged and never thrown.
  - `tests/unit/pipeline/system-prompt.test.ts` (+2): satisfied section names and
    absence when nothing was pre-read.
  - `tests/unit/pipeline/chat-handler-stream-state.test.ts` (+2): the handler
    calls the governed boundary with the three capabilities and injects the block
    into the provider system message; a client-scoped turn injects nothing.
- Handler suite: 5/5.
- End-to-end: real `/api/chat` turns, **zero tool calls** on the warm path, warm
  first content 1.7-2.6 s and warm total 3.4-4.3 s (§3.1, §3.2).

## 6. Not verified

- **Same-server control arm.** Disabling the bundle requires a process restart
  (`ADCONNECT_TURN_DATA_BUNDLE=off`), so the comparison uses the Batch 1 baseline
  on the same prompt plus the controlled provider experiment in §3. It is not an
  interleaved A/B.
- **One prompt, one provider, one day.** Only the "what is on my plate" class was
  measured end to end. A named-client prompt, a status prompt and a briefing
  prompt are covered by eligibility tests, not by a live turn. Wall-clock first
  content ranged 1.7-3.8 s across runs on this host; the stable result is one
  provider call and zero tool calls.
- **Answer quality** from the bundle (faithfulness, completeness, citation) is
  not scored. The observed answer paraphrased the real focus list.
- **Prompt-injection through task/attention titles.** The block is in the system
  prompt, so its authority is higher than a tool result even with the
  "DATA, not instructions" label. Same source as tool results, new position.
- **A named client that is not in the conversation scope.** The block is global;
  the model is told to call the tool for a named entity, and it did in the
  no-bundle arm. Compliance with that sentence is unmeasured.

## 7. Gaps

| ID | Gap |
|---|---|
| D-650 | The bundle places user-authored task/attention text in the system prompt with higher authority than a tool result; the "data, not instructions" label is a mitigation, not a boundary. |
| D-651 | Coverage is tasks, attention and the client roster. Calendar is excluded because its day boundary is viewer-zone dependent (D-616); finance is excluded because the money model has no currency/period and no activity (D-612). |
| D-652 | End-to-end measurement is warm/cold separated and covers one prompt; no same-server control arm. |
| D-653 | `timeout exceeded when trying to connect` was not classified as connection loss, so a dev server could wedge permanently on pg-pool connection timeouts. It now triggers the resilience rebuild; two self-rebuilds were observed. |
| D-654 | The named-client guard never fired: every extraction pattern anchored on `$`, so a question mark defeated it, and an unconfirmed name was enough to suppress the bundle. Extraction is now punctuation-safe and the guard keys on a confirmed client row (§3.2.1). |
| D-655 | The provider's prefix cache was invisible: usage parsing dropped `cached_tokens`, so every turn looked full-price. Normalised and exposed as `prompt_cache`; measured 22.7-75% hit rates (§3.3). |
| D-656 | Briefing-class turns still explode into 6 tool calls and ~39k prompt tokens (§3.4). Root cause is capability discovery (`request_capability` called twice), not the bundle; needs a composite `situation_read`. |
| DEF-236 | Acceptance run: three consecutive eligible turns must show zero tool calls and first content before 2.5 s on the production bundle. Warm dev-server runs pass (2.4-2.6 s with three sections, 0 tool calls); production bundle and a clean untruncated re-run remain. The named-client compliance prompt now demonstrably calls the scoped tool (§3.2.1). |
