# P7-1 workflow stages: promotion UI, dedicated editors and browser acceptance (D-777 / D-779)

**Date:** 2026-12-25
**Status:** IMPLEMENTED AND VERIFIED — closes **D-777** and **D-779**
**Governing policy:** `.opencode/docs/architecture-quality-and-disposition-policy.md` (evidence before disposition; one canonical owner; no parallel promotion path)

## 1. Goal beyond the goal

Not "add a Promote button" and "polish a few editors", but: an operator can **author, run, inspect and govern** P7-1 non-deterministic workflow stages entirely in the product, with truthful shadow/promotion state and no manual fingerprint copying, raw API calls, or model self-promotion.

## 2. Evidence found before disposition

Reading the raw runtime and UI surfaces exposed four real defects below the debt notes:

1. **`builderToDefinition` silently dropped canvas-added `model`/`judgment`/`human` steps.** `knownTypes` in `src/core/workflow/builder-adapter.ts` listed only the older stages; a new node of one of these types produced no step at all (or preserved the old base step verbatim, ignoring edits).
2. **The execution list/detail API and the UI disagreed on the node-run shape.** `/api/workflows/run` returned `nodes: [{nodeId, status}]` and `/api/workflows/run/[id]` returned `nodes` without `output`; `BusinessWorkflowProvider.mapExecution` read `nodeRuns`, so `ExecutionsView` always received **zero node runs**. `AWAITING_PROMOTION` and `SHADOWED` had no status configuration and fell back to the grey "Cancelled" styling.
3. **Non-deterministic stages had no mandatory output-schema editor.** `validateAuthoringSteps` and `buildModelStage`/`buildJudgmentStage` require `outputSpec.schema`, but both the canvas inspector and the structured editor fell back to a generic JSON `config` textarea and could not edit `outputSpec`.
4. **The Automations card nested a `<button>` inside a `<button>`**, producing a React console error whenever the Automations tab rendered, and the structured editor's capability notice still claimed only Tool/Delay/Condition were executable.

## 3. Architecture and disposition

One owner per responsibility; no parallel promotion or execution path:

| Responsibility | Canonical owner | Change |
|---|---|---|
| Bounded run evidence + live promotion read | `src/core/workflow/run-evidence.ts` (NEW, read-only) | Projects `WorkflowNodeRun.output` to a bounded safe shape (strips `rawResponse`/`rawAnswer`), extracts `templateId` + `engineFingerprint` only from `SHADOWED` rows, joins active `JudgePromotion` rows and the caller ceiling mode. |
| Run APIs | `src/api/workflows/service.ts`, `src/app/api/workflows/run/route.ts` | Emit `nodeRuns` with bounded evidence and promotion state; keep `nodes` for compatibility. |
| Human promotion authority | `POST /api/quality/judge/promote` (unchanged, human-only, prohibited to `route_write`) | **No new promotion writer.** The run inspector calls the existing route with `caller: "workflow-model"` and the exact evidence identity. Judgment promotion continues to require earned labels through the Quality judge panel. |
| Dedicated stage editors | `src/v2/workflow/builder/StageConfigFields.tsx` (NEW) | Shared Model/Judgment/Human field editors + mandatory JSON Schema output contract, used by both `PropertiesPanel` (canvas) and `StructuredEditor`, with one output-spec default. Authoritative Ajv validation remains server-side. |
| Canvas ↔ definition conversion | `src/core/workflow/builder-adapter.ts` | `knownTypes` now includes `model`, `judgment`, `human`; `createNode` seeds their default `outputSpec`; `PropertiesPanel.defaultCanvasConfig` delegates to canonical `defaultConfigForStepType`. |
| Run/trigger UI | `ExecutionsView.tsx`, `AutomationsView.tsx`, `business-workflow-provider.ts` | Lowercase node-status normalization; `awaiting_promotion`/`shadowed` status config and tabs; Promotion section with template id, fingerprint, live state and human Promote action; `missed` and `skipped_nonexistent` trigger-history badges; fixed nested-button console error. |

## 4. Security and governance

- Promotion stays behind `requireRouteAuthWithActor` and `promoteJudgeQuestion`; unauthenticated `POST /api/quality/judge/promote` returns **401**; `POST /api/quality/judge/promote` is listed as `prohibited` in `src/core/operations/route-capability-policy.ts` (no model-reachable path can grant itself enforcement).
- `run-evidence.ts` never returns raw model text and never invents a promotion when the ledger read fails.
- Judgment stages still require earned human labels; the UI explicitly states that instead of offering a bypass.

## 5. Verification (outside judges)

- **Unit:** new `tests/unit/workflow/run-evidence.test.ts` (5) and new canvas-added-stage round-trip test in `tests/unit/workflow/p7-1-builder-roundtrip.test.ts`; focused `tests/unit/workflow` + `tests/unit/api/workflows` **34 files / 289 tests green**.
- **Browser acceptance:** `scripts/workflow-p7-stages-browser-check.mjs --browser=all` **PASS in Chromium, Firefox and WebKit** against real Postgres and the real promotion route (7 checks per engine): AWAITING_PROMOTION/SHADOWED rendering, template id + fingerprint display, Promote → `JudgePromotion` row → `promotion.enforced === true`, Model/Judgment/Human dedicated fields in structured editor **and** canvas inspector, missed + DST-skipped trigger history, zero console/page errors, **0 fixture residue**.
- **Gates:** `npx tsc --noEmit` clean; ESLint 0 errors; `npm run check:capability-groups` PASS (588 / 99 / 430, grant 563); `npm run check:operation-manifest` OK; promotion-route 401 without auth.

## 6. Residuals and non-goals

- Remaining DEF-285 residuals: **D-781** (semantic retrieval benchmark / provider-dependent), **D-782** (attribution-only curation merge), **D-783** (HTTP validity/derivation schemas) and **DEF-300** (agent-stage JCode launch, blocked on the D2 Linux host gate).
- Judgment promotion still requires human labels in the Quality judge UI by policy; the workflow inspector reports its earned/promoted state and explains the requirement rather than duplicating the label workflow.
- Full unit suite: **930 passed | 1 failed | 1 skipped (932 files), 8,285 passed | 28 skipped (8,313 tests)**; the only failure was `tests/unit/ingestion/repository-semantic-index.test.ts` hitting the known Windows parallel `.gitconfig` race (D-788), which passes 8/8 in isolation.
