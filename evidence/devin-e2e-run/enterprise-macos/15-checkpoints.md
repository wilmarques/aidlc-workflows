# 15 — Checkpoints (read-only captures taken during the run)

Each checkpoint holds aidlc-state.md, the full audit, an aidlc/ tarball (sessions excluded), git log/status/tree, and sessions.db totals. The raw checkpoint folders stay on the run host; this table lists the totals they recorded.

| Checkpoint | Captured (UTC) | Calls (dedup) | Input tokens | Output tokens | ACU | Credit |
|---|---|---|---|---|---|---|
| 00-pre-run | 2026-12-14T00:27:21Z | 6 | 38368 | 1407 | — (calibration call before run) | — |
| 01-ideation-end | 2026-12-14T01:14:02Z | 237 | 466396 | 119370 | 0.0 | 0 |
| 02-inception-end | 2026-12-14T04:44:51Z | 894 | 3042167 | 880122 | 0.0 | 0 |
| 03-u1-foundation-end | 2026-12-14T10:20:19Z | 1945 | 8955100 | 2042460 | 0.0 | 0 |
| 04-u2-audit-trail-end | 2026-12-14T13:21:30Z | 2616 | 11760781 | 2622398 | 0.0 | 0 |
| 04-u2-codegen-gate-premature | 2026-12-14T13:03:32Z | 2523 | 11521411 | 2571605 | 0.0 | 0 |
| 05-u7-delivery-packaging-end | 2026-12-14T16:30:40Z | 3097 | 14486568 | 3105034 | 0.0 | 0 |
| 06-construction-end-workflow-completed | 2026-12-14T20:15:12Z | 3995 | 17844493 | 3782784 | 0.0 | 0 |

`04-u2-codegen-gate-premature` was taken when the u2 Code Generation gate first opened (13:03Z); the engine then found a stale review receipt and ran a re-review before the real u2 close (13:19Z).
