# OmniChat System 2 — Streaming & TTFT Audit, Optimization and Verification

**Date:** 2026-11-23
**Scope:** OmniChat response generation (System 2): provider dispatch → provider stream → server SSE → client rendering → voice hand-off.
**Primary model:** `deepseek-v4.1-flash` (Opencode Go). **Fallback:** `mimo-v2.6-flash` (same provider).
**Baseline:** the RDE implementation of 2026-11-22 is treated as current and was not reopened.

---

## 1. Executive summary

The pipeline was **already streaming correctly**. Provider deltas reached `onToken`, the server wrote each released segment with no debounce, the SSE contract disabled proxy buffering, and the client rendered each chunk. The audit did **not** find a hidden "wait for the full response" bug.

What it did find was four classes of real, measurable loss:

1. **A hidden reasoning phase.** DeepSeek V4.1 Flash streams `delta.reasoning_content` **before** `delta.content`. The parser only understood `delta.content`, so 0.7–3.3 s of active model work looked like a stalled request, and a reasoning-only completion returned `''` — a silent, empty turn. On a 200-word question, the first *content* token arrived **3.25 s after the provider's first byte**, all of it invisible.
2. **A silent-failure class.** A 200 stream carrying an in-band `{ error }`, or producing no content and no tool call, was treated as a successful empty answer. The fallback was never tried because the request "succeeded".
3. **Blocking work on the presentation path.** Shadow intent observation was `await`ed between the provider's last token and the release of the retained tail (and between tool iterations). It was explicitly documented as something that must never affect TTFT.
4. **A transport that stayed invisible while it worked.** The response headers were returned immediately, but no byte was written until kernel boot / capability scan / provider dispatch completed. On the cold path the first byte arrived **2.0 s after the headers**.

All four are fixed, plus a provider-declared reasoning-control path for mechanical turns and a stale-while-revalidate capability snapshot. Verified against the live provider and the real route handler.

**Measured, same harness, warm process, real provider:**

| Case | Before TTFT | After TTFT | Before first visible | After first visible |
|---|---|---|---|---|
| Greeting ("Hello! How are you today?") | 1488 ms | **1017 ms** (−32%) | 1603 ms | **1103 ms** (−31%) |
| Greeting ("hello") | — | 1438 ms* | — | 1504 ms* |
| Factual ("capital of France?") | 3558 ms | 3041 ms | 3784 ms | 3056 ms |
| 200-word explanation | 5805 ms | 3872 ms | 5818 ms | 3887 ms |
| Cold first byte (headers → byte) | 2541 − 468 = **2073 ms** | 467 − 466 = **1 ms** | — | — |

\* Provider variance run; the structural result is `first_content ≈ response_headers` (no reasoning phase) rather than the specific millisecond.

Only the greeting row and the cold-first-byte row are **structural** (a phase removed, a byte written). The factual and 200-word rows include provider run-to-run variance; reasoning is still enabled there, and their movement is not claimed as attributable to this change. The per-run causal evidence is that `first_content − response_headers` fell from 703 ms to ~2 ms on the greeting path, and that the provider's reasoning boundary is now reported (`first_reasoning_token`) instead of being invisible.

**Fallback verified end-to-end:** with the primary role pointed at a non-existent model, the provider answered `400 model…`, the ordered fallback `mimo-v2.6-flash` streamed the answer in 3 chunks with `finish_reason: stop`, and the turn completed with no duplicated content.

**Cancellation verified:** abort at 800 ms → stream terminated with an `error` frame, no `done`, zero content.

**RDE, permission sandbox, approval gate, provider budgets and the execution lifecycle are unchanged.**

---

## 2. Verified pre-implementation streaming architecture

```
POST /api/chat
  └─ parse body, auth, chat-context, conversation id           (route)
  └─ new ReadableStream.start():
       heartbeat timer, disconnect signals                     (route)
       kernel.execute({type:'chat', signal, timeoutMs})         (route → kernel)
         └─ ExecutionPipeline → handleChatRequest               (pipeline → handler)
              ├─ ensureLoaded(), agent/grant/lifecycle checks
              ├─ RDE decideRequest()                            (selection only)
              ├─ context branches (vault/knowledge/ICM/continuity) in parallel
              ├─ capability discovery (registry) + tool schemas
              ├─ compactContext (only when oversized)
              ├─ streamComplete({stream:true, tools, candidates})
              │    └─ fetch POST {baseUrl}/chat/completions
              │       └─ SSE reader → delta.content → onToken()
              ├─ sentence segmenter (clause 64 / bound 192)
              │    └─ sendEvent('chunk', {content}) → controller.enqueue()
              └─ done / telemetry / persistence
```

Verified properties (before the change):

- Provider request body included `stream: true`; the reader parsed `data:` frames and fired `onToken` **per delta** (`src/lib/llm-providers.ts`).
- `sendEvent` called `controller.enqueue(sseFrame(...))` **synchronously** — no batching, no timer (`chat-handler.ts`).
- The SSE contract sent `text/event-stream`, `no-transform`, `X-Accel-Buffering: no`, `Connection: keep-alive`, plus a 15 s comment heartbeat (`src/lib/sse.ts`, `/api/chat`).
- The client used `TextDecoder(stream:true)`, buffered split frames across reads, accumulated `chunk` events and replaced the accumulation on `done` (`src/v2/components/chat-stream.ts`, `OmniChat.tsx`).
- Provider candidates were resolved once per turn; retry (503/429) and ordered fallback already existed; a caller abort was re-thrown as a cancellation, never treated as a candidate failure.
- Timing instrumentation already existed: `stage_ms`, per-attempt `ProviderTiming` (`request_start_ms`, `response_headers_ms`, `first_stream_chunk_ms`, `first_content_delta_ms`, `generation_end_ms`), and a validated `ServerTurnTiming` contract.

So the work was not "add streaming". It was "make what streams honest, complete and observable".

---

## 3. Findings and source evidence

### F1 — Reasoning deltas were discarded (HIGH, perceived TTFT + correctness)

Live probe of the configured primary (Opencode Go, `deepseek-v4.1-flash`), 200-word prompt:

```
control:  headers 917ms, firstReason 921ms, firstContent 4389ms, reasoningChars 1427,
          reasoningTokens 313, finish "length"
```

The parser read only `delta.content` (`llm-providers.ts`, stream loop). Consequences:

- No progress signal for 0.7–3.3 s after the provider had started answering.
- `result` became `none` when reasoning consumed the budget before any text.
- The handler returned an empty successful answer (`finalContent = ''`), the client rendered nothing, and the fallback was never tried.

### F2 — Empty and in-band-failed completions were "successful" (HIGH, reliability)

`streamComplete` returned `{content: ''}` for a 200 stream with no content. `parsed.error` was never inspected, so a gateway error event was skipped as "malformed". The fallback exists precisely for this class and could not engage because no attempt was considered failed.

### F3 — Presentation tail blocked by awaited shadow observation (MEDIUM, tail latency)

`chat-handler.ts` ran `await detectIntent(...)` after every generation, before deciding the iteration had produced tool calls. The retained segmenter tail is released after that block. A slow/hanging detector therefore delayed the last visible text of an already-complete answer. The block's own comment claimed it "cannot affect TTFT".

### F4 — No byte on the wire until work finished (MEDIUM, cold-start and proxy behaviour)

The route returned SSE headers immediately, then `kernel.execute()` booted/loaded/resolved before the first `start` frame. Measured cold: headers at 543 ms, first byte at 3586 ms. Proxies and browsers see a connection with no bytes; users see an unexplained wait.

### F5 — Capability freshness could block dispatch (MEDIUM, first capability turn)

`UnifiedCapabilityRegistry.ensureInitialized(60s)` blocked and re-read every source when the window expired. First capability-bearing turn measured ~1.3 s between `context_loaded` and `llm_generation_start` (candidate causes: the blocking reload and lazy tool-schema module loading; both are now pre-paid or non-blocking).

### F6 — SSE parsing was narrower than the SSE spec (LOW, compatibility)

The reader required `data: ` with a space, ignored comments implicitly, and did not join multi-line `data:` fields. A differently-framed but valid stream (notably a fallback provider or an intermediary) became an empty answer.

### F7 — Full Markdown re-render per network read (LOW, long-stream rendering)

`setLiveContent(stream.content)` ran on every read. With the whole Markdown tree re-parsed per update, cost grows with answer length × chunk count. Not a TTFT issue; a long-answer smoothness issue.

### F8 — An error after partial output erased what the user saw (LOW, honesty)

`pushChatStreamChunk` replaced accumulated content with `"Error: …"` when an error frame arrived. The partial answer was real and already presented.

### F9 — Provider exposes a reasoning-off control (opportunity, measured)

```
thinking: { type: "disabled" }   firstContent  832ms   reasoningChars 0
reasoning_effort: "none"         firstContent  780ms   reasoningChars 0
control                          firstContent 4389ms   reasoningChars 1427
```

A 3.5 s reduction in first-content time on the same prompt — but only for turns where deliberation cannot add value. Applied narrowly (see D3).

---

## 4. Baseline measurements

Method: the **real** `/api/chat` route handler, real kernel, real Postgres, real provider, driven in-process with a real `ReadableStream` and a real SSE consumer. Timing is monotonic from before `POST()`.

| Case | headers | 1st byte | server TTFT | provider headers | provider 1st content | 1st visible chunk | chars |
|---|---|---|---|---|---|---|---|
| cold execution (warmup) | 468 | 2541 | 4791 | 4265 | 4269 | 7078 | 4 |
| greeting | 28 | 33 | 1488 | 692 | 1395 | 1603 | 124 |
| factual (10 tools) | 17 | 21 | 3558 | 1401 | 2190 | 3784 | 52 |
| 200-word explanation (8 tools) | 13 | 17 | 5805 | 2429 | 5681 | 5818 | 1263 |
| complex (125 tools, 4 iterations) | 16 | 21 | 71674 | 2236 | — | 71881 | 3995 |

Pre-LLM prep on warm turns was already small: `context_loaded` 35–57 ms, RDE 2–12 ms, `llm_generation_start` 93–124 ms. TTFT was provider-bound. The complex case exposed a separate product gap: 108k input tokens across 4 tool iterations before the first user-visible text (D-540).

Raw provider probes (no app):

| Probe | headers | first content | reasoning chars |
|---|---|---|---|
| tiny prompt | 646–1270 ms | +18–101 ms | 0–50 |
| 8k-token system prompt | 1537 ms | 1546 ms | 0 |
| 200-word prompt | 917 ms | 4389 ms | 1427 |

Prompt size is a secondary factor (+~0.9 s from +8k tokens); the reasoning phase is the dominant content-TTFT component.

---

## 5. Root causes

1. **The provider's output model was not modelled.** Content was the only delta kind the transport understood; reasoning, finish reason, in-band errors and reasoning token accounting were invisible.
2. **"No content" was conflated with "success".** The fallback contract ("before any user-visible output") was unreachable for the most common silent failure.
3. **Observation was placed on the critical path.** An explicitly non-behavioural telemetry call was awaited before presentation.
4. **The transport had no first write.** Headers alone do not make a stream observable.
5. **Freshness was "block until fresh"** rather than "serve and revalidate".
6. **The client rendered at I/O cadence, not paint cadence.**

---

## 6. Decisions

### Remove
- The awaited shadow `detectIntent` on the response path (now fire-and-forget, with the same log payload).
- The duplicated dead abort check at the end of `streamComplete`.

### Fix
- Reasoning deltas are parsed, counted, timed and **never exposed**; the first one emits one truthful `state: thinking`.
- In-band provider errors: fallback if nothing was presented, terminal `LlmStreamError` if content was already presented (never restart mid-answer).
- Empty completion (no content, no tool call): the attempt is a failure; fallback is attempted; if every candidate produces nothing, the turn fails with an explicit message instead of silence.
- SSE `data:` with or without a space, multi-line `data:` join, comments and CRLF.
- Error-after-partial keeps the partial and reports the error alongside it.
- An immediate `: open` comment frame before any application work.

### Optimize
- Provider-declared `reasoningOff` fragment, applied only when the RDE classifies the turn as a mechanical greeting. Deployment note: the fragment lives on the provider row (`LlmProvider.metadata`), exactly like the extra headers already stored there:
  ```json
  { "reasoningOff": { "thinking": { "type": "disabled" } } }
  ```
  A provider without the key is called exactly as before (no unknown parameters), so the fallback and every unconfigured environment keep working. The dev Opencode Go row is configured and verified.
- Capability registry: stale-while-revalidate; first call still blocks, reload failure keeps the last good snapshot, concurrent stale reads share one reload; boot warms it in the background.
- Client live content: first slice paints synchronously, later slices coalesce to one per animation frame; the authoritative `liveContentRef` stays exact.

### Split
- Transport-open (route) / presentation timing (handler) / provider transport (llm-providers) / display cadence (client) now each own their boundary; no layer infers another's.

### Add
- `ProviderTiming.first_reasoning_delta_ms`, `reasoning_chars`, `finish_reason`, `reasoning_control`.
- `stage_ms.first_reasoning_token`; `generation_provider.iterations[]` reasoning fields; validated `ServerTurnTiming.providers[]` reasoning fields.
- `usage.reasoning_tokens`, `CompletionResponse.finish_reason`.
- `LlmStreamError` for "failed after presentation began".

### Preserve
- DeepSeek primary / MiMo fallback and their order.
- Retry policy (one retry on 503/429), idle/total provider bounds, execution ceiling.
- Kernel, ExecutiveAgent, PermissionSandbox, approval and Human Attention boundaries.
- RDE decision surface; no re-classification, no new planner.
- The 64/192 presentation policy (measured gap: 13–226 ms — not a bottleneck; changing it would risk TTS phrasing for negligible gain).
- Reasoning text is never logged, returned or displayed.

### Defer
- Disabling reasoning for broader turn classes (needs a quality benchmark) — DEF-208.
- Speculative/hedged second generation — DEF-209.

---

## 7. Files changed

| File | Change |
|---|---|
| `src/lib/llm-providers.ts` | Reasoning parsing/timing (count only), SSE framing tolerance, in-band error handling, empty-completion fallback, `finish_reason`/reasoning usage, `reasoning:'off'` with provider declaration, `LlmStreamError`, no duplicate abort block |
| `src/core/pipeline/chat-handler.ts` | One truthful `thinking` state on first reasoning delta, `first_reasoning_token` stage, non-blocking shadow observation, reasoning policy from RDE `requestClass`, provider timing telemetry fields |
| `src/app/api/chat/route.ts` | Immediate `: open` frame at stream start |
| `src/lib/sse.ts` | `SSE_OPEN_FRAME` / `sseOpen()` |
| `src/core/governor/unified-registry.ts` | Stale-while-revalidate freshness, single-flight reload, snapshot preserved on failure |
| `src/core/boot/boot-layer.ts` | Background capability-registry warmup (mirrors the existing Laya warmup) |
| `src/v2/components/chat-stream.ts` | `createLiveContentCoalescer`, `error` on stream state, partial preserved on error |
| `src/v2/components/OmniChat.tsx` | Frame-coalesced live rendering with synchronous first paint; incomplete-turn marking for terminal errors |
| `src/lib/voice/turn-timing.ts` | Reasoning/finish/control fields in the validated provider timing contract |
| `tests/unit/intelligence/llm-stream-reasoning.test.ts` | New — 12 cases |
| `tests/unit/governor/unified-registry-freshness.test.ts` | New — 5 cases |
| `tests/unit/pipeline/chat-handler-stream-state.test.ts` | New — 3 cases |
| `tests/unit/v2/chat-stream.test.ts` | Error/partial + coalescer cases |
| `tests/unit/api/chat-route-transport.test.ts` | Open-frame contract, comment-aware parsing |
| `tests/unit/voice/turn-timing-contract.test.ts` | Reasoning round-trip/rejection |
| `tests/unit/intelligence/llm-provider-timing.test.ts` | Empty stream is now a failed attempt |
| `tests/unit/v2/omnichat-server-state.test.ts` | Assertions follow the coalesced path |
| `docs/DEBT.md`, `docs/DEFERRED-WORK.md`, `AGENTS.md` | Debt, deferral and status |

---

## 8. Final streaming architecture and data flow

```
provider SSE frame
  ├─ usage / finish_reason                → CompletionResponse (+ reasoning_tokens)
  ├─ delta.reasoning_content              → count + first_reasoning_delta_ms
  │                                          → onReasoningDelta(chars) → state:thinking (once)
  │                                          → NEVER shown, logged or stored
  ├─ delta.content                        → fullContent + first_content_delta_ms
  │                                          → onToken → segmenter (64/192)
  │                                          → presentCleaned → chunk frame → controller.enqueue
  ├─ delta.tool_calls[index]              → accumulated fragments
  └─ { error }                            → no content yet? fail attempt → fallback
                                            content already shown? LlmStreamError (terminal)

end of stream
  ├─ content → success
  ├─ tool calls only → tool iteration
  └─ nothing → failed attempt → next candidate → honest error if all fail

route:  `: open` → …events… → close, 15 s heartbeat, disconnect → abort
client: decode → parse (split frames) → accumulate → coalesced paint (sync first) → done replaces
```

**Fallback contract:** a candidate is abandoned only while nothing has been presented. Once a content delta has been emitted, the turn cannot switch providers or restart; the only outcomes are completion or an explicit truncated failure.

---

## 9. Tests and verification

**TypeScript:** `npx tsc --noEmit` → clean.
**ESLint (changed files):** 0 errors (28 pre-existing `any` warnings).
**Full unit suite:** 664 files, 6097 tests → **660 files / 6092 tests pass; 5 failures, all pre-existing and unrelated.**

All five are drift from the working tree's Video Studio / VideoHub changes, not from this track:

- `ual-014-identity-discovery`, `agent-definition-loader`, `conversational-agent-permissions` (2) expect 124 operator tools; `.os/agents/operator.md` now lists `video_studio` + `video_thumbnail` instead of `media_generation` (125).
- `route-capability-adapter` reports two new routes missing from the generated manifest (`GET /api/videohub/renders/stream`, `GET /api/videohub/thumbnails`).

They were left untouched rather than "fixed" by editing another workstream's expectations.

New coverage:

- reasoning is counted/timed and never reaches content or logs;
- tool-call-only iterations remain distinct from reasoning-only ones;
- `data:` without a space, multi-line `data:`, comments, CRLF;
- in-band error before content → fallback; after content → terminal, no duplicate call;
- empty completion → fallback → honest aggregate error;
- `usage.reasoning_tokens` + `finish_reason`;
- reasoning-off fragment applied only to a declaring provider, never to the fallback;
- registry: first call blocks, fresh serves, stale returns immediately, single-flight, failure keeps snapshot;
- handler: exactly one reasoning `thinking` state, reasoning text absent, `first_reasoning_token` recorded, reasoning policy per RDE class, hanging detector cannot block `done`;
- route: the stream opens before kernel boot; comments are not application events;
- timing contract: reasoning fields round-trip and malformed values are rejected;
- client: first paint immediate, later updates coalesced, flush/cancel no loss, partial preserved on error.

**Live provider verification (real model, real key):**

| Scenario | Result |
|---|---|
| Greeting | reasoning control applied (`thinking: disabled`), `first_content ≈ response_headers` |
| Factual | reasoning 196 chars reported at `first_reasoning_token`, content streamed |
| 200-word | reasoning 878–1418 chars, first truthful state at ~1.7–2.1 s, content streamed |
| Primary failure | `400 model…` → MiMo fallback streamed 3 chunks, `finish: stop`, no duplication |
| Cancellation | abort at 800 ms → error frame, no done, 0 chars, execution cancelled |
| Cold start | first byte 1 ms after headers (was 2073 ms) |

### Verification limitations (honest)

- `next build` OOMs on this host (documented D-523) and `next dev` (Turbopack) stalls at instrumentation compilation, and webpack dev fails on a pre-existing client/server boundary (`pg` → `fs`). A production `next start` HTTP benchmark was therefore not possible. The harness drives the **real route handler** and the real `ReadableStream`, which is the application's transport code; only the Next HTTP server layer is absent. Header flush and proxy behaviour are verified from the contract and the open-frame test, not through nginx.
- Browser-level visual confirmation of frame-coalesced rendering was not possible without a dev server; covered by unit tests only.
- Voice first-audio was not re-measured with a live TTS call in this session; the server-side first-chunk timing that gates it is measured (1.5 s on the greeting path).

---

## 10. Before / after

Warm process, same harness, same provider/model.

| Metric | Before | After | Note |
|---|---|---|---|
| Greeting TTFT | 1488 ms | **1017 ms** | reasoning phase removed (structural) |
| Greeting first visible | 1603 ms | **1103 ms** | |
| Provider content after headers (greeting) | 703 ms | **2 ms** | reasoning control |
| Factual first visible (separate run) | 3784 ms | 3056 ms | reasoning still on; run variance |
| 200-word first visible (separate run) | 5818 ms | 3887 ms | reasoning still on; run variance |
| First truthful state during reasoning | none | ~1.7–2.1 s | new `thinking` frame |
| Cold first byte after headers | 2073 ms | **1 ms** | open frame |
| Silent empty turns | possible | **impossible** | failure or fallback |
| In-band provider error | ignored | classified | fallback/terminal |
| Tail flush blocked by shadow | awaited | **not awaited** | |
| Display updates | per read | ≤1/frame after first | first paint unchanged |

Numbers marked "run variance" are not claimed as improvements attributable to the change: provider latency moved between runs (first content ranged 1776–2190 ms on the factual prompt across runs). The structural changes are the ones with causal evidence: reasoning phase removal (content == headers), open-frame flush (byte == headers), and failure classification.

---

## 11. Remaining issues, blockers, debt

- **D-539** — on a mid-stream failure, segments already released are preserved, but the segmenter's retained tail (≤192 chars) is inside the failed scope and is lost. The client keeps everything it was shown and the turn is marked interrupted. Fixing it requires the handler to own the tail across the provider call.
- **D-540** — tool-heavy complex turns can spend 70–100 s before the first user-visible text: RDE exposes all 125 capabilities, the model reasons and batches tool calls, and four iterations each re-send a ~50–108k-token context. Truthful states and tool events make the wait legible; reducing it needs a product decision (e.g. plan-then-answer, narrower exposure).
- **D-541** — `reasoningOff` is only sent to a provider that declares it in `LlmProvider.metadata`; the dev row for Opencode Go is configured, but a fresh deployment must declare it (documented in the report/DEFERRED). Without the declaration the fast path is simply absent, never broken.
- **D-542** — `deepseek-v4.1-flash` has no price entry (`[UsageInterceptor] Unknown model pricing`), so cost is recorded as unavailable. Token counts are correct.
- **Blocked verification:** no usable `next dev`/`next build` on this host (pre-existing), so no HTTP-level/browser-level benchmark. No product blocker.
- Pre-existing unrelated failure: `ual-014-identity-discovery` tool-count drift from the Video Studio permission change.

---

## 12. Invariants confirmed

- **RDE:** untouched. The handler consumes `decision.requestClass` exactly as before; the only new use is reading `greeting`. No new classifier, no second planner, no change to the confidence/fallback logic.
- **Permissions / approval / Human Attention:** no path changed. Capability discovery still goes through the registry, the sandbox still decides each invocation, high-risk calls still park behind durable approval. The reasoning-control fragment affects the provider request body only; it grants nothing.
- **Provider configuration:** DeepSeek remains primary, MiMo fallback, in the same order, with the same retry policy and bounds.
- **Fallback semantics:** only before any presented content; after content, terminal failure with the partial preserved. No splicing, no duplicate answer.
- **Cancellation:** abort → provider fetch signal → reader → handler → execution → route; verified live at 800 ms, and the transport `cancel()` path still aborts the execution signal (existing tests pass).
- **Execution governance:** Kernel, ExecutiveAgent, pipeline state transitions, canonical history and usage persistence unchanged.
- **Reasoning privacy:** only character counts and timestamps are recorded. No reasoning text is returned, streamed, logged or persisted.
