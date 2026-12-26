# Capability Registry Atomic Snapshot Fix

**Date:** 2026-11-26
**Status:** Implemented; focused suites and tsc clean; full unit suite recorded below.
**Trigger:** Live voice turns "do I have anything scheduled tomorrow?" and "show me the cash flow"
answered that calendar and finance capabilities did not exist.

## 1. Finding

The capability discovery machinery was working. The live model called `capability_status`,
saw `registry: { available: true, complete: true }`, and reported what the tool told it.

The registry itself was serving a **55-contract partial snapshot** instead of the full
**155-contract** registry. The 55 are exactly the synchronous sources: 43 tool pointers plus
12 `ConfigService` capabilities. The missing 100 are the planning, proposal, canvas, workflow,
and 85 operation-manifest contracts, including `calendar_list_events` and `finance_summary`.

### Why

`UnifiedCapabilityRegistry.ensureInitialized()` serves a stale snapshot while starting a
background reload. The old reload called `initialize()`, which began with
`this.contracts.clear()` and then awaited Prisma/MCP/plugins/manifest. The clear happened
synchronously before the first `await`, so the turn that triggered the reload immediately read
the cleared/partial map. The turn's prompt index and its `capability_status` context shared that
same partial array, so they agreed with each other and disagreed with reality.

`registryHealth.complete` was `contracts.length > 0 && !loadError`. During the reload
`loadError` was already reset, so the partial map was reported as complete.

The user's voice turns were 68-455 seconds apart, so every turn was the first after the 60 s
window and every turn took the cold path. A warm turn 12 seconds after a previous turn saw the
full 155 and executed `request_capability` → `calendar_list_events` successfully.

## 2. Fix A — atomic snapshots

`src/core/governor/unified-registry.ts`:

- `initialize()` now builds a new map through `loadSources()` and swaps `this.contracts` only
  when the load completes. The live map is never cleared.
- `ensureInitialized()` returns the committed snapshot. A stale read starts one shared
  background reload and immediately returns the last good snapshot.
- A first load still awaits all sources. No turn ever awaits revalidation.
- If a reload reports any source failure and a previous snapshot exists, the previous contracts
  are kept and the served snapshot is marked `complete: false` with the source error. A first
  load publishes its partial result explicitly incomplete.
- `CapabilityRegistrySnapshot` carries `contracts`, `complete`, `loadError`, and `committedAt`.

`src/core/pipeline/chat-handler.ts` now uses the returned snapshot for the prompt index, the
RDE exposure plan, and the `capability_status` / `request_capability` context. It no longer
reads the live map after awaiting initialization.

## 3. Fix C — truthful completeness

- `CapabilityDiscoveryContext.registryComplete` is required and comes from the committed
  snapshot.
- `registryHealth.complete` is `context.registryComplete === true`; it is no longer derived
  from contract count.
- `formatCapabilityIndex` and `formatAvailableTools` treat unknown completeness as incomplete.
  An incomplete snapshot never authorizes a nonexistence claim.

## 4. Fix B — free-text query semantics

`src/core/governor/capability-discovery.ts` now separates the two inputs:

- `capability` is an exact name. Only this path may say "it does not exist", and only against a
  complete committed snapshot.
- `query` is free text. It returns `matches` from the shared lexical scorer and says
  "No exact capability is named … Closest registered matches: …". It never says "does not exist".
  If nothing matches, it says existence is unconfirmed.

Curated descriptions now carry the vocabulary the model and user actually use:

- `calendar_list_events`: schedule, meetings, agenda.
- `finance_summary`: cash flow.

## 5. D — corrections

- `.os/skills/capability-audit-log.md` was replaced with a correction. Its earlier
  "no calendar capability exists" / "55 registered" conclusions were produced from the partial
  snapshot and are void.
- The `17:59:29` `not_found` record in `.os/temp/capability-misses.jsonl` has an appended
  `annotation: "registry_race_artifact"` record pointing at the original execution.

## 6. Verification

- `npx tsc --noEmit`: clean.
- Focused governor/decision/pipeline/tools suite: **68 files / 657 tests passed**.
- New regression coverage:
  - `ensureInitialized(0)` immediately after `initialize()` still returns the full snapshot.
  - A delayed source never exposes a smaller or `complete: true` partial snapshot.
  - A failed reload keeps the last good contracts and reports `complete: false`.
  - A first turn after `>60 s` idle sees `calendar_list_events` and `finance_summary`.
  - Handler prompt uses the committed snapshot even when the live map is empty mid-refresh.
  - Free-text `cash flow` returns `finance_summary`; free text never says "does not exist".
- Full unit suite: **710 files passed + 1 skipped**, **6,567 tests passed + 20 skipped**, 0 failures.
- Live acceptance after a clean dev-server restart:
  - First turn: `request_capability` → `calendar_list_events` → 0 events.
  - 61 s idle, then the cold turn: `request_capability` → `calendar_list_events` again.
  - Same run, cash flow: `request_capability` → `finance_summary` → zero-valued totals.
  - A separate 61 s cold turn for "Show me the cash flow": `request_capability` →
    `finance_summary` + `expense_list` → both executed.
  - `capability_status` with no args: `{ available: true, complete: true }`, total **155**.
  - Free-text `query: "cash flow"`: `matches: [finance_summary]`, message
    "No exact capability is named ... Closest registered matches: finance_summary."
  - Miss log added `loaded` records for calendar and finance; no new `not_found`.

## 7. Running the cold-turn test

From the repository root, with the dev server running:

Run each prompt as its own cold turn (the wait applies before that run's first prompt):

```powershell
npx tsx scripts/capability-cold-turn-check.ts --wait-ms 61000 `
  "What is on my calendar tomorrow?"

# wait at least 61 seconds again, then:
npx tsx scripts/capability-cold-turn-check.ts --wait-ms 61000 `
  "Show me the cash flow"
```

Each run waits 61 seconds, sends the prompt to `/api/chat` as a fresh conversation, and
prints the exact tool calls, tool results and assistant text. Expected:

- `capability_status` reports **155 registered**, not 55.
- Calendar: `request_capability` → `calendar_list_events` → events (or an empty list).
- Cash flow: `request_capability` → `finance_summary` / `revenue_list` → finance totals.
- No `not_found` for either capability.

For the UI, open a **fresh conversation**, wait at least 61 seconds after the previous
capability-bearing turn, then ask each question. The first turn after the window is the cold
turn; it must serve the last good snapshot while the refresh runs.

## 8. Not verified

- A production `next build`.
- Firefox/WebKit voice playback; unrelated to this change.
- Live MCP contracts; the source-failure path is unit-tested but no MCP server was exercised.
- A real source failure during refresh on the live server (unit-tested only).
- Approval policy is unchanged; D-608 remains the next job.
