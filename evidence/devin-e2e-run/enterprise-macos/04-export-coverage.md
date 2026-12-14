# 04 — `--export` coverage

One Devin session, `rune-chair`, three CLI processes. Each process was started with `--export <abs path>` and `AIDLC_DEVIN_USAGE=1`; each export was written when its process exited (`rc=0` each time). The names below identify the now-untracked exports, and the SHA-256 values are of the **unredacted** run-host files. [ORIGINALS.sha256](ORIGINALS.sha256) separately records the previously tracked redacted copies.

| # | File | Process | Wall clock (UTC) | Covers | Steps (export metadata) | Size | SHA-256 (raw) |
|---|---|---|---|---|---|---|---|
| 01 | `exports/01-proc1.md` | `devin --model swe-2-max-priority --export …/01-proc1.md` | 00:25:57 → 01:13 | Workspace trust, `/aidlc enterprise …`, Initialization, Ideation 1.1–1.6, Approval Handoff presented | 171 | 913,560 B | `67aaa44d20cefba78b0c96224e4fed13f6f7c8f7a4c10b31561e9dc8221670f8` |
| 02 | `exports/02-proc2.md` | `devin --resume rune-chair --model swe-2-max-priority --export …/02-proc2.md` | 01:14 → 04:46 | Approval Handoff approval, all of Inception (2.2–2.9) | 117 | 626,298 B | `968c78c2b95aab6d98004dceb9a6067edaead187f55f9c98e2f2fdc4c52c0b1a` |
| 03 | `exports/03-proc3.md` | `devin --resume rune-chair --model swe-2-max-priority --export …/03-proc3.md` | 04:47 → 20:15 | All of Construction (u1, u2, u7, u3), close-out skips, Build and Test, Operation skips, `WORKFLOW_COMPLETED`, `/aidlc --status`, `/aidlc-issue-report`, `/exit` | 166 | 706,727 B | `79e626b2147e057d25ce7f5abae434260f54233a0b6e2a80a17c1140f361159a` |

Checkpoints (`15-checkpoints.md`) were taken at Ideation end, Inception end, and each Unit end; a CLI restart per Construction Unit was not done, so process 03 spans the whole Construction phase.

Limits:

- Export metadata token totals (e.g. 03: 15,166,188 prompt / 52,308 completion) differ from `sessions.db` totals (`05-usage-tokens.txt`). The export metadata appears to count only the parent chain's retained turns; `sessions.db` counts every assistant call including subagents. (Inference.)
- The audit recorded 25 `SESSION_COMPACTED` events. Some steps that the audit shows inside process 03 (for example the 18:44Z `aidlc engine state complete-workflow --help` refusal) do not appear verbatim in that export, which fits the CLI exporting the compacted conversation. Use the audit (`08-audit-extract.txt`) as the authoritative step record. (Inference.)

## Cited extract: issue-report privacy check

Process 03, step 156: “the report contains AI-DLC's records but not the Devin transcript.” Step 157 records a successful cover and a failing privacy check (`"ok": false`). Steps 158–159 show the conductor inspecting the audit-field shape and then cleaning fields in `safe.json`. Step 160 records the repeated check as `"ok": true, "hits": []`. See the [retained cover](11-issue-report-cover.md).
