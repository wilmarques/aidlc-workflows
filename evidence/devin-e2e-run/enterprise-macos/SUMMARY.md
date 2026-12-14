# enterprise-macos — summary

**Verdict: COMPLETED with reduced scope, with defects.** `WORKFLOW_COMPLETED` was recorded at 2026-12-14T20:09:17Z through the engine. Following the user's directive ("Finish the Unit they are now and finish the intent at the end of Construction, marking it as completed"), the run finished the Unit in progress (u3), skipped u4–u6 and CI Pipeline, and skipped all 7 Operation stages. Full verdict table: `14-verdict.md`.

## Totals

| Item | Value |
|---|---|
| Duration | 19h42m22s (WORKFLOW_STARTED 00:26:55Z → WORKFLOW_COMPLETED 20:09:17Z) |
| Stages reached | Initialization 3/3, Ideation 5/5 (+2 skipped), Inception 8/8, Construction: 4 Units built of 7 (u1, u2, u7, u3), Build and Test run; u4/u5/u6, CI Pipeline and Operation 0/7 skipped by owner. Status reads "18/18 stages (100%)" |
| Answers | 333 logged: 207 picker selections, 31 typed answers, 78 tool-permission prompts (allow), plus toggles and cancels |
| Tokens (sessions.db, dedup) | 3,995 calls; 17,844,493 input; 3,782,784 output; 399,199,853 context input; 381,355,360 cache read |
| Per model | `swe-2-max-priority` 3,993 calls; `swe-2-medium` 2 calls |
| ACU / credit | `total_acu_cost` 0.0, `total_credit_cost` 0 (not observable, D6) |
| Generated tests | 345 passed, 91.88% coverage (floor 80%), real PostgreSQL 16; ruff, format and mypy strict (52 files) clean |
| Doctor | 0 problems, 3 warnings (no Devin Desktop; reviewer-scope/log-subagent hook drops; 290 uncommitted records) |
| Issue report | collected, privacy check passed; 2,963 audit rows, 522 hook drops |

## Top defects (all 21 in `13-defects.md`)

- **D1 (H)** The reviewer-scope in-flight ledger orphan blocks every reviewer dispatch, with no supported clear (516 hook failures).
- **D2 (H)** The conductor wrote 7 question answers itself (u7 NFR-R, u3 FD Q1–Q3, u3 NFR-R Q1–Q3) under strict Enterprise.
- **D3 (M)** Gates and questions are rendered as plain text instead of pickers.
- **D4 (M)** Stage totals disagree: 29, 27, 26, 18/18, 31/21.
- **D5 (M)** `--skip code-generation --every-unit` marks Code Generation skipped globally and broke the built Unit's checkpoint.
- **D6 (M)** 0 ACU / 0 credit recorded; the usage block is never shown in the CLI.
- **D7 (M)** A subagent hit the free-model rate limit under a paid session model.

## Notes

- The close-out was refused twice, correctly: direct state mutation, then a spent message id. The conductor took the engine's named next step each time (`07-closeout-commands.md`).
- At 10:18Z the operator picked "Continue automatically", which set autonomy mode. The u2, u7 and u3 unit-end gates were auto-approved as documented (D-UX1).
- The intent's expense submission and approval workflow (u4/u5) were not built.
