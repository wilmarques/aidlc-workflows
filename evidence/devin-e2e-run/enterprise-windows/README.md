# Enterprise E2E Run — Windows (`enterprise-windows`)

End-to-end attended run of the AI-DLC Devin CLI harness on **Windows Server 2022** using the `enterprise` scope (29 stages) and model `swe-2-max-priority` (SWE-2 Max Priority, paid tier), watched turn-by-turn with `devin --export`.

## Verdict

**PARTIAL — STOPPED AT CONSTRUCTION (Unit 1 of 5: `u1-skeleton` Code Generation, after 155/155 generated tests passed)**

- **Stages completed:** 15/29 top-level stages (Initialization 3/3, Ideation 7/7, Inception 8/8) + Unit 1 (`u1-skeleton`) Functional Design, NFR Requirements, NFR Design, Infrastructure Design, and Code Generation build (155/155 tests passing, 90.18% coverage).
- **Stop reason:** Hit two compounding blockers during `u1-skeleton` Code Generation's adversarial review dispatch:
  1. **Harness defect (subagent inflight ledger):** Two rejected background `run_subagent` calls + one completed dev agent left 3 orphaned entries in the protected subagent inflight ledger; the guard blocked dispatching the architecture reviewer, and the agent attempted to drain the ledger by spawning 3 trivial foreground subagents.
  2. **Rate-limit block (>45 min):** Immediately during those drain subagents, Devin CLI exited with `Error: Agent error: Reached free model rate limit. Upgrade to Max for higher limits, or switch to a different model. Your limit will reset in 53 minutes (at 06:31 UTC).` (exceeding the 45-minute no-progress stop threshold).

## File Index

| File | Contents |
|---|---|
| `README.md` | This overview and file index |
| `SUMMARY.md` | Full report: environment, timeline, stage results, token/ACU totals, defects, test results, verdict |
| `00-environment.txt` | OS, tool versions, model ID, install channel, session & intent IDs |
| `01-answer-log.md` | Verbatim human product-owner answers with UTC timestamps (Turns 2–64) |
| `02-checkpoint-ideation-state.md` | `aidlc-state.md` snapshot after Ideation (7/7) |
| `03-checkpoint-inception-state.md` | `aidlc-state.md` snapshot after Inception (8/8) |
| `04-checkpoint-construction-state.md` | `aidlc-state.md` snapshot at Construction stop (`u1-skeleton` Code Generation) |
| `05-status-final.txt` | `AIDLC_DEVIN_USAGE=1 bun .devin/tools/aidlc.ts engine status` output |
| `06-sessions-db-usage.json` | Read-only `sessions.db` token totals deduplicated by `(session_id, message_id)` + ACU/credit cost |
| `07-doctor-final.txt` | `bun .devin/tools/aidlc.ts doctor --verbose` output (0 problems, 2 warnings) |
| `08-issue-report-safe.json` | Redacted `safe.json` from `engine issue-report collect` |
| `09-pytest-final.txt` | Generated FastAPI project test run (`pytest -v`: 155 passed in 4.40s) |
| `10-export-inventory.txt` | Inventory & SHA-256 hashes of all 64 `--export` turn files |
| `11-export-final-excerpt.md` | Tail excerpt of `export-64.md` showing the ledger defect and rate-limit exit |
| `MANIFEST.sha256` | SHA-256 checksums of all files in this directory |
