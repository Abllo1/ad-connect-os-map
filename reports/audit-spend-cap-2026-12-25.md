# Self-audit provider spend cap (D-741, 2026-12-25)

## What was found first

Before writing code, the checkout and `git log -- src/lib/audit/engine.ts` were checked for an
existing per-run or monthly ceiling on `runAudit` / `generateAIRecommendations`. None existed in
main: `runAudit` called the provider whenever it had metrics, with no `max_tokens`, no usage
accounting, and no budget check. The canonical provider-usage ledger `AgentUsageLog`
(`src/lib/observability/usage-tracker.ts`) already existed and was reused; no second ledger or
parallel audit engine was introduced.

## Architecture

| Module | Responsibility |
|---|---|
| `src/lib/audit/spend-policy.ts` | Pure, validated config, conservative prompt-token estimate, pre-flight reservation (`planAuditProviderCall`), skip reasons and honest display lines. |
| `src/lib/audit/spend-ledger.ts` | Reads run and UTC-month totals from `AgentUsageLog` and writes each call through `logAgentUsage` (`agentName='self-audit'`, `actionId=<Audit.id>`). |
| `src/lib/audit/engine.ts` | One owner of `runAudit` and `generateAIRecommendations`; injectable `complete` / ledger / policy / clock seams for tests; writes `aiSpend` into the `Audit` row. |
| `src/core/system/system-status-service.ts` | Carries `aiSpend` in `RunAuditResult` (`system_audit_run`) and `AuditRecord` (Audit history). |
| `src/core/operations/system-operation-catalog.ts` | Documents the ceilings and skip behaviour in `system_audit_run`. |
| `src/v2/workspaces/system/views/AuditView.tsx` | One short honest line after a run and on recent history rows. |

### Configuration and meaning

- `ADCONNECT_AUDIT_RUN_TOKEN_CAP` — default **8,000** tokens. Maximum total tokens (conservative
  prompt estimate + capped completion) that one audit run may reserve for AI recommendations.
- `ADCONNECT_AUDIT_MONTHLY_TOKEN_BUDGET` — default **100,000** tokens. Maximum total tokens all
  self-audit AI recommendations may spend in the current UTC calendar month; clamped up to at
  least the per-run cap.
- `ADCONNECT_AUDIT_MAX_OUTPUT_TOKENS` — default **1,200** tokens. Passed as `max_tokens` to the
  provider and clamped to at most the per-run cap.

Invalid or non-positive env values fall back to the documented default rather than disabling a
ceiling. Prompt size is estimated at `ceil(chars / 3) + 64` (deliberately conservative). The
pre-flight reservation is checked against the per-run cap first and the monthly budget second;
`max_tokens` is tightened to fit whichever remaining window is smaller. A provider honouring
`max_tokens` cannot exceed either ceiling.

### Honest skip reasons

`token-cap`, `monthly-budget`, `no-metrics`, `provider-unavailable` (provider or JSON failure),
and `budget-unavailable` (usage ledger unreadable → fail closed). A skipped call returns only the
rule-based recommendations, never fabricated AI ones. Reported provider usage is logged to
`AgentUsageLog`; when the provider omits usage, the row keeps null token fields with
`usageStatus='unavailable'` — no fabricated token count enters the canonical ledger. Missing usage
therefore cannot be counted toward the monthly aggregate; the pre-call reservation still bounds
the call itself.

## Verification

- `npx tsc --noEmit` — clean.
- `npx eslint src/lib/audit src/core/system/system-status-service.ts src/core/operations/system-operation-catalog.ts src/v2/workspaces/system/views/AuditView.tsx src/v2/workspaces/system/hooks/use-system-data.ts` — 0 errors (only pre-existing style warnings).
- `npx vitest run tests/unit/audit tests/unit/system` — **5 files / 30 tests passed**, covering
  config validation, prompt estimate, run/monthly reservation, UTC month start, under-cap call
  with `max_tokens` and usage logging, `token-cap` skip, `monthly-budget` skip, `budget-unavailable`
  fail-closed, `provider-unavailable`, missing usage staying null, `runAudit` persistence of
  `aiSpend`, no-metrics → no call, `system_audit_run` output and `getAuditStatus` read-back.
  **No real provider spend**: fake provider and fake canonical ledger throughout.
- `npm run check:capability-groups` — PASS (588 contracts, 430 operations, operator grant 563).
- `npm run check:operation-manifest` — OK.

## Residuals

- Usage accounting covers reported provider usage; if the provider omits usage, the monthly
  aggregate undercounts that call while the per-run reservation still enforces the bound.
- The ceilings are process-local checks over a shared DB ledger, so concurrent audits in
  different processes can race on the last few tokens. There is no scheduler calling `runAudit`
  today; revisit if audits become scheduled or multi-instance.
