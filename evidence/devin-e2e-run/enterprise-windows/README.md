# Enterprise E2E Run — Windows (`enterprise-windows`)

End-to-end attended run of the AI-DLC Devin CLI harness on **Windows Server 2022** using the `enterprise` scope (29 stages) and model `swe-2-max-priority` (SWE-2 Max Priority, paid tier), watched turn-by-turn with `devin --export`.

## Verdict

**PARTIAL — Four of five Construction Units were built and verified, but the engine did not mark the intent complete.** The run resumed after the Turn 64 reviewer ledger and rate-limit stop. Closing out Construction hit a circular Code Generation skip refusal; a second rate-limit error prevented another CLI turn. See the [final summary](SUMMARY.md) for the completion attempts and defects.

## File Index

| File | Contents |
|---|---|
| `README.md` | This overview and file index |
| `SUMMARY.md` | Full report: environment, timeline, stage results, token/ACU totals, defects, test results, verdict |
| `00-environment.txt` | OS, tool versions, model ID, install channel, session & intent IDs |
| `01-answer-log.md` | Product-owner answers with UTC timestamps through the first stop (Turns 2–64) |
| `02-checkpoint-ideation-state-extract.txt` | Selected state after Ideation (7/7) |
| `03-checkpoint-inception-state-extract.txt` | Selected state after Inception (8/8) |
| `04-checkpoint-construction-stop-state-extract.txt` | Selected state at the final Construction stop |
| `05-status-final.txt` | `AIDLC_DEVIN_USAGE=1 bun .devin/tools/aidlc.ts engine status` output |
| `06-sessions-db-usage.json` | Read-only `sessions.db` token totals deduplicated by `(session_id, message_id)` + ACU/credit cost |
| `07-doctor-final.txt` | `bun .devin/tools/aidlc.ts doctor --verbose` output (0 problems, 2 warnings) |
| `08-issue-report-extract.txt` | Collection window, counts and transcript limitation from the untracked `safe.json` |
| `09-pytest-final.txt` | Generated FastAPI project test run (`pytest -v`: 510 passed in 48.23s, 94.35% coverage) |
| `10-export-inventory.txt` | Inventory and hash prefixes of all 103 `--export` turn files |
| `11-export-final-excerpt.md` | Tail excerpt of `export-64.md` showing the first ledger defect and rate-limit exit |
| `MANIFEST.sha256` | SHA-256 checksums of all files in this directory |
| `ORIGINALS.sha256` | Checksums of the removed state snapshots and issue-report bundle (not tracked) |
