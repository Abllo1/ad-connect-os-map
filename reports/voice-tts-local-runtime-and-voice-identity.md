# Voice TTS: local permanent runtime, Anna voice, and TTS identity cleanup

**Date:** 2026-11-21
**Status:** Implemented and verified locally; VPS fallback updated
**Scope:** Pocket TTS reachability, voice selection, provider identity, and permanence

## 1. Reported symptoms

- OmniChat voice produced no speech.
- The TTS provider appeared unreachable.
- The provider "kept disconnecting/shutting down".
- LuxTTS and Voicebox were still presented as the project's text-to-speech engines even though neither is used.
- The configured voice had to become Anna's voice.

## 2. Root cause

The Oracle VPS Pocket TTS systemd service was healthy and had **zero restarts since 2026-11-13**. The unstable component was the local access path:

```text
ssh -i ~/.ssh/adconnect-2026-11-07 -N -L 8765:127.0.0.1:8765 ubuntu@132.145.28.56
```

That session was started by hand (and again by another OpenCode terminal at 05:52) with no keepalive, no supervision, and no restart. When it died, `127.0.0.1:8765` disappeared and every TTS request failed. The Ad-Connect app was also not running on port 3000 at the time (`ad-connect-app` exited two days earlier), so the browser had no route to call.

A second, independent defect: the agent tool `text_to_speech` still implemented a **LuxTTS → Voicebox → HuggingFace** fallback chain. It did not call Pocket TTS at all, so the voice identity and the actual runtime disagreed.

## 3. Changes

### 3.1 Voice

- `POCKET_TTS_VOICE` and the config type are now `anna`.
- Systemd unit and Dockerfile default to `--default-voice anna`.
- `anna` resolves to `vctk/p228_023_enhanced.wav` (VCTK, CC BY 4.0). Attribution is recorded in `docs/operations/voice-tts-runtime.md`.
- Verified against the real provider: `voice_url=anna` returns `RIFF/WAVE, 16-bit PCM, mono, 24 kHz`.

### 3.2 Provider identity

- `src/lib/tools/text-to-speech.ts` now calls only `POCKET_TTS_URL/tts` (loopback) and returns WAV bytes. Speed and format parameters were removed because Pocket TTS does not support them; an optional `voice` selects another built-in Pocket voice.
- `src/lib/tools/pointers.ts` no longer advertises voice cloning.
- `LXTTS_URL` and `VOICEBOX_URL` were removed from runtime config, environment validation, the system environment route, the JCode child allowlist, and its test.
- `docs/architecture/Voice-Architecture-&-Interaction-Design.md` now records Pocket TTS as the selected and implemented provider and LuxTTS as rejected on M0 evidence (0.30x realtime warm, ~2.5 GB RSS, short-utterance defect, non-runnable committed server).
- Historical audit/report mentions of LuxTTS are retained as evidence of why it was rejected.

### 3.3 Permanence

The local development path is now a native Windows x64 Pocket TTS process, not a tunnel:

- Pinned asset: `pocket-tts-3.3.0-x86_64-pc-windows-msvc.zip` from release `v4.0.1`.
- SHA-256 verified: `98753041f2e65744b989776f87bccb93f1f574a08afe1890c5427ec94cd6309c`.
- Installed at `%LOCALAPPDATA%\adconnect-pocket-tts\bin\pocket-tts.exe`.
- Model cache: `%LOCALAPPDATA%\adconnect-pocket-tts\state\huggingface` (433 MiB).
- Logon task `AdConnectPocketTTS` runs `scripts/voice/pocket-tts-windows-supervisor.ps1`.
- The supervisor restarts the provider after any exit, backs off on repeated fast failures, and stops a legacy `ssh -L 8765:127.0.0.1:8765` process if it owns the port.
- The VPS unit is now `Restart=always` and `--default-voice anna`; it remains the optional fallback through `scripts/voice/start-vps-tunnel.ps1`.

## 4. Cold vs warm latency (local Windows provider, 2026-11-22)

Measured on the development machine with the pinned Windows x64 binary, `anna`, `RAYON_NUM_THREADS=2`.

| Phase | Measurement |
| --- | --- |
| First-ever bootstrap | One-time ~433 MiB model download, then model load; the installer allows up to 5 minutes |
| Process cold start (kill → `/health` healthy, model cached) | **9.34 s** and **11.80 s** across two runs (includes the supervisor's 2 s restart delay) |
| First synthesis immediately after start, `Yes.` | **0.72 s**, 67 KB WAV |
| First synthesis immediately after start, 73 characters | **2.78 s**, 263 KB WAV |
| Warm `Yes.` | 0.72–1.06 s |
| Warm 43 characters | 1.23–2.33 s |
| Warm 148 characters | 5.32 s |
| Provider throughput | ~1.8–2.0x faster than real time (30–35 ms per generation step) |

Time to first byte from Pocket is 5–7 ms because the WAV header is sent immediately; the audible
start follows the first generated frames, so a short warm utterance is effectively sub-second.

### Post-resume degradation (found while measuring)

The provider PID that had run for **38.7 hours** across a Windows sleep/resume answered `/health`
but had degraded to **275 ms per generation step** (versus 30–35 ms) and returned a **44-byte
header-only WAV** after the 180 s request timeout. The supervisor only reacted to process exit, so
the degraded process stayed up.

The supervisor now runs a liveness watchdog:

- `/health` probe every 30 s.
- A **real synthesis probe** every 5 minutes (`SynthesisProbeSeconds`, default 300).
- Two consecutive probe failures restart the provider through the existing kill/restart path.

The probe was validated directly against the live provider (HTTP 200, 97,964 bytes), and the
restart path was validated by killing the provider (new healthy PID within 15 s).

### Verification

| Check | Result |
| --- | --- |
| Local binary version | `pocket-tts 3.3.0` |
| Loopback listener | `127.0.0.1:8765`, owned by `pocket-tts.exe` |
| Health | `{"status":"healthy"}` |
| Synthesis `voice_url=anna` | HTTP 200, valid 24 kHz mono WAV |
| Short text (`Yes.`) | 0.71 s, 67,244 bytes |
| 43 characters | 1.23 s, 136,364 bytes |
| 148 characters | 6.84 s, 497,324 bytes |
| Supervisor restart | Killed the provider; a new PID was healthy within 15 s |
| Legacy tunnel | Stopped by the installer; no longer the runtime path |
| VPS unit | `active`, `Restart=always`, `--default-voice anna`, `/health` healthy |
| Unit tests | 155 passed across `tests/unit/voice`, the TTS route suite, and the JCode env suite |
| Lint | 0 errors on changed files |

The app-level `POST /api/voice/tts` → `GET /api/voice/tts/stream` path was exercised against the running dev server; the stream returned `audio/wav` bytes generated by the local provider.

## 5. Residual risks and limitations

- The local provider runs on the development machine's CPU. It is available whenever that machine is logged in; it is not a substitute for the production deployment.
- Only one process can own `127.0.0.1:8765`. The native provider and the VPS tunnel are mutually exclusive by design.
- WebKit/Safari progressive WAV playback remains unaccepted, inherited from M2.
- `scripts/voice/c9-provider-probe.ts` has a pre-existing TypeScript error (`Buffer` used as `BodyInit`) from concurrent work; it is unrelated to this change and was not modified.
- The native Windows provider is a development runtime. Production remains the ARM64 systemd/Docker provider documented in `docs/operations/voice-tts-runtime.md`.
