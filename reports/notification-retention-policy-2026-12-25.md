# Notification retention and cleanup policy — DEF-274 / D-744

**Date:** 2026-12-25  
**Status:** Implemented, unit-covered and live-proved  
**Related:** `docs/DEFERRED-WORK.md` DEF-274; `docs/DEBT.md` D-744 and D-769;
`docs/reports/lifeos-notification-residuals-2026-12-24.md`;
`docs/reports/dashboard-workspace-parity-2026-12-05.md` §5.

## 1. Disposition of the existing implementation

Commit `86ac4c75` (D-769) already delivered the canonical owner
`src/core/notifications/retention.ts`, a daily boot-step-13 timer, the
`notification_retention_run` capability with independent read-back verification,
and a live proof (`scripts/verify-notification-residuals.ts`). Evidence established
that it satisfied the **age policy**, **schedule**, **protected hold/digest/parent
decisions** and **unread-never-by-age** conditions, but only part of DEF-274:

- no row cap, so an inbox whose rows are never marked read could still accumulate
  the 626-unread pattern that caused the one-off clear in D-744;
- no explicit predicate protecting notifications that back an open Human Attention
  item (the schema has no FK from `Notification` to `AttentionRequest`);
- no read-before-unread selection order to test;
- the log line reported counts but not the policy used.

Per `docs/architecture-quality-and-disposition-policy.md`, the missing pieces were
added **to the canonical service**, with no second retention system.

## 2. Policy (documented defaults)

| Bound | Default | Env override | `0` |
|---|---|---|---|
| Terminal `NotificationDecision` age | 180 days | `ADCONNECT_NOTIFICATION_DECISION_RETENTION_DAYS` | disables decision pruning |
| Read `Notification` age | 365 days | `ADCONNECT_NOTIFICATION_INBOX_RETENTION_DAYS` | disables age pruning |
| Inbox row cap | 500 rows | `ADCONNECT_NOTIFICATION_INBOX_MAX_ROWS` | disables cap pruning |

Options `decisionRetentionDays`, `inboxRetentionDays` and `maxInboxRows` on
`runNotificationRetention()` and `notification_retention_run` take precedence over
env. The daily timer (`ADCONNECT_NOTIFICATION_RETENTION_AUTO=0` disables it,
60 s first delay, 24 h cadence) and the callable operation share the same pass.

Inbox selection order is deterministic:

1. age-expired read rows (`read: true`, `createdAt < inboxCutoff`);
2. oldest read rows (`createdAt asc, id asc`) until the cap is satisfied;
3. only once eligible read rows are exhausted, oldest unread rows.

Protected rows are excluded from **both** the inbox and decision queries:

- attention sources `human-attention`, `attention`, `governance-approval`;
- `entityType: 'AttentionRequest'` with an `entityId` of any `pending` AttentionRequest;
- any row sharing the `entityType`/`entityId` of a `pending` AttentionRequest;
- the existing open holds, pending digests and decisions still referenced as a
  `parentDecisionId`.

Every OR branch carries explicit `not: null` guards on nullable fields so SQL
three-valued logic cannot silently spare ordinary rows; `NotificationDecision.source`
is non-nullable and uses a table-appropriate clause. Deleting a `Notification`
nulls `NotificationDecision.notificationId` (FK `ON DELETE SET NULL`), preserving
the audit decision.

Each pass logs one structured line with `decisionRetentionDays`,
`inboxRetentionDays`, `maxInboxRows`, both cutoffs, `policyVersion`, `policyHash`,
per-stage delete counts, `protectedAttentionRetained` and `retainedParents`, and
emits `notification.retention.pruned` on the `notifications` OS ledger stream when
rows were removed.

## 3. Verification

| Check | Result |
|---|---|
| `npx tsc --noEmit` | clean |
| `npx eslint` on changed paths | clean |
| `npx vitest run tests/unit/notifications` | 11 files / 89 tests passed (query-shape suite + in-memory behavioural ordering/protection suite) |
| `npx vitest run tests/unit/api tests/unit/operations tests/unit/governor` | 162 files / 1,201 tests passed |
| `npm run check:capability-groups` | PASS |
| `npm run check:operation-manifest` | OK |
| `npx tsx scripts/verify-notification-retention.ts` | **PASS 4 checks**, cleanup residue 0: age window + protected attention rows + unread survival; canonical read-back `verified`; cap read-before-unread with real-data preservation; idempotent second run |
| `npx tsx scripts/verify-notification-residuals.ts` | **PASS 4 checks** (D-769 FK/retention, DEF-293 overrides, DEF-294 candidate gate) |

No UI change was needed; the policy is stated in the canonical service docs and
the Dashboard surface action `notifications.retention-run`. No servers or paid
services were used.
