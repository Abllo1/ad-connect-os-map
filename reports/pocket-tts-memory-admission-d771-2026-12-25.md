# D-771 — Pocket TTS host memory admission and back-pressure

**Date:** 2026-12-25
**Status:** IMPLEMENTED, DEPLOYED TO THE WINDOWS SUPERVISOR AND VERIFIED — closes **D-771**

## 1. Goal beyond the goal

Not just "restart less often", but: when the host is starved, voice **stops making the starvation worse** and the OS reports the real admission state so a slow turn is never misdiagnosed as a model or synthesis defect.

## 2. Evidence

`docs/DEBT.md` D-771 recorded free RAM falling to 333–980 MB while the provider degraded to 0.12–0.4x real time. The existing supervisor had a real synthesis throughput watchdog and a 3/hour restart cap, but no memory signal: under low free RAM it still launched fresh 433 MiB model processes and restarted a starved provider, deepening the problem. The old supervisor also had no machine-readable status (D-618 solved log build-stamp identification only).

## 3. Architecture

| Component | Responsibility |
|---|---|
| `scripts/voice/pocket-tts-admission.ps1` (NEW) | Pure admission decisions (`Get-PocketTtsAdmission`), live host measurement (`Get-PocketTtsFreeMemoryMb`) and atomic status writer (`Write-PocketTtsAdmissionStatus`). No process control or network I/O. |
| `scripts/voice/pocket-tts-windows-supervisor.ps1` | New `MinFreeMemoryMb = 1536` parameter. Defers launch when free RAM is below the floor; skips health/throughput-driven restarts when free RAM is low or the 3/hour cap is reached, keeping the existing provider and resetting failure counters instead of cycling. Publishes `state/admission.json` every 30 s with decision, reason, free/min memory, cap state, provider health and build stamp. Build stamp now includes the admission module timestamp (D-618 pattern). |
| `src/lib/voice/tts-admission.ts` (NEW) | Read-only, bounded, freshness-checked (10 min) consumer of the supervisor status file. No second store. |
| `src/app/api/voice/tts/health/route.ts` | Attaches `admission` to Pocket health responses; keeps the existing healthy/unavailable HTTP semantics. |

Threshold rationale: 1,536 MB is well below the ~2.3–4.2 GB observed free during healthy operation and above the 333–980 MB starvation band; equal-to-minimum is allowed (`<` check), so a host at exactly the floor is not blocked.

## 4. Verification (outside judges)

- **Pure admission suite:** `pwsh -NoProfile -File scripts/voice/test-pocket-tts-admission.ps1` — **16/16 PASS** (healthy launch, low-memory launch defer, boundary equality, low-memory restart skip, restart-cap skip, under-cap restart, probe preservation, status-file atomic JSON round-trip). Supervisor AST parse clean.
- **Live supervisor deployment:** clean replacement via `scripts/voice/pocket-tts-control.ps1 restart`; log confirms `minFreeMemoryMb=1536` and `script=.../admission:...`; the running supervisor wrote `state/admission.json` with live free RAM and `providerHealthy: true`; `/health` on `127.0.0.1:8765` returned `healthy`.
- **Live API:** `/api/voice/tts/health` returned `{"status":"healthy","provider":"Pocket TTS (local)","protocol":"pocket","admission":{...}}` with the live memory figure.
- **Tests/gates:** `tests/unit/voice/tts-admission.test.ts` (2) + voice unit suite **23 files / 320 tests green**, `npx tsc --noEmit` clean, ESLint 0 errors.

## 5. Residuals and non-goals

- Windows has no cgroup-style memory reservation for this process; admission back-pressure defers launches and suppresses destructive restarts below the floor, but it cannot free RAM held by other processes. The dev-server memory growth itself is tracked by **D-683**; vector DB lock contention observed during parallel verification is **D-726**.
- A physical low-RAM host stress test was not induced (would destabilise the workstation); the admission decision table is verified by the pure PowerShell suite and the live status path by the running supervisor.
- Remaining DEF-285 residuals: **D-781** (semantic retrieval benchmark), **D-782** (curation merge synthesis), **DEF-300** (agent-stage JCode launch, blocked on D2 host gate).
- Full unit suite: **933 passed | 1 skipped (934 files), 8,300 passed | 20 skipped (8,320 tests), 0 failures** in 306 s.
