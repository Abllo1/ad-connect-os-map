# Business nav gap closure — archive truth, upload lifecycle, settings and scanning (2026-12-03)

**Scope.** The four residual defects (D-710–D-713) and three deferrals (DEF-251–DEF-253) recorded at the end of
`docs/reports/business-nav-parity-2026-12-03.md`. The standard is still: every person action has an assistant
capability with the same effect and gate, and every claim in `/docs` must match what the code does.

**Outcome.** All seven items are implemented. Four new residual limits are recorded (D-714–D-717) and two
security items are deferred with explicit preconditions (DEF-254, DEF-255). Verification is unit, static,
capability, live-database/API and browser (Chromium, Firefox and WebKit).

---

## 1. D-710 — the archive catalog is no longer a throttled projection

The previous catalog reconciled at most once a minute on a list read. Three layers now replace that:

1. **Write-through.** Every archive/restore/delete in the five domains already emitted `resource:*` lifecycle
   events. `src/core/archive/archive-catalog-sync.ts` subscribes at boot (boot step 10), immediately upserts the
   catalog row for an archived source, marks restored rows restored, and **removes** the row when the source is
   deleted. A deleted source is not left as a "deleted" graveyard row.
2. **Lazy correction.** `hydrate()` compares the rows it is about to render with the live source. A source
   restored outside Archive is corrected on the read that sees it, so the page cannot show a stale
   "archived" claim.
3. **Bounded repair.** The repair sweep pages the archived sources **oldest-first** with a
   `(updatedAt, id)` cursor. The old `take(limit)` always re-read the newest rows, so rows past the first page
   were never indexed. A run stops at a time budget (2.5 s cadence / 5 s HTTP) and a page cap; the rest completes
   on the next run. `force` starts a new pass.
4. **Read-pure list.** `GET /api/archived-items` no longer writes on every read. A fresh catalog does one short
   warm-up (800 ms, 10 pages), and `archive_reconcile`/`POST /api/archive/reconcile` expose the same service.
5. **Truthful health.** `archiveStats` adds a live comparison (`catalogArchived`, `liveArchived`, `drift`,
   `inSync`, `verified`) and a durable last-repair record. The repair state is written to
   `.os/config/archive-catalog-state.json` so a request bundle and the boot bundle see the same timestamp.
   The Archive Overview's old hardcoded "All systems healthy / Integrity check: passed / Last verification:
   today" was replaced with that live comparison and a **Reconcile now** action.

**Measured live:** creating an artifact, setting `ARCHIVED`, and calling `GET /api/archived-items?search=…`
returned the row immediately with `sourceStatus: ARCHIVED`; restoring it through Archive returned the source to
`DRAFT`. The reconcile pass reported `indexed: 1, completed: true, pages: 40` on the first boot and
`drift: 0, inSync: true` on the next stats read.

---

## 2. D-711 — uploaded bytes follow the artifact

**On delete.** `deleteArtifactRecord` and Archive's artifact delete call `removeUploadIfUnreferenced`. The file is
removed only after the database transaction and only when no content record still names the path. The live check
deleted a just-uploaded artifact and the file was gone (`file exists after delete: False`).

**Existing orphans.** `src/core/assets/upload-inventory.ts` scans every content-bearing record that can carry an
upload URL: artifacts, artifact versions, knowledge items and revisions, briefings, vault items, entity notes,
client/project/task/lead/contact notes, messages, session messages and Canvas JSON. It lists top-level
`public/uploads` files only (VideoHub owns its subdirectories), ignores files younger than the grace period, and
repeats the reference scan immediately before deleting.

- `upload_orphan_list` (read) is the dry run.
- `upload_orphan_sweep` (high risk, durable approval) deletes.
- `POST /api/uploads/sweep` is the page adapter; System → Storage → Cleanup runs the scan and shows candidates,
  sizes and the real total. The old "temp files are cleaned automatically" copy was replaced with what is
  actually true.

**Measured live:** the dry run found 32 unreferenced files (3.8 MB) and none of the files referenced by an
artifact, version or note. The probe across every text/JSON column in the database found no reference for the
sampled candidates, so the scan's "orphan" verdict was not hiding a reference.

**Residual:** JSON blobs outside Canvas are not exhaustively searched (D-715); deletion is approval-gated,
dry-run by default and has a seven-day grace period.

---

## 3. D-712 — upload roots and scan mode are settings, not environment-only

- `.os/config/uploads.json` stores `sourceRoots` and `scanMode`; `ADCONNECT_UPLOAD_SOURCE_ROOTS` remains the
  deployment baseline. The effective set is the baseline (or the built-in project-root/temp defaults when no
  baseline is set) plus saved roots.
- Validation refuses relative paths, missing paths, non-directories, filesystem roots and more than 20 roots; a
  saved root is stored as its real path. The change is feed-logged (`upload_settings_updated`).
- System → Configuration → **Uploads** is the person surface: add/remove roots, see the deployment roots and the
  effective roots, choose Strict / Warn / Off. `upload_settings_get` and `upload_settings_update` are the
  assistant surface with read-back verification.

**Measured live:** a temp directory saved and appeared in `effectiveRoots`, `scanMode: warn` was stored, and
both reset to `[]`/`strict`. A relative root returned 400 with `Invalid upload root: relative`.

**Residual:** any authenticated operator can widen the read boundary; there is no second factor/security-admin
role (D-717).

---

## 4. D-713 — collections are created where they are assigned

`createCollection` is the one service behind the Assets toolbar's **Collection** dialog, `POST /api/collections`
and `asset_collection_create`. It refuses a duplicate name under the same parent and logs/emits the create. The
dialog closes, the new row appears in the collection filter, and the filter selects it immediately.

**Measured live:** create 201, duplicate 400, delete 200; browser Chromium/Firefox/WebKit all created a
collection from the toolbar.

---

## 5. DEF-251 — snapshot and policy writes

- `archive_snapshot_create` measures **live** project/client/task/document counts and lifetime paid-invoice
  revenue. Client-supplied counts are ignored; the route only names the snapshot.
- `archive_snapshot_delete` is high risk and approval-gated.
- `archive_policy_update` updates only the supplied fields; legal hold/auto-archive/notifications are boolean,
  durations must be non-empty strings.
- Policies are seeded on first read (eight resources: Clients, Projects, Tasks, Financial Records, Reports,
  Documents, Packages, Audit Logs) so the Retention tab and the capability are usable. The rows are editable;
  there is intentionally no "delete policy" person action.
- Archive → Snapshots has a New snapshot form and a Delete confirmation; Archive → Retention has an inline editor
  with Save/Cancel. Both were exercised in all three browsers.

**Measured live:** snapshot 201 with `projectCount 2, clientCount 2, taskCount 6, documentCount 21`; delete 200;
policy `keepFor` changed to `9 years (live)` and restored to `7 years`.

---

## 6. DEF-252 and DEF-253 — background repair and content scanning

**Background repair** is the write-through plus cadence described in §1: first run 5 s after boot, then every
10 minutes, 2.5 s/40 pages per run, oldest-first cursor, `ADCONNECT_ARCHIVE_CADENCE_AUTO=0` disables it. It never
touches a source record; it only repairs catalog rows. **Residual:** the cursor is in memory (D-714).

**Content scanning** runs on every upload path (`uploadAssetFromBytes`, `uploadAssetImageFromBytes`, and therefore
`/api/upload`, `/api/upload/batch`, `/api/upload/image`, `asset_upload`, `asset_upload_image`):

| Check | Result |
|---|---|
| MZ / ELF / Mach-O / machine-code signature | blocked |
| Active extension (`.exe`, `.bat`, `.ps1`, `.js`, `.html`, `.php`, …) | blocked |
| HTML/PHP markup regardless of extension | blocked |
| Extension/content mismatch (image, PDF, Office ZIP) | blocked |
| SVG `<script>`, `foreignObject`, inline event, `javascript:`, `<!ENTITY>` | blocked |
| Clean PNG/JPEG/GIF/WEBP/PDF/text/Markdown/JSON/CSV/Office | allowed |
| Optional ClamAV INSTREAM (`ADCONNECT_CLAMAV_HOST`) | FOUND blocked; outage warning or blocked when required |

Modes: **strict** (default) refuses, **warn** records and allows, **off** skips. The artifact's `executionLog`
stores the verdict; the response returns `scan`. A blocked upload writes no artifact and no file.

**Measured live:** an MZ payload named `evil.png` returned 400 (`Upload rejected by content scan: … executable …
mismatch`) and the browser showed the same refusal; a valid 69-byte PNG returned 200 with
`verdict: clean, detectedMime: image/png`. The live orphan scan also proved the inventory read path.
**Residual:** live clamd/signatures are unverified (D-716); uploads still share the app origin (DEF-254).

---

## 7. Verification

**Static.** `npx tsc --noEmit` clean; ESLint 0 errors on every changed source tree.

**Capability and manifest.** `npm run check:capability-groups` PASS — **318 contracts / 102 visible / 216 grouped
members / 46 groups / 216 operations**, operator grant **293**, complete registry. `npm run check:operation-manifest`
OK with **732 classified / 566 exposed** routes. New operations: `asset_collection_list`, `asset_collection_create`,
`archive_snapshot_create`, `archive_snapshot_delete`, `archive_policy_update`, `archive_reconcile`,
`upload_settings_get`, `upload_settings_update`, `upload_orphan_list`, `upload_orphan_sweep`.

**Unit.** Focused asset/archive/scan/settings/inventory/parity/grant suites: **9 files / 105 tests**, then after
the final changes **6 files / 53 tests** plus the parity suite, all green. Full unit suite:
**865 files — 862 passed, 2 skipped, 1 failed; 8,311 tests — 8,283 passed, 25 skipped, 3 failed.** The only
failing file is the pre-existing provider-dependent `src/lib/semantic/embeddings.test.ts` (circuit open in this
environment), unchanged from before this pass.

**Live API (real dev server + Postgres).**

- invalid MZ upload → 400 content scan; valid PNG → 200 clean; artifact delete removed the file;
- collection create 201 / duplicate 400 / delete 200;
- snapshot create 201 with measured counts / delete 200;
- policy update 200 / restored 200; eight policies seeded;
- archive write-through: archive → immediate catalog row (`sourceStatus: ARCHIVED`) → restore → source DRAFT;
- `GET /api/settings/uploads`, invalid root 400, save/reset 200;
- `POST /api/uploads/sweep` dry run returned 32 candidates / 3.8 MB and did not delete;
- `POST /api/archive/reconcile` completed a pass.

**Browser.** `node scripts/business-nav-gap-browser-check.mjs --browser=chromium|firefox|webkit` — **PASS in all
three**: collection dialog, executable upload refusal, snapshot create/delete, retention edit/save, live health +
Reconcile now, uploads scan-mode save, orphan scan. No unexpected console errors. Fixtures and uploaded bytes were
removed; 25 feed rows from the browser fixtures were deleted; the eight retention policies remain seeded.

**Not verified.** A live ClamAV daemon and signature refresh; a genuinely hostile file beyond signature/active
markup checks; the upload origin/CSP decision; multi-process repair cursor coordination; a human listening test is
unrelated to this pass. The dev server still wedges under memory pressure (D-683) and had to be restarted during
verification; that is pre-existing, not introduced here.

---

## 8. Files that changed

**New**
- `src/core/archive/archive-catalog-sync.ts` — event write-through + cadence.
- `src/core/archive/archive-catalog-state.ts` — durable last-repair state.
- `src/core/assets/upload-settings.ts` — persisted roots/scan mode + validation.
- `src/core/assets/upload-scan.ts` — signature/active-content/mismatch/SVG/ClamAV scanner.
- `src/core/assets/upload-inventory.ts` — reference scan, orphan list/delete, per-delete cleanup.
- `src/core/assets/upload-file-types.ts` — one extension → MIME vocabulary.
- `src/core/operations/upload-operation-catalog.ts` — four upload/settings operations.
- `src/app/api/settings/uploads/route.ts`, `src/app/api/uploads/sweep/route.ts`,
  `src/app/api/archive/reconcile/route.ts`.
- `src/v2/workspaces/business/agency/assets/CreateCollectionDialog.tsx`,
  `src/v2/workspaces/system/views/UploadsConfigTab.tsx`.
- `tests/unit/assets/upload-scan.test.ts`, `tests/unit/assets/upload-settings.test.ts`,
  `tests/unit/assets/upload-inventory.test.ts`.
- `scripts/business-nav-gap-browser-check.mjs`.

**Changed**
- `src/core/archive/archive-service.ts` — write-through, lazy hydration, paged repair, health, snapshot/policy
  writes, default policy seed, upload cleanup on source delete.
- `src/core/assets/asset-service.ts` — scan integration, collection create, async effective roots.
- `src/lib/artifacts/artifact-write.ts` — upload cleanup after artifact delete.
- `src/core/briefings/briefing-service.ts` — archive/restore lifecycle events (the catalog listener needs them).
- `src/core/boot/boot-layer.ts` — boot step 10.
- `src/core/operations/{archive,asset}-operation-catalog.ts`, `manifest-loader.ts`,
  `operation-manifest.json`, `business-operation-verification.ts`; `capability-groups.ts`; `.os/agents/operator.md`.
- `src/app/api/{archive-snapshots,archive-policies,collections,upload,upload/image}` routes.
- `src/v2/workspaces/business/agency/{views/AssetsView,assets/views,archive/ArchiveSnapshotsTab,
  archive/ArchiveRetentionTab,archive/ArchiveOverviewTab}.tsx`.
- `src/v2/workspaces/system/views/{ConfigurationView,StorageView}.tsx`.
- `src/core/assets/asset-surface-actions.ts`, `src/core/archive/archive-surface-actions.ts`.
- `tests/unit/{assets,archive}` fixtures and the two operator-grant suites.
- `docs/DEBT.md`, `docs/DEFERRED-WORK.md`, `AGENTS.md`.

---

## 9. Residual register

- **D-714** — repair cursor is process-local; a restart restarts the oldest-first sweep. Correct, some rework.
- **D-715** — orphan scan does not walk every arbitrary JSON blob; dry-run/approval/grace are the mitigation.
- **D-716** — ClamAV integration is code-complete but unverified against a running daemon; no signature updater.
- **D-717** — widening upload roots is authenticated but not separately re-authenticated.
- **DEF-254** — untrusted uploads still share the app origin; CSP/attachment headers not decided.
- **DEF-255** — ClamAV signature lifecycle/health probe is future work.

All are recorded in the canonical registers; none is silently accepted.
