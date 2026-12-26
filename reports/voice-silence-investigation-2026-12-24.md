# Voice silence investigation — 2026-12-24

## Symptom

Operator: "voice silences is too much when talking to me" on the local voice path
(OmniChat hands-free / speak replies through Pocket TTS on `127.0.0.1:8765`).

## What was actually happening

Three independent causes, all measured:

### 1. The local provider was running below the player's streaming floor

`PcmStreamPlayer` treats a producer delivering less than `slowProducerRate = 1.2`
audio-seconds per wall-second as unable to sustain real-time playback. Below that
it stops streaming and **holds each segment until it is complete** (up to
`maxHoldSeconds = 5 s`) so silence falls between sentences instead of inside a
word. Every held segment is a multi-second silence before that sentence starts.

The Windows supervisor defaulted to `-Threads 2` (`RAYON_NUM_THREADS=2`).
Measured on this host with the same 6.5 s sentence back to back:

| threads | 6.5 s sentence wall time | rate |
|---|---|---|
| 2 (old default) | 6.5–7.5 s | 0.87–1.00× |
| **4 (new default)** | 3.4–3.5 s | 1.82–1.86× (1.56–2.71× on later runs) |
| 6 | 3.2–3.3 s | 1.91–1.93× (no meaningful gain) |

So the default was at or below the streaming floor: nearly every segment took
the slow-producer path.

### 2. Host memory pressure starved the provider intermittently

Free RAM was found at 333 MB (and later 980 MB). Contributors:

- A leftover recursive `Get-ChildItem` log scan (PID 24904) from this
  investigation had not exited.
- Two orphaned/background `tsc --noEmit` runs (755 MB at 230 % of one core, then
  1.4 GB) from other tooling on the same host.
- The Next dev server on `:3000` had wedged and grown to 2.2–3.1 GB (already
  tracked as D-683); its `[::1]:3000` listener stopped answering while the
  process still held memory.

When RAM was tight, direct Pocket TTS calls dropped to **0.12–0.4×** (provider
log: "Generated 9520 ms of audio in 47787 ms so 0.20x", "Prompting text took
6403 ms"). Once the stuck scan and `tsc` were killed, the same 9 s sentence ran
at **1.72–2.39×**, then **2.54–3.04×** after the dev server was restarted. The
provider was not wedged; it was being paged/starved.

### 3. The supervisor's health probe falsely restarted a healthy provider

The watchdog probed with the 3-character text `"Hi."` (1.3–1.5 s audio) and
required **1.5×**. That short clip includes ~0.2 s fixed prompting cost, so a
healthy 4-thread process measures 0.9–2.0× on it, while a full sentence on the
same process measures 1.56–3.0×. The supervisor logged failures at 1.23× and
1.42× and restarted the provider (02:32:46; cold reload), causing an avoidable
outage.

Separately, the provider's WAV is progressive when healthy: the 44-byte header
arrives in ~5–25 ms, the first PCM chunk in ~130–220 ms, and 0.8 s of audio is
buffered by ~440–700 ms. When the host was starved, chunks arrived in 64 KiB
bursts only at the end (first PCM at 4.2–6.0 s).

## Changes made

- `scripts/voice/pocket-tts-windows-supervisor.ps1`
  - default `-Threads` 2 → **4**, with the measured table in the comment.
  - `-MinRealtimeFactor` 1.5 → **1.2** (same threshold the player uses to decide
    whether it can stream continuously).
  - probe text `"Hi."` → **`"The morning briefing is ready for your review."`**
    (~2.5–3 s audio) so the measurement is not dominated by fixed startup cost.
- `scripts/voice/install-pocket-tts-windows.ps1`: passes `-Threads $Threads`
  (default 4) when registering the supervisor task, so re-running the installer
  keeps the setting.
- Operator host cleanup (not code): killed the stuck scan and `tsc`, restarted
  the wedged Next dev server (freed 2.2–3.1 GB; it responds again on
  `[::1]:3000`). The dev server logs to `.os/temp/dev-server.log`.

No voice pipeline code changed in this pass.

## Verification (2026-12-24)

- Supervisor restarted via `scripts/voice/pocket-tts-control.ps1 restart`: log
  shows `threads=4`, `Provider priority set to High.`, no probe failures or
  restarts since. The new probe ran 2560 ms of audio in 837 ms = **3.06×**.
- Direct provider calls: 1.56–2.71× with the dev server idle; 2.54–3.04× once
  memory was freed.
- End-to-end pipeline measurement against the real route handlers
  (`POST /api/voice/tts` → `GET /api/voice/tts/stream`) with the app's own
  segmentation (`prepareSpeechText`, `splitFirstSpeechSegment`,
  `splitSpeechText`) and the app's one-ahead / suspended-prefetch sequencing
  model, using the two segments a 337-character answer produces:
  - first audio **547 ms** after the first segment was requested;
  - per-segment time to 0.8 s buffered: **460 ms / 484 ms**;
  - provider rates: **2.85× / 3.04×**;
  - inter-segment gap: **80 ms** (the player's `leadSeconds`), total gap 80 ms
    over 22.3 s of speech.
- Earlier under the same 4-thread provider while host memory was constrained
  (buffer-ready read from the end of the stream because PCM was delivered in
  bursts): first audio ~6.1 s — this is the exact failure mode fixed by freeing
  host memory.

Not verified in this pass: a real-browser `AudioContext` session of a live
microphone conversation, Firefox/WebKit, and a human listening test. The
measurements above are server/provider timing plus the pipeline's scheduling
model (the browser path was measured separately in the earlier voice reports).

## Residual risk

Host contention can still starve the provider: the Next dev server alone has
been observed at 1.9–3.1 GB, and other sessions run `tsc --noEmit` (1.4 GB).
The supervisor now avoids unnecessary restarts and recovers a genuinely
degraded process, but it cannot create RAM or CPU. Tracked as **D-771** in
`docs/DEBT.md`. The wedged-dev-server growth remains D-683.
