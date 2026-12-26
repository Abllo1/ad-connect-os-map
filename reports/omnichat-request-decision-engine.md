# OmniChat Request Decision Engine (RDE) — Audit and Implementation

**Date:** 2026-11-22
**Scope:** OmniChat only. Every other workspace keeps its existing path.
**Decision model:** Laya (settled; self-hosted `laya-serve`, `laya` 0.5.2, Apache-2.0 checkpoint from Convai Innovations).
**Status:** Implemented, unit/integration verified; production build blocked by a Turbopack OOM on this host (see §8). No second planner, registry, execution engine or permission system was introduced.

---

## 1. Verified current implementation (audit)

The request path in this checkout is:

```
OmniChat / voice turn
  → POST /api/chat (body parsed once, auth, browser context)
  → kernel.execute({ type: 'chat' })
  → ExecutionPipeline.execute → handleChatRequest
  → ChatHandler:
       body/rate limit → identity + grant profile → lifecycle gate
       → UI navigation projection
       → vault branch
       → canonical user turn
       → context branches (vault, client, project, task, knowledge, ICM,
         agent, continuity) all started concurrently
       → UnifiedCapabilityRegistry.initialize() + getToolDefinitions()
       → system prompt + tool catalogue
       → compactContext
       → canonical assistant in-progress turn
       → resolveCandidates(GENERAL_INTELLIGENCE)
       → streamComplete → tool loop → done/telemetry
```

Findings that still matched the previous latency investigation:

1. **Knowledge was unconditional.** `buildKnowledgeContext()` ran for every non-empty prompt. Its embedding provider call had a 15 s timeout and retried every turn after a 401 (D-230). A cold one-word turn measured **16.0 s to `context_loaded`**; knowledge was 14.4 s of it.
2. **ICM was unconditional.** `loadICMContext()` scanned `.os` on every turn. Warm it is ~56 ms; cold it measured 15.5 s and was the tail of the cold turn.
3. **Work continuity was unconditional.** Seven Prisma queries plus canonical history ran for greetings and one-word answers. Warm ~150 ms.
4. **The whole capability catalogue was advertised on every turn.** `registry.initialize()` reloaded every source per turn and `getToolDefinitions()` resolved 124–125 tools. The prompt therefore carried every schema on every request, including greetings.
5. **Recovery blocked the turn.** `recoverInterruptedTurns()` was awaited before the canonical user turn, although it is maintenance and its own active-execution guard makes it safe to overlap.
6. **Provider resolution started after context.** `resolveCandidates()` (Prisma + credential decryption) ran at generation start, after context preparation.
7. **`detectIntent` was already off the hot path.** Shadow instrumentation runs after generation and does not filter tools. This audit did not change that.
8. **The ExecutiveAgent boundary was already correct.** Chat requests are `type: 'chat'` and the ExecutiveAgent delegates them to the pipeline. `type: 'execute'` remains the ExecutiveAgent's own path; the RDE does not call it or create a parallel planner.

The new RDE sits between step “identity/lifecycle” and “context preparation”. It does not replace any owner below it.

---

## 2. The decision contract

`src/core/decision/types.ts` defines the minimum record. It is additive and versioned (`version: 1`):

| Field | Purpose |
|---|---|
| `requestClass` | greeting, conversational, context_question, knowledge_question, tool_assisted, governed_action, complex_work |
| `route` | conversation, chat_tools, clarification, executive |
| `needsKnowledge` / `needsIcm` / `needsContinuity` | conditional preparation selection |
| `needsConversationHistory` | transcript/history read, distinct from work-state continuity |
| `needsCapabilities` + `capabilityFamilies` + `capabilityCandidates` | capability exposure selection |
| `capabilitySelection` | none / candidates / all |
| `clarification` | whether the model must ask before acting |
| `method` | deterministic / laya / laya+deterministic / fallback |
| `confidence`, `abstained`, `reasonCodes`, `fallback` | validation, abstention, safe-path evidence |
| `timing` | total, deterministic and Laya durations; no hidden reasoning |
| `evidence` | prompt length, conversation/context facts, existing intent labels |

No chain-of-thought, prompt text or model state is stored in the record.

### Deterministic first

`src/core/decision/deterministic-classifier.ts` reuses the existing `resolveConversationIntent()` and the existing `toolPointers` catalog. It handles mechanical facts and hard constraints:

- greetings/acknowledgements → conversation, no retrieval, no tools;
- navigation/UI manipulation → conversation (the existing UI command projection applies it);
- explicit mutation/execution/approval, or a high-risk verb plus a domain noun → governed action;
- explicit multi-step signals → complex work (executive route);
- explicit knowledge wording → knowledge question;
- explicit domain/read/tool signals → tool-assisted with candidates;
- context references with prior state → context question;
- unresolved references, vague action phrases and empty prompts → low confidence (semantic check).

Deterministic confidence ≥ 0.65 is used immediately. Laya is not called for mechanical facts, explicit governed actions, explicit knowledge/tool/complex requests, greetings or ordinary conversation.

### Laya only for the genuinely ambiguous remainder

`src/core/decision/laya-decision-model.ts` is the single Laya boundary. It uses the documented `POST /v1/systemone` wire contract; there is no SDK, Python import or model-specific code elsewhere in OmniChat.

One composite question (`request_shape`) returns class + capability family + clarification in a single forward pass. The five-question contract was measured at **10.4 s** on this CPU; one question is **0.99–2.05 s warm** (first inference ~9 s). The one-question design is what makes a CPU deployment usable at all.

Laya output is validated structurally: every requested question must be present, the choice must be one of the declared labels, confidence must be finite, and abstention is rejected. Malformed output, unsupported labels, low confidence, timeouts, HTTP failures and an open circuit all return `undefined`; the engine then uses deterministic confidence ≥ 0.6 or the existing safe full-preparation path.

A boot-time warmup (`warmLaya()`, started by `ensureBoot`) keeps the first inference out of the first real decision. While a warmup is pending or failed, inline Laya is skipped rather than queued behind checkpoint initialization.

---

## 3. Request preparation boundary

### A. Essential synchronous work (unchanged)

- Authentication, body parse, request validation.
- Conversation identity (`Conversation` row), grant profile and lifecycle gate.
- Rate limit, security/policy checks and the information required to make a safe decision.
- Canonical user-turn persistence.
- The model/provider request itself.

### B. Conditional synchronous work (now selected by the RDE)

| Work | When it runs |
|---|---|
| Knowledge retrieval + embeddings | class needs knowledge (explicit knowledge wording, Laya, or safe fallback) |
| ICM rules/skills | governed actions, complex work, Laya says so, or fallback |
| Work continuity (goals/planning/attention/activity) | context questions, governed actions, complex work, fallback |
| Conversation history | every non-greeting, non-navigation, non-clarification turn; `includeWork: false` reads history only |
| Entity/vault context | existing validated `clientId`/`projectId`/`taskId`/canvas anchors (unchanged) |
| Capability discovery | only when `needsCapabilities`; names are narrowed before schema resolution |

### C. Deferrable work

- `recoverInterruptedTurns()` is started fire-and-forget after the canonical user turn is queued. It never blocks the provider and its active-execution guard keeps the current turn safe.
- `prisma.conversation.update`, usage logging and skill-usage tracking were already fire-and-forget.
- Provider candidate resolution is started in parallel with context preparation.

Nothing whose absence compromises correctness, authorization, safety or execution context is deferred.

---

## 4. Request-sensitive capability exposure

The Unified Capability Registry remains the only registry and the only source of schemas. Two additive changes were made:

1. `ensureInitialized()` — chat discovery no longer calls `initialize()` (full source reload) on every turn; registration is still live through `registerCapability()`, and the freshness window is 60 s.
2. `modelNames?: readonly string[]` on `CapabilityDiscoveryAuthorization` — an **exposure filter** applied after authorization, never a grant.

`src/core/decision/capability-exposure.ts` scores the already-registered contracts against the prompt and the RDE candidates, keeps at most 10, and always adds `clarify_question` for a clarification turn. If no candidate is trustworthy it returns `modelNames: null` (the full authorized surface), never a guess.

Every exposed definition is still:

- bounded by `selectedAgentPermissions` from `PermissionSandbox` (`getAgentToolPermissions`);
- resolved by the registry's own five-dimension checks (enabled, available, authorized, executable, schema);
- executed through `processToolCalls` → `PermissionSandbox` → high-risk approval gate/JCode boundary.

RDE cannot grant a permission, bypass approval or authorize execution. A selected name that is not in the grant profile is dropped by the registry; the regression test asserts this directly.

Measured exposure:

| Prompt | Before | After |
|---|---|---|
| `hello` | 124–125 tools | 0 |
| `Reply with exactly one word: pong` | 124–125 | 0 |
| `List all clients` | 125 | 10 (including `list_clients`, `get_client_vault`) |

---

## 5. Integration points and what was preserved

| Authority | Preserved |
|---|---|
| Kernel / ExecutionPipeline / ExecutiveAgent | Chat still enters through `kernel.execute` and the pipeline. `route: 'executive'` selects the existing chat tool loop; the ExecutiveAgent still owns pipeline `execute` requests. No second planner. |
| ICM / Knowledge / Continuity | Same owners and same builders; only the guard changed. `buildContinuityContext({ includeWork })` is the same context path, not a parallel one. |
| Unified Capability Registry | Same registry, same registration, same invalidation; `ensureInitialized` and `modelNames` narrow work, they do not replace it. |
| PermissionSandbox / high-risk approval / Human Attention | Unchanged. RDE neither calls nor bypasses them. |
| Runtime / JCode / outcome verification | Unchanged. Tool execution still goes through the existing boundary. |
| Cancellation, budgets, execution lifecycle | Unchanged; the RDE receives the turn signal so a cancelled decision does not hold the request open. |
| Telemetry | Same SSE `telemetry` frame. Added `request_decision` and `capability_resolution.exposure/authorized`; the same summary is persisted in the usage row metadata. No second observability system. |

---

## 6. Measured results

All numbers are from this checkout on 2026-11-22, Windows, local dev server, real provider (Opencode Go/deepseek-v4.1-flash). They are **measurements**, not estimates. Provider TTFT varies materially between runs; ranges are shown where measured.

### Baseline (production server before the change, warm)

| Prompt | TTFT | `context_loaded` | Tools |
|---|---:|---:|---:|
| `Reply with exactly one word: pong` | 7,040 ms | 197 ms | 124 |
| same, first request after boot | 24,425 ms | 16,021 ms | 124 |

Cold breakdown: knowledge 14.4 s (embedding 401/15 s timeout), ICM 15.5 s, continuity 12.9 s.

### A/B on the same dev server (`RDE_ENABLED=false` vs default)

| Prompt | RDE off TTFT | RDE on TTFT | Context off → on | Tools off → on |
|---|---:|---:|---:|---:|
| `hello` | 2,088 ms | 1,478–3,137 ms | 199 ms → 45–274 ms | 125 → 0 |
| `pong` | 4,504 ms | 1,993–2,948 ms | 1,359 ms → 28–108 ms | 125 → 0 |
| `List all clients` | — | 4,793 ms | 36 ms | 125 → 10 |
| `What did we decide about that?` | — | 4,127 ms | 102 ms | 125 → 0 |

The pong row is the cleanest A/B: **4.5 s → 2.0 s TTFT** and **1.36 s → 28 ms context** on the same server. The final 2.9 s run reflects provider variance; the pre-RDE production baseline for the same prompt was 7.0 s.

### Cold and specialized paths

- Knowledge request (first after restart): 12.5–17.9 s, dominated by the embedding provider. After the breaker opened, the next knowledge turn was **8.2 s TTFT / 80 ms context**.
- Governed action (cold ICM): 9.4 s TTFT, 1.55 s context (ICM 1.53 s). Warm ICM is ~50 ms.
- Every RDE decision measured **0.5–14.5 ms** deterministic, with no Laya call for the tested mechanical prompts.

### Real Laya verification

`scripts/verify-laya-rde.ts` against a real `laya-serve` (CPU, 16 threads, `english` checkpoint):

| Prompt | Shape | Confidence | Warm elapsed |
|---|---|---:|---:|
| `hello` | greeting | 0.958 | 1.5 s |
| `List all clients` | crm_read | 0.817 | 1.0 s |
| `According to our stored notes, what did the client decide?` | context_question | 0.444 | 18.4 s (outlier run) |
| `What did we decide about that?` | clarify | 0.679 | 7.5 s (outlier run) |
| `Can you look into that for me?` | conversational | 0.812 | 1.8 s |
| `Delete the Acme client` | governed_action | 1.000 | 2.1 s |
| Q4 plan/analyze | complex_work | 0.932 | 4.8 s |

The 0.444 answer is correctly rejected by the validator; that request uses the deterministic/safe path. This is why the confidence and abstention checks matter more than a “model said so” shortcut. This table exercises the model directly, including prompts the engine resolves deterministically; it is not the engine's Laya call distribution.

---

## 7. Files changed

### New

| File | Reason |
|---|---|
| `src/core/decision/types.ts` | Versioned RDE contract |
| `src/core/decision/deterministic-classifier.ts` | Mechanical facts/hard constraints from existing intent resolver + pointer catalog |
| `src/core/decision/laya-decision-model.ts` | Replaceable Laya HTTP boundary, validation, timeout, circuit breaker, warmup |
| `src/core/decision/laya-questions.ts` | One composite Laya question set |
| `src/core/decision/request-decision-engine.ts` | Merge, validate, fallback and decision record |
| `src/core/decision/capability-families.ts` | Candidate vocabulary (not a registry) |
| `src/core/decision/capability-exposure.ts` | Bounded exposure plan over authorized registry contracts |
| `scripts/verify-laya-rde.ts` | Real-model verification/timing script |
| `tests/unit/decision/request-decision-engine.test.ts` | 20 RDE/Laya/fallback/exposure tests |
| `tests/unit/pipeline/chat-handler-rde.test.ts` | 8 OmniChat × RDE integration tests |
| `tests/unit/governor/registry-exposure.test.ts` | 5 registry exposure/authorization tests |

### Modified

| File | Reason |
|---|---|
| `src/core/pipeline/chat-handler.ts` | Start RDE early; gate knowledge/ICM/continuity/history/capabilities; defer recovery; overlap provider resolution; telemetry |
| `src/core/governor/unified-registry.ts` | `ensureInitialized()` + request-scoped `modelNames` exposure filter |
| `src/core/runtime/continuity-context.ts` | `includeWork: false` history-only mode (same context path) |
| `src/lib/semantic/embeddings.ts` | D-230 hot-path guard: 1.5 s timeout + immediate breaker on auth/missing key, 60 s open |
| `src/core/boot/boot-layer.ts` | Background Laya warmup at boot |
| `src/env/validation.ts`, `.env.example` | `LAYA_*`, `EMBEDDING_TIMEOUT_MS`, `RDE_ENABLED` documentation |
| `scripts/benchmark-chat-ttft.ts` | Prints `request_decision` telemetry |
| `tests/unit/pipeline/chat-handler-latency-observability.test.ts` | Pins the unrelated latency suite to full preparation via an explicit RDE mock; adds new stage keys |
| `tests/unit/pipeline/chat-handler-knowledge-scope.test.ts` | Pins RDE to full preparation (suite is about scope propagation) |
| `tests/unit/pipeline/chat-context-manifest.test.ts` | Same; also fixes `toolPointers` mock to an array |
| `tests/unit/semantic/embedding-probe.test.ts` | Resets the new process-global embedding breaker between tests |
| `.gitignore` | Ignores the local `.laya-venv` and `.bench` |
| `docs/DEBT.md` | D-536/D-537/D-538 |
| `docs/DEFERRED-WORK.md` | DEF-206/DEF-207 |
| `docs/architecture/knowledge-memory-learning-reasoning.md` | Laya status and superseded recommendation |
| `docs/audits/fast-decision-constrained-action-audit.md` | Supersession note |

No user-authored working-tree changes outside these files were reverted. The pre-existing Video Studio, voice and artifact changes remain untouched.

---

## 8. Tests, build and remaining blockers

### Executed

| Suite | Result |
|---|---|
| `tests/unit/decision` | 20/20 pass |
| `chat-handler-rde` | 8/8 pass |
| `registry-exposure` | 5/5 pass |
| `chat-handler-knowledge-scope`, `chat-context-manifest`, `embedding-probe` | 24/24 pass |
| Full unit suite | **656/661 files, 6063/6069 tests pass** |
| Integration `chat-handler-canonical-history` (real DB, 120 s timeout) | 5/5 pass |
| `npx tsc --noEmit` | clean |
| ESLint on changed source | 0 errors; warnings are pre-existing `any`/unused parameter |

The 4 failing unit files / 5 tests are the pre-existing Video Studio drift recorded in **D-524**: `video_thumbnail` not yet in the expected operator grant (3 files) and two VideoHub routes missing from the generated route manifest (1 file). The sixth failure is the pre-existing `repository-provenance` parallel-environment race (`ADCONNECT_REPOS_DIR` is process-global); it passes 6/6 in isolation. They are unrelated to the RDE and were not hidden or weakened.

### Build blocker

`next build` (Next 16.2.7 Turbopack) aborts on this host with a Rust allocation failure (`memory allocation of 10485760 bytes failed`) at 3.5–7 GB free physical memory, before route compilation. `next build --webpack` reaches route compilation but fails on the pre-existing client bundle for `pg`/`tls`. The measurements above were taken on a working dev server before the final dependency reinstall. At handoff, after restoring missing transitive packages (`@babel/runtime`, `@alloc/quick-lru`) with `npm install`/`npm ci`, a cold `next dev` compile remains stuck at `Compiling instrumentation Node.js` on this host; that is an environment/dependency-state blocker, not an application-code failure. No test was skipped to mask it. A host with more memory and a clean Turbopack cache (or a fresh `node_modules` from the lockfile) is required to complete production build/start verification.

### Explicitly deferred / open

- **D-536:** CPU Laya inference is 1–18 s; inline gating is budgeted and falls back. GPU/accelerated deployment is required for Laya on every ambiguous turn.
- **D-537 / DEF-207:** no labelled evaluation corpus for RDE precision/recall or capability recall. Representative fixtures pass; production accuracy is not claimed.
- **D-538 / DEF-206:** `laya-serve` is not yet a supervised service/container with pinned weights and a restart policy.
- **D-230:** the embedding provider still returns 401 in this environment; the new breaker bounds the cost, but the credential/endpoint must be fixed for real knowledge retrieval.
- **D-524:** pre-existing Video Studio test drift.

---

## 9. Final data flow

```
OmniChat / voice transcript
        │
        ▼
POST /api/chat  ── auth, body parse (once), conversation id, browser context
        │
        ▼
Kernel.execute({type:'chat'}) ── ExecutionPipeline ── handleChatRequest
        │
        ├─ essential: rate limit, identity, grant profile, lifecycle gate
        │
        ▼
Request Decision Engine (src/core/decision/)
        ├─ deterministic classifier (existing intent resolver + pointer catalog)
        ├─ confidence ≥ 0.65 ──────────────────────────────┐
        └─ confidence < 0.65 → one Laya question ── validate ┤
             timeout / malformed / low confidence / unavailable
                              └─ deterministic or safe fallback
        │
        ▼
selected preparation (concurrent where selected)
        ├─ conversation history (non-greeting)
        ├─ work continuity      (context/governed/complex)
        ├─ knowledge retrieval  (knowledge class)
        ├─ ICM rules/skills     (governed/complex)
        └─ entity/vault blocks  (existing validated context)
        │
        ▼
UnifiedCapabilityRegistry.ensureInitialized()
        ├─ grant profile allowedTools (PermissionSandbox)
        ├─ RDE exposure plan (≤10 names; all on fallback/complex)
        └─ real schemas, five-dimension checks
        │
        ▼
provider candidates (started in parallel) → streamComplete
        │
        ├─ SSE: start/state/context_loaded/chunk/done/telemetry
        │     telemetry.request_decision + capability_resolution
        │
        └─ tool calls → processToolCalls → PermissionSandbox
              → HighRiskApprovalGate → JCode/domain execution
              → outcome verification → canonical turns
```

The RDE is a selection layer on this path. It never owns the conversation, the registry, permissions, approvals, execution or verification.
