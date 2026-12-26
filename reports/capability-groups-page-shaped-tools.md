# Page-shaped capabilities: one read tool and one write tool per domain

**Status:** implemented 2026-11-27
**Scope:** the model-facing capability surface, the unified policy, the Governor,
the RDE catalog, capability status, the Tools API and the operator control matrix.
**Operator decision:** Tasks and Kanban are one domain; `video_render` stays
single-purpose; grouped members stay callable by their old names for one release;
Kanban/Tasks is the pilot.

## 1. The idea

The operator asked for the VideoHub shape everywhere:

> one tool per page, with a menu of actions inside it, and the gate attached to
> the menu item, not to the tool.

VideoHub already worked that way: `video_studio_read` has `status`, `list`,
`get`, `notes`, `renders` inside it; `video_thumbnail` has its own operations.
Kanban and CRM did not. Every verb was a separate capability
(`get_kanban_tasks`, `create_kanban_task`, `update_kanban_task`,
`review_kanban_task`, `kanban_task_delete`, ...), so the model-facing surface
read like a list of engineering verbs, and the same page's policy was scattered
across many contracts.

This pass makes the page the envelope and the operation the unit of policy.

## 2. What was built

### 2.1 Operation-aware contract

`src/core/governor/capability-contract.ts` adds `CapabilityOperation` and
`operations` on a contract. Each operation carries:

- stable action id (`delete`, `client_list`, ...);
- human label for approval cards and the control matrix;
- the member capability id it dispatches to;
- effect, risk, permissions, approval and verification;
- an optional input schema (pointer schemas stay lazy).

A contract with `operations` is a **group**. A contract without it behaves
exactly as before.

### 2.2 Group projection

`src/core/governor/capability-groups.ts` owns the canonical grouping map and
builds each group from already-registered members:

- schema: `{ action: enum, params: object }`, with `action` required;
- description: the page's actions, labels and optional parameter hints;
- dispatcher: resolves `action`, validates `params` against the member's real
  schema, strips `action`, calls the member executor;
- unknown action → `forbidden`; missing required param → a precise tool error;
- member contracts are marked `hiddenFromDiscovery` and `groupedInto`, but stay
  registered and executable by their old names.

The group is never the gate. `approvalRequired` on the group is `false`; the
selected operation supplies approval, permissions, risk and verification.

### 2.3 Unified policy

`src/core/governor/capability-policy.ts` resolves `parameters.action`:

- unknown action → `forbidden` with the action name;
- member switched off in Settings → Tools → `disabled_by_user`;
- group grant opens all actions; a legacy **member** grant opens only that
  action (least privilege during migration);
- approval comes from the selected operation, not the group;
- the result carries the resolved operation so the execution boundary cannot
  invent a second decision.

### 2.4 Governor

`src/core/governor/governor.ts` now passes the **policy** decision to the
execution boundary, not `contract.approvalRequired`:

- `capabilityApprovalRequired: policy.approvalRequired`;
- `capabilityPermissions` from the operation;
- `capabilityOperationId` / `capabilityOperationLabel` for the approval card;
- per-operation input validation before any side effect;
- verification runs as the member capability, with the member's parameters.

### 2.5 Approval card

The card now names the action:

```
"Delete a kanban task" (tasks_write) requires human approval before execution
```

instead of a bare `tasks_write`. The durable approval is still bound to the
exact parameters by fingerprint, so granting "delete task X" cannot authorize
"delete task Y".

### 2.6 Discovery, status and the RDE

- `getToolDefinition` skips `hiddenFromDiscovery`; groups are the advertised
  entry.
- `planCapabilityExposure` skips hidden members.
- `buildRdeCapabilityCatalog` emits groups and removes their members; the
  family vocabulary (`capability-families.ts`) uses group names.
- `capability_status` reports a group with per-action rows:
  `(N actions, M approval)`, and resolves a legacy member name to
  `group.action` instead of saying it does not exist.
- `request_capability` resolves a legacy read member to its owning read group
  (for example `calendar_list_events` → `calendar_read`).
- `CAPABILITY_FLOOR` advertises the read groups, not the individual members.
- `/api/tools` serves the same visible surface to the Tools workspace.

### 2.7 Operator control matrix

`scripts/capability-table.ts` generates the table the operator asked for from
the live registry and the same policy:

```bash
npm run capability-table -- --workspace business
npm run capability-table -- --workspace business --nav crm
npm run capability-table -- --workspace business --nav tasks
npm run capability-table -- --json
```

Each row is a tool, an action, what it does, the decision and whether it needs
approval. The table cannot drift: it calls `evaluateCapabilityPolicy` for every
row.

Example, Tasks:

| Tool | Action | What it does | Decision | Approval |
|---|---|---|---|---|
| `tasks_read` | `list` | List tasks and Today's Focus | allowed | no |
| `tasks_write` | `create` | Create a kanban task | allowed | no |
| `tasks_write` | `update` | Update or move a kanban task | allowed | no |
| `tasks_write` | `delete` | Delete a kanban task | **approval** | yes |

## 3. The grouping map

29 groups cover 106 operations. Visible contracts drop from 159 to 82; 106
members are hidden but callable. Grouped domains:

| Page | Read tool | Write tool | Operations |
|---|---|---|---|
| CRM | `crm_read` (9) | `crm_write` (11) | 20 |
| Tasks + Kanban | `tasks_read` (4) | `tasks_write` (7) | 11 |
| Projects | `projects_read` (1) | `projects_write` (2) | 3 |
| Workflows | `workflows_read` (6) | `workflows_write` (7) | 13 |
| Finance | `finance_read` (9) | — | 9 |
| Calendar | `calendar_read` (2) | `calendar_write` (2) | 4 |
| Documents | `documents_read` (3) | `documents_write` (3) | 6 |
| Vault + Artifacts | `vault_read` (4) | `vault_write` (5) | 9 |
| Agents | `agents_read` (5) | `agents_write` (3) | 8 |
| Knowledge | `knowledge_read` (1) | `knowledge_write` (2) | 3 |
| Skills | `skills_read` (2) | `skills_write` (1) | 3 |
| Integrations | `integrations_read` (3) | — | 3 |
| Packages | `packages_read` (3) | — | 3 |
| Configuration | `config_read` (3) | — | 3 |
| Scheduler | `scheduler_read` (2) | `scheduler_write` (1) | 3 |
| Workspace | `workspace_resources_read` (2) | — | 2 |
| History | `history_read` (2) | — | 2 |
| Human Attention | `attention_read` (1) | — | 1 |

Single-purpose primitives stay single: `terminal`, `execute_code`,
`spawn_agent`, `computer_use`, `video_render`, `route_read`, `route_write`,
`route_operation_search`, `governance_approve`, the reasoning tools, and the
VideoHub surface. Grouping them would hide a gate, not simplify it.

Planning and Canvas remain individual in this pass; see §6.

## 4. Per-operation gate, proven

Synthetic tests:

- `tests/unit/governor/capability-groups.test.ts` (7): composition, dispatch,
  unknown action, missing params, non-object params, effect mismatch, missing
  members.
- `tests/unit/governor/capability-policy-group.test.ts` (7): routine action
  allowed, destructive sibling parks, member grant least privilege, user
  toggles, group risk does not decide the operation.
- `tests/unit/governor/capability-status-group.test.ts` (4): group entry,
  per-action state, legacy-name resolution, index annotation.
- `tests/unit/decision/capability-catalog-groups.test.ts` (4): the RDE selects
  groups, not members; action vocabulary survives.

Live, against the running application:

| Turn | Tool call | Result |
|---|---|---|
| "List my kanban tasks" | `tasks_read` action `list` | 8 real tasks (5 Task + 3 KanbanTask) |
| "Move task `nonexistent-group-check` to done" | `tasks_write` action `update` | first attempt used `id`, got `missing required field: taskId`; retry executed and returned `Task not found or no fields to update` |
| "Delete task `nonexistent-group-check`" | `tasks_write` action `delete` | `requiresApproval: true`; approval request created; rejected after the test |
| "List my clients" | `crm_read` action `client_list` | 2 clients |
| `capability_status('tasks_write')` | group status | 7 actions, 1 approval (`delete`) |
| `capability_status('kanban_task_delete')` | legacy name | resolved to `tasks_write.delete`, approval required |

The approval card reason from the rejected test request:

```
"Delete a kanban task" (tasks_write) requires human approval before execution
```

The same operation was then re-created and **approved** under the env-token admin. The first
attempt failed at the approval resolver (`Approval requires the authenticated initiating
principal`); after binding both chat and the approval resolver to the canonical single-user
identity, the approval resolved 200, the continuation logged
`Consumed approval — continuing operation`, and the action reached the business layer, which
correctly returned `Kanban task 'nonexistent-approval-live-check' not found`. The fake id
means nothing executed; the identity gap of D-623 is closed. See §6.

No real Kanban, CRM, client or task row was created or changed. The only write
attempts used a deliberately nonexistent id.

## 5. Migration and compatibility

- Every grouped member remains registered, granted and executable by its old
  name. Old sessions, approval continuations, queue jobs and external callers
  keep working.
- Members are hidden from discovery only. The model sees the group.
- A legacy **member** grant opens only that operation inside the group, so an
  existing narrower identity does not silently gain the whole page.
- The operator grant declares both the groups (for the new surface) and the
  members (for the migration window).
- Removing the members is the next migration step, after the release window.

## 6. Gaps and deferred work

- **DEF-226 — Planning and Canvas grouping.** Their execution path injects a
  server-validated scope and authorizes the target by the exact tool name
  before the Governor (`planning_generate_situation_briefing`,
  `planning_execute_proposal`, Canvas document/version injection). Folding them
  into a group without moving that authorization onto the action would weaken
  the boundary. They stay individual until that is done.
- **D-620 — 12 metadata-only declarations** (`Browser Access`, `Filesystem
  Access`, ...). The control matrix reports them as `metadata only`; they still
  inflate the catalog. Wire or remove them in a separate pass.
- **D-621 — closed 2026-11-28.** `/api/tools` now carries each group's
  operation menu and action-enum tools expand theirs; the Tools workspace
  renders Pages, action-menu tools and single-purpose tools, with expandable
  action rows showing effect, risk and approval. Search matches actions.
- **D-623 — closed 2026-11-28.** `/api/chat` binds the env-token admin to the
  canonical single-user `User` before the approval is created, and
  `/api/governance/approvals` presents the same identity. The live grouped
  delete approved and continued; the business lookup rejected the fake id.
  A multi-user deployment must use UserApiKeys.
- **D-622 — closed 2026-11-28.** The Governor remaps a legacy `video_studio`
  read action to `video_studio_read` before resolution, so old callers keep
  working for one release while the model-facing write schema stays clean.

## 7. Verification commands

```bash
npx tsc --noEmit
npx vitest run tests/unit/governor tests/unit/decision tests/unit/pipeline
npm run check:capability-groups
npm run capability-table -- --workspace business --nav tasks
npm run check:capability-policy
```

`check:capability-groups` is the outside judge: it fails if a member is
missing, a member belongs to two groups, an operation drops the member's
approval/permission/verification, a group is not granted, or a hidden member is
no longer callable.

### Verification result

- **Parity:** `registry: 188 contracts, 82 visible, 106 grouped members, 29
  groups, 106 operations, complete=true`; `PASS — every operation is accounted
  for and no gate was loosened.`
- **Full unit suite:** 2,507 suites / 6,736 tests, 6,716 passed, 20 skipped,
  **0 failed**. `repository-semantic-isolation` is excluded from the aggregate
  because the host `.gitconfig` makes a parallel git call fail intermittently;
  it is unrelated and passes in isolation. The focused identity tests were
  re-run after the final canonical-identity module move.
- **TypeScript:** `npx tsc --noEmit` clean.
- **Focused suites:** governor 329, decision 50, pipeline 176, operations 107,
  security/runtime/tools 702.
- **Tools API:** `/api/tools` returns 70 executable entries (82 visible minus the
  12 metadata-only declarations), including `crm_read`, `tasks_read`,
  `tasks_write`, `vault_read` and `workflows_write`; it returns no hidden
  member (`list_clients`, `get_kanban_tasks`, `kanban_task_delete`). 29 entries
  are page groups (`grouped: true`) and 10 are action-enum primitives; every
  group carries its per-action menu. `tasks_write.delete` and all
  `video_render` actions are marked `approval`; no member `inputSchema` is
  shipped to the page.
- **Business control matrix:** 121 operations across 16 pages, 9 approval rows,
  0 restricted rows. This expands action-enum tools too, so VideoHub's four
  tools show their real menus (`video_studio_read`: status/list/get/notes/
  renders; `video_studio`: four writes; `video_thumbnail`: eight actions;
  `video_render`: render/cancel/wait).
- **Live:** the six turns in §4, including the approval card and the legacy-name
  status resolution. The grouped delete then approved and continued to the
  business lookup under the env-token admin (D-623).
- **Follow-up tests:** catalog 3, provider group payload, ToolCard menu 3,
  `/api/chat` initiator binding 2, `/api/governance/approvals` principal 2,
  legacy invocation 5 (4 pure + Governor remap).

## 8. Files

New:

- `src/core/governor/capability-groups.ts`
- `scripts/capability-group-parity.ts`
- `scripts/capability-table.ts`
- `tests/unit/governor/capability-groups.test.ts`
- `tests/unit/governor/capability-policy-group.test.ts`
- `tests/unit/governor/capability-status-group.test.ts`
- `tests/unit/decision/capability-catalog-groups.test.ts`
- `src/core/governor/tool-catalog.ts` (operator Tools catalog + action menus)
- `src/core/governor/legacy-invocation.ts` (one-release `video_studio` read shim)
- `src/lib/tools/video-studio-actions.ts` (shared read/write vocabulary)
- `src/lib/auth/canonical-user.ts` (single-user env-token principal)
- `tests/unit/tools/tool-catalog.test.ts`
- `tests/unit/governor/legacy-invocation.test.ts`
- `tests/unit/api/governance-approvals-principal.test.ts`
- `tests/unit/v2/tool-card-operations.test.tsx`

Changed:

- `src/core/governor/capability-contract.ts`
- `src/core/governor/capability-policy.ts`
- `src/core/governor/governor.ts`
- `src/core/governor/unified-registry.ts`
- `src/core/governor/capability-status.ts`
- `src/core/governor/capability-discovery.ts`
- `src/core/decision/capability-exposure.ts`
- `src/core/decision/capability-catalog.ts`
- `src/core/decision/capability-families.ts`
- `src/core/conversation/executor.ts`
- `src/security/high-risk-tool-approval.ts`
- `src/core/runtime/agent-definition-validation.ts`
- `src/lib/tools/index.ts`
- `src/lib/tools/video-studio.ts`
- `src/lib/canvas/canvas-api.ts` (uses the shared canonical identity)
- `src/app/api/chat/route.ts` (canonical chat initiator)
- `src/app/api/governance/approvals/route.ts` (resolver principal binding)
- `src/app/api/tools/route.ts`
- `src/v2/workspaces/core-intelligence/tools/{types,api-provider,hooks,ToolCard,ToolExplorer}.tsx`
- `tests/unit/api/chat-route-transport.test.ts`
- `tests/unit/tools/tools-workspace.test.ts`
- `.os/agents/operator.md`
- `package.json`
- `scripts/capability-policy-report.ts`
- `tests/unit/security/high-risk-tool-approval.test.ts` (grouped label + risk)
- `tests/unit/runtime/agent-definition-loader.test.ts`,
  `tests/unit/security/conversational-agent-permissions.test.ts`
- `tests/unit/operations/*-operation-catalog.test.ts` (group discovery)
- `tests/unit/pipeline/chat-handler-rde.test.ts` (grouped fixtures)
- `tests/unit/decision/request-decision-engine.test.ts`,
  `tests/unit/decision/capability-catalog.test.ts`
- `.os/agents/operator.md` (groups + members during migration).
