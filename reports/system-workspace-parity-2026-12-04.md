# System workspace parity — 2026-12-04

**Scope:** the 10 mounted System navs (`src/v2/workspaces/system/manifest.ts`):
Overview, Configuration, Storage, Backup & Recovery, Environment, Networking,
Updates, Audit, Archive, Activity.

**Checklist:** every person action enumerated (57), the System route family
proven authenticated in-handler, every action covered by a governed capability,
presentation, or an explicit human-only policy, the six uncovered reads and two
uncovered controls built with live read-back, four truthfulness defects fixed,
two duplicate surfaces consolidated, live-database proof, and browser
acceptance in Chromium, Firefox and WebKit.

---

## 1. What was actually wrong

The System workspace was mounted and looked complete, but it had **no assistant
surface at all**: `/api/system` is classified `internal` in
`route-capability-policy.ts`, and no `system_*` capability group existed. The
person could see storage, backups, environment, networking, updates and audits;
the assistant could not. Reading the routes to build that surface exposed four
defects the pages were hiding:

### 1.1 The Networking page reported headers the app does not send

`/api/system/networking` returned a hand-copied `SecurityHeaders` object. Its CSP
said `… connect-src 'self'` while `next.config.ts` actually sends
`… connect-src 'self'; frame-src 'self' http://127.0.0.1:* http://localhost:*`.
A control room page was describing a configuration it could not see.

**Fix:** `src/core/system/security-headers.ts` is the one contract;
`next.config.ts` builds `headers()` from `NEXT_HEADER_RULES` and the route reads
`SECURITY_HEADER_VALUES`. `tests/unit/system/security-headers.test.ts` loads the
real next.config and asserts equality, so drift fails a test.

### 1.2 The Audit posture hardcoded three greens

`securityPosture` returned `securityHeaders: true`, `rateLimiting: true` and
`secretsProtected: true` without checking anything, and the page rendered them
as "configured". **Fix:** the posture now carries only checkable facts —
`corsConfigured` (set and not `*`), `securityHeaders` (true by construction and
covered by the equality test), `webhookSignatureValidation` (secret present),
`rateLimiting` (provider resolved), `authEnabled`, and `secretsHidden` (the
environment read returns names and flags; a live check asserts no value field).

### 1.3 Run audit had no control

The Audit page said `Run an audit via POST /api/audit/run` — a person had to
open a terminal to use their own product, and there was no capability either.
**Fix:** the Audit Log header has an audit-type selector and a **Run audit**
button; `/api/audit/run` and `system_audit_run` share `runSystemAudit`, which
stores the row and reads it back before reporting success.

### 1.4 The backup control has never worked

Three independent faults in one path:

1. `DATABASE_URL` carries Prisma's `?schema=public`, and `pg_dump` rejects it:
   `invalid URI query parameter: "schema"`. Every dump failed.
2. The command was a shell pipeline `pg_dump … | gzip > file`, so it needed a
   POSIX shell **and** a separate `gzip`; on Windows it cannot run at all.
3. Opening or listing backups ran retention cleanup, so a **read deleted files**
   — and an assistant read would have done the same.

**Fix:** `runDatabaseBackup` strips only Prisma-only parameters
(`schema`, `connection_limit`, `pool_timeout`, `pgbouncer`,
`statement_cache_size`, `socket_timeout`), spawns `pg_dump` and pipes it through
Node's `zlib` gzip, honours `PG_DUMP_PATH`, and reports a clear message when the
client tools are missing. The list is pure; retention runs after each backup and
the page says **After each backup** and shows how many files are overdue.

### 1.5 Smaller findings, fixed

- `PATCH /api/system/queue` had **zero** callers and wrote `BackgroundJob`
  directly, bypassing `src/lib/queue/engine.ts` and the governed
  `runtime_queue_retry`. Deleted; route manifest 744 → 742 handlers.
- The webhook secret editor PUT a bare object: no revision, so a concurrent edit
  was silently overwritten (D-735), and it replaced the whole file with
  `{secret, updatedAt}`. It now reads the file, merges, sends
  `expectedRevision`, and turns a 409 into a visible "nothing was saved".
- System → Activity's Logs tab read the in-memory `logger.getRecentErrors` ring
  while Business → Logs read `DiagnosticEventRecord`, so the two pages disagreed
  about what a log is.
- System → Archive re-implemented a read-only four-section subset of the archive
  catalog that Business already owns with seven tabs.

---

## 2. The surface contract

`src/core/system/system-surface-actions.ts` — **57 actions**, audited to zero
findings by `tests/unit/operations/system-surface-parity.test.ts`.

| Nav | Actions | Covered | Presentation | Human-only |
|---|---:|---:|---:|---:|
| Overview | 7 | 5 | 2 | 0 |
| Configuration | 7 | 4 | 1 | 2 |
| Storage | 8 | 5 | 3 | 0 |
| Backup & Recovery | 6 | 4 | 1 | 1 |
| Environment | 6 | 5 | 1 | 0 |
| Networking | 6 | 4 | 1 | 1 |
| Updates | 4 | 2 | 0 | 2 |
| Audit | 5 | 4 | 1 | 0 |
| Archive | 5 | 4 | 1 | 0 |
| Activity | 3 | 2 | 1 | 0 |
| **Total** | **57** | **39** | **12** | **6** |

Human-only actions carry a policy id and a forbidden-capability pattern the
audit checks against the live registry and manifest:

| Policy | Actions |
|---|---|
| `provider-config-human-only` | read/write the AI & Models configuration |
| `webhook-secret-human-only` | rotate the webhook signing secret |
| `backup-restore-human-only` | run a database restore |
| `deployment-human-only` | apply updates, roll back the application |

The `system_write` group has exactly two members and both are claimed by an
action, so a new write cannot ship unaccounted for.

---

## 3. Capabilities built

| Capability | Group | Risk | Gate |
|---|---|---|---|
| `system_storage_status` | `system_read` | low | read |
| `system_backup_list` | `system_read` | low | read, pure |
| `system_environment_status` | `system_read` | low | read, no values |
| `system_network_status` | `system_read` | low | read, shared contract |
| `system_updates_status` | `system_read` | low | read |
| `system_audit_list` | `system_read` | low | read |
| `system_backup_create` | `system_write` | medium | read-back: file listed with a size |
| `system_audit_run` | `system_write` | medium | read-back: completed `Audit` row |

One owner per surface: `src/core/system/system-status-service.ts`. Every
`/api/system/*` route is now a thin wrapper over the same function the
capability calls, so the page and the assistant cannot drift.

Wiring: `manifest-loader.ts` binding, 8 `operation-manifest.json` entries,
`capability-groups.ts`, the operator grant (500 declared), the `system`
capability family, and `system_read` in the always-on discovery floor.
`system_backup_create` and `system_audit_run` are **not** in the floor.

---

## 4. Consolidation

**Archive.** The seven Business archive tabs moved to
`src/v2/archive/workspace/` and became `ArchiveWorkspace`. Business, Personal
(which already mounted Business's view) and System now mount the same
implementation; System gained restore/delete/snapshot/retention, which its copy
never had. One implementation, three mounts.

**Activity.** System mounts the shared `ActivityView` + `LogsView` exactly as
Business does, so both read `DiagnosticEventRecord` through `/api/logs`.

**Operating System** originally kept its own archive page (restore/delete over
the same catalog) because it had been verified in the OS pass the previous day;
recorded as **D-739**. That duplicate was removed on 2026-12-25 (T06):
`src/v2/workspaces/os/views/ArchiveView.tsx` now mounts `ArchiveWorkspace`, and
`src/v2/workspaces/os/archive/` is deleted. All four workspaces now share one
archive implementation, with list, source detail, restore and delete verified in
Chromium, Firefox and WebKit by
`scripts/os-archive-consolidation-browser-check.mjs`; **D-739 is closed**.

---

## 5. Verification

| Check | Result |
|---|---|
| `npx tsc --noEmit` | clean |
| `npx eslint <changed files>` | 0 errors, 11 warnings (pre-existing patterns in the files touched) |
| `tests/unit/operations system-surface-parity` | 4/4 |
| `tests/unit/security/system-route-auth` | 1/1 (27 handlers, 401/403) |
| `tests/unit/system/security-headers` | 4/4 (real next.config equality) |
| `tests/unit/system/system-ui-contracts` | 5/5 |
| `tests/unit/api/system-backup-retention` | 3/3 (read pure, write prunes) |
| Focused suites (operations+config+archive) | 54 files / 390 tests |
| `npm run check:capability-groups` | PASS — 525 contracts, 148 visible, 377 grouped, 90 groups, 377 operations, grant 500 |
| `npm run check:operation-manifest` | OK — 362 operations, route manifest 742 classified / 566 exposed |
| `scripts/verify-system-capabilities.ts --with-backup` | **23/23** |
| Browser check (Chromium, Firefox, WebKit) | **10/10 surfaces in each**, zero console errors |
| Full unit suite | **not run** (see §7) |

### Live proof detail

`npx tsx scripts/verify-system-capabilities.ts --with-backup` against the real
database: 165 tables / 16,503 rows, 25 environment variables (10 configured, no
values), 8 installed versions, 100 applied migrations, a real audit run with a
verified completed row, and a real 1.86 MB gzip backup whose file was listed
back with its size.

`PG_DUMP_PATH` pointed at a shim that runs `pg_dump` inside the
`ad-connect-postgres` container: **this host has no PostgreSQL client tools on
PATH**, so the product path was exercised with the container's client rather
than a host binary. `BACKUP_ENABLED=false` in `.env`, so the proof set it to
`true` for the run. Both are environment facts, not code paths (D-740).

Cleanup: the proof removed its audit rows and its backup files; the database is
back to 0 audits, the backup directory to 0 files.

---

## 6. Numeric summary

| Metric | Before | After |
|---|---:|---:|
| Registry contracts | 515 | **525** |
| Capability groups | 88 | **90** |
| Grouped operations | 369 | **377** |
| Operator grant | 490 | **500** |
| Operation manifest | 354 | **362** |
| Route manifest | 744 classified / 566 exposed | **742 / 566** |
| System surface actions | 0 declared | **57 (39 covered)** |

---

## 7. What was not verified

- **Full unit suite.** Not run after the changes; the focused suites cover the
  touched areas (operations, config, archive, security, system API and views).
  Running the whole suite on this host needs a quiet tree.
- **A real host `pg_dump`.** No client tools on this Windows host; the live
  proof used the PostgreSQL 15 container's binary. Production needs
  `pg_dump` on PATH or `PG_DUMP_PATH` set (D-740).
- **Backup restore.** Human-only by policy and CLI-only; not exercised.
- **Mobile widths.** The browser check ran at 1600×1000 only.
- **A full audit's cost.** The capability spends model tokens to generate
  recommendations; the proof ran one `performance` audit and the browser checks
  ran `full` audits (all removed). There is no per-run token cap (D-741).

## 8. Residuals

Recorded in `docs/DEBT.md` (D-739 closed 2026-12-25 by T06; D-740–D-742) and
`docs/DEFERRED-WORK.md` (DEF-271–DEF-273). Evidence and dispositions:
`docs/audits/system-workspace-parity-2026-12-04.md`.
