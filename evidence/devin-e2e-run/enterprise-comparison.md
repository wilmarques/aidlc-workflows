# Devin Enterprise end-to-end comparison

On December 14, 2026, three attended Devin CLI sessions started within three minutes of one another. All used the Enterprise scope for a multi-tenant FastAPI expense-approval API, pinned `swe-2-max-priority`, and ran the harness from `63479281e` (AI-DLC 2.12.0). Linux and macOS recorded workflow completion **at the owner's reduced stopping point**, not a complete Enterprise implementation or deployment. Windows resumed after its first stop and verified four Units, but its final verdict was **PARTIAL**: the engine never marked the intent complete.

## Environment and monitoring

| | Linux | macOS | Windows |
| --- | --- | --- | --- |
| OS | Ubuntu 22.04.5 LTS, x86-64, kernel 6.8.0-1060-aws | macOS 26.6.2 (25G83), arm64, Darwin 25.6.0 | Windows Server 2022, build 20348, x86-64 (MSYS) |
| Devin CLI | 3000.17.16 (`fd34b432f577`) | 3000.17.16 (`fd34b432f577`) | 3000.17.16 (`fd34b432f577`) |
| Session / install | `potent-lawyer`; standalone native binary and staged runtime after managed install refused the missing offline attestation | `rune-chair`; offline native release bundle with SHA-256 fallback | `fierce-exoplanet`; source-copy `dist/devin` after the bare native binary could not find an installed harness |
| `--export <absolute-path>` | 125 attended `--print` turns, resuming the same session; index, hashes and excerpt retained | One interactive session across three CLI processes; each wrote its snapshot on exit; coverage, hashes and a cited extract retained | 103 numbered print-turn exports; final inventory and first-stop excerpt (Turn 64) retained |
| Evidence | [Linux readme](enterprise-linux/README.md), [export coverage](enterprise-linux/08-export-coverage.md) | [Environment](enterprise-macos/00-environment.txt), [export coverage](enterprise-macos/04-export-coverage.md) | [Environment](enterprise-windows/00-environment.txt), [export inventory](enterprise-windows/10-export-inventory.txt) |

These ATIF JSON snapshots were inspected between print turns or after interactive process exit; they are not live token streams. Resume can repeat steps, and compaction can drop earlier steps. State, audit, and read-only session DB queries supplement the exports.

## Timeline, delivered work, and closeout

All times are UTC on December 14. Linux duration starts at CLI launch, macOS at audit `WORKFLOW_STARTED`, and Windows uses the database session creation and last activity. Wall time includes operator and review delays; install channel, input mode, Unit decomposition, and test suites differ, so these are not performance benchmarks.

| | Linux | macOS | Windows |
| --- | --- | --- | --- |
| Start → last evidenced milestone | 00:23:51 → 19:49:39 (**19h 25m 48s**), completed | 00:26:55 → 20:09:17 (**19h 42m 22s**), completed | 00:24:54 → 20:18:11 (**19h 53m 17s**), partial; resumed after the 05:36:33 stop |
| Through Ideation | Initialization 3/3; Ideation 7/7, handed off at 01:10:47 | Initialization 3/3; Ideation 5 run, 2 skipped, handed off at 01:14:32 | Initialization 3/3; Ideation 7/7, handed off at 01:09:19 |
| Inception | 8/8; Construction from 04:08:24 | 8/8; Construction from 04:44:31 | 8/8; Construction from 03:30:09 |
| Construction | Built and approved u0 Foundation, u1 Observability, u2 Authentication and u3 Audit; formal aggregate Build and Test and CI Pipeline skipped | Built u1 Foundation, u2 Audit Trail, u7 Delivery Packaging and u3 Identity and Access; formal Build and Test ran, CI Pipeline skipped; u4–u6 skipped | Four of five Units built and verified: `u1-skeleton`, `u2-access`, `u5-packaging`, and `u4-policy`; `u3-workflow` skipped |
| Closeout | Construction verified; Operation never started. `WORKFLOW_COMPLETED` emitted. | `WORKFLOW_COMPLETED` emitted after recording seven Operation skips. | **PARTIAL**. Operation not run per owner's instruction; Construction left open and no `WORKFLOW_COMPLETED`. |
| Generated-project checks | **288 passed**, 1 warning, 20.49s; Black, Ruff and mypy clean; local PostgreSQL via Docker Compose | **345 passed**, 91.88% coverage; Ruff, format and strict mypy clean; Homebrew PostgreSQL 16 | **510 passed**, 17 warnings, 48.23s; 94.35% coverage against PostgreSQL 16 (Docker) |
| Detailed evidence | [Stage timeline](enterprise-linux/16-stage-timeline.md), [tests](enterprise-linux/06-final-tests.txt), [quality](enterprise-linux/06-final-quality.txt) | [Stage durations](enterprise-macos/01-stage-durations.md), [tests](enterprise-macos/12-generated-tests.txt), [quality](enterprise-macos/12-lint-format-types.txt) | [Timeline and result](enterprise-windows/SUMMARY.md), [tests](enterprise-windows/09-pytest-final.txt) |

The owner asked: “Finish the Unit they are now and finish the intent at the end of Construction, marking it as completed.” Linux approved u3, recorded outstanding Unit-stage work as skipped, then removed the remaining aggregate and Operation stages through the engine. macOS finished u3, recorded the remaining Unit and phase skips through the engine, and ran Build and Test against the delivered scope. On Windows, `report --result skipped` for Code Generation directed the conductor to `next --skip`, which sent it back to the rejected report. The engine refused direct `state complete-workflow` and rejected the recommended `config-change` route with the available message IDs (one spent, one also used for plan approval). A second free-model rate-limit error prevented another CLI turn for a fresh response, despite both the paid parent model and the paid `swe-2-flash-medium-priority` subagent pin applied before Turn 65. Passing generated tests did not mark the Windows workflow complete.

Closeout evidence: [Linux commands](enterprise-linux/14-completion-commands.txt), [Linux final state](enterprise-linux/04-final-state-extract.txt), [macOS commands](enterprise-macos/07-closeout-commands.md), [macOS final state](enterprise-macos/08-state-final-extract.txt), [Windows closeout commands](enterprise-windows/SUMMARY.md#engine-completion-attempt-end-of-construction), [Windows final state](enterprise-windows/04-checkpoint-construction-stop-state-extract.txt).

## Session usage

`sessions.db` counts were deduplicated by `(session_id, message_id)`. Context input includes cached input; do not add context input and cache read together. Export metadata does not provide equivalent session totals. Linux and macOS generation metadata also show `swe-2-medium` alongside the pinned model (two calls on macOS); Windows records the parent and configured subagent models but provides no per-call model split.

| Metric | Linux | macOS | Windows |
| --- | ---: | ---: | ---: |
| Distinct message IDs in capture | 4,288 | 3,995 | 4,019 |
| Input tokens | 20,671,964 | 17,844,493 | 19,976,656 |
| Output tokens | 3,657,983 | 3,782,784 | 2,628,830 |
| Context input tokens | 411,675,932 | 399,199,853 | 368,071,792 |
| Cache read tokens | 391,003,968 | 381,355,360 | 348,095,136 |
| Cache creation tokens | Unreported | Unreported | 0 |
| ACU / credits | Unavailable (raw 0.0 / 0) | Unavailable (raw 0.0 / 0) | Unavailable (raw 0.0 / 0) |

The raw zeros do not verify zero billed usage. Sources: [Linux DB capture](enterprise-linux/03-final-usage.json), [macOS DB capture](enterprise-macos/05-usage-tokens.txt), [Windows DB capture](enterprise-windows/06-sessions-db-usage.json).

## Cross-OS defects

Severity is the highest impact observed: **H** = approval integrity or hard stop; **M** = rerun, misleading status, or manual recovery; **L** = localized friction or diagnostics. A dash means not established in the retained capture, not that the platform is unaffected. Symptoms are grouped where the evidence overlaps; this does not assert a common root cause.

| Defect / symptom | Severity | Linux | macOS | Windows |
| --- | --- | --- | --- | --- |
| Orphaned in-flight entries prevented later reviewer dispatch | H | — | [D1](enterprise-macos/13-defects.md) | [#1](enterprise-windows/SUMMARY.md#harness-defects-found) |
| Conductor supplied answers without an attended reply | H | [u1; restored gated mode and recollected answers](enterprise-linux/SUMMARY.md#defects-and-limits) | [D2, u7/u3](enterprise-macos/13-defects.md) | — |
| Free-model rate limit under paid session pin | H | — | [D7, recovered](enterprise-macos/13-defects.md) | [#2, stopped Turns 64 and 103](enterprise-windows/SUMMARY.md#harness-defects-found) |
| Code Generation skip loops back to its own refusal; direct closeout also refused | H | — | — | [#3 and closeout refusals](enterprise-windows/SUMMARY.md#engine-completion-attempt-end-of-construction) |
| CLI file tools and shell see different files after resume | M | — | — | [#4](enterprise-windows/SUMMARY.md#harness-defects-found) |
| Picker missing, canceled, or more questions recorded than shown | M | [Print-mode cancel; resumed in text](enterprise-linux/10-ideation-observations.md) | [D3/D17, interactive](enterprise-macos/13-defects.md) | — |
| Stage totals disagree or exclude skipped stages | M | [Stage count convention](enterprise-linux/10-inception-observations.md) | [D4](enterprise-macos/13-defects.md) | — |
| Closing remaining work obscures already-built Unit evidence | M | [Aggregate skip state and post-close checkpoint resolution](enterprise-linux/SUMMARY.md#approval-and-early-completion) | [D5, global Code Generation skip](enterprise-macos/13-defects.md) | — |
| Missing session usage or unverified billing | M | [Status read limit; raw ACU/credits zero](enterprise-linux/SUMMARY.md#tests-and-usage) | [D6](enterprise-macos/13-defects.md) | [Raw zeros](enterprise-windows/06-sessions-db-usage.json) |
| Review formatting, frozen artifacts, and receipt/review loops | M | [Inception findings](enterprise-linux/10-inception-observations.md) | [D8/D9](enterprise-macos/13-defects.md) | — |
| Shared edits reopen otherwise approved Unit checkpoints | M | [Strict checkpoint reopens](enterprise-linux/SUMMARY.md#defects-and-limits) | [D16](enterprise-macos/13-defects.md) | [#5, recovery budgets exhausted](enterprise-windows/SUMMARY.md#harness-defects-found) |
| Summary confirmation sequencing or duplicate prompts | M | [Re-saves and revised confirmations](enterprise-linux/10-inception-observations.md) | [D20](enterprise-macos/13-defects.md) | — |
| Native install setup did not work as attempted | M | [Missing local release attestation](enterprise-linux/README.md#environment-and-commands) | — | [#6, bare executable had no staged harness](enterprise-windows/SUMMARY.md#harness-defects-found) |
| Code Generation handoff/approval refuses incomplete evidence | M | — | [D10](enterprise-macos/13-defects.md) | [#1, brief lacked testing contract](enterprise-windows/SUMMARY.md#harness-defects-found) |
| Collaborator contribution names or unresolved contract drift | M | — | [D11/D12](enterprise-macos/13-defects.md) | — |
| Audit tags/attribution, unexpected record path, or stale continuation | L | — | [D13–D15/D18](enterprise-macos/13-defects.md) | — |
| Hook drops leave incomplete audit or reviewer enforcement | H | [693 reviewer-scope skips; no out-of-scope read proved](enterprise-linux/SUMMARY.md#defects-and-limits) | [D21](enterprise-macos/13-defects.md) | [Continue-workflow hook warning](enterprise-windows/07-doctor-final.txt) |
| Issue report lacks Devin chat or needs privacy cleanup | L | [Transcript absent; safe fields cleaned and rechecked](enterprise-linux/SUMMARY.md#defects-and-limits) | [D19](enterprise-macos/13-defects.md) | — |

Snapshot sources: Linux `fdb6bd397`, macOS `71c8d451e`, Windows `44c5d397a`. In line with the [retained-artifact policy](../../docs/reference/research/devin/14-regression-and-evidence.md#retained-artifact-policy), this report keeps extracts, coverage, and results rather than full ATIF exports, state snapshots, or issue-report bundles. Per-OS manifests verify the tracked evidence; separate checksum inventories identify the removed [Linux](enterprise-linux/ORIGINALS.sha256), [macOS](enterprise-macos/ORIGINALS.sha256), and [Windows](enterprise-windows/ORIGINALS.sha256) copies. Run-host hashes and reported sizes are unchanged. Removing the files from the current tree does not erase earlier Git history.
