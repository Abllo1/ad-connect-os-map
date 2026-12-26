# Goal spine: Client, Project, and Task goals with computed progress and Canvas links

**Date:** 2026-11-28
**Clip:** `YF4zPWech4oO` (operator review of Goals, Notes/Detail, Canvas links, and Planning records)
**Status:** Implemented and verified at the API/domain/test level. Browser acceptance pending.

## 1. What the operator asked for

The clip and the follow-up message asked for:

- Client Goals, Project Goals, and Task Goals, with more than one goal per owner.
- A clear answer to where goals live in the UI.
- A real progress mechanism, not a bare percentage field.
- Goals linkable to Canvas scope work, in both directions, with the linked record viewable.
- A personal Goals surface whose navigation and progress are understandable.
- The same review also raised Notes → Detail, the missing strategic registers
  (Vision/Roadmap/Initiative/Scenario/Forecast), concise decision records, and
  milestone/Canvas navigation. Those are recorded as deferred work, not silently
  claimed as delivered.

## 2. The model

### 2.1 Scope is derived, never duplicated

A goal belongs to exactly one owner:

| Owner | Foreign key | Meaning |
|---|---|---|
| Client | `Goal.clientId` | An outcome the client relationship exists to produce |
| Project | `Goal.projectId` | An outcome the project exists to produce |
| Task | `Goal.taskId` | An outcome the task must achieve |
| Personal | all three null | The existing personal register |

There is no `scopeType` column. `goalScopeOf()` derives the scope from the foreign
keys, so a goal cannot claim one scope while pointing at another. Writes reject more
than one owner (`validateGoalScopeFields`).

Hierarchy rules enforced by the API:

- A client goal may parent project goals and task goals of the same client.
- A project goal may parent task goals of the same project.
- A task goal is a leaf; it cannot parent another goal.
- Personal goals stay in the personal tree and cannot have a business parent.
- Cycles are rejected by walking the proposed parent's ancestry.

### 2.2 Progress has a source

`Goal.progressMode` is one of:

- **manual** — the stored percentage the user enters.
- **derived** — rolled up from child goals by priority weight (critical 4, high 3,
  medium 2, low 1). Inactive children (archived/cancelled) are excluded from the
  roll-up but still counted. A derived task goal with no child goals follows its
  task status (`triage 0`, `todo 10`, `ready 20`, `in_progress 50`, `review 80`,
  `blocked 30`, `completed 100`).
- **metric** — normalized from `baselineValue`, `currentValue`, `targetValue`,
  `metricDirection` (`increase` or `decrease`).

Every API response carries:

- `effectiveProgress` — the computed value the UI should show.
- `progressSource` — `manual | derived | metric | task-status | completed | inactive`.
- `health` — `overdue | at-risk | watch | on-track | completed | paused | inactive | unknown`.
- `scope`, `childCount`, and the resolved client/project/task display relation.

`Goal.progress` remains the stored/manual value. Derived values are persisted by
`recomputeGoalTree()` after goal writes and after a task status change through
`PATCH /api/tasks`, while reads always recompute so a stale column cannot lie to the
API. Client progress is the weighted roll-up of project goals, and project progress
is the weighted roll-up of task goals, once those links exist.

### 2.3 Health is pace, not a second opinion

`goalHealthOf()` compares effective progress with elapsed time between
`startDate`/`createdAt` and `targetDate`. Overdue is a real date comparison; at-risk
is 20 points behind the elapsed pace; watch is 5 points behind. A completed goal is
100 regardless of its stored value.

## 3. Where goals populate in the UI

| Surface | Placement | What it shows |
|---|---|---|
| **Client space** | New **Goals** tab after Overview | Client goals, project goals, and task goals in one hierarchy; overall progress; create/edit/detail; Canvas links |
| **Client Overview** | **Client goals** card after the stats grid | Overall progress, the three highest-risk active goals, link to the Goals tab |
| **Project space** | Existing **Goals** tab, upgraded | Project goals and their task goals; create/edit/detail; Canvas links |
| **Project Overview** | **Project goals** card | Overall progress and active goals, link to the Goals tab |
| **Task space** | Existing **Goals** tab, upgraded | Task goals; a task goal can follow task status; link to its project/client goal |
| **Task Overview** | **Active Goals** count and a **Goals** shortcut | Real count from the task-scoped API, one click to the tab |
| **Personal → Goals** | Scope rail above the list: All / Personal / Clients / Projects / Tasks | Same data, filtered by scope; scope chips, health, source, expandable description |
| **Canvas** | Goal nodes and any note can carry a Goal reference | `+ Goal` on a selected Goal node creates a canonical goal in the current client/project/task scope and links it |
| **Goal detail** | Canvas section | Every board/node where the goal appears, with Open and Unlink actions; link to an existing note or create a new Goal note |

Deep links now open the right tab: `goalRecordUrl()` includes `scope`, `entity`,
`entityType`, and `tab=goals`. `useSpaceTab` consumes a valid `?tab=` once (and
removes it from the address bar) so a Canvas reference lands on the Goals tab
instead of resetting to Overview.

## 4. Canvas linking

The Canvas remains the owner of layout and keeps only `{kind:'Goal', id}` on a node.
`/api/goals/[id]/canvas` adds the reverse path without copying record data:

- `GET` scans the caller's owned boards and returns every node that references the
  goal (`documentId`, `documentTitle`, `scopeType`, `scopeId`, `version`, `nodeId`,
  `nodeTitle`).
- `POST { documentId, nodeId? }` links the goal to an existing note, or creates a
  Goal note at a free position. If the note already references another record, it
  returns `409` unless `replace: true`.
- `DELETE ?documentId=&nodeId=` removes only the matching Goal reference.
- Writes are compare-and-swap on `CanvasDocument.version`, so two tabs cannot
  silently overwrite each other.

The Canvas toolbar's `+ Goal` action posts a derived goal in the canvas scope and
then writes the node reference. This is the "link it to Canvas scope work" path the
operator could not find in the clip.

## 5. API contract

`GET /api/goals` accepts:

- `scopeType=client|project|task&scopeId=...` (canonical), or the legacy
  `clientId` / `projectId` / `taskId` pair.
- `personal=1` for the unscoped register.
- `id`, `status`, `search`, `parentId` (`root` for top-level), `page`, `limit`.
- Client scope expands downward: direct client goals, project goals of the
  client's projects, and task goals of those projects (or directly client-linked
  tasks). Project scope expands to its task goals. Task scope is exact.

`POST` / `PATCH` validate the owner against the real Client/Project/Task records,
validate the parent scope and cycle, and refuse direct `progress` on derived or
metric goals. `DELETE` refuses to orphan child goals and returns `404` for an unknown
id.

Migration: `20261128121505_goal_scope_and_metrics` adds `Goal.clientId`,
`progressMode`, `successCriteria`, `baselineValue`, `targetValue`, `currentValue`,
`metricUnit`, and `metricDirection`, plus the client relation and index.

## 6. Verification

### Automated

| Check | Result |
|---|---|
| `npx tsc --noEmit` | clean |
| `npx eslint` on changed sources | 0 errors (warnings are pre-existing or explicit `any` in legacy core) |
| Focused V2/Canvas/Goals/Planning suite (Goal-spine baseline) | **159 files, 1,604 tests passed** |
| Kernel/Planner/Cognitive/Runtime suite | **79 files, 711 tests passed** |
| Full unit suite (`npx vitest run tests/unit`) | **742 files passed + 1 skipped, 6,791 tests passed + 20 skipped, 0 failures** after the review loop and assistant capability. Two earlier reruns each hit one known parallel git-fixture flake (`repo-manager` / `repository-provenance`); `tests/unit/ingestion` passes **11 files / 91 tests** together and each flake passes isolated. This is the pre-existing ingestion concurrency race, not a Goal failure. |
| Focused goal/review/operation/capability suite | **10 files, 63 tests passed** |
| `tests/unit/goals/goal-model.test.ts` | 16 passed (scope, metric, task status, weighting, inactive children, completion, cycle, health, stored-source fallbacks) |
| `tests/unit/api/goals-route.test.ts` | 8 passed (title, owner ambiguity, task validation, task parent, metric, derived progress) |
| `tests/unit/api/goal-canvas-link.test.ts` | 5 passed (reverse lookup, link note, conflict, create note, unlink) |
| `tests/unit/v2/goal-workspace.test.tsx` | 3 passed (hierarchy, detail + Canvas, scoped create dialog) |
| `tests/unit/v2/use-space-tab.test.tsx` | 3 passed (deep link, session fallback, invalid tab) |
| `tests/unit/goals/goal-review.test.ts` | 10 passed (completion, target extension, priority, stored basis, regression, child risk, pause, no auto-apply) |
| `tests/unit/goals/goal-review-service.test.ts` | 8 passed (live-graph review, typed missing goal, named apply, empty/unknown/already-applied rejection, list truthfulness) |
| `tests/unit/v2/goal-reviews.test.tsx` | 3 passed (evidence render, explicit apply, run review) |
| `tests/unit/operations/goal-operation-catalog.test.ts` | 3 passed (manifest publication, risk/approval, group ownership) |

### Real database, in-process routes

A disposable fixture (the existing Peach Ville client plus a temporary project and
task; the temporary project/task and all test goals were deleted afterwards)
exercised the actual route handlers and the real Postgres database:

- Client goal 201, project goal 201 with the client parent, task goal 201 with the
  project parent.
- Client scope returned all three goals: task `10/task-status`, project
  `10/derived`, client `10/derived`.
- `PATCH /api/tasks` moved the task to `in_progress`; the tree recomputed to
  `50/50/50`.
- Completing the task goal rolled the project and client goals to `100`.
- Metric goal returned `25/metric`; a two-owner write returned 400.
- Canvas: created a board, linked a note to the goal, `GET` found the link, unlink
  succeeded, board and goals were deleted. Final counts: 0 `VERIFY` goals, 0 fixture
  tasks.

The route manifest was regenerated after adding `/api/goals/[id]/canvas`:
**706 routes classified, 545 exposed** (`scripts/generate-route-capabilities.ts`). The
link mutation is classified as a write (`POST`) and unlink as approval-required
(`DELETE`), so the new route cannot bypass the UAL-023 policy.

### Browser acceptance (Chromium, real dev server)

After killing a stale Next child that was holding port 3000 without serving, a clean
`npm run dev` answered `/api/health` 200 and `/v2` 200. The full operator journey was
then driven in Chromium against the real database:

- **Client goal** created in Peach Ville → Goals. The empty state, New goal dialog,
  parent picker, and overview refresh all worked. The row rendered `Rolled up`.
- **Project goal** created in a disposable Peach Ville project. The parent picker
  offered the client goal, proving hierarchy selection is wired to the real scope.
- **Task goal** created in the project's disposable task. The parent picker offered
  both the project and client goals. With the task in `triage`, the row showed
  **Task status** and `0%`.
- **Roll-up**: `PATCH /api/tasks` moved the task to `in_progress`; the task goal became
  `50%`, the project goal rolled to `50%`, and the client goal rolled to `50%`. The
  UI showed **Task status** on the leaf and **Rolled up** on both ancestors.
- **Deep links**: `?view=crm|projects&scope=…&entity=…&entityType=…&tab=goals` opened
  the correct client/project/task space directly on the Goals tab and removed the
  one-shot `?tab=` afterwards. This is the destination used by Canvas references.
- **Canvas**: from the goal detail, a Goal note was created on a disposable board,
  the section showed `CANVAS 1`, **Open in Canvas** navigated to the board with the
  Goal node selected (`GOAL`, `active · 50%`, linked goal id), and **Unlink from
  Canvas** returned the section to `CANVAS 0` with the honest empty message.
- **Personal → Goals**: scope rail showed `All 3 / Personal 0 / Clients 1 / Projects 1
  / Tasks 1`, with 50% and the correct source label on each card.
- **Overview surfaces**: Client overview card `CLIENT GOALS 3` at 50% with three
  rows and View all; Project overview card `PROJECT GOALS 2` at 50%; Task overview
  showed `1 Goal`, `Active Goals 1`, and Goals/Canvas shortcuts.

The browser pass found one truthfulness defect: a **derived** goal with no children
reported `progressSource: "manual"` (and the UI said **Manual**), even though the
stored percentage was only a placeholder until a child existed. `GoalProgressSource`
now has a distinct `stored` value used by derived-with-no-basis and incomplete-metric
goals; the UI label is **Stored value**. Two new unit tests cover both cases
(`goal-model.test.ts`, 16 tests).

All browser fixtures were deleted afterwards: 0 `BROWSER ACCEPT` goals, tasks,
projects, and Canvas documents remained.

### Not verified

- **Firefox / WebKit.** The pass used Chromium only; the CSS and Canvas behavior in
  other engines is unmeasured.
- **Real user goals.** The dev database had zero goals before the pass. The browser
  pass used disposable client/project/task rows that were removed afterwards.
- **Task deletion / project deletion re-scoping.** The current relation is
  `onDelete: SetNull`; deleting a task can leave its goals unscoped. See D-631.
- **Automatic metric ingestion and scheduled reviews.** The review loop exists, but no
  cadence scheduler or metric source ingestion was added. See DEF-232 / D-636.
- **Live approval card for `goal_review_apply`.** The capability is high-risk and
  approval-required (catalog and group parity tests), and the UI applies proposals
  directly with the user's click, but a real chat approval card for this action was not
  driven end to end in this pass.

## 7. Goal review loop and assistant capability

### Review loop

- `GoalReview` (migration `20261128190000_goal_reviews`) stores an immutable snapshot:
  progress/health/source at review time, confidence, evidence signals, named proposals,
  notes, and the applied changes.
- `assessGoalReview` is deterministic: it reads the live graph and proposes only
  evidence-backed changes — complete when a linked task or all child goals are done,
  extend a passed target by 14 days, raise a low/medium priority when health is at-risk
  or overdue, and pause only when nothing is active or moving. Every proposal carries
  `requiresApproval: true`; a review never edits a goal.
- `applyGoalReview` requires named proposal ids, applies only those fields in a
  transaction, records `appliedChanges` with the actor, and recomputes the tree.
- The Goal detail renders **Reviews** below Canvas: run a review, see confidence,
  signals and proposals, select proposals, apply them, and see the applied/pending
  count. Earlier reviews are listed.
- Browser verification: a disposable completed task goal with a passed target produced
  **High confidence**, a critical **Target date passed** signal, and two proposals
  (**Mark the goal completed**, **Extend the target date**). Selecting only completion
  and applying it changed the goal status to `completed`, showed **Applied**, and left
  the target-extension proposal pending. The client/project ancestors rolled to 100%.
- The same path was exercised against real Postgres in-process: 0 → 50 → 100, a review
  with `complete-goal`, application recorded `complete-goal:active->completed`, and the
  client goal returned 100 derived. All `VERIFY` rows and reviews were deleted.

### Assistant capability

- `goals_read` (list/get/review_list) and `goals_write` (create/update/review/apply_review)
  are page-shaped groups in the UnifiedCapabilityRegistry, the operator grant, the RDE
  families and the always-on capability floor. Every member is a reviewed manifest
  operation; `goal_review_apply` is high-risk and approval-required.
- The assistant operations reuse the same shared owner/parent validation as the HTTP
  route (`src/lib/goals/goal-owner.ts`), not a second set of rules.
- Live chat verified `goals_read`: "List our goals for Peach Ville…" returned the three
  real goals with scope, status, effective progress and health, and noted that the
  parent goals were still administratively active at 100%. Telemetry resolved
  `crm_read` + `goals_read`.
- Live chat verified `goals_write`: "Create a personal goal called CHAT VERIFY…" was
  classified as a governed action, resolved `goals_write`, created the goal with
  `metadata.createdBy: assistant`, and the row was removed afterwards.
- The filter/health list reads are capped at 1,000 goals for the first pass; D-634's
  personal-register truncation remains for the UI.

## 8. Gaps and deferred work

Debt: D-629 (partially resolved: route auth added, per-user ownership remains) and
D-630–D-637 in `docs/DEBT.md`. D-633 is resolved: goals are a governed capability
group.
Deferred: DEF-228–DEF-232 in `docs/DEFERRED-WORK.md` (Notes → Detail catalog,
strategic registers, decision summaries, milestone navigation, and the remaining
automatic review cadence / metric ingestion).
