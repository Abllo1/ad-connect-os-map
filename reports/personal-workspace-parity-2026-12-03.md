# Personal workspace parity — 2026-12-03

**Status:** Implemented and verified. Registry **368 contracts / 58 groups / 254 grouped operations**;
operator grant **343**; manifest **236 operations**; route manifest **734 classified / 568 exposed**.
**Scope:** Personal → Habits, Journal, Learning, Assets (documents + media), Knowledge, Finance, Calendar,
Reports, Briefings, Archive, Activity, Settings, Canvas, Projects, Tasks and Goals.

## 1. What the audit found

The Business workspace had a checked contract per nav; the Personal workspace did not. Enumerating every
person action (`src/core/personal/personal-surface-actions.ts`, **69 actions**) found that four life
domains had **no assistant capability at all**:

| Nav | Before | Consequence |
|---|---|---|
| Habits | none | "log my habit" reached only CRM reads; the model had no habit tool |
| Journal | none | "write today's journal" could not be performed |
| Learning | none | reviews, progress and items were invisible to the assistant |
| Assets → Media | none | the media library could not be read |
| Settings | localStorage only | the profile, briefing time and reminders looked saved but nothing outside that browser could read them; there was no capability and no server record |

The same audit found silent data bugs on the person side:

- `JournalRepository.count` ignored search, date, and (partially) the filters used by `findMany`, so a
  filtered list reported the unfiltered total and a wrong page count.
- `JournalRepository` appended `T23:59:59.999Z` to every `dateTo`, so a full ISO instant became
  `Invalid Date`. The new "today" read exposed this immediately.
- Personal media always reported `collections: []` and `favorite: false`, so the collection filter and
  favourite state were decorative even when the metadata contained them.
- The Learning type union did not include `tutorial`, `article`, `workshop` or `certification` even though
  the create form and filter offer them; those filters could never match.
- Habit completion used the server's UTC day. A completion at 23:30 in Tokyo was filed under the previous
  UTC date.
- None of the Personal HTTP routes authenticated inside the handler (`requireRouteAuth` absent); they were
  protected only by the proxy. `GET/PUT /api/personal/settings` additionally needed a real proxy scope
  mapping, which is now `settings`.
- `personal-documents` carried its own Prisma CRUD instead of using the reviewed document service that the
  `documents_write` capabilities already call.

## 2. What was implemented

### 2.1 Shared services, not a second path

- `src/core/personal/habit-completion.ts` — pure completion math (moved from the route), now takes an
  explicit `today` and `localDateInZone(now, timeZone)`.
- `src/core/personal/habits.ts` — list/get/create/update/delete/complete, metadata parsing and validation.
- `src/core/personal/journal.ts` — list/get/today/create/update/delete, derived word count, feed entries.
- `src/core/personal/learning.ts` — list/get/stats/create/update/review/delete; review scheduling uses
  `src/core/personal/learning-review.ts` (the view re-exports the same rule).
- `src/core/personal/media.ts` — normalises media tags, collections and favourite state, and backs both the
  route and `media_read`.
- `src/core/personal/settings.ts` — validated, server-side personal settings record; the browser theme stays
  local because it is a per-device display preference.
- `src/core/personal/reports.ts` — read bindings over the canonical `ReportService`.
- `src/core/canvas/canvas-document-service.ts` — Canvas document lifecycle (create, rename/move/save, delete,
  checkpoints), with ownership required from the execution context. Node editing keeps its existing
  open-document overlay tools.

Every HTTP route for these domains now calls the same service, and every one authenticates inside the
handler (`requireRouteAuth`). The personal settings route maps to the existing `settings` proxy scope so
issued browser keys do not need reissuing.

### 2.2 Capability surface

New page groups and members (ceiling remains 20 members per group):

| Group | Members |
|---|---|
| `habits_read` | `habit_list`, `habit_get` |
| `habits_write` | `habit_create`, `habit_update`, `habit_complete`, `habit_delete` |
| `journal_read` | `journal_list`, `journal_get`, `journal_today` |
| `journal_write` | `journal_create`, `journal_update`, `journal_delete` |
| `learning_read` | `learning_list`, `learning_get`, `learning_stats` |
| `learning_write` | `learning_create`, `learning_update`, `learning_review`, `learning_delete` |
| `media_read` | `media_list`, `media_get` |
| `personal_settings_read` | `personal_settings_get` |
| `personal_settings_write` | `personal_settings_update` |
| `reports_read` | `report_list`, `report_metrics`, `report_dashboard_list` |
| `canvas_read` | `canvas_list`, `canvas_get`, `canvas_checkpoint_list` |
| `canvas_write` | `canvas_create`, `canvas_update`, `canvas_delete`, `canvas_checkpoint_create`, `canvas_checkpoint_restore`, `canvas_checkpoint_delete` |
| `knowledge_read` (extended) | added `knowledge_list`, `knowledge_get`; the existing client-link action keeps `action: "list"` |
| `knowledge_write` (extended) | added `knowledge_delete` |

**38 new operations** (23 personal life + 3 reports + 9 Canvas + 3 knowledge). Deletes are high risk,
approval-gated and verified absent on read-back; every other write declares an independent read-back
strategy (`src/core/personal/verification.ts`, `src/core/canvas/canvas-document-verification.ts`).

The RDE gains `personal_read` / `personal_write` families, and the `planning` family now carries
`canvas_read` / `canvas_write`, so "log my habit", "write a journal entry", "mark my course reviewed" and
"create a canvas" select the right tools without a lexical hunt.

### 2.3 Person-side fixes

- Journal filtered totals and full-instant `dateTo` now work.
- Media collections and favourite state are real; the collection filter is populated.
- Learning's type union matches every value the form and filter offer.
- Habit completion is filed under the viewer's local day; the client sends its IANA zone.
- Settings loads before the form renders (a GET response can no longer overwrite a value the person just
  typed), saves to the server, and reports a readable error when a save fails.
- `personal-documents` uses the same service as `documents_write`; no route-only Prisma writes remain.

## 3. Verification

- `npx tsc --noEmit` — clean.
- `eslint` on every changed source — 0 errors.
- Focused suites: personal (settings, habit timezone, route auth, surface parity), operations (personal,
  Canvas, document, domain, manifest, route adapter) — green.
- Full unit suite: **823 files passed + 1 skipped (824)**, **7,582 tests passed + 20 skipped**, 0 failures.
- `npm run check:capability-groups` — **PASS**, 368 / 58 / 254, operator grant 343, no gate loosened.
- `npm run check:operation-manifest` — **OK**, 236 operations, 734 classified / 568 exposed.
- Live database: `npx tsx scripts/verify-personal-workspace-parity.ts` — **PASS**, 0 residue. It exercises
  habits (create → local-day completion → rename → list → delete), journal (create → update → filtered total
  → today → delete), learning (create → schedule → complete review → progress → stats → delete), media
  (list → get), knowledge (create → list → get → delete), Canvas (create → rename → checkpoint → restore →
  checkpoint delete → document delete), reports (list → metrics → dashboards), and settings (save → read
  back in an isolated file).
- Browser: `node scripts/personal-nav-browser-check.mjs --browser=all` — **PASS in Chromium, Firefox and
  WebKit**: habit create + Today log, journal create + list, learning create + list, settings save +
  reload persistence, reports render, zero console errors. All fixtures were removed; feed rows created by
  the proof were deleted (0 residue).

## 4. Residuals

- **D-687** (existing): task and project deletion still have no assistant capability. This is the only
  `missing` action left in the Personal surface contract; it is shared with Business.
- **D-718**: personal settings are a single-user JSON record (`.os/config/personal-settings.json`); there is
  no per-user row or cross-device sync. The theme remains device-local by design.
- **D-719**: habit completion history is still `Habit.metadata.completions`. Weekly/monthly `target`
  semantics and a per-completion table are not modelled; streak math is daily.
- **D-720**: personal media is read-only to the assistant. The UI has no create/edit/favourite/delete path
  either; media rows are created outside this surface.
- **D-721**: `canvas_update` replaces the whole document when content changes; it does not reconcile nodes
  incrementally outside the open-document overlay.
- **D-722**: the settings profile is a preference record; it does not rename the auth `User` row.
- **DEF-256**: media write capabilities, once media creation has a person-facing owner.
- **DEF-257**: habit weekly/monthly target semantics and a completion-table migration.
- **DEF-258**: learning analytics/recommendations (the APIs exist) once the Personal view exposes them.

## 5. Decisions

1. **Habits keep their existing storage.** A completion table is cleaner, but moving 100% of the display
   and capability reads in the same pass would be a migration project. The date math was fixed where it is
   wrong (viewer zone) and the limitation is recorded (D-719).
2. **Settings are a server record, not a `User` write.** The page is a preference surface; changing the
   auth identity from it would couple display preferences to login. D-722 records the gap.
3. **Canvas lifecycle is a capability; node editing stays an overlay tool.** The overlay is scoped to the
   document the person has open and already enforces ownership. Document create/rename/delete and
   checkpoints are toolbar actions and now have the same gates.
4. **Reports are reads over the canonical `ReportService`.** No second metrics query.
5. **Deletes are destructive and approval-gated.** Habit, journal, learning, knowledge and Canvas deletes
   park for a human and are read back absent; no delete is retried automatically.

## Residual closure (2026-12-04)

The residuals recorded in this pass — `D-718`–`D-722` and `DEF-256`–`DEF-258` — are closed, along with the
shared `D-687` project/task delete gap. Settings are owner-keyed, habit history is indexed with
frequency-aware targets, media has a person-facing and assistant-facing write path, Canvas has node-level
capabilities, Learning has an Insights panel with matching read capabilities, and project/task spaces have
guard-railed Delete actions. See `docs/reports/personal-residuals-2026-12-04.md`.
