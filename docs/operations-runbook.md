# Operations runbook and scheduling plan (draft)

Status: **draft for review**. Last verified locally on 2026-12-07 with Python 3.13.14,
PostgreSQL 16 in Docker, and the committed repository state at `5132ec5`.
This document describes how to operate the existing scripts. It does not add a new
service or change any SQL behaviour. Where a decision is still open, it is marked
as a gate rather than assumed.

## 1. Local verification baseline

Before drafting this runbook, the end-to-end acceptance script was run locally:

```bash
python scripts/verify_e2e.py \
  --admin-dsn postgresql://postgres:postgres@127.0.0.1:5432/postgres \
  --db ml_e2e
```

Result: **11/11 checks passed** on a freshly created database (schema order,
fixture, then the real Blum, Laminex and Antaro imports; 235 materials total).
The checks cover exact search for Antaro part numbers, facets, list/detail
round-trip, Antaro completeness (83/83) with zero price rows, JSONL/CSV/JSON
exports with consistent counts and a schema-valid JSON envelope, and the `/ui`
shell.

Use this as the release gate whenever schema, mapping, importer or API code
changes. It deliberately creates and drops its own database, so it is an
on-demand operator command, not a CI step.

## 2. Invariants the operator must preserve

These are properties of the design, not preferences:

1. **No public create API.** New materials are filed as `material_create_request`
   rows from the UI, approved by a second actor, then materialised by
   `--apply-creates`. Do not add a direct `POST /v1/materials`.
2. **Dry-run is the default.** `apply_change_requests.py` does not write unless
   `--apply`, `--apply-creates` or `--verify ... --resolve` is given explicitly.
   `prune_change_requests.py` does not delete unless `--apply` is given.
3. **No automatic retry.** A 4xx is `failed`; a 5xx, timeout or connection error
   is `failed` with `error = uncertain_outcome`. The executor never sends a
   second PATCH for the same request. A human decides after verification.
4. **Five-minute lease with `SKIP LOCKED`.** Overlapping workers are safe: they
   take disjoint batches and a stale claim becomes claimable after five minutes.
5. **The watermark is the import guard.** Every 2xx advances
   `material_writeback_state`, including `applied_unverified` cases. Retention
   must never delete the watermark or `material_event`.
6. **Only terminal rows are pruned.** `applied` and `rejected` change-request and
   create-request rows older than the retention window are removable. `pending`,
   `approved` and `failed` rows are actionable and must stay.
7. **Secrets never enter reports or logs.** `ML_JF_TOKEN` is redacted in plans
   and is not written to `--json` output.

## 3. Prerequisites

### 3.1 Runtime

- Python 3.11+ with `api/requirements.txt` and `ingest/requirements.txt` installed.
  A virtual environment at the repository root is sufficient.
- PostgreSQL 16. The worker needs the normal write-back role: read the snapshot
  workspace header, call the write-back SQL functions, and read/write the request
  and material tables. Use a dedicated DB role, not a human superuser.
- NTP/time synchronisation on the host. Leases, watermarks and the 90-day window
  all use database `now()`; skewed hosts make incident review harder.
- A writable report directory, for example `/var/lib/material-library/reports`
  on Linux or `C:\ProgramData\MaterialLibrary\reports` on Windows.

### 3.2 Environment variables

Set these in the service account or a protected `EnvironmentFile` with mode
`0600`. Never commit them and never put them in a scheduler command line.

| Variable | Used by | Meaning |
| --- | --- | --- |
| `ML_WRITEBACK_DSN` or `ML_DSN` | all worker/prune commands | PostgreSQL DSN. `ML_WRITEBACK_DSN` wins. |
| `ML_JF_BASE_URL` | `--apply`, `--verify` | joineryflow base URL. Required; there is no default live endpoint. |
| `ML_JF_TOKEN` | `--apply`, `--verify` | Bearer token. Required for live upstream calls. |
| `ML_JF_WORKSPACE` | `--apply`, `--verify`, `--apply-creates` | Must match `workspace_slug` in the committed snapshot header. A mismatch is a hard error. |
| `ML_JF_TIMEOUT` | `--apply`, `--verify` | Seconds, `0 < t <= 60`, default `5`. |
| `ML_JF_ACTOR` | all worker commands | Worker identity in the audit trail; default `executor`. Prefer a stable value such as `ml-worker`. |

`--apply` and `--verify` exit **2 before touching the database** if the base URL
or token is missing. That is intentional: it makes a half-configured worker safe.

### 3.3 Open gates before enabling live upstream writes

The code isolates the following unknowns, but operations should keep external
`--apply` disabled until the upstream owner confirms them:

1. Does joineryflow honour `Idempotency-Key`? Until confirmed, failed requests
   are never retried automatically.
2. What is the exact workspace guard: a token scope plus header name, or a
   path-level check? The adapter currently sends `X-Workspace-Slug`.
3. Does the upstream accept a partial PATCH body, or require the full row?
4. What exactly does `GET /catalog/{slug}/{mid}` return? The adapter maps flat
   column names; a missing column yields `unreachable`, never a mismatch.
5. Is a read-scoped token available for `--verify`?
6. Does the live joineryflow snapshot expose `updated_at` for incremental sync?

Until these are answered, `--apply-creates`, dry-run, prune and local acceptance
can run normally. Treat external `--apply` as a manual, reviewed action.

## 4. Scheduled jobs

### 4.1 Recommended cadence

| Job | Cadence | Command | Notes |
| --- | --- | --- | --- |
| Apply approved creations | every 5 min | `apply_change_requests.py --apply-creates --limit 100 --actor ml-worker --json .../creates.json` | Local only; no upstream call. Safe to run frequently. |
| Apply approved edits | every 10 min | `apply_change_requests.py --apply --limit 100 --actor ml-worker --json .../edits.json` | Enable only after the open gates in section 3.3 are closed. |
| Verify unresolved requests | every 15 min | `--verify ID` / `--verify ID --resolve` per candidate | Read-only unless `--resolve` is added after a confirmed match. |
| Prune terminal requests | daily 03:15 | `prune_change_requests.py --older-than 90 --apply --json .../prune.json` | Requires a successful backup first. Dry-run first. |
| End-to-end acceptance | on demand | `verify_e2e.py --admin-dsn ... --db ml_e2e` | After schema/import/API changes; expect 11/11. |
| Snapshot export | after each accepted import | `export_snapshot.py --dsn ... -o preview_snapshot.json` then `build_preview.py` | Refreshes the self-contained static page. |

The 10-minute edit interval is below the five-minute lease only in the sense
that a slow batch may be picked up by the next run. That is safe: `SKIP LOCKED`
prevents double claims, and a worker that dies leaves a lease that expires after
five minutes. If the upstream is sensitive to write bursts, increase the interval
rather than adding a second lock.

### 4.2 Verify candidate query

Do not guess which request to verify. Use the states SQL recognises:

```sql
SELECT id
  FROM material_change_request
 WHERE status = 'failed'
   AND error IN ('uncertain_outcome', 'stale_base', 'material_inactive',
                 'local_write_failed', 'verified_not_applied')
 ORDER BY id;
```

For each id:

```bash
python scripts/apply_change_requests.py --verify ID
# only when the report says verdict = upstream_matches:
python scripts/apply_change_requests.py --verify ID --resolve
```

`unreachable` means "we do not know", not "not applied". Do not resolve it, and
do not retry the PATCH. `upstream_differs` is a human decision for the data
steward.

### 4.3 systemd timers (Linux)

Create `/etc/material-library/ml.env` with mode `0600`, owned by the service
account, containing the variables from section 3.2. Then create one `oneshot`
service and one timer per job. Example for edit write-back:

```ini
# /etc/systemd/system/ml-writeback-apply.service
[Unit]
Description=Material Library - apply approved write-backs
After=network-online.target postgresql.service
Wants=network-online.target

[Service]
Type=oneshot
User=mlsvc
Group=mlsvc
WorkingDirectory=/opt/material-library
EnvironmentFile=/etc/material-library/ml.env
ExecStartPre=/usr/bin/mkdir -p /var/lib/material-library/reports
ExecStart=/opt/material-library/.venv/bin/python scripts/apply_change_requests.py --apply --limit 100 --actor ml-worker --json /var/lib/material-library/reports/edits.json
```

```ini
# /etc/systemd/system/ml-writeback-apply.timer
[Unit]
Description=Run Material Library write-back every 10 minutes

[Timer]
OnBootSec=2min
OnUnitActiveSec=10min
AccuracySec=30s
Persistent=true

[Install]
WantedBy=timers.target
```

Enable with:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now ml-writeback-apply.timer
```

Repeat with different names and `ExecStart` commands for creates
(`--apply-creates`), verification and pruning. For the daily prune timer use
`OnCalendar=*-*-* 03:15:00` instead of `OnUnitActiveSec`.

`Persistent=true` catches up after a reboot. It does not replay failed runs;
alerts in section 6 are still required.

### 4.4 Windows Task Scheduler

Do not embed DSNs or tokens in the `/TR` command line: task definitions are
readable by other local users. Set the variables on the task's service account,
or use a tightly ACLed wrapper that only invokes Python. Example wrapper
(`C:\ProgramData\MaterialLibrary\run-writeback.cmd`, ACL restricted to the task
account and administrators):

```bat
@echo off
"C:\path\to\Material Library\.venv\Scripts\python.exe" ^
  "C:\path\to\Material Library\scripts\apply_change_requests.py" ^
  --apply --limit 100 --actor ml-worker ^
  --json "C:\ProgramData\MaterialLibrary\reports\edits.json"
```

Register it with a 10-minute interval:

```powershell
schtasks /Create /TN "Material Library - Apply writes" /TR "C:\ProgramData\MaterialLibrary\run-writeback.cmd" /SC MINUTE /MO 10 /RL HIGHEST /F
```

Use `/SC DAILY /ST 03:15:00` for the prune job. Run the task as a dedicated
service account with a non-expiring password or a managed identity; avoid a
personal account whose password rotation will silently stop the jobs.

## 5. Backup and restore

The database becomes the company's only source of truth, so a backup is a
precondition for prune and for any schema migration.

```bash
pg_dump -Fc "$ML_DSN" -f "/backup/material-library-$(date +%F).dump"
```

- Keep at least 30 daily dumps and one monthly dump off-host.
- Verify the dump is non-empty and readable; a failed backup blocks prune.
- Run a restore drill quarterly into a throwaway database:

```bash
pg_restore --clean --if-exists --dbname "$RESTORE_DSN" /backup/material-library-YYYY-MM-DD.dump
```

- The dump includes `material_event` and `material_writeback_state`. Never
  delete either table to "clean up" storage.

## 6. Monitoring and alerts

| Signal | Severity | Action |
| --- | --- | --- |
| Worker exit code 2 | page | Configuration error. No DB write happened; check env file, DSN and workspace. |
| Worker exit code 1 | page | At least one request ended `failed` or `unknown`. Read the JSON report; follow section 7. |
| Any `failed` request with `uncertain_outcome` | ticket immediately | Run `--verify`; do not retry the PATCH. |
| Verify candidate older than 24 h | ticket | Upstream read or token problem; escalate to upstream owner. |
| `approved` row unclaimed for > 15 min | ticket | Worker not running or DB permission issue. |
| `claimed_at` older than 5 min | ticket | Worker died mid-batch; lease should expire, confirm it does. |
| `pending` approval older than 24 h | reminder | Data steward needs to decide. |
| Prune dry-run report missing | ticket | Daily job not running. |
| `pg_dump` missing for a day | page | Backup SLA missed; block prune and migrations. |
| Disk usage > 80% | ticket | Prune is not the fix; check WAL, logs and dumps. |
| `verify_e2e.py` not 11/11 | block | Do not deploy or refresh the published snapshot. |

Retain JSON reports for at least 90 days. They are the operator-side record of
what each batch attempted; the database audit trail remains in `material_event`.

## 7. Failure playbook

### 7.1 Exit 2: configuration error

Typical causes: missing `ML_JF_BASE_URL` or `ML_JF_TOKEN`, invalid
`ML_JF_TIMEOUT`, or `ML_JF_WORKSPACE` not matching the snapshot's
`workspace_slug`. Nothing was written. Fix the environment file and re-run the
job manually. A workspace mismatch is a security guard, not a typo to override.

### 7.2 4xx `failed`

Inspect the row in `--json`: `http_status`, `error` and `url`. Fix the underlying
data or permission problem, then have a second actor re-approve the diff before
using `--retry ID`. Do not loop the scheduler on a 4xx.

### 7.3 5xx, timeout or `uncertain_outcome`

The upstream write may or may not have landed. **Never retry the PATCH.**
Run `--verify ID`. Then:

- `upstream_matches`: run `--verify ID --resolve` to let SQL apply the diff home
  and advance the watermark.
- `upstream_differs`: keep the request failed; a human compares the upstream row
  with the approved diff and decides.
- `unreachable`: keep the request failed; fix the read token or the field-name
  mapping first.

### 7.4 `stale_base`, `material_inactive`, `local_write_failed`

A 2xx arrived, so the watermark has already advanced. These are
`applied_unverified` cases and must be verified before any local correction.
Do not write the diff home manually and do not delete the row.

### 7.5 Prune incident

If a prune deleted more than the dry-run predicted, stop, restore from the most
recent dump into a separate database, and compare `material_change_request`,
`material_create_request`, `material_event` and `material_writeback_state`.
Normal prune never touches the last two.

## 8. Change control checklist

Before changing schema, mappings, importers or API code:

1. Run `python scripts/verify_e2e.py ... --db ml_e2e` and require 11/11.
2. Run `python scripts/check_mappings.py` and the unit test suite.
3. Take a `pg_dump` of the production database.
4. Deploy during a change window; confirm the worker timers are healthy.
5. After an accepted import, run `export_snapshot.py` and `build_preview.py` and
   refresh the published static page only if the user asks for a re-publish.
6. Record the deploy, the backup name and the acceptance output in the change log.

## 9. Ownership

| Role | Responsibility |
| --- | --- |
| Data steward | Approve/reject requests, resolve `upstream_differs`, own retention decisions. |
| Operations owner | Timers/tasks, environment secrets, backups, alerts, on-call rotation. |
| Developer | Schema, mappings, imports, API changes, `verify_e2e.py` gate. |
| Upstream owner | joineryflow credentials, workspace guard, Idempotency-Key, GET response shape. |

No single person should both file and approve a material change; the UI already
enforces the self-approval warning, and the audit trail is only meaningful if
the actor identities are real.
