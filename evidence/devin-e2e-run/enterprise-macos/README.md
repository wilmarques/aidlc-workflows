# enterprise-macos — environment and manifest

A real Enterprise AI-DLC intent driven through the interactive Devin CLI on macOS. The run started 2026-12-14 00:26Z, and `WORKFLOW_COMPLETED` was recorded at 20:09Z. It is one of three runs of the same intent, one per OS. The person was played by the operating agent through tmux: it answered every question and gate it was shown as a reasonable product owner, and logged each answer with a timestamp. Read `SUMMARY.md` for the verdicts.

## Intent

```
/aidlc enterprise Build a multi-tenant expense-approval REST API service in Python (FastAPI): tenants and users with role-based access (employee, approver, admin), token authentication, submitting expenses with receipts metadata, multi-level approval workflow with audit history, PostgreSQL persistence with migrations, unit and integration tests, OpenAPI docs, a Dockerfile and deployment manifests, and basic observability (structured logs, health and metrics endpoints).
```

## Environment

| Item | Value |
|------|-------|
| OS | macOS 26.6.2 (25G83), Darwin 25.6.0, arm64 (VM) |
| Source | `feat/devin-harness` at `63479281e2cf66361e3d2135dd250cd901461783` |
| Devin CLI | `devin 3000.17.16 (fd34b432f577)` |
| Model | `swe-2-max-priority` (export label "SWE-2 Max Priority"). The CLI model list shows `swe-2-max` as Free; `swe-2-max-priority` is the paid SWE-2 Max tier |
| AI-DLC | `aidlc 2.12.0 (runtime 2.12.0)`, harness `devin`, install channel **native** |
| Toolchain | bun 1.4.4; Python 3.12.16 (project venv), system Python 3.9.6; PostgreSQL 16.16 (Homebrew); git 2.50.1 |
| Session | one Devin session `rune-chair`, three CLI processes, `AIDLC_DEVIN_USAGE=1` |
| Redaction | project path → `<project>`, source checkout → `<source>`, home → `<home>`, temp dirs → `<tmp>`, host name/IP → `<host>`/`<host-ip>`, email → `<email>`, local DB user → `<user>` |

## Commands

```bash
# build + native install (source checkout)
bun scripts/package.ts
bun scripts/build-binaries.ts --target native
bun scripts/package-release.ts
# copy the release dir to scratch, add an empty aidlc-release.intoto.jsonl there (the local release has no provenance),
# then install offline with gh attestation disabled -> SHA-256 checksum fallback
AIDLC_GH_BIN=/usr/bin/false scripts/install.sh <offline release dir>
#   WARN GitHub CLI attestation verification is unavailable; continuing with SHA-256 release checksums.
#   PASS installed AI-DLC 2.12.0 with all harness runtimes
mkdir <project> && cd <project> && git init && aidlc config --harness devin --yes
# run (tmux session "run")
env AIDLC_DEVIN_USAGE=1 devin --model swe-2-max-priority --export <abs>/01-proc1.md
env AIDLC_DEVIN_USAGE=1 devin --resume rune-chair --model swe-2-max-priority --export <abs>/02-proc2.md
env AIDLC_DEVIN_USAGE=1 devin --resume rune-chair --model swe-2-max-priority --export <abs>/03-proc3.md
# in-CLI at the end: /aidlc --status ; /aidlc-issue-report ; /exit
# post-run, in the project:
.venv/bin/python -m pytest tests --cov=app --cov-report=term-missing --cov-fail-under=80 -q -rs
.venv/bin/python -m ruff check . ; .venv/bin/python -m ruff format --check . ; .venv/bin/python -m mypy
aidlc doctor
AIDLC_DEVIN_USAGE=1 aidlc --status
```

`sessions.db` was read with `sqlite3 -readonly "file:…?mode=ro"`. Token totals were deduplicated by `(session_id, message_id)` over assistant rows that carry metrics.

## Artifacts

| File | What it is |
|------|------------|
| `SUMMARY.md` | Verdict, totals, defects at a glance |
| `00-environment.txt` | OS, versions, model id, install channel, run window |
| `01-timeline.tsv` | Every lifecycle audit event (workflow/phase/stage/unit/gate) |
| `01-stage-durations.md` | Wall-clock duration per stage and per Unit |
| `02-stage-results.md` | Stage-by-stage result and notes |
| `03-answer-log.tsv` | Every answer the person gave, verbatim, with UTC timestamps (pickers, typed text, permission prompts) |
| `04-export-coverage.md` | The three `--export` files: processes, windows, stages covered, steps, checksums |
| `05-usage-tokens.txt` | Final `sessions.db` totals per model (deduplicated) |
| `06-acu-credit.json` | `total_acu_cost` / `total_credit_cost` |
| `07-closeout-commands.md` | The user's close-out directive: exact commands, refusals (verbatim) and what the engine recorded |
| `08-state-final-extract.txt` | Selected lines from the final `aidlc-state.md` |
| `08-audit-extract.txt` | Audit event counts, close-out entries in full, errors and blocks grouped |
| `09-status-shell.txt` / `09-status-cli.txt` | Final `/aidlc --status` from the shell (usage env on) and as rendered in the CLI |
| `10-doctor.txt` | Final `aidlc doctor` |
| `11-issue-report-cover.md` / `11-issue-report-safe.json.sha256` | `/aidlc-issue-report` cover and the checksum of its `safe.json` (kept on the run host) |
| `12-generated-tests.txt` / `12-lint-format-types.txt` | Generated project's test suite and static checks |
| `13-defects.md` | Harness defects with evidence |
| `14-verdict.md` | Verdict table |
| `15-checkpoints.md` | Per-checkpoint token, ACU and credit totals |
| `ORIGINALS.sha256` | Checksums of the removed state snapshot and three previously tracked CLI export copies |
| `MANIFEST.sha256` | SHA-256 of every other file in this directory |

## Not retained in the tree

The scratch project, the full audit shard (31k lines), the final state snapshot, the checkpoint tarballs, `sessions.db`, the issue-report `safe.json` (1.98 MB), the three full CLI exports and the tmux pane captures are not tracked here.
