# 01 — Stage and Unit durations (from the audit, wall clock UTC)

Run: WORKFLOW_STARTED 2026-12-14T00:26:55Z → WORKFLOW_COMPLETED 2026-12-14T20:09:17Z = 19h42m22s

## Stage-level (STAGE_STARTED → STAGE_COMPLETED/STAGE_SKIPPED)

Construction per-unit stages (Functional Design … Infrastructure Design) open at 04:44Z and close only after every Unit has passed them, so their stage-level duration spans the whole Construction loop; see the Unit table for real work time.

| # | Stage | Phase | Start | End | Duration | Result |
|---|---|---|---|---|---|---|
| 1 | workspace-scaffold | initialization | 2026-12-14T00:26:55Z | 2026-12-14T00:26:55Z | 0h00m00s | completed |
| 2 | workspace-detection | initialization | 2026-12-14T00:26:55Z | 2026-12-14T00:26:55Z | 0h00m00s | completed |
| 3 | state-init | initialization | 2026-12-14T00:26:55Z | 2026-12-14T00:26:55Z | 0h00m00s | completed |
| 4 | intent-capture | ideation | 2026-12-14T00:26:55Z | 2026-12-14T00:41:22Z | 0h14m27s | completed |
| 5 | market-research | ideation | 2026-12-14T00:41:22Z | 2026-12-14T00:51:25Z | 0h10m03s | completed |
| 6 | feasibility | ideation | 2026-12-14T00:51:25Z | 2026-12-14T01:00:06Z | 0h08m41s | completed |
| 7 | scope-definition | ideation | 2026-12-14T01:00:06Z | 2026-12-14T01:06:01Z | 0h05m55s | completed |
| 8 | team-formation | ideation | 2026-12-14T01:06:01Z | 2026-12-14T01:07:27Z | 0h01m26s | skipped |
| 9 | rough-mockups | ideation | 2026-12-14T01:07:27Z | 2026-12-14T01:07:53Z | 0h00m26s | skipped |
| 10 | approval-handoff | ideation | 2026-12-14T01:07:53Z | 2026-12-14T01:14:32Z | 0h06m39s | completed |
| 11 | practices-discovery | inception | 2026-12-14T01:14:32Z | 2026-12-14T01:38:58Z | 0h24m26s | completed |
| 12 | requirements-analysis | inception | 2026-12-14T01:38:58Z | 2026-12-14T01:49:15Z | 0h10m17s | completed |
| 13 | user-stories | inception | 2026-12-14T01:49:15Z | 2026-12-14T02:37:28Z | 0h48m13s | completed |
| 14 | refined-mockups | inception | 2026-12-14T02:37:28Z | 2026-12-14T03:02:42Z | 0h25m14s | completed |
| 15 | domain-design | inception | 2026-12-14T03:02:42Z | 2026-12-14T03:41:07Z | 0h38m25s | completed |
| 16 | units-generation | inception | 2026-12-14T03:41:07Z | 2026-12-14T04:02:14Z | 0h21m07s | completed |
| 17 | contract-design | inception | 2026-12-14T04:02:14Z | 2026-12-14T04:40:35Z | 0h38m21s | completed |
| 18 | delivery-planning | inception | 2026-12-14T04:40:35Z | 2026-12-14T04:44:31Z | 0h03m56s | completed |
| 19 | functional-design | construction | 2026-12-14T04:44:31Z | 2026-12-14T19:50:17Z | 15h05m46s | completed |
| 20 | nfr-requirements | construction | 2026-12-14T19:50:17Z | 2026-12-14T19:51:28Z | 0h01m11s | completed |
| 21 | nfr-design | construction | 2026-12-14T19:51:28Z | 2026-12-14T19:52:19Z | 0h00m51s | completed |
| 22 | infrastructure-design | construction | 2026-12-14T19:52:19Z | 2026-12-14T19:53:10Z | 0h00m51s | completed |
| 23 | build-and-test | construction | 2026-12-14T19:53:10Z | 2026-12-14T20:08:42Z | 0h15m32s | completed |
| 24 | ci-pipeline | construction | 2026-12-14T20:08:42Z | 2026-12-14T20:08:56Z | 0h00m14s | skipped |
| 25 | deployment-pipeline | operation | 2026-12-14T20:08:56Z | 2026-12-14T20:09:09Z | 0h00m13s | skipped |
| 26 | environment-provisioning | operation | 2026-12-14T20:09:09Z | 2026-12-14T20:09:11Z | 0h00m02s | skipped |
| 27 | deployment-execution | operation | 2026-12-14T20:09:11Z | 2026-12-14T20:09:12Z | 0h00m01s | skipped |
| 28 | observability-setup | operation | 2026-12-14T20:09:12Z | 2026-12-14T20:09:13Z | 0h00m01s | skipped |
| 29 | incident-response | operation | 2026-12-14T20:09:13Z | 2026-12-14T20:09:14Z | 0h00m01s | skipped |
| 30 | performance-validation | operation | 2026-12-14T20:09:14Z | 2026-12-14T20:09:16Z | 0h00m02s | skipped |
| 31 | feedback-optimization | operation | 2026-12-14T20:09:16Z | 2026-12-14T20:09:17Z | 0h00m01s | skipped |

## Units (first unit-tagged audit row → unit-end GATE_APPROVED)

| Unit | First row | Unit-end gate | Duration | Result |
|---|---|---|---|---|
| u1-foundation | 2026-12-14T04:51:19Z | 2026-12-14T12:53:30Z | 8h02m11s | built (FD→NFR-R→NFR-D→Infra→Code Generation) |
| `(missing marker)` | 2026-12-14T08:01:41Z | — | — | not a Unit: 22 audit rows during u1 Code Generation carry `Unit: (missing marker)` (defect D13) |
| u2-audit-trail | 2026-12-14T10:21:42Z | 2026-12-14T13:19:11Z | 2h57m29s | built (FD→NFR-R→NFR-D→Infra→Code Generation) |
| u7-delivery-packaging | 2026-12-14T13:19:41Z | 2026-12-14T16:27:48Z | 3h08m07s | built (FD→NFR-R→NFR-D→Infra→Code Generation) |
| u3-identity-access | 2026-12-14T16:33:00Z | 2026-12-14T19:46:19Z | 3h13m19s | built (FD→NFR-R→NFR-D→Infra→Code Generation) |
| u4-approval-workflow | 2026-12-14T19:46:56Z | — | — | skipped by owner directive: functional-design, nfr-requirements, nfr-design, infrastructure-design (+ code-generation via recompose) |
| u6-tenant-administration | 2026-12-14T19:48:39Z | — | — | skipped by owner directive: functional-design, nfr-requirements, nfr-design, infrastructure-design (+ code-generation via recompose) |
| u5-expense-management | 2026-12-14T19:48:44Z | — | — | skipped by owner directive: functional-design, nfr-requirements, nfr-design, infrastructure-design (+ code-generation via recompose) |
