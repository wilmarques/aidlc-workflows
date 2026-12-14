# Windows Enterprise AI-DLC E2E Run — Summary

## Verdict

**PARTIAL (Construction 4/5 units built & verified; Operation skipped per user instruction; engine completion blocked by circular skip/guard refusals + second free-model rate limit).**

- **Repository / Branch:** `wilmarques/aidlc-workflows` @ `feat/devin-harness` (`63479281e`), evidence on `devin/1797226730-e2e-enterprise-windows`
- **OS / Runtime:** Windows Server 2022, Devin CLI `3000.17.16 (fd34b432f577)`, Bun, Python 3.13, PostgreSQL 16 (Docker)
- **Install Channel:** Source-copy (`dist/devin/` copied into scratch project after bare native `aidlc.exe` `aidlc config --harness devin` failed with `harness devin is not installed`)
- **Models:**
  - Parent conductor session (`fierce-exoplanet`): `swe-2-max-priority` (SWE-2 Max Priority, paid)
  - Subagents (Turns 1–64): `model: inherit` (`swe-2-max-priority`)
  - Subagents (Turns 65–103, pinned at user's request): all 14 shipped AI-DLC agents pinned to `swe-2-flash-medium-priority` (paid, low-cost: `$0.1 / 1M` input, `$0.5 / 1M` output) via `bun --config=.devin/tools/aidlc-bunfig.toml --no-env-file .devin/tools/aidlc.ts config models --agent <slug> --model swe-2-flash-medium-priority --local --yes` (recorded in `aidlc.settings.local.json`)
- **Stages Reached:** `19/29` top-level stages (`66%`):
  - **Initialization:** 3/3 complete
  - **Ideation:** 7/7 complete
  - **Inception:** 8/8 complete
  - **Construction:** 4 of 5 units built and verified (`u1-skeleton`, `u2-access`, `u5-packaging`, `u4-policy`); `u3-workflow` skipped per user instruction
  - **Operation:** 0/7 (skipped per user instruction)
- **Generated Project Tests (`09-pytest-final.txt`):** **510 passed, 0 failed**, **94.35% coverage** (floor 80%) against real PostgreSQL 16 + Alembic migrations `0001 -> 0002 -> 0003`
- **Doctor (`07-doctor-final.txt`):** Run at end of session
- **Issue report:** [Collection metadata and counts](08-issue-report-extract.txt) are retained; the full bundle is not tracked.
- **Exports (`10-export-inventory.txt`):** 103 numbered CLI exports (`export-01.md`–`export-103.md`)

## Token & ACU Totals (`06-sessions-db-usage.json`)

Deduplicated by `(session_id, message_id)` across `fierce-exoplanet` (`4,019` messages with usage metrics):

| Metric | Total |
|---|---|
| `input_tokens` | `19,976,656` |
| `output_tokens` | `2,628,830` |
| `cache_read_tokens` | `348,095,136` |
| `cache_creation_tokens` | `0` |
| `context_input_tokens` | `368,071,792` |
| `total_acu_cost` | `0.0` |
| `total_credit_cost` | `0` |

## Engine Completion Attempt (End of Construction)

Per user instruction (*"Finish the Unit they are now and finish the intent at the end of Construction, marking it as completed"*), after finishing `u5-packaging` (510 tests, 94.35% coverage) and skipping `u3-workflow`, we attempted to close Construction and mark the intent completed through the engine's own commands:

1. `bun --config=.devin/tools/aidlc-bunfig.toml --no-env-file .devin/tools/aidlc.ts engine orchestrate report --stage code-generation --unit u4-policy --result skipped --user-input "Finish the Unit they are now and finish the intent at the end of Construction, marking it as completed"`
   - **Refusal (verbatim):** `{"message":"Stage \"code-generation\" is execution: ALWAYS; only a CONDITIONAL stage can report skipped. If the person asked to skip it, run \`bun --config=.devin/tools/aidlc-bunfig.toml --no-env-file .devin/tools/aidlc-orchestrate.ts next --skip code-generation\`: its step skips it the way they asked, for one Unit only or for every Unit.","kind":"error"}`
2. `bun --config=.devin/tools/aidlc-bunfig.toml --no-env-file .devin/tools/aidlc-orchestrate.ts next --skip code-generation`
   - **Named next step (verbatim):** `Run \`bun --config=.devin/tools/aidlc-bunfig.toml --no-env-file .devin/tools/aidlc-orchestrate.ts report --stage code-generation --unit u4-policy --result skipped --reason 'the person asked to skip it'\``
3. Running that named command returned the **exact same refusal** (circular loop).
4. `bun --config=.devin/tools/aidlc-bunfig.toml --no-env-file .devin/tools/aidlc.ts engine state complete-workflow`
   - **Refusal (verbatim):** `{"error":"Stage status cannot be changed with aidlc-state.ts complete-workflow because that bypasses the workflow's completion and approval checks. ... When they say so, run \`bun --config=.devin/tools/aidlc-bunfig.toml --no-env-file .devin/tools/aidlc-utility.ts config-change --guard.state-transition off --message '<id>'\` yourself, with <id> the id of the person's message that asked for it (their yes)."}`
5. `bun --config=.devin/tools/aidlc-bunfig.toml --no-env-file .devin/tools/aidlc-utility.ts config-change --guard.state-transition off --message "e31f0a06"` (and `"5521daf1"`)
   - **Refusal (verbatim):** `{"error":"Cannot record this setting: message e31f0a06 arrived before the last approval or decision (2026-12-14T20:03:54Z), so it is spent. Only a message the person sent after it can answer this question."}` (and `5521daf1` was rejected because it also contained a plan approval). A fresh CLI turn could not be sent because Devin CLI hit a 1h41m free-model rate limit on Turn 103.

## Harness Defects Found

1. **Subagent inflight ledger leak (blocking, repeatable):** PreToolUse-rejected `run_subagent` calls (e.g. brief-guard rejection) leave orphaned legacy entries in `subagent-inflight.json` whose discard never fires, blocking all subsequent reviewer dispatches until drained by resuming a non-reviewer subagent with no-ops. Hit twice (Turn 64 and Turn 94/103).
2. **Free-model rate limit despite paid `--model swe-2-max-priority` AND paid subagent pin `swe-2-flash-medium-priority` (blocking):** Hit twice — Turn 64 (`reset in 53 minutes`) and Turn 103 (`Reached free model rate limit. Upgrade to Max for higher limits, or switch to a different model. Your limit will reset in 1 hour 41 minutes (at 22:01 UTC)`), even after pinning all 14 agents to paid `swe-2-flash-medium-priority`.
3. **Circular `next --skip` / `report --result skipped` refusal on `execution: ALWAYS` stages:** `report --result skipped` tells the user to run `next --skip code-generation`, which tells the user to run `report --result skipped`, which fails with the same error.
4. **Windows file-tool vs shell filesystem divergence (Devin CLI):** After resuming `fierce-exoplanet`, Devin CLI's `read`/`write`/`edit` tools wrote to a divergent filesystem view invisible to `exec`/`bun`/engine hooks; the conductor worked around this via shell heredocs.
5. **Re-arming checkpoint cascade & `REVIEW_RECOVERY_SPENT` / `SOURCE_RECOVERY_SPENT`:** Cross-unit edits to shared files (`docker-compose.yml`, `.env.example`, `tests/conftest.py`) and repo-wide `ruff format` re-armed `u1-skeleton` and `u2-access` checkpoints 7 times and exhausted recovery budgets, forcing full unit reopens (`u5-packaging` twice, `u4-policy` once).
6. **Native `aidlc.exe` bare install friction:** `aidlc config --harness devin --yes` failed with `error: harness devin is not installed`; fell back to source-copy (`dist/devin/`).
