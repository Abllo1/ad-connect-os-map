# OmniChat — TTFT Measurement and Audio Playback Diagnostics

**Date:** 2026-11-15  
**Scope:** Items 4 and 5 from the clip `yy4IxAR0zTfj` follow-up: separate `/api/chat` time-to-first-token from total stream time, and make “speech did not play aloud” diagnosable instead of guessing.

## 1. TTFT is now measured separately from total stream time

Added `scripts/benchmark-chat-ttft.ts`. It POSTs to `/api/chat`, parses SSE, and reports:

- response headers
- first SSE event
- first content `chunk`
- total stream time
- the server `telemetry` frame: `ttft_ms`, `stage_ms`, `context_stage_ms`, `generation_provider`, `capability_resolution`

Usage:

```powershell
npx tsx scripts/benchmark-chat-ttft.ts
npx tsx scripts/benchmark-chat-ttft.ts "How many skills are available? Use skill_list, then answer with the count."
```

It prints timings and metrics only, not response text.

### Real local measurements (production build, port 3210)

Simple prompt: `Reply with exactly one word: pong`

| Run | Headers | First content | Server TTFT | Provider headers | Context-loaded |
|---|---:|---:|---:|---:|---:|
| 1 | 130 ms | 6,755 ms | 6,625 ms | 6,331 ms | 198 ms |
| 2 | 112 ms | 10,131 ms | 10,046 ms | 8,223 ms | 1,638 ms |

Skills prompt: `How many skills are available? Use skill_list, then answer with the count.`

| Measure | Value |
|---|---:|
| Headers | ~100 ms |
| First content | **8,338 ms** |
| First sentence | **12,663 ms** |
| Total stream | **17,504 ms** |
| Context loaded | 2,544 ms |
| Knowledge context branch | 2,522 ms |
| First provider response headers | 5,716 ms |
| Capability resolution | `skill_list` |
| Offered tools | 117 |

### Conclusion

- The clip's “more than 10 seconds before it starts replying” is real, but it is not a 55-second app delay. The 55.4s network duration in the clip was the **whole stream**, including tool iterations and the approval wait.
- The app-side pre-token cost was **~0.2–1.6 s context**, then provider time dominated: **~6.3–8.2 s to provider response headers**, **6.6–10.0 s server TTFT**.
- The skills path adds a tool round trip: first content **~8.3 s**, first sentence **~12.7 s**. The `skill_list` call is resolved; it is not terminal approval anymore.
- This is provider latency, not a client render or capability-discovery stall. No optimization is claimed yet. Reducing it requires provider routing/model selection or a lower-latency provider, which is outside this fix.

## 2. Audio playback is now observable

The UI already reported `synthesizing`, `playing`, `blocked`, `stopped`, and `error`. It did not expose what the actual `<audio>` element was doing, so “no sound” could mean autoplay blocking, muted volume, zero current time, a dead output device, or a UI state mismatch.

`src/v2/components/speech-playback.tsx` now exposes media-element diagnostics through `SpeechPlaybackState.audio`:

- `currentTime`
- `duration`
- `paused`
- `muted`
- `volume`
- `readyState`

The speech button exposes them as `data-speech-audio-*` attributes. The state updates on `playing`, `timeupdate`, and `volumechange` for both the streaming engine and one-shot playback.

### Behavior changes

- One-shot playback now maps `NotAllowedError` to the recoverable **blocked** state and keeps the audio element, so **Start audio** works. Previously it fell into the generic error path.
- The assistant bubble shows “Audio blocked by the browser. Click Start audio.” when blocked.
- Streaming playback keeps its existing blocked state and one-audio queue.

### Browser acceptance

The M5 Playwright suite now waits until the playing button reports `data-speech-audio-time > 0`, `muted=false`, and `volume>0`. That proves the media element advanced, not merely that React set `status='playing'`.

Result: **16 passed** (Chromium 8, Firefox 8), including the existing M5/M4 voice regression.

### Remaining limit

Element playback is not physical speaker proof. OS mixer routing, Bluetooth output, muted hardware, and speaker volume are outside the browser test. **D-484/D-486 physical device acceptance remains open.** What is now excluded is the code-level ambiguity: the UI can show whether the element is blocked, muted, or actually advancing.

## 3. Verification

```text
npx tsx scripts/benchmark-chat-ttft.ts
npx tsx scripts/benchmark-chat-ttft.ts "How many skills are available? Use skill_list, then answer with the count."
npx vitest run
npx tsc --noEmit --pretty false
npx eslint <changed files>
npm run build
npx playwright test --config=playwright.m5.config.ts
```

- Full unit suite: **653 files passed, 1 skipped; 6,291 tests passed, 5 skipped**
- TypeScript: clean
- Changed-file ESLint: clean
- Build: compiled
- Browser: **16 passed** (Chromium 8, Firefox 8)

## 4. Files changed

- `scripts/benchmark-chat-ttft.ts` (new)
- `src/v2/components/speech-playback.tsx`
- `src/v2/components/OmniChat.tsx`
- `tests/unit/v2/omnichat-speech-playback.test.tsx`
- `e2e/voice-m5-hands-free.spec.ts`

## 5. Known gaps

- Real provider TTFT varies (6.6–10.0 s for the same one-word prompt in two runs). No latency SLA is claimed.
- Knowledge context added ~2.5 s on the skills prompt; it is a separate contributor from provider TTFT.
- Physical speaker output cannot be proven by browser element diagnostics.
- The clip's total 55.4 s included tool iterations and a pending approval; total stream time is not TTFT and must not be reported as such.
