# P7-1 — Workflow Stage Expansion, Output Contracts, Side-Effect Rule and Occurrence Scheduler

**Date:** 2026-12-24  
**Status:** implemented and verified in the bounded scope below; owner review pending.  
**Plan of record:** [`docs/engineering/lifeos-quality-loop/P7-1-workflow-stages-and-scheduler.md`](../engineering/lifeos-quality-loop/P7-1-workflow-stages-and-scheduler.md)  
**Owner decisions:** 2026-12-24 (`model → judgment → human → agent`; mandatory JSON Schema contracts; strict side-effect ancestor rule; occurrence-aware scheduler; close DEF-297)

## 1. What shipped

### 1.1 New stage types and mandatory contracts

- `src/core/workflow/definition.ts` adds `model`, `judgment`, `human` step types/configs and additive `execution.guard` metadata. Existing definitions remain valid.
- `src/core/workflow/json-schema-validation.ts` validates non-deterministic output contracts with the reviewed `ajv` dependency (pinned `8.20.0`): object type required, invalid JSON/missing required/type mismatch/enum/nested errors explicit; no free-text fallback.
- `model`, `judgment` and `agent` require `outputSpec.schema`; `outputSpec.required: false` is refused. Authoring validation and `prepareWorkflowRun` share the rule.
- `src/core/workflow/authoring-step-support.ts` marks `model`/`judgment`/`human` executable in the palette with default configs; `parallel`/`subworkflow`/`approval`/`notification`/`http`/`database` stay unsupported. `agent` stays blocked with the D-411/executable-launch reason (DEF-300).
- Builder adapter round-trips all new types/configs/guard metadata; palette offers Model, Judgment and Human Approval; inspector falls back to JSON config for these types (D-779).

### 1.2 `model` and `judgment` stages (shadow first)

- `src/core/workflow/stage-runtime.ts` uses the single Phase 3 transport:
  - `callStructuredModel` was added to `src/core/evaluation/judge-transport.ts` (same GENERAL_INTELLIGENCE role, timeout, secret scan, strict JSON parse, engine fingerprint) and `callJudgeModel` handles the workflow callers.
  - `src/core/evaluation/callers.ts` registers `workflow-model` and `workflow-judgment` callers with explicit daily call/token budgets; thresholds/deciding remain in `decide()`.
- Every call records an `EvaluationRun` row for budget accounting and evidence; invalid JSON/schema mismatch fails with raw-response + validation evidence stored on the failed stage; retry happens only when the step declares an explicit `retry.maxAttempts` (bounded ≤10).
- Effective authority:
  - `judgment`: `getJudgeQuestionStatus(caller='workflow-judgment', templateId, engineFingerprint)` requires earned human labels **and** human promotion for the current fingerprint; stale promotion reverts to shadow; `decide()` is the only threshold comparison; uncertain/malformed/refused answers are never pass.
  - `model`: requires an active human promotion in `JudgePromotion` for `caller='workflow-model'`, the derived template id (prompt + system prompt + schema hash) and the exact engine fingerprint; the existing human-only `/api/quality/judge/promote` route supports `caller='workflow-model'` (no label-earning bar for model templates; D-777 notes the missing UI control).
- **Shadow semantics:** an unpromoted stage runs, validates and stores evidence, then parks with node `SHADOWED` and run `AWAITING_PROMOTION`. No downstream step or side effect executes; the parked run is evidence, not a failed run and not a success. A promoted rerun executes downstream. Queue/executor/state/deriveTerminalStatus and engine event handling were extended for this state.

### 1.3 Side-effect ancestor rule (strict, authoring + preflight + runtime)

- `src/core/workflow/side-effect-guard.ts` classifies side effects as write/execute tool capabilities and agent stages (unknown effect defaults write), computes transitive ancestors, and validates:
  - a deterministic validation ancestor (`condition` or read-only tool with an object output schema covering the declared preconditions) that transitively precedes the side-effect stage;
  - a `human` stage ancestor that explicitly lists the exact `{stageId, operation}` it authorizes;
  - the side-effect `execution.guard.validates` / `approvedBy` binding, with `operation` matching the actual `tool:<name>` / `agent:<id>`.
- Authoring validation, `prepareWorkflowRun`, and `WorkflowBuilder` preflight (using registry tool effects) run the same rules; unguarded write/execute stages are refused by name.
- Runtime (`NodeExecutor`) checks persisted state before invoking a side-effect tool/agent: validation ancestor SUCCEEDED; durable approval bound to the exact operation, run, stage and canonical params fingerprint (approval parameters store per-target `{stageId, operation, paramsFingerprint}` computed by the human stage from resolved target args). Missing/unrelated/mismatched evidence gives `Side-effect guard refused node …` and the tool/agent is never invoked. Existing Governor/high-risk approval remains on top.

### 1.4 `human` stage

- `src/core/workflow/human-stage.ts` parks the node on the existing durable approval gate with `toolName = workflow_human:<stageId>` and parameters carrying workflow id, run id, stage id, prompt and authorizations. It never creates a new approval engine.
- `src/security/tool-approval-continuation.ts` recognizes the reserved human-stage prefix after the atomic claim: it consumes once, records the decision payload `{ decision: 'approved', approvalRequestId, decidedBy, decidedAt, stageId }` and calls the existing workflow `onExecuted` continuation (node SUCCEEDED + `RUN_WORKFLOW` resume). Rejections/timeouts use the existing `onRejected` path (node/run FAILED with reason). No tool replay and no caller-scope requirement for a human decision.
- `timeoutMs` is validated and `onTimeout` can only deny, but no durable expiry worker exists yet (D-776).

### 1.5 Occurrence-aware scheduler and DEF-297

- Reviewed dependency `cron-parser` (pinned `5.12.0`, MIT) is the cron-timezone/DST calculator in new `src/core/workflow/occurrence.ts`: cron/IANA validation, occurrence enumeration, deterministic wall-slot occurrence keys (`occ1:…`), spring-forward nonexistent detection (cron-parser shifts forward; we detect the shift and skip instead), fall-back wall-slot dedupe (first occurrence once), bounded scans and grace resolution (default 5 minutes, bounded 0–60 minutes, env override).
- Migration `20261224170000_workflow_trigger_occurrence` (applied; 108 migrations): `WorkflowTrigger.scheduleCursorAt`, `WorkflowTrigger.scheduleGraceMs`, `TriggerExecutionLog.occurrenceKey`, `TriggerExecutionLog.scheduledFor`, unique `(triggerId, occurrenceKey)`, index on `(triggerId, scheduledFor)`.
- `src/lib/scheduler/trigger-scheduler.ts` is now one tick loop over registered enabled schedule triggers (no node-cron timing ownership). It:
  - initializes a null cursor to now on first observation (no historical flood);
  - logs occurrences past grace as `missed` without firing/backfilling;
  - fires within-grace occurrences through the existing `fireTrigger` with an occurrence claim (claimed log row first; unique loser skips as `SKIPPED`, no second run);
  - logs spring-forward nonexistent slots as `skipped_nonexistent`;
  - advances the cursor monotonically and tops out at the bounded 50-per-tick scan (continues backlog next tick rather than skipping it).
- `trigger-operations.ts` validates cron/IANA timezone/grace on create/update using the same module and supports the occurrence claim/log fields; `fireTrigger` claim works with the unique index.
- **DEF-297 closed:** `src/core/standing/adapters.ts` (`workflow.schedule-triggers/1.1.0`) uses `previousOccurrence` (cron/IANA/DST-aware) plus recorded firing status (`triggered`/`failed`/`missed`/`skipped_nonexistent`) to judge the latest expected occurrence; the old silence window remains only as a compatibility fallback for legacy rows without schedule config.

## 2. Files touched

- New: `src/core/workflow/{json-schema-validation,side-effect-guard,stage-runtime,human-stage,occurrence}.ts`; `prisma/migrations/20261224170000_workflow_trigger_occurrence/`; `scripts/verify-p7-1-workflow-stages.ts`; tests `tests/unit/workflow/{occurrence,json-schema-validation,p7-1-stages,stage-runtime,p7-1-node-executor,human-stage,trigger-scheduler,p7-1-builder-roundtrip}.test.ts`.
- Changed (flow): `src/core/workflow/{definition,authoring-step-support,authoring-validation,stage-contract,builder-adapter,definition-adapter,node-executor,scheduler,state,executor,operations/trigger-operations,capabilities/workflow-run-composition}.ts`; `src/lib/scheduler/trigger-scheduler.ts`; `src/lib/queue/registry.ts`; `src/security/tool-approval-continuation.ts`; `src/core/evaluation/{judge-transport,callers,judge-calibration}.ts`; `src/core/standing/adapters.ts`; builder UI `NodePalette/PropertiesPanel/WorkflowBuilder`; `package.json`/`package-lock.json` (`ajv@8.20.0`, `cron-parser@5.12.0`); `prisma/schema.prisma`.
- Tests updated: `authoring-step-support`, `stage-contract`, `standing/adapters`, `security/workflow-approval-continuation`.

## 3. Verification

| Check | Result |
|---|---|
| New focused workflow/standing/security tests | **34 files / 305 tests passed** (includes 27 new model/judgment/occurrence/guard tests, 7 NodeExecutor dispatch/guard tests, 8 human-stage/continuation tests, 5 scheduler tests, 1 builder round-trip test) |
| Evaluation + continuation rerun | **9 files / 79 tests passed** |
| Live proof `npx tsx scripts/verify-p7-1-workflow-stages.ts` | **PASS 16 checks**, residue 0: missed outside grace (11:00), within-grace fire once (12:00), occurrence key, real run, duplicate claim SKIPPED with one run, spring-forward nonexistent skipped without run, non-firing log unique claim, standing adapter fails missed expected occurrence |
| `npx tsc --noEmit` | clean |
| `npm run check:capability-groups` | PASS (568 contracts / 97 groups / 412 operations, grant 543) |
| `npm run check:operation-manifest` | OK |
| Prisma | migration `20261224170000_workflow_trigger_occurrence` applied, client regenerated |
| Full unit suite (`npx vitest run tests/unit`) | **exit 0 — 911 files passed + 1 skipped (912), 8,197 tests passed + 20 skipped (8,217), 0 failed** (521.69s) |
| ESLint on touched paths | 0 errors (118 warnings, mostly pre-existing/React setState advisory) |

### Explicitly not verified / residual

- No live provider calls were spent for `model`/`judgment`; their transport/authority/validation semantics are covered with the single transport mocked, and the transport additions are covered by existing evaluation suites.
- No live durable-approval card walk-through for a `human` stage in the browser; the continuation branch and gate contract are unit-tested and reuse the already-proven workflow approval continuation path.
- `agent` stage remains blocked: no reviewed executable JCode launch capability exists in this build (DEF-300). The mandatory schema and side-effect guard are wired and unit-tested; the agent execution path fails closed as before.
- No Chromium/Firefox/WebKit acceptance for the new builder stages/parked states in this pass (D-779); builder adapter round-trip and palette/support tests pass.
- Residuals: D-776 (human timeout has no durable expiry worker), D-777 (model template promotion has no UI control), D-779 (minimal editors/browser acceptance), DEF-300 (agent JCode capability).
