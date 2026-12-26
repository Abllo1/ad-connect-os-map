# Too much silence, and acknowledgements that were never heard

**Date:** 2026-11-27
**Reported:** "there is silence is too much between segments" and "it not saying those acknowledgements you added".
**Debt:** D-618 (new). Related: D-563, D-603, D-605, D-593, DEF-221.

## 1. The provider was at 0.09x and nobody restarted it

The supervisor log for the morning of 2026-11-27, every 2.5 minutes:

```
13:26  factor=0.77x   13:31  factor=0.09x   13:35  factor=0.11x
13:38  factor=1.12x   13:41  factor=0.84x   13:45  factor=0.39x
13:50  factor=0.09x   13:54  factor=0.57x
```

At 0.09x a ten-second sentence takes **110 seconds** to synthesize. The slow-producer hold waits for
the whole segment, so it waited — that is the silence. Nothing was wrong with the hold logic; it was
faithfully waiting on a producer that had collapsed.

**Why the watchdog did not restart it:** the fix shipped on 2026-11-25 is correct, but the *running*
supervisor process had started on 2026-11-25 and PowerShell reads the script once, at process start.
The scheduled task ran the repository script, the task reported `Running`, the provider had restarted
at 02:08 that morning — all under the **old** code. The log proves it: it was still writing
`Provider probe failed (1/2)`, the pre-fix wording, instead of `Throughput probe failed`.

Restarting the task was not enough either: `Stop-ScheduledTask` left the provider holding the port, so
the new supervisor logged `Port 8765 is already owned by PID 18240 ... Waiting before retry` while the
old provider kept serving at 0.09x. A clean replacement is: stop the task, stop the provider, start the
task.

After the clean restart the fixed code acted on its own at 14:04:

```
14:04:32  Throughput probe failed (2/2) pid=26160
14:04:32  Restarting slow provider pid=26160 after 2 consecutive throughput failures
14:06:00  Provider started: pid=26680
```

and the provider measured **2.16 / 2.31 / 2.24x** immediately afterwards. The supervisor now records
the script's own timestamp in its first log line (`script=...`) so the running build is identifiable.

## 2. The hold now has a bound

Waiting for a whole segment is right at 0.5x and untenable at 0.09x. `maxHoldSeconds` (default 5 s)
caps it: past the bound the player starts with the audio it has and counts the holes.

Measured with a real clip and a bandwidth-capped page:

| Producer | Hold bound | Onset | Held | Inserted silence |
|---|---|---|---|---|
| 0.5x | none (999 s) | 20.1 s | 31.9 s | 0 |
| 0.5x | 5 s | **8.8 s** | 10.1 s | 5.6 s in 181 small holes |
| 2.5x | 5 s | 1.35 s | 0 | 0 |

So a degraded provider now starts speaking 11 s sooner and finishes sooner; the price is many short
holes instead of one long wait. At healthy speed nothing changes.

## 3. Acknowledgements were never heard — two independent causes

**(a) The phrase was requested at the deadline, not before it.** `arm()` only set a timer; `speak()`
ran when the timer expired, so the provider had to synthesize (~0.7 s) *after* the silence was already
too long, and the answer's own request supersedes any in-flight synthesis (a different response always
wins the slot). The phrase was routinely abandoned before producing a sample.

`arm()` now starts synthesis immediately, while the model is thinking, and the timer only decides
whether to **play**. Measured in Chromium against the real route: prepare at 1 ms, audio buffered at
**102 ms**, `play()` at the 1,505 ms deadline, `playing` at 1,629 ms, `ended` at 2,377 ms — a complete
phrase, before the answer could supersede it.

**(b) The cancellation fired on the first text token.** The handler called `firstSilenceAck.cancel()`
when the first `chunk` frame arrived, which is *text*, not sound. The acknowledgement was cut while
the answer was still being synthesized. It is now cancelled when the answer's **audio** starts
(`speech.state.status === 'playing'`), and the phrase fades out over 120 ms if it is mid-word.

Together with the 16-phrase pool and the persisted rotation (D-593/D-571 report), the acknowledgement
path is now: prepare at send → play at 1.5 s if nothing is speaking → fade when the answer speaks.

## 4. Verification

| Check | Result |
|---|---|
| `first-silence.test.ts` | 16/16 — prepare at arm, play at the deadline, abandon an unprepared phrase, stop once, rotation, pool |
| `pcm-stream-player.test.ts` | 28/28 — includes the hold bound: starts before the stream ends, records the bound |
| Voice + v2 suites | 140 files / 1,201 tests pass |
| `tsc` | clean |
| Live acknowledgement | prepared 102 ms, played 1,505 ms, ended 2,377 ms |
| Live hold bound | 0.5x: onset 20.1 s → 8.8 s |
| Supervisor | new code active at 14:04 (2/2 → restart), provider back to 2.2x |

## 5. Not verified

- **No listening test.** Whether the fade is inaudible and whether the acknowledgement now feels
  well-timed needs your ear.
- The hold bound at 0.09x: the measurement above is 0.5x, where the trade is visible; at 0.09x the
  player would still be choppy after the 5 s bound, only much sooner.
- The remaining silence between segments at healthy speed (~150 ms) is unchanged and expected.
