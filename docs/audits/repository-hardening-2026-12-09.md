# RepoRadar performance hardening · 2026-12-09

`robertdevore/reporadar`, branch `main`, started clean at `537541ca7b803934911f4ee357164bc6c672e68e`. Verified implementation `8bef4b8c25f68ddcedb99ad852045bbfe8dafd28`. RepoRadar inventories local Git worktrees and publishes scan snapshots and activity in SQLite. Git and Kujo are required. GitHub CLI enrichment is opt-in.

| Priority | Finding | Implementation and evidence | Status |
| --- | --- | --- | --- |
| P1 | History publication ran a standalone SQLite date query and an insert per commit. | `src/metadata.kujo` provides a single SQL date expression. `src/registry.kujo` folds it into writes and batches the upsert, retaining the transaction in `scan_and_store`. The registry test covers duplicate updates across batches, quoting, and timezone rollover. | Fixed |
| P2 | HEAD metadata used a history completeness probe and read two records. Detached scans fetched the metadata twice. | `src/scanner.kujo` shares NUL-framed log collection, reads one row for HEAD metadata, and reuses it within a detached scan. The metadata harness checks empty and detached Git repositories. Full history still checks its cap and shallow status. | Fixed |

## Measurements

On macOS with Kujo 1.10.0 and Git 2.42.0, a standalone Kujo fixture inserted 10,000 synthetic history entries into a fresh on-disk registry inside a transaction. Each subject included apostrophes and each timestamp used Git's legacy `+0530` form. Five whole-process samples per version included startup, fixture construction, SQL and result verification. Median was 43.92 s before (35.85–56.07 s) and 33.02 s after (22.55–34.21 s) on a heavily loaded host. Each result had 10,000 commits with the same UTC conversion and message text. The batch path makes 79 SQLite calls for these rows, down from 20,000. Longer rows can cause additional batches. Ordinary latest-commit reads issue one Git log and omit the separate shallow probe. Detached scans also eliminate the duplicate log and shallow probe. RSS and endpoint-level latency were not measured.

## Coverage and compatibility

- Phases 0–4 reviewed the CLI and server scan entry points, Git subprocesses, registry transaction, SQLite date work, retention, and history batch resource use. The baseline and final verification used temporary fixture databases and repos.
- Phases 5–6 checked CLI JSON, bounded query results and full exports. Model prompts, replay and tool registration do not apply.
- Phases 7–10 checked escaped paths and metadata, malformed Git records, empty and detached HEAD, shallow history, rollback and client contracts. SQLite date normalization and upsert order remain compatible. No API, CLI, schema, environment, or configuration change is required. Git races between status and history were previously documented as R19 in the November pass and remain a separate consistency issue.
- Phases 11–16 reviewed the dependency-free Kujo manifest, pinned CI setup, existing shell/SQL boundaries, tests, release docs and supported scanner helpers. The current suite exercises both runtimes. No new dependency or timing gate was added.
- Phases 17–18 implemented and verified the two findings above. The previous review tracks unrelated path fidelity, settings atomicity and discovery behavior. No cross-repository change is required.

## Verification

The source checks, tests, and contract harnesses passed on the baseline and after the changes. These were the commands, with `PYTHONDONTWRITEBYTECODE=1` for Python:

```sh
for source in src/*.kujo; do kujo check "$source"; done
kujo test --runtime dual
python3 tests/cli_contract_harness.py
python3 tests/server_smoke_harness.py
python3 tests/hardening_harness.py
python3 tests/metadata_harness.py
node tests/frontend_harness.js
for source in static/*.js; do node --check "$source"; done
git diff --check
```
