# OmniChat voice: the stutter was a sentence handoff defect

**Date:** 2026-11-25
**Symptom:** "it still sounds as if it is stuttering"
**Debt:** D-592 (closed), D-593 (open)
**Related:** D-574 (prefetch suspend), D-591 (spoken identifiers)

## 1. What the user heard

The operator's report came after the identifier fix, which only changed *what* is said. The stutter is
audio-level, so the text path was ruled out first: the visible transcript is clean, the spoken text is
deterministic, and the words are not repeated.

"Stuttering" here means: **each sentence's ending is clipped and the next sentence starts on top of it.**
The defect is in the playback adapter's end-of-segment detection, and it got worse when prefetch was fixed.

## 2. How it was measured

Two probes, both against the real app stream, instrumenting `AudioContext.createBufferSource().start(when)`
and `resume()` and comparing them with `context.currentTime`:

1. **Single segment, live stream.** 34 buffers, contiguous schedule, 0 late starts, 0 gaps. The scheduler is
   fine.
2. **Three segments, one-ahead like the engine.** This is where it showed:

```
segment 0: play @ 258 ms   reached "ended" @ 3,638 ms   scheduled 2,440 ms
segment 1: play @ 3,671 ms reached "ended" @ 7,444 ms   scheduled 3,640 ms
segment 2: play @ 7,445 ms reached "ended" @ 11,934 ms  scheduled 4,360 ms
```

Context 0 resumed at 258 ms but its clock stayed at **0** until ~1.0 s, then ran. Buffers scheduled at
`0.08, 0.16, 0.24 …` while frozen play correctly once the clock starts — but the end check was armed with
`setTimeout(duration)` **at `play()`**, so `ended` fired ~0.7 s before the audio had been heard. The engine
then disposes that adapter (`player.stop()` + `context.close()`) and starts the next segment — cutting the
tail and sounding the next sentence over it.

The prefetch suspend (D-574) is what introduced the variable: before it, contexts were already running and
`play()` meant sound immediately, so wall time and audio time agreed.

## 3. The fix

`src/lib/voice/voice-audio.ts`:

- `ended` is derived from the audio clock, not a wall-clock timer: a 40 ms poll checks
  `context.currentTime - startTime >= scheduledSeconds`. While the context is suspended the clock does not
  move, so it cannot report finished.
- `playing` is emitted when the clock has actually passed the first scheduled buffer, not when a buffer is
  scheduled or `resume()` resolves. `oncanplay` still fires as soon as audio is buffered.

Both events now come from the same clock that plays the audio, which is the only clock the engine's
segment chaining can safely use.

After the fix, the same three-segment probe measures handoffs of **33 ms** and **1 ms**, with no overlap.

## 4. What the fix does not change

- **Startup latency.** A prefetched segment still pays `resume()` before its first sound (headless Chromium:
  ~0.7 s; the browser harness measures onset 232–265 ms warm). This is a delay, not a stutter.
- **Per-sentence gaps** in a real browser are the residual startup cost, because every segment owns its own
  `AudioContext`. Sharing one context across segments would remove it, but the engine's lifecycle (one
  adapter per segment, disposed on end) would have to change; not required to fix the reported defect.
- **The acknowledgement** can still be clipped mid-word when the answer wins the race (D-593).

## 5. Verification

| Check | Result |
|---|---|
| New regression test (frozen clock longer than the clip) | passes; the old timer failed it |
| `tests/unit/voice/voice-audio.test.ts` | 11/11 |
| Voice + speech-engine suites | 23 files, 287 tests |
| `npx tsx scripts/voice-turn-harness.ts playback` | adapter checks + prefetch isolation green, onset 232–265 ms warm |
| tsc / eslint | clean on touched files |

The browser probe used the app's own `/api/voice/tts` stream (Pocket, local, free), so no provider budget was
spent.
