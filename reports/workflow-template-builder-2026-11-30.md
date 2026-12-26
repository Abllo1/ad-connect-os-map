# Workflow template builder — visual executions, real stage types, and governed triggers

**Date:** 2026-11-30
**Clip:** `bvR0mVAHNOFB` — "Workflow template review and execution feedback"
**Scope:** `src/core/workflow/**`, `src/v2/workflow/**`, `src/app/api/workflows/**`,
`src/core/operations/**`, `src/core/governor/capability-groups.ts`, `.os/agents/operator.md`,
`prisma/schema.prisma` (one migration).

## 1. What the recording asked for

Read from the transcript and the frames (0:00–2:50, 5:54):

1. The new workflow browser template / visual execution needs **add, duplicate and delete** for
   steps.
2. "If you're able to choose the types. Why can't I choose another types?" — the Type selector
   offered only `Tool`; every other type was disabled.
3. Descriptions and ordering: "It depends on whatever order stores. You should be able to
   [reorder]."
4. The code view is the only thing on screen there and **should be bigger**.
5. "Why are they all this one I did not…" — every visual node was `TOOL / unknown`, because the
   Tool field was free text defaulting to `unknown`.
6. AI assistance: is it real, and should it be removed? (Kept — it is a real provider call; this
   pass did not remove it.)
7. Publishing: after publishing, the workflow must **leave the draft list**; it still said
   **Edit draft**.
8. "Template page is not scrolling… add pagination."
9. The Executions **Live** button "is just short life nothing else" — it said LIVE without saying
   what it does.
10. Permissions: every action the user can take should be exposed (schedule, webhook, history).
    "Read the frame and check what it means."

## 2. What changed

### 2.1 Three executable stage types, not one

The canonical engine previously executed only `tool` (and `agent`, blocked by D-411). Two
deterministic control-flow stages are now first-class:

| Stage | Contract | Execution | Why it is safe |
|---|---|---|---|
| `delay` | no capability, no permissions, no approval, no verification, cancellable | abortable wait, output `{waitedMs, requestedMs, completedAt}` | advances only the run clock; max 10 minutes (`MAX_WORKFLOW_DELAY_MS`), longer waits belong in a schedule trigger |
| `condition` | no capability, no approval | evaluates `config.conditions` against run variables, `previousStep` outputs, merged upstream inputs, or a constant; output `{result, outcomes}` | reads only values already inside the run |

`buildWorkflowStageContracts` builds both, `NodeExecutor` executes both, and
`authoring-step-support.ts` now marks exactly `tool | delay | condition` executable. Every
remaining type carries a reason **and an alternative** (e.g. approval → a Tool whose capability
requires approval; parallel → independent steps that share a dependency).

Shared comparison semantics live in `condition-evaluation.ts` and are used by both the condition
stage and the scheduler's edge conditions, so a branch edge cannot disagree with the stage that
produced it.

### 2.2 Branching actually branches

- Condition edges now test the stage's own `{result}` (`definition-adapter.ts`), not the first
  configured field with a coerced operator.
- `getFrontier` treats `SKIPPED` as settled (`resolver.ts`).
- `ConditionEvaluator.evaluateEdgeLiveness` runs a node when **at least one** incoming branch is
  live (source succeeded + edge condition passed) and skips it when every branch is dead. The
  previous all-or-nothing check skipped converging joins whenever the untaken branch's edge was
  false.
- A branch target that also lists the condition in `dependsOn` (the UI does this to order it) no
  longer gets an unconditional edge, which previously made both branches run.
- Skipped nodes are persisted and emitted to the ledger as `outcome: skipped`.

### 2.3 The authoring model is ordered and cannot lie

- New steps chain after the previous one (`dependsOn: [previous]`) instead of fanning out from the
  trigger.
- Insert-after, duplicate, delete, move up/down and drag-reorder keep a linear chain linear;
  branching graphs keep their explicit dependencies.
- Adding a dependency that would close a loop is refused with a named message.
- Changing a step's type resets its config to that type's shape (a tool's `{tool,args}` is not a
  delay).
- `validateAuthoringSteps` (new, pure) adds execution validation to the schema validation:
  empty tool, tool not in the registry, missing/over-long delay, condition without conditions,
  invalid timeout. Warnings stay visible per step and in the Errors tab.
- The Tool field is now a picker over `GET /api/workflows/tools` — the capability registry filtered
  by the exact rules the stage-contract builder applies — with risk, approval and description, and
  an explicit manual-entry fallback that is flagged until it matches a contract. Visual nodes get
  the same picker and type-specific editors.

### 2.4 Lifecycle and publishing

- Publishing runs a preflight and **refuses** when blocking errors exist (the dialog lists them).
- Publishing marks the definition and the builder shows a **Template** badge and an **Unpublish**
  action; publication still does not activate (unchanged, truthful).
- The Templates gallery no longer lists published workflows under "Unpublished drafts" with
  **Edit Draft**; both draft and template cards carry **Edit**. Page state is clamped instead of
  reset in an effect.
- **Found while verifying Edit:** `WorkflowBuilder`'s loader fetched `/api/workflows?id=…`, but the
  list route ignores `?id` and returns the collection, so the loader took `data[0]` — the newest
  workflow. Every Edit/Draft action therefore opened the wrong workflow. The loader now selects the
  row whose id matches, cancels stale responses, and reports a missing workflow instead of silently
  showing another one.
- Template gallery scrolling was broken by a non-flex wrapper in `WorkflowsView`
  (`flex-1 overflow-hidden` around a `flex-1` child); the wrapper is now a flex column with
  `min-h-0`, so the inner `overflow-auto` owns scrolling.

### 2.5 Code view and Executions

- Code view hides the console strip, gets a line-number gutter, 13px/1.5rem line height, Format,
  Copy and Save, and no longer turns read-only when the definition has validation errors (that
  made the errors impossible to fix).
- Executions "Live" is a real polling contract: it states `Live · 5s`, shows seconds since the
  last refresh, pauses while the tab is hidden, has a Refresh-now action, and switches itself on
  when a run is in flight.

### 2.6 Triggers execute through the governed run path

`TRIGGER_EXECUTION_SUPPORTED` was `false` because "no enforceable policy authorizes workflow
initiation from a trigger". There is one now: `fireTrigger` calls the **same**
`startComposedWorkflowRun` the `workflow_run` capability uses, which refuses anything that is not
active, archived, revision-less, or whose stages cannot bind to real capability contracts.

- Accepted → a durable `WorkflowRun(PENDING)` owned by a `RUN_WORKFLOW` job, and the trigger log
  says `triggered` (not `success` — completion is the run's own state).
- Refused → nothing is dispatched; the log records `failed` with the reason and **no run
  reference** (migration `20261130220000_trigger_execution_log_optional_run` makes
  `TriggerExecutionLog.workflowRunId` nullable so the schema stops forcing a fake run).
- Webhooks must carry a signing secret (`config.secret`, or explicit
  `config.allowUnsigned: true`) before they may start a run; the webhook route returns 409 for a
  recognised but refused firing.
- Schedule, event and manual firings pass their `via` for audit.

### 2.7 Capability surface (the "permissions" ask)

Nine operations joined the reviewed manifest, the `workflows_read` / `workflows_write` groups,
and the operator grant:

| Operation | Risk | Approval | Verification |
|---|---|---|---|
| `workflow_template_list` | low | no | none |
| `workflow_template_publish` / `_unpublish` | medium | no | read-back |
| `workflow_trigger_list` / `_history` | low | no | none |
| `workflow_trigger_create` / `_update` | medium | no | read-back |
| `workflow_trigger_fire` | medium | no | none |
| `workflow_trigger_delete` | high | **yes** | read-back |

`npm run check:capability-groups` reports 218 contracts, 32 groups, 193 operator grants, PASS.
The route manifest was regenerated (722 classified / 561 exposed) for the new
`GET /api/workflows/tools` route.

## 3. Verification

**Automated**

- `npx vitest run tests/unit/workflow` — 20 files / 202 tests pass, including new
  `condition-branch-execution.test.ts` (16): comparison semantics, all four field sources, edge
  liveness, both branch paths end to end, and a delay inside the run.
- Updated truthfulness suites: `authoring-step-support` (executable set, unsupported reasons,
  authoring validation), `stage-contract` (delay/condition contracts, the 10-minute bound),
  `trigger-truthfulness` (governed run accepted, refusal recorded without a run, unsigned webhook
  refused), `workflow-tool-execution` (condition is no longer an unsupported runtime type).
- Focused sweep (`operations`, `api`, `p1`, `security`, `runtime`, `v2`, `planning`): pass except
  two pre-existing, unrelated failures described in §5.
- Full unit suite: 771 files passed + 1 skipped, 7,118 tests passed + 20 skipped; the 5 failures
  and 2 erroring files are the pre-existing `c5-entity-dialogs` (`entityApi.getById is not a
  function`) and a `boot/retrieval-warmup` unhandled rejection — neither imports workflow code.
- `npx tsc --noEmit` clean; `eslint` 0 errors on all changed paths.

**Live, real database**

- `scripts/verify-workflow-trigger-run.ts` — creates a workflow (tool → delay → condition →
  two branches), activates it, creates a schedule trigger, fires it, runs the queued job:
  run `SUCCEEDED`, `list/pause/cond/yes` `SUCCEEDED`, `no` `SKIPPED`, trigger log `triggered`.
  Re-run with an always-true condition flipped the skip to the false branch — both paths proven.
  All rows deleted afterwards.
- `scripts/verify-workflow-trigger-operations.ts` — create/list/update/delete through the
  capability operations; firing a trigger on a non-active workflow is refused with the activation
  reason and appears in history as `failed` with `runId: null`.
- `scripts/workflow-builder-browser-check.mjs` — Chromium against the real app: 11/11 steps
  (Builder opens, add step, linear chain, registry tool picker binds `list_clients`, Type accepts
  Condition with a real editor, code view full-height with 13px type and no console strip,
  templates scroll 585px in 297px at a short viewport, no "Edit Draft" for published templates,
  a draft opens through Edit, the published template opens through Edit, Live states
  `Live · 5s`), no failed API request, no console error.

## 4. Decisions and their reasons

- **Delay/condition as engine stages, not tool capabilities.** They have no external effect, so
  forcing them through the governor would add permissions and approvals to operations that cannot
  do anything. They still produce contracts, ledger dispatches and node states.
- **HTTP/notification/database stay unsupported.** There is no governed outbound-HTTP or
  notification capability to bind them to; offering them would be a bypass. The UI says so and
  names the capability-based alternative.
- **Triggers reuse `startComposedWorkflowRun`.** A second initiation path would duplicate
  activation, revision pinning, contract resolution, idempotency and queue ownership. The policy
  is therefore the activation gate itself, not a new flag.
- **Refusals are recorded without a run.** A failed firing that never produced a run must not
  invent one; hence the nullable FK.
- **Publication remains non-activation.** The clip's "remove it from draft" is honoured in the
  gallery and the badge; the definition is still a draft until activated, because saying otherwise
  would misreport executability.

## 5. Known gaps (closed 2026-12-01)

The five gaps recorded at delivery were attended in a follow-up pass:

- **D-663** was a stale test mock, not an app defect: `c5-entity-dialogs` now supplies
  `entityApi.getById` and passes 8/8.
- **D-664** — the canvas inspector now has the same Type selector, with config reset shared through
  `defaultConfigForStepType`; a step routed down both condition branches is refused by name at
  authoring validation. Residual: the canvas still lets the author draw both edges; publication
  blocks it.
- **D-665** — publication is a queryable `publishedAsTemplateAt` column (backfilled migration), so
  template search, count and paging are real Postgres queries.
- **D-666** — a recovered run computes the delay's remaining window from the persisted `RUNNING`
  node run and waits only that. Still not a timer table: downtime counts toward the wait, and the
  stage cap stays at 10 minutes.
- **DEF-241** — the builder has a lifecycle badge and Activate/Deactivate through
  `POST /api/workflows/[id]/activation`, which invokes `workflows_write` through the Governor.
  Activation parks on the durable approval, the builder renders Approve/Reject, the existing
  continuation runs it once, and the builder reads the state back. Deactivation runs in place.

Browser verification is still Chromium-only.

## 6. Follow-up pass — the five recorded gaps (2026-12-01)

The five gaps in §5 are closed. Details and evidence:

**D-663 — stale entity-dialog mock.** `c5-entity-dialogs` mocked `entityApi` with only
create/update/delete, while `EntityEditDialog` seeds from `entityApi.getById`. The mock now supplies
a resolving `getById` (null keeps the documented caller-values fallback). 8/8 pass.

**D-664 — canvas type change + branch ambiguity.** `defaultConfigForStepType` moved to
`src/core/workflow/authoring-step-support.ts` and is used by both the structured editor and the
canvas inspector (the canvas resets to its own `toolName`/`durationMs` vocabulary). Authoring
validation refuses a condition whose `trueBranch` and `falseBranch` both list the same step, by
name. Unit coverage: config reset plus the both-branch error; browser coverage: canvas Type moves
Condition → Delay and the delay editor appears.

**D-665 — queryable publication.** Migration `20261201120000_workflow_template_publication` adds
`Workflow.publishedAsTemplateAt`, backfilled from `definition.metadata.publishedAsTemplate` or the
legacy `definition.status = 'active'`. `updateWorkflowWithRevision` accepts the marker in the same
update that writes the definition/revision. `GET /api/templates` and `listTemplates` now use a
Prisma `where` (publication + case-insensitive search), `count`, `skip`/`take`. Live DB:
publish → stamped/list total 1 → unpublish → cleared/0.

**D-666 — delay resumption.** `src/core/workflow/delay-resume.ts` derives a remaining window per
delay node from the persisted `RUNNING` node run's `startedAt`; it is threaded through
`executeFromDefinition` → scheduler → node executor, and `executeDelayNode` sleeps only that
remainder while reporting `requestedMs`/`resumedAfterMs`. A 30 s delay with a 5 ms window resumes in
about 5 ms under test. Residual: no timer table; downtime counts toward the wait and the 10-minute
cap stands.

**DEF-241 — builder activation.** New `GET`/`POST /api/workflows/[id]/activation` authenticates the
caller, passes `callerScopes` to the Governor, and invokes `workflows_write` (`activate` /
`deactivate`). POST activation returns `awaiting_approval` with the durable request id; the builder
renders Approve/Reject, resolves through `/api/governance/approvals`, and the existing
`ToolApprovalContinuation` executes the operation once. The toolbar shows Draft/Active/Paused,
disables lifecycle changes while dirty, and reads the state back. Live route proof: park → approve →
`active`/`isActive`; deactivate → `paused` (completed_verified). Browser check steps 12–14 pass.

**Route policy.** The activation bridge is classified as an internal authenticated bridge in
`route-capability-policy.ts` (the handler owns the governed operation), so the generated manifest is
724 classified / 561 exposed and route parity passes.

**Verification.** tsc clean; workflow-focused suites green (authoring, delay, branches, templates,
route); `check:capability-groups` PASS (235 contracts / 34 groups / 210 grants);
`check:operation-manifest` OK; Chromium `workflow-builder-browser-check.mjs` 15/15.
Not verified: Firefox/WebKit, and the dirty-state comparison against a definition whose JSON key
order changes without semantic change (it would show dirty, never the reverse).
