# Business nav parity — Activity, Briefings, Assets, Archive (2026-12-03)

**Why:** the owner's rule (clip `IhSMELICsNrV`, R1.1/R1.3) is that anything a
person can do in a workspace, the assistant can do too, as read and write, with
the same effect and the same gate. CRM, Workflows and Finance already had
checked parity contracts. This pass closes the four Business navs recorded in
`docs/audits/business-nav-parity-backlog-2026-12-02.md`: Activity/Logs,
Briefings, Assets and Archive.

**Result in one line:** 32 reviewed operations in 8 page groups, four surface
contracts with 56 enumerated person actions and zero findings, real upload and
real archive restore semantics, and the route-auth holes those navs carried.

## 1. What a person can do, and what the assistant can now do

| Nav | Person actions | Capability | Notes |
|---|---|---|---|
| Activity | read feed, search/filter/page, stats, record activity | `activity_read` (5), `activity_write` (2) | Logs share the same page: list/get + record. |
| Briefings | list, read, generate, mark read, archive/restore, read/save schedule, sources | `briefings_read` (5), `briefings_write` (4) | Sources are now real live counts, not three zeros. |
| Assets | list/search/filter/sort/page, open, create text, upload, edit, collection, insert image, download, archive/restore, favourite, analytics, delete | `assets_read` (3), `assets_write` (6) + `artifact_create` | Upload is one shared path for the page and the capability. |
| Archive | list/search/filter/page, open, restore (single/bulk), delete (single/bulk), stats, snapshots, policies, storage | `archive_read` (5), `archive_write` (2) | Restore acts on the source record; delete refuses client/lead. |

Registry after the pass: **306 contracts / 44 groups / 206 operations**;
operator grant **281 tools**; manifest **188 reviewed operations**. Capability
parity PASS, route manifest OK.

Each nav has a checked surface contract:

- `src/core/activity/activity-surface-actions.ts` (13 actions)
- `src/core/briefings/briefing-surface-actions.ts` (12)
- `src/core/assets/asset-surface-actions.ts` (17; one declared external
  capability, `artifact_create` owned by `artifact_write`)
- `src/core/archive/archive-surface-actions.ts` (14)

`tests/unit/operations/business-nav-surface-parity.test.ts` audits all four
against the real groups and manifest: 29 tests, including a fixture per audit
rule. It fails on a new person action without a capability, a lost approval, a
foreign capability without a declaration, or a write member no action claims.

## 2. Decisions that were open in the backlog

### Assets: expose upload, not "human-only"

The backlog asked for a decision: an `artifact_upload` capability, or keep
uploads human-only. The owner's standard decides it. `asset_upload` accepts
either:

- `filePath` — an absolute file already on the server, resolved to its real
  path and required to be inside `ADCONNECT_UPLOAD_SOURCE_ROOTS` (default: the
  project root and the OS temp directory); or
- `contentBase64` + `fileName` — bytes in, private upload reference out.

Max 20 MB. The service writes `public/uploads/<timestamp>_<random>_<safe-name>`,
creates the artifact with the `_asset` tag through
`createArtifactWithInitialVersion`, logs the feed entry, and removes the file if
the artifact transaction fails. `/api/upload`, `/api/upload/batch` and the
capability all call that one service, so they cannot drift. `asset_upload_image`
returns a `/uploads/...` path for an inline body image.

Assets are **not** a second store: they are user-created artifacts. Favourites
are the `_favorite` tag (persisted; the old toggle was lost on reload),
collections are `Artifact.collectionId` (now shown, filtered and assignable),
and usage is real: Canvas nodes that point at the artifact, KnowledgeLink rows,
and version count.

### Archive: restore acts on the source; the catalog is a projection

`ArchivedItem` was a hand-maintained table nothing wrote to. The UI could flip
a row to `restored` while the artifact/briefing/knowledge/client stayed
archived. Restore now means:

| Type | Archived when | Restores to | Permanent delete from Archive |
|---|---|---|---|
| artifact | `ARCHIVED` | `DRAFT` | yes (versions + artifact) |
| briefing | `archived` | `generated` (read/delivered cleared) | yes |
| knowledge | `ARCHIVED` | `ACTIVE` (archivedAt cleared) | yes |
| client | `archived` | `active` | **no** — use `crm_write.client_delete` |
| lead | `archived` | `new` | **no** — use `crm_write.lead_delete` |

The catalog is reconciled from those five domains (throttled to one pass a
minute, capped at 500 per type) and every list/read hydrates the live source
status, so the page says "source missing" instead of pretending. A catalog-only
row restores honestly as "catalog-only"; a missing source is not called a
restore. The catalog has one row per source (`@@unique([sourceType, sourceId])`)
and records the source status observed at restore in `previousStatus`.

### Activity/Logs: one service, the same dedupe

The routes had their own mapping and the 10-second double-fire dedupe lived only
in `/api/activities`. Both the routes and the capabilities now call
`src/core/activity/activity-service.ts`. Activity write is retry-safe because
the dedupe reuses the same row; a diagnostic log write is not retried.

### Briefings: management, and the real sources

Generate/read/archive/schedule are capabilities. `/api/briefings/sources` used
to return three hardcoded sources with `itemCount: 0`; it now returns the seven
real inputs `generateBriefing` reads, with live counts (ready/running tasks,
projects, active clients, follow-ups due, meetings awaiting summaries, pending
approvals, scheduled-task attention).

## 3. Defects found and fixed on the way

1. **No handler-level auth on the navs' routes.** Every route in this pass was
   proxy-gated only: activities, logs, all eight briefing routes,
   archived-items, archive stats/snapshots/policies, the three upload routes,
   the artifact list/detail routes, and the collections routes. All now call
   `requireRouteAuth` (or `requireRouteAuthWithActor` where the actor is
   needed) in the handler.
2. **Assets favourites were in-memory only.** The star looked real and was lost
   on reload. It is now the `_favorite` tag and survives.
3. **Assets filters and metadata were invented.** Seven fake categories and five
   fake statuses could never match; collections were always `[]`; usage was
   always 0; size was the artifact content length. Now: real task type,
   lifecycle statuses `DRAFT/IN_REVIEW/FINAL/ARCHIVED`, real collections, real
   byte size parsed from the upload line, real Canvas/knowledge references.
4. **The Assets detail had no delete control**, although the page is the
   upload/library surface. Added with the shared `ConfirmDialog`; the same
   artifact delete path, approval-gated for the agent.
5. **Archive could not restore anything real** (see §2). It also filtered by
   fake categories (`clients`, `projects`, `invoices`, …), so every filter
   returned nothing. Fixed to the five real source types.
6. **Archive stats counted every catalog row, including restored ones**, as
   `totalItems`. It now counts archived rows and the size of archived rows.
7. **Briefings sources were fabricated** (three sources, all zero).
8. **`markBriefingRead` in the generator only set `delivered`**, while the route
   set `delivered/readAt/status`. One service now sets all three.
9. **Upload artifacts could be orphaned by a failed artifact write.** The one
   service removes the file when the transaction fails.
10. **The asset service had no MIME-by-extension check**; a `.png` is now
    `image/png` even when the browser sends an empty type, and a declared MIME
    that disagrees with the extension is refused.

## 4. Verification

- **Parity:** capability group parity PASS — 306 contracts, 100 visible, 206
  grouped members, 44 groups, 206 operations, complete; operator grant 281
  declared. `check:operation-manifest` OK.
- **Unit:** 29 surface-parity tests (four real nav contracts + one fixture per
  rule); 16 asset/archive service tests; 18 activity/briefing service tests; the
  two operator-grant suites updated to the 281-tool grant (23 tests). Focused
  run: 87 passed.
- **Full unit suite:** 863 files — 860 passed, 2 skipped, 1 failed; 8,297
  tests — 8,269 passed, 25 skipped, 3 failed. The only failing file is the
  pre-existing provider-dependent embeddings suite (`Embedding provider circuit
  open` in this environment).
- **Live Postgres:** `npx tsx scripts/verify-business-nav-parity.ts` exercises
  activity create/list/stats, log create/list, briefing
  generate/read/mark-read/archive/restore, schedule read/save, asset
  upload/favourite (including the `favorite: true` filter)/archive/restore/
  update/list/delete, archive artifact restore and delete, briefing restore,
  and the client delete refusal + restore. Every row is read back and removed;
  the uploaded file is removed. The full run with real LLM generation passed on
  2026-12-03; a later rerun hit provider variance, so the script now has a
  180 s generation deadline and `PARITY_SKIP_BRIEFING_GENERATE=1`, which proves
  the remaining steps on a fixture. That run exited 0 with 0 residue.
- **Route auth:** the changed routes re-authenticate in the handler; the
  production proxy is no longer the only gate.
- tsc clean, eslint 0 errors on changed source.

**Browser (Chromium, real dev server + real database):** `node scripts/business-nav-browser-check.mjs`
PASS — uploaded an asset, favourited it (the favourite survived the reload and the API filter), deleted it
through the detail dialog; saw an archived artifact in Archive → Resources, restored it, and proved the source
artifact returned to `DRAFT`; recorded and saw an activity and a log; opened Briefings → Schedule and read the
real generation time. No console errors. The run's fixtures were removed and its orphan upload files deleted.
Firefox and WebKit were not run.

## 5. Remaining gaps

Recorded in `docs/DEBT.md` (Track 146) and `docs/DEFERRED-WORK.md`:

- **D-710** — the archive catalog is a throttled projection, not a synchronous
  index: an archive action in another workspace appears on the Archive nav at
  the next list/reconcile (≤60 s), and a source deleted outside Archive leaves
  a catalog row that hydration reports as "source missing" until reconcile.
- **D-711** — deleting an uploaded asset removes the artifact but not the file
  under `public/uploads`; orphan files need a sweep.
- **D-712** — server-path uploads are limited to the configured roots (project
  root + temp); there is no settings UI for `ADCONNECT_UPLOAD_SOURCE_ROOTS`.
- **D-713** — Assets can assign an existing collection, but collection
  create/rename/delete remains API-only (Client Assets has the tree; the Assets
  nav does not).
- **DEF-251** — archive snapshot and policy writes are not capabilities because
  the Archive page only reads them; expose them if the owner wants authoring.
- **DEF-252** — the archive list writes on a read (reconcile). At scale, move
  the reconcile to a bounded background job and keep the read pure.
- **DEF-253** — asset upload has no malware/content scanner; MIME is
  extension-derived and the 20 MB bound is the only content limit.

## 6. Closure

All items in §5 were implemented on 2026-12-03 in the follow-up pass recorded in
`docs/reports/business-nav-gap-closure-2026-12-03.md`: write-through archive catalog with lazy correction and
bounded repair, upload file cleanup plus an orphan inventory/sweep, persisted upload roots and scan mode with a
Settings UI, collection create in the Assets toolbar, measured snapshot create/delete and policy editing, a
background reconcile cadence, and server-side content scanning on every upload path. Residual limits are
D-714–D-717 and DEF-254/DEF-255.
