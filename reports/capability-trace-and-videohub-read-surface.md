# Capability trace and the VideoHub read surface

**Date:** 2026-11-27
**Status:** Implemented and verified
**Scope:** OmniChat/voice tool execution, a one-command capability diagnostic, the VideoHub
capability surface, and the VideoHub render route classification.

## 1. Why this pass exists

Two questions came up while investigating repeated "fixed one layer, another blocks" failures:

1. How does OmniChat/voice call and execute tools? Is it Code Mode?
2. Are there only three VideoHub tools, and can OmniChat/voice actually use them?

The answers exposed two concrete defects: the VideoHub tools were granted but not reachable on
read turns, and `POST /api/videohub/projects/:id/render` could start a real render through
`route_write` without the approval that the native `video_render` tool requires.

## 2. Tool execution: native function calling, not Code Mode

OmniChat and voice do **not** use Code Mode. The path is ordinary provider function calling:

1. `src/core/pipeline/chat-handler.ts` advertises the turn's tool definitions and sends
   `tools` + `tool_choice: 'auto'` to the provider.
2. The provider returns JSON tool calls. The model never gets code execution through this path.
3. `processToolCalls` (`src/lib/tools/index.ts`) parses the arguments and calls the Governor.
4. `executeConversationAction` (`src/core/conversation/executor.ts`) applies the
   `PermissionSandbox`, the durable high-risk approval gate and the action store.
5. `executeTool` resolves a pointer tool, plugin or MCP tool and calls its exported `execute`
   in-process.
6. The loop is bounded at 10 provider round trips (`chat-handler.ts`, `MAX_ITERATIONS`).

Voice is the same path: `VoiceRuntime` posts the transcribed turn to `/api/chat`, so it inherits
the same registry, exposure, Governor, approvals and tool loop. Only ASR/TTS are voice-specific.

`execute_code` exists, but it is not a Code Mode bridge: it ships the code to JCode
(`src/lib/hermes/tools/execute-code.ts`) and is on the high-risk approval list.

### UTCP Code Mode

The referenced project is [universal-tool-calling-protocol/code-mode](https://github.com/universal-tool-calling-protocol/code-mode).
It lets an agent write code in a sandbox and call generated tool interfaces as functions, so one
program can batch and post-process many tool calls. That is a different execution architecture.
Adopting it would require a per-invocation governance bridge so every call inside a code block
still passes through the Governor, sandbox and approval gate. It is recorded as **DEF-224**, not
implemented. Native function calling remains the contract.

## 3. VideoHub had three tools, and none could serve a read turn

The three native tools were:

| Tool | Effect derived by the registry | Consequence |
|---|---|---|
| `video_studio` | `write` (mixed read/write action enum) | not advertised on read turns |
| `video_thumbnail` | `write` | not advertised on read turns |
| `video_render` | `execute`, high risk | advertised only on action turns, then parked for approval |

The capability registry derives one effect per tool (`derivePointerEffect`), and
`planCapabilityExposure` deliberately excludes write/execute capabilities from read turns
("a read question must never surface a write merely because the noun matches"). Because
`video_studio` mixed reads and writes, a prompt such as "show me my video projects" reached the
RDE as a navigation or conversational turn and the model received no VideoHub tool at all.

Fix: a fourth, read-only capability, **`video_studio_read`** (`src/lib/tools/video-studio-read.ts`):

- actions: `status`, `list`, `get`, `notes`, `renders`;
- delegates to the same `video_studio` implementation, so result shapes do not fork;
- rejects every write action before delegation (fail closed);
- shares `VIDEO_STUDIO_READ_ACTIONS` with `video_studio` so the two action lists cannot drift;
- pointer category `read`, explicit `riskLevel: 'low'`, declarative `media`/`artifacts` families,
  and granted in `.os/agents/operator.md`.

The mixed `video_studio` remains the write surface (`create`, `mark_note`, `request_review`,
`register_artifact`) and is exposed only on governed-action/complex turns. `video_thumbnail`
stays a write surface on action turns. `video_render` stays high-risk and approval-gated.

The RDE classifier also gained the missing media signal:

- `MEDIA_RE` now recognizes `video`, `videos`, `film`, `thumbnail`, `thumbnails`, `render`;
- "show me my video projects" is no longer treated as pure navigation when the media noun is a
  data object; explicit "open video studio" remains tool-free navigation;
- the entity-status branch adds the `media` family for media requests.

## 4. Capability trace

New command:

```bash
npx tsx scripts/capability-trace.ts video_studio_read --prompt "show me my video projects"
# or
npm run check:capability-trace -- video_render --prompt "render the promo video"
```

It reports, in runtime order:

1. registry snapshot completeness;
2. the capability contract (source, effect, risk, enabled, approval, execution mode);
3. the operator grant declaration;
4. the Settings → Tools toggle;
5. the five registry dimensions;
6. provider schema resolution;
7. approval (`route_write` is checked against the exact route id, not the tool name);
8. RDE turn exposure (with `--prompt`).

The first `BLOCK` is the reason the tool is unreachable; every later gate is still shown.
`--json` is available for tooling. Exit code is 0 when reachable, 1 when blocked.

Verified examples:

| Trace | Result |
|---|---|
| `video_studio_read` + "show me my video projects" | REACHABLE, advertised, no approval |
| `video_studio_read` + "what videos do I have" | REACHABLE, advertised, no approval |
| `video_render` + "render the promo video" | REACHABLE, advertised, **durable human approval** |
| `video_thumbnail` + "create a thumbnail for the promo video" | REACHABLE on the action turn |
| `route_write` + `POST /api/videohub/projects/:id/render` | REACHABLE, **durable human approval** |
| `route_write` + `POST /api/clients` | REACHABLE, runs directly (manifest-backed) |

The script imports `scripts/lib/esm-require-shim.ts` first because `src/lib/prisma.ts` initializes
the generated client with a bare `require()` intended for Next's bundler. The shim defines the
global only when absent and does not change Next behavior. The trace closes the Prisma pool before
exit so the CLI does not hang.

## 5. Render route approval

`src/core/operations/route-capability-policy.ts` classified the VideoHub render route as
`manifest-backed` (medium, no approval) because `render` was not in `APPROVAL_WRITE_SEGMENTS`.
The route handler calls `startRender`, so it has the same effect as `video_render`.

Fix:

- `render` joins the approval-required execution verbs in the route policy;
- `scripts/generate-route-capabilities.ts` regenerated the manifest;
- only that route's classification changed from `manifest-backed`/`medium` to
  `approval-required`/`high`. The regeneration also picked up two calendar routes that were
  already in the route tree but missing from the stale manifest (`GET /api/calendar/availability`,
  `GET /api/calendar/conflicts`; both low-risk reads).

`route_write` resolves approval per exact `routeId` (`src/core/operations/route-approval.ts`), so
the generic route adapter now parks the render exactly like the native tool.

## 6. Verification

- `npx tsc --noEmit` — clean.
- `npx eslint` on changed files — 0 errors (pre-existing warnings only).
- Focused suite (19 files / 180 tests): video tools, route policy, route adapter, RDE,
  agent-definition loader, conversational permissions — all pass.
- Full unit suite (JSON reporter, excluding one environmental suite):
  2,488 suites / 6,686 tests, 6,666 passed, 20 skipped, **0 failed**.
  `repository-semantic-isolation` was excluded from the aggregate because the first run hit
  `unable to access C:/Users/Hashi/.gitconfig: Permission denied` in a parallel git call; it
  passes 3/3 in isolation and is unrelated to these changes.
- New tests:
  - `tests/unit/operations/route-capability-policy.test.ts` (5)
  - `tests/unit/videohub/video-studio-read-tool.test.ts` (3)
  - VideoHub classification cases in `tests/unit/decision/request-decision-engine.test.ts`
- Live trace runs above, including the approval contrast.

## 7. Residual and deferred

- **DEF-224** — UTCP-style Code Mode for OmniChat is not implemented. It needs a governed
  per-call bridge, a sandbox, generated tool interfaces and telemetry before it can replace or
  augment native function calling.
- VideoHub **editing** (timeline, live preview, film code) remains in the embedded UI. The tools
  operate the project record, notes, review, thumbnails, renders and artifact registration.
- `video_studio` still contains read actions so an action turn can inspect and then mutate; the
  read-only surface is the boundary for read turns. A future consolidation may split the mixed
  tool entirely.
- The trace is an operator CLI. Per-turn capability truthfulness remains the job of
  `capability_status` and `src/core/governor/capability-status.ts`.
