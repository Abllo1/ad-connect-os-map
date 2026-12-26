# CRM client delete capability (R2.2)

**Source:** clip `IhSMELICsNrV`, requirement **R2.2** — "Delete a client: single delete, bulk
select and bulk delete."
**Task:** `.work/tasks/T01-client-delete.md`
**Date:** 2026-12-02

## What changed

`crm_write` now has a real `client_delete` action. It is the reviewed manifest operation
`client_delete`, not a new parallel tool:

| Surface | Value |
|---|---|
| Capability group | `crm_write` member `client_delete` / "Delete clients" |
| Manifest operation | `client_delete` (`classification: manifest-backed`, `domain: crm`) |
| Effect / risk | write / **high** |
| Permissions | `write:clients` |
| Approval | `approval.required: true` (durable human approval) |
| Verification | read-back: every requested id must be absent |
| Execution | `domain-service` → `deleteClients` in `crm-operation-service` |
| Old name | `client_delete` is granted and stays callable for one release |

The executor accepts either shape, or both together:

```json
{ "action": "client_delete", "params": { "id": "cl_..." } }
{ "action": "client_delete", "params": { "ids": ["cl_...", "cl_..."] } }
```

Ids are trimmed, de-duplicated and validated. A mixed batch reports `notFound` and `failed`
alongside `deletedIds`; a request that deletes nothing fails with the reason instead of
reporting a vacuous success.

## One delete implementation

`src/lib/bulk/client-bulk.ts` is now the only client bulk loop. It owns the
delete/archive/restore action table and calls the canonical `runBulkOperation`, so each
deleted client produces the existing `client_deleted` feed entry and one
`resource:deleted` lifecycle event. The HTTP route (`POST /api/clients/bulk`) and the agent
executor both call it; neither has its own delete loop.

## Files

- `src/lib/bulk/client-bulk.ts` — shared client bulk actions (new).
- `src/app/api/clients/bulk/route.ts` — delegates to the shared module; same request and
  response contract, same 400/500 behaviour.
- `src/core/operations/crm-operation-catalog.ts` — `client_delete` definition.
- `src/core/operations/crm-operation-service.ts` — `deleteClients` executor.
- `src/core/operations/crm-verification.ts` — `ClientDeleteVerificationStrategy`.
- `src/core/operations/operation-manifest.json` — reviewed entry + activation.
- `src/core/governor/capability-groups.ts` — `crm_write` member.
- `.os/agents/operator.md` — operator grant.
- `tests/unit/operations/client-delete.test.ts` — new suite (14 tests).
- Updated exact-grant lists in `tests/unit/runtime/agent-definition-loader.test.ts`,
  `tests/unit/security/conversational-agent-permissions.test.ts`, and the CRM catalog
  count/sets in `tests/unit/operations/crm-operation-catalog.test.ts`.

## Verification

- `npx tsc --noEmit` — clean.
- `npx vitest run tests/unit/operations tests/unit/governor tests/unit/runtime/agent-definition-loader.test.ts tests/unit/security/conversational-agent-permissions.test.ts`
  — **63 files / 511 tests passed**, including the new client-delete suite.
- `npm run check:capability-groups` — **PASS**, 236 contracts / 34 groups / 146 operations;
  no gate loosened.
- `npm run check:operation-manifest` — **OK**, manifest valid; `client_delete` reported as
  `manifest-backed, enabled=true, domain=crm`.
- Live policy table (`npx tsx scripts/capability-table.ts --workspace business --nav crm`)
  reports `crm_write.client_delete` as **approval / yes**.
- Live database check against the dev Postgres through the real executor: one single delete
  and one bulk delete each returned `deleted: 1`; two `client_deleted` feed entries were
  written; both rows were gone (`remaining: 0`); an unknown id failed with
  `Client '<id>' not found`. The two fixture clients and the probe script were removed.
- ESLint on every changed/added file — 0 errors.

### Repository-level note (pre-existing, not caused by this task)

`npm run lint` (eslint with no path) currently exits 1 on the working tree because
`eslint.config.mjs` does not ignore gitignored scratch directories (`.tmp/`, `.work/`,
`.fast/`, `data/`, `vendor/`, `.laya-venv/`) and because
`tests/unit/voice/pcm-stream-player.test.ts` already has one
`@typescript-eslint/no-this-alias` error at HEAD. `npx eslint src` and the touched test
directories are 0 errors. This is recorded in `.work/HANDOFF.md` for the parity pass, not
fixed here (out of T01 scope).

## Not in scope

- Agent archive/restore (`POST /api/clients/bulk` supports them; R2.2 asks for delete).
- Any UI change.
- Project/task delete (D-687, outside this run).
- Campaigns (deferred by the user's decision).
