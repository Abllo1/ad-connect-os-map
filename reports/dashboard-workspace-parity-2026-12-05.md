# Dashboard workspace parity — 2026-12-05

**Scope:** the last workspace without a measured assistant surface: Dashboard
(`overview`, `activities`, `logs`, `notifications`, `ai-briefing`, `workloads`,
`recent-work`, `system-health`, `settings`).

**Outcome:** 26 person actions — **18 covered, 6 presentation, 2 missing**
(tracked by DEF-154), **0 unaccounted**. Five new governed operations and two
new page groups. The pass also closed four defects the pages were hiding,
including one that made every grouped read-back silently skip verification on
first use.

---

## 1. The surface

`src/core/dashboard/dashboard-surface-actions.ts` enumerates every action in
the nine navs and names its disposition:

| Nav | Actions | Covered | Presentation | Missing |
|---|---|---|---|---|
| Overview | 10 | 9 | 1 | 0 |
| Activities | 3 | 1 | 2 | 0 |
| Logs | 2 | 1 | 1 | 0 |
| Notifications | 3 | 3 | 0 | 0 |
| AI Briefing | 1 | 1 | 0 | 0 |
| Running Workloads | 1 | 1 | 0 | 0 |
| Recent Work | 1 | 1 | 0 | 0 |
| System Health | 1 | 1 | 0 | 0 |
| Settings | 4 | 0 | 2 | 2 (DEF-154) |

The audit (`tests/unit/operations/dashboard-surface-parity.test.ts`) checks the
list against the live groups and operation manifest, proves each rule fires on
a broken fixture, and requires every cross-domain capability to name its owning
group. Navigation, filtering, CSV export (a browser download of the rows
already read) and the browser-local theme are presentation; notification
delivery and density/motion preferences have no consumer and are recorded as
missing rather than rendered as inert controls.

## 2. New capabilities

| Group / capability | Effect | Gate |
|---|---|---|
| `notifications_read` — `notification_list`, `notification_unread_count` | read | low, no verification |
| `notifications_write` — `notification_mark_read`, `notification_mark_all_read` | write | medium, read-back |
| `dashboard_overview` (standalone) | read | low |

- **One owner.** `src/core/notifications/notification-service.ts` backs the HTTP
  route and the capabilities: same filters, same ordering, same unread count.
  Marking an unknown id is refused and the missing ids are named instead of a
  silent no-op; the raw list is bounded before dedupe; marking the inbox reports
  how many rows actually changed.
- **One overview read.** `src/core/dashboard/dashboard-overview-service.ts`
  produces the page's Business / Personal / Operating System summaries *and* the
  assistant's `dashboard_overview`. Every section is `ok` or `error` on its own;
  a failed section is never a zero. The habit "done today" count is omitted
  without a viewer zone (D-616) rather than guessed.
- **Read-back.** `notification-verification.ts` reads the persisted rows; a
  mismatch or an unreachable database is `unavailable`, never verified success.
  `markAll` writes a cutoff before the update and verifies every row that
  existed at that instant is read — a notification arriving during the write is
  a new arrival, not a missed row (the global unread count is a moving target
  and is not used as the criterion).

Registry **532 contracts / 92 groups / 381 operations**; operator grant **507**;
operation manifest **367**; route manifest **743 classified / 567 exposed**.

The RDE gained a `notifications` family and a branch that treats an exact
capability name ("Read dashboard_overview…") as a request to use it. The
Notifications and Dashboard view names are navigation keywords, so content
requests now keep their read path (the Briefings collision class); pure "open
notifications" stays a projection. An exact operation name that implies a write
(`_write`, `_mark`, `_delete`, …) is classified as a governed action, so a named
write is never filtered out of a read turn.

## 3. Defects found and fixed

1. **Read-back did not run on first use.** Strategies registered lazily only
   when the invoked id appeared in the hand-maintained
   `DEFAULT_STRATEGY_CAPABILITIES` trigger set. The notification writes were
   absent, so the first `mark_read` returned *"No verification strategy
   registered"* and the chat labelled it `not_required`. Measuring the set
   against the registry showed **83 implemented strategies** were unreachable
   the same way: the first verifiable mutation of most types after boot was
   unverified, and later ones worked only because a trigger id had registered
   everything. Registration is now one shared promise per registry — still lazy
   (on first verification, not at boot), but no longer conditional on which
   capability happened to be first. A coverage test asserts every manifest
   operation with `verification.required` has a strategy; it found **twelve
   pre-existing** declared-but-unimplemented read-backs (goal, workflow trigger
   and template, knowledge delete) — recorded as **D-743** with an exception
   list that only shrinks.
2. **A failed grouped read-back was reported as `not_required`.** The chat
   mapping read the group envelope (`verification.required: false`) instead of
   the selected member operation. It now resolves the operation from
   `args.action`; a failed member read-back stays `unverified`.
3. **The chat client never sent the viewer zone.** `buildContext()` omitted
   `timeZone`, so `situation_read`'s calendar and `dashboard_overview`'s habit
   day were always omitted in the real UI even though the server supported them
   (D-616). One shared `browserTimeZone()` now feeds OmniChat, the Dashboard
   overview request and the calendar forms; the browser check asserts the turn
   body carries it.
4. **`/api/notifications` and `/api/dashboard` had no handler auth** (the D-348
   class), and the notification SSE stream trusted the proxy alone. All three
   now re-authenticate in-handler.
5. **`/api/dashboard` fabricated zeros** on a database failure and counted only
   `KanbanTask`. It now returns the canonical business summary or a 500.
6. **The Personal summary's habit count was always zero.** It read
   `metadata.completions`, which the HabitCompletion migration replaced; it now
   uses the same overview service as everything else.
7. **Today's Focus had no failure state** (a failed read rendered "No urgent
   tasks") and used UTC "today", a day late west of Greenwich. It reports
   "Focus unavailable" and compares viewer-local days.
8. **Dashboard Settings showed inert disabled toggles.** They are replaced with
   statements of what is and is not available (DEF-154); the test asserts no
   `skeuo-toggle` is rendered and the theme still applies immediately.

## 4. Verification

| Check | Result |
|---|---|
| `tsc --noEmit` | clean |
| ESLint (changed files) | 0 errors |
| Capability group parity | PASS — 532 / 92 / 381, grant 507 |
| Operation manifest | OK — 367 operations |
| Route manifest | 743 classified / 567 exposed |
| Focused suites (operations, governor, decision, security, notifications, dashboard, api, tools) | **213 files / 1,561 tests passed** |
| Full unit suite | see §6 |
| Live proof `scripts/verify-dashboard-capabilities.ts` | **18/18** |
| Browser `scripts/dashboard-workspace-browser-check.mjs --browser=all` | **PASS — Chromium, Firefox, WebKit**, zero console errors |

Live proof details:

- Registry: both groups and all four members resolve, the writes carry
  `read-back`, and `dashboard_overview` is standalone.
- Two disposable notifications: scoped list = 2; mark one = 1 updated; marking
  the same list again updates only the remaining unread row; `markAll` cleared
  the live inbox (**626** rows) and the unread count read 0; the captured unread
  ids were restored exactly (626) and both fixtures were deleted (residue 0).
- `dashboard_overview` returned all four sections `ok`; clients/projects/task
  counts matched direct database counts; without a zone the habit day is `null`
  with a reason.

Live chat turns (real provider):

- "Read dashboard_overview…" → one `dashboard_overview` call, four `ok`
  sections, answer quoting the real counts, and the habit day counted in
  `Africa/Lagos` (`doneToday: 0`, date present) — no guessed day.
- "Use notifications_read…" → `notifications_read`, real unread count.
- "Use notifications_write to mark the notification titled … as read" → list,
  then `notifications_write.mark_read` on the exact id, returning
  `verificationStatus: "verified"` with evidence
  `{ ids, unreadCount, claimedUnread }`, and a follow-up read confirming the row.

Browser acceptance covers the Overview numbers (no fabricated dashes),
Activities, Logs, notification mark-one + Read tab + Mark all read, AI Briefing,
Running Workloads, Recent Work, System Health, Settings honesty/theme, and the
OmniChat turn body carrying `timeZone`; the script restores the inbox state it
changed and deletes its fixtures.

## 5. Residuals

- **D-743** — twelve operations declare a read-back the registry does not
  implement (goal create/update/metric/review, workflow template publish/
  unpublish and trigger create/update/delete, knowledge delete). They fail
  closed (`unverified`), and the coverage test makes the list visible and
  shrink-only.
- **D-744 (resolved 2026-12-05)** — the live inbox held **626 unread**
  notifications, almost all "RESIDUAL-E2E"/E2E/NAV artifact, task, project,
  client and knowledge rows from acceptance runs. The pass restored the feed
  exactly rather than deciding the person's inbox; immediately after, the owner
  asked for them to be cleared. All 626 were exported to
  `.os/temp/notification-clear-backup-2026-12-05T01-39-42-131Z.json` and
  deleted; unread is **0**, the 22 read notifications remain. There is still
  no retention policy — **DEF-274**.
- **D-745** — `/api/dashboard` is no longer called by the UI (the page uses
  `/api/dashboard/overview`). It is kept as a compatibility read; it is honest
  but currently has no consumer.
- **DEF-154** — notification delivery channels and density/motion preferences
  remain unimplemented; the page states this and the surface audit carries the
  DEF id.

## 6. Full suite

`npx vitest run tests/unit` — **860 files passed + 1 skipped (861), 7,742 tests
passed + 20 skipped, 0 failures** (353 s). An earlier full run under the same
tree had two load-sensitive ingestion/git fixtures fail; both pass alone
(26 files green), the same environment flake recorded in earlier passes.

## 7. Files

New: `src/core/notifications/notification-service.ts`,
`src/core/dashboard/dashboard-overview-service.ts`,
`src/core/dashboard/dashboard-surface-actions.ts`,
`src/core/operations/notification-operation-catalog.ts`,
`src/core/operations/notification-verification.ts`,
`src/core/operations/dashboard-overview-operation-catalog.ts`,
`src/v2/lib/browser-time-zone.ts`,
`src/app/api/dashboard/overview/route.ts`,
`scripts/verify-dashboard-capabilities.ts`,
`scripts/dashboard-workspace-browser-check.mjs`,
tests for the surface, service, overview, intent, mapping, group verification
and verification coverage.

Changed: notification and dashboard routes, notification SSE, OmniChat context,
Dashboard hooks/widgets/settings, capability groups, discovery floor, RDE
families and classifier, intent resolver, verification registry and mapping,
operator grant, route/operation manifests, and the regenerated route manifest.
