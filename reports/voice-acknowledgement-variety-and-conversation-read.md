# Acknowledgement variety, a gentle cancel, and a real conversation read

**Date:** 2026-11-27
**Trigger:** voice feedback on the 2026-11-25 fix — "the acknowledgement should also be respectful,
and should have different type of acknowledgement… only noticed like 2 different acknowledgement
statements… add more… and also add something like 'hmmm' 'hmm hmm' 'haha' 'ha ha'", plus the clip's
earlier refusal to repeat a previous answer ("no conversation reading tool is available in this
session").
**Debt:** D-593 resolved. No new debt; the listening test remains D-571.

## 1. Why only two acknowledgements were ever noticed

`SILENCE_ACK_PHRASES` had four phrases, rotated by a module-level cursor. The cursor was created on
page load and lived only in memory, so after a reload the rotation restarted at phrase 1. Any session
that tests a couple of turns per reload therefore only ever produces the first two phrases — which is
exactly what was reported.

Two changes:

1. **The pool is now 16 phrases in two registers.** Ten neutral/professional ("One moment.",
   "Let me check that.", "Of course. Let me check.", "Pulling that up."), and five thinking-out-loud
   phrases carrying the interjections asked for ("Hmm, let me see.", "Hmm. One moment.",
   "Hmm, hmm. Let me check.", "Ah, right. Let me look.", "Ha ha, let me check."), plus one more
   neutral. Every phrase stays process-only: none claims an outcome, so the assistant cannot "find"
   anything before it has looked.
2. **The rotation is persisted** under `omnichat-ack-phrase-cursor`, read lazily on first use. A reload
   continues the rotation instead of restarting it. Storage failure (private mode, sandboxed iframe)
   falls back to the in-memory cursor.

## 2. Are the interjections pronounced, or spelled out?

Duration alone would not answer that, so each phrase was synthesized with the configured provider
(Pocket, voice `anna`) and transcribed back through the app's own ASR route:

| Phrase | Audio | Heard |
|---|---|---|
| One moment. | 1.64 s | One moment. |
| Let me check that. | 1.80 s | Let me check that. |
| Looking that up. | 1.80 s | Looking that up. |
| Just a second. | 1.80 s | Just a second. |
| One moment, please. | 2.20 s | One moment, please. |
| Certainly. One moment. | 2.60 s | Certainly. One moment. |
| Of course. Let me check. | 2.60 s | Of course. Let me check. |
| Let me look into that. | 1.80 s | Let me look into that. |
| Pulling that up. | 1.72 s | Pulling that up. |
| Okay, let me look. | 1.96 s | Okay, let me look. |
| Right, one moment. | 2.04 s | Right, one moment. |
| Hmm, let me see. | 1.96 s | **Hmm, let me see.** |
| Hmm. One moment. | 2.52 s | **Hmm, one moment.** |
| Hmm, hmm. Let me check. | 3.72 s | **Hmm. Hmm. Let me check.** |
| Ah, right. Let me look. | 2.44 s | **Ah, right. Let me look.** |
| Ha ha, let me check. | 1.88 s | **Haha, let me check.** |

Every phrase round-trips to itself, including "Hmm. Hmm." and "Haha", and the durations are normal
speech for the word count (1.6–3.7 s), so the provider is speaking them, not spelling them. The 3.7 s
"Hmm, hmm. Let me check." is the longest in the pool and is the one most likely to be faded out early.

## 3. Cutting the acknowledgement no longer chops a word

When the answer starts first, `FirstSilenceAck.cancel()` used to pause and dispose the player at an
arbitrary sample — heard as a clipped syllable (D-593). `StreamingVoiceAudio` now exposes
`fadeOut(seconds)`, which ramps the segment gain to zero with `linearRampToValueAtTime` (or steps the
element volume on the non-PCM fallback), and the acknowledgement disposes only after the ramp. The
phrase trails off under the first words instead of stopping dead.

## 4. "Repeat what you just said" now has a tool

The clip caught the assistant refusing: "I have no transcript to pull from sir. No conversation
reading tool is available in this session." It was right — there was no such tool; only
`session_search` over *other* sessions.

New capability `conversation_read`:

- reads the canonical `Conversation.messages` through the existing projector
  (`readConversationTurns`, purpose `model`: completed/accepted/interrupted turns with content);
- returns the most recent turns (default 6, max 20), optionally filtered to user or assistant;
- **cannot choose a conversation**: the id is injected server-side in `processToolCalls` from the turn's
  own `conversationId` and overwrites anything the model passes. With no server-supplied id it fails
  closed with `conversation_unavailable`;
- is a `read` effect with `riskLevel: 'low'`, granted to the operator and included in the always-on
  capability floor;
- the operator prompt now says to call it and quote exactly, and never to claim there is no transcript.

### Live verification (real server, real provider)

Two turns in one conversation; the second sends **only** the new user message:

```
turn1  "Remember this exactly: the amber ledger closes on Thursday at noon."
turn2  "Repeat exactly what you just told me, word for word."
       tool_start conversation_read {"limit":4,"role":"assistant"}
       tool_end   {"conversationId":"cmwy69gn3000nkgerllzffhxy","returned":1,"total":1,"truncated":false,...}
turn2 text: "Here it is, word for word, Sir: "Noted, Sir. The amber ledger closes on Thursday at noon. …""
```

The model chose `conversation_read` on its own, passed no conversation id, and quoted the previous
answer verbatim from the persisted conversation.

## 5. Verification

| Check | Result |
|---|---|
| New tool tests (`tests/unit/tools/conversation-read.test.ts`) | 5/5 — server-scoped id, fail-closed without one, speaker filter + truncation, limit cap, honest empty |
| Acknowledgement tests | 14/14 — pool size/uniqueness/shortness, ≥4 interjection phrases, rotation, rotation survives a reload, process-only wording |
| Adapter tests | fade ramp asserted as `cancel → set → ramp(0)`; no-op after stop |
| Grant/registry suites | 1,235 tests green (expected tool lists updated for the new grant) |
| `tsc` / `eslint` | clean |
| Live | the two-turn check above |

## 6. Not verified

- **Still no listening test.** The ASR round-trip proves pronunciation, not pleasantness.
- Whether "Ha ha, let me check." lands well; it is one phrase in sixteen and is the first candidate to
  remove if it reads as amusement at the user rather than at the situation.
- The fade was measured by its ramp schedule, not by ear.
- Long-run rotation behaviour across many turns and reloads in a real browser session.
