# Devin Enterprise E2E — Linux

This live run used the Enterprise intent to build a multi-tenant FastAPI expense-approval API. At the user's later direction, it ended after the approved Audit Unit; it did not ship the full service.

## Environment and commands

- Ubuntu 22.04.5 LTS, kernel 6.8.0-1060-aws, x86-64; Python 3.12.16; Docker Compose 5.8.0.
- Harness source: `wilmarques/aidlc-workflows` at `63479281e` on `feat/devin-harness`. Built with `bun scripts/package.ts` and `bun scripts/build-binaries.ts`. The managed offline installation refused with `FAIL offline source is missing aidlc-release.intoto.jsonl`. The run used the standalone native binary and its staged runtime; `aidlc config --harness devin --yes` configured the scratch project. No harness patches were made during the run.
- Devin `3000.17.16 (fd34b432f577)`; AI-DLC `2.12.0 (runtime 2.12.0)`; session `potent-lawyer`; CLI pin `swe-2-max-priority`. The final database also lists `swe-2-medium` in generation metadata, so subsequent generations were not all on the pinned model.
- All turns used `devin -p <answer> --model swe-2-max-priority --respect-workspace-trust false --permission-mode dangerous --export <absolute path>`. Turns 2–125 added `--resume potent-lawyer` and logged exact reply text before sending. The environment put the staged binary first in PATH and set `AIDLC_INSTALL_ROOT`, `AIDLC_OFFLINE=1` and `AIDLC_DEVIN_USAGE=1`.
- Status: `aidlc engine status --devin-usage-session potent-lawyer` (read-only equivalent to issuing a new `/aidlc --status` turn). Final diagnostics: `aidlc --doctor`, then `aidlc engine issue-report collect --project . --since 2026-12-14T00:23:51Z --until 2026-12-14T19:50:00Z`, `cover --out <report>` and `check --out <report>`. No issue was submitted.

## Evidence index

| Files | Contents |
| --- | --- |
| `01-*` to `03-*` | Checkpoint status and SQLite token/ACU/credit captures |
| `04-*` to `06-*` | Final state extract, intent registry, Doctor, pytest and quality checks |
| `07-*`, `08-*` | 124 attended turn replies and sizes/stage coverage for all 125 exports |
| `09-*`, `10-*` | Live status and phase observations |
| `11-*` | Issue collection/check output and the generated cover describing the untracked safe JSON bundle |
| `12-*` to `16-*` | Selected audit fields, original export hashes, actual completion commands/refusals, terminal export excerpt and stage timings |
| `MANIFEST.sha256` | Checksums for this folder's published files |
| `ORIGINALS.sha256` | Checksums of the removed state snapshot and issue-report bundle (not tracked) |

The raw recordings and phase snapshots remain local in the sibling capture directory; the final snapshot includes the full audit, raw final export and command captures. The report uses excerpts and hashes rather than publishing 67.8 MB of raw CLI traces, which can contain local paths, scratch connection details, and tool payloads. The live screenshot also remains local because it was captured full-screen without path redaction. Shared captures redact personal paths; the command transcripts preserve engine arguments and order.

Usage came from a read-only transaction in `~/.local/share/devin/cli/sessions.db`. It aggregates assistant `message_nodes.chat_message.metadata.metrics` grouped by `message_nodes.session_id` and `chat_message.message_id`; duplicate records must agree. Model IDs come from `sessions.model` and `chat_message.metadata.generation_model`. Raw `total_acu_cost` and `total_credit_cost` come from `sessions.metadata` JSON, selected by `sessions.id`. They are not verified billing.
