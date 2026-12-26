# D-762 — OmniChat turn feedback browser acceptance

**Date:** 2026-12-25
**Status:** VERIFIED — closes **D-762** (no product code change required)

## 1. Goal beyond the goal

Prove on the real screen, in every supported engine, that the assistant bubble's Helpful / Wrong / Correct controls complete the governed feedback path end to end — a UI claim is only as good as its browser proof.

## 2. Method

`scripts/omnichat-turn-feedback-browser-check.mjs --browser=all` drives Chromium, Firefox and WebKit against the real dev server, real `/api/quality/feedback` route and real Postgres. A deterministic SSE reply is intercepted on `/api/chat` (with `X-Conversation-Id`) so the test exercises the feedback controls and canonical persistence rather than model quality.

For each engine:
1. Open the OmniChat panel and send a turn; verify the assistant bubble exposes `Was this right? Helpful Wrong Correct`.
2. Click **Helpful** → `Recorded (rated_good)` and a persisted `Feedback` row with `targetType: ASSISTANT_TURN`, `verdict: rated_good`.
3. Click **Wrong** → `Recorded (rated_bad)` and a persisted row.
4. Click **Correct**, enter unique correction text, submit → `Recorded (corrected)` with the correction content and `category: assistant_correction` persisted.
5. Assert zero console/page errors and delete all fixture rows (**0 residue**).

## 3. Verification

- **Browser:** **15/15 PASS across Chromium, Firefox and WebKit**, zero console/page errors, 0 fixture residue.
- No product defects found: the controls, routes and canonical feedback service behaved correctly; the only gap was the missing browser acceptance proof.
- **Observation (tracked):** the Next dev server on port 3100 wedged/was restarted during the run (known **D-683**); instrumentation boot also showed transient Prisma connection timeouts under host contention (handled by **D-620** resilience). Neither affected the delivered feedback path.
- Full unit suite: the run for this docs/test-only commit was killed by the 600 s host timeout under concurrent verification load before reporting a summary; the subsequent quiet-host full suite at commit `65b4e2e0` passed cleanly: 936 passed | 1 skipped (937 files), 8,309 passed | 20 skipped, 0 failures.
