# Calendar Timezones, Conflict Override, and Client Notes

**Date:** 2026-11-27
**Scope:** D-615 (manual conflict enforcement), D-616 (explicit timezone
contract), Phase 4 client-note append.
**Related:** `docs/architecture/unified-calendar-scheduled-items.md`,
`docs/reports/calendar-unified-event-phase-2b-3.md`.

## 1. Why these three together

They share one property: a scheduled item or a client observation must mean the
same thing when it is read later, by another surface or from another zone.

- A conflict check that the UI skips lets a human double-book.
- A wall time resolved in the server's zone changes meaning when the server moves.
- A note appended by rewriting a text column can silently erase an earlier note.

Each fix therefore lives at the authoritative boundary (the event write, the
time resolver, the notes transaction), not only in the screen that happened to
show the problem.

## 2. Explicit timezone contract (D-616)

`CalendarEvent.timeZone` (migration `20261127180000_calendar_event_timezone`)
stores the IANA zone that a wall clock was resolved in. `startDate`/`endDate`
remain exact instants; the zone explains them.

### Resolution

`src/core/calendar/event-times.ts`:

- `resolveTimeZone(value)` validates the zone with `Intl.DateTimeFormat` and
  rejects an unknown value. An omitted zone falls back to the host zone so old
  callers still work, and the applied zone is always returned and stored.
- `zonedTimeToInstant` performs two offset passes and then round-trips the
  candidate. A nonexistent spring-forward time resolves to the first real local
  time after the gap; an ambiguous fall-back time resolves to the earlier
  occurrence.
- `formatWallTime` / `formatDateOnly` accept the zone, so the meeting adapter and
  the virtual `startTime` metadata read the event's intended local time rather
  than the server's.
- All-day items still use UTC day boundaries: they are calendar dates, not
  instants, and must not shift when viewed from another zone.

### Producers

- The Event dialog sends `Intl.DateTimeFormat().resolvedOptions().timeZone`.
- `calendar_create_event` / `calendar_update_event` accept an explicit
  `timeZone`.
- `/api/meetings` accepts `timeZone` and preserves the event's zone on update.
- Availability accepts date-only `from`/`to` plus `timezone` and reports the zone
  it applied.

### Deliberate limit

The public booking phase must capture the visitor's zone. It is not correct to
reuse the operator's browser zone for an anonymous visitor, and that page does
not exist yet (Phase 5).

## 3. Conflict preview and explicit override (D-615)

### Same rule everywhere

`findCalendarConflicts` is the one collision service. Both the agent capability
and the manual route call it.

- `/api/events` POST and PATCH refuse an overlap with
  `409 { code: "calendar_conflict", conflicts, message }` unless the request
  carries `allowConflicts: true`.
- A title-only PATCH does not re-check the window, so an event that already
  overlaps (created with an override, or imported) remains editable.
- A date-only (unscheduled) item and an explicit all-day item are never reported
  as collisions. Their rows still block availability according to the documented
  rules: unscheduled never blocks; all-day blocks its day.
- `timeZone` is resolved before the check, so the conflict window is the real
  window.

### Preview

`GET /api/calendar/conflicts` resolves the same form fields through the same
`resolveEventTimes`, accepts `excludeEventId` for edits, and returns the busy
rows or a `skipped` reason.

The Event dialog debounces field changes by 400 ms and shows a passive notice
while a conflict exists. On save, the structured 409 becomes a blocking panel
with the conflicting titles/times and one **Keep this time** action. That action
is the only path that sends `allowConflicts: true`; retrying the save does not
silently override.

### Why not hard-block before the UI existed

The earlier decision deferred route enforcement until a preview existed,
because a hard block with no way to see or accept the conflict is a dead end.
The preview and the override shipped in this pass, so the route can now
enforce.

## 4. Client note append (Phase 4)

Capability `client_note_append` (manifest-backed, `write:clients`, medium risk,
read-back verification, not retried automatically).

### Atomic append

`appendClientNote` runs in one interactive transaction:

1. `SELECT "id", "notes" FROM "Client" WHERE "id" = $1 FOR UPDATE`
2. Format `[YYYY-MM-DD HH:MM <zone>] <note>` and append it after the existing
   text, separated by a blank line.
3. Write the whole notes value and return the exact entry, the previous length,
   and a SHA-256 of the previous text.

The row lock is what prevents two concurrent appends from reading the same old
value and one overwriting the other.

### Verification

`ClientNoteAppendVerificationStrategy` re-reads the client through
`ClientService` and requires:

- the exact appended entry is present;
- it starts at or after the preserved prefix length;
- the SHA-256 of `notes.slice(0, previousLength)` equals the reported hash.

A rewrite that keeps the new note but changes old text therefore fails. A
title/field update through `client_update` remains an explicit replacement of
the notes field, which is a different intent.

### Gaps

`Client.notes` is still one text column: no per-entry id, author, or independent
edit/delete. Recorded as D-619 and deferred until the client portal needs it.

## 5. Files

| Area | Files |
|---|---|
| Time contract | `src/core/calendar/event-times.ts`, `prisma/schema.prisma`, migration `20261127180000_calendar_event_timezone` |
| Availability / windows | `src/core/calendar/availability.ts` |
| Conflict write path | `src/app/api/events/route.ts`, `src/app/api/calendar/conflicts/route.ts`, `src/lib/validations.ts` |
| Dialog preview/override | `src/v2/entities/api/calendar-conflicts.ts`, `entity-api-client.ts`, `EntityCreateDialog.tsx`, `EntityEditDialog.tsx`, `CalendarConflictNotice.tsx`, `EntityForm.tsx` |
| Meeting adapter | `src/core/calendar/meeting-compat.ts` |
| Agent capabilities | `src/core/operations/domain-operation-service.ts`, `domain-operation-catalog.ts` |
| Client notes | `src/core/operations/crm-operation-service.ts`, `crm-operation-catalog.ts`, `crm-verification.ts`, `operation-manifest.json`, `.os/agents/operator.md`, `src/core/governor/verification.ts` |

## 6. Verification

- Focused: event-times (17), availability (6), meeting-compat (6),
  conflicts route (10), event write route (6), client-note append (10),
  CRM catalog and verification (10).
- `tsc --noEmit`: clean.
- Migration applied: 84 migrations, schema up to date.
- Full unit suite: **721 files passed + 1 skipped**, **6,658 tests passed + 20
  skipped**, 0 failures.

## 7. Results

- Focused run: **8 files / 75 tests** for calendar + operations; the two route
  suites add **16 tests**; all pass.
- Full unit suite: **721 files passed + 1 skipped**, **6,658 tests passed + 20
  skipped**, 0 failures.
- Live API (dev server, real database):
  - Created a UTC event 10:00-11:00; a second 10:30 create returned `409
    calendar_conflict` with the real row; the same create with
    `allowConflicts: true` returned 201.
  - Created 09:00 in `America/New_York` and read back
    `startDate: 2026-12-10T14:00:00.000Z` with `timeZone` persisted and virtual
    `startTime: 09:00`.
  - `GET /api/calendar/conflicts` returned the overlapping row before the write.
  - Test rows were deleted afterwards; the backfilled `Test` row remains the only
    pre-existing event.
- Real-database integration test: `tests/integration/client-note-append.test.ts`
  created a client with existing notes, appended two entries in two zones, read
  the row back verbatim, and `ClientNoteAppendVerificationStrategy` returned
  `verified`. The row was deleted afterwards.

## 8. Known limits

- Browser UI interaction (typing a time, seeing the preview panel, clicking
  **Keep this time**) is not manually exercised in this pass.
- The dialog does not expose a zone picker: creation uses the browser's zone and
  editing preserves the event's stored zone. Reinterpreting an event in another
  zone needs the explicit `timeZone` field on the API/capability, or the Phase 5
  booking surface.
- The public booking page still needs the visitor-zone contract (Phase 5).
- All-day writes intentionally do not ask for conflict overrides; the row still
  blocks the day in availability.
- `Client.notes` remains text-only (D-619).

