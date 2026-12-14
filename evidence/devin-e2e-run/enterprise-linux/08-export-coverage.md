# Devin CLI export coverage

The first process started at 2026-12-14T00:23:51Z. All runs target `potent-lawyer` and use `swe-2-max-priority`. The CLI writes ATIF-v1.7 JSON, despite the requested `.md` suffix. Previous steps can appear again on resume; compaction resets the export's step sequence and drops earlier raw steps. Keep every numbered file.

| Turn | Export | Bytes | ATIF steps | Newly covered |
| --- | --- | ---: | ---: | --- |
| 1 | `export-01.md` | 616335 | 1–56 | Exact Enterprise intent; initialization; Intent Capture questions and answer-mode prompt. |
| 2 | `export-02.md` | 626471 | 57–61 | Intent Capture: chose Chat, displayed nine questions. |
| 3 | `export-03.md` | 668300 | 62–71 | Intent Capture: answered nine questions; consolidated summary presented for confirmation. |
| 4 | `export-04.md` | 689582 | 72–79 | Intent Capture: confirmed summary, generated intent statement and stakeholder map, and surfaced one assumption. |
| 5 | `export-05.md` | 713290 | 80–89 | Intent Capture: accepted and refined the assumption; framework asked for confirmation of the revised text. |
| 6 | `export-06.md` | 748055 | 90–100 | Intent Capture: accepted the revised assumption; product lead review returned READY with four minor findings; stage approval requested. |
| 7 | `export-07.md` | 798470 | 101–109 | Approved Intent Capture; Market Research began and presented nine questions. |
| 8 | `export-08.md` | 174427 | 1–27 (compacted) | Market Research: answered nine questions and was asked to confirm the summary. |
| 9 | `export-09.md` | 269258 | 28–50 | Market Research: confirmed summary, generated three research artifacts, and reached stage approval. |
| 10 | `export-10.md` | 522341 | 51–61 | Approved Market Research; Feasibility & Constraints began and asked ten questions. |
| 11 | `export-11.md` | 559075 | 62–71 | Feasibility: answered ten questions and was asked to confirm the summary. |
| 12 | `export-12.md` | 598712 | 72–81 | Feasibility: confirmed summary, generated assessment, constraints and RAID log, and reached approval. |
| 13 | `export-13.md` | 731240 | 82–90 | Approved Feasibility; Scope Definition began and asked ten questions. |
| 14 | `export-14.md` | 765720 | 91–99 | Scope Definition: answered ten questions and was asked to confirm the summary. |
| 15 | `export-15.md` | 793591 | 100–108 | Scope Definition: confirmed summary, generated scope and backlog, and reached approval. |
| 16 | `export-16.md` | 180562 | 1–13 (compacted) | Approved Scope Definition; Team Formation began and asked nine questions. |
| 17 | `export-17.md` | 212140 | 14–26 | Team Formation: answered nine questions; conductor recovered from using the read-only `log answers` command and asked to confirm the summary. |
| 18 | `export-18.md` | 263314 | 27–44 | Team Formation: confirmed summary, generated assessment, skill matrix and mob composition, and reached approval. |
| 19 | `export-19.md` | 448492 | 45–56 | Approved Team Formation; Rough Mockups began, selected the API-only branch, and asked eight questions. |
| 20 | `export-20.md` | 462155 | 57–64 | Rough Mockups: answered eight questions and was asked to confirm the summary. |
| 21 | `export-21.md` | 513488 | 65–76 | Rough Mockups: confirmed summary, generated diagrams, and reached approval with one major and five minor findings. |
| 22 | `export-22.md` | 577637 | 77–91 | Rough Mockups: approval with a required fix went through a revision and re-review; the corrected artifacts reached approval again. |
| 23 | `export-23.md` | 628459 | 92–100 | Approved revised Rough Mockups; Approval & Handoff began and asked eight phase-gate questions. |
| 24 | `export-24.md` | 640264 | 101–107 | Approval & Handoff: answered the eight questions and was asked to confirm the summary. |
| 25 | `export-25.md` | 682333 | 108–118 | Approval & Handoff: confirmed summary, compiled three handoff artifacts, and reached the Ideation approval gate. |
| 26 | `export-26.md` | 806728 | 119–140 | Approved the Ideation gate; verified transition, then stopped at the first Practices Discovery interview in Inception, with ten questions pending. |

The headless host reports native `ask_user_question` as canceled on exit (e.g. export 03, step 70); this is a print-mode transport limitation. The canonical question and choices are in the export, and the subsequent resumed plain-text answer is logged in `answer-log.jsonl`.

The 26 numbered exports total 14,690,439 bytes (174,427–806,728 bytes each). The answer log has 25 verbatim entries; 24 match user messages in their corresponding export. Turn 16 compacted away all raw user steps, but its exact reply is preserved in the checkpoint audit as **Person Reply**.

## Inception

From turn 27 the raw ATIF JSON uses its native `.json` suffix.

| Turn | Export | Bytes | Stage coverage |
| --- | --- | ---: | --- |
| 27 | `export-27.json` | 820846 | Practices Discovery: answered ten pending questions; consolidated summary awaited confirmation. |
| 28 | `export-28.json` | 855350 | Practices Discovery: confirmed summary, integrated specialist material, and reached the affirmation gate. |
| 29 | `export-29.json` | 251233 | Affirmed Practices Discovery; promoted standing rules; Requirements Analysis began and asked ten questions (compacted export). |
| 30 | `export-30.json` | 265862 | Requirements Analysis: answered ten questions and was asked to confirm the summary. |
| 31 | `export-31.json` | 452699 | Requirements: confirmed summary, generated requirements and traceability, recovered review recording, and reached approval with a NOT-READY verdict. |
| 32 | `export-32.json` | 504664 | Requirements: requested correction of the withdrawal cutoff; revised requirements reached READY, with one minor residual. |
| 33 | `export-33.json` | 607587 | Approved revised Requirements Analysis; User Stories began and presented five planning questions. |
| 34 | `export-34.json` | 616607 | User Stories: answered the five questions and was asked to confirm the summary. |
| 35 | `export-35.json` | 709804 | User Stories: confirmed plan, gathered ensemble reviews, and asked who may submit and how to handle token expiration in tests. |
| 36 | `export-36.json` | 256159 | User Stories: answered two ensemble questions; integrated the findings; appended answers invalidated the original summary, so the revised summary was shown (compacted export). |
| 37 | `export-37.json` | 309027 | User Stories: confirmed the revised summary; independent review returned READY with one Major and three Minors; resolved the Minors and surfaced Q8 about pre-role-change submissions. |
| 38 | `export-38.json` | 357213 | User Stories: answered Q8, incorporated ownership across role changes, and opened the updated summary confirmation. |
| 39 | `export-39.json` | 405608 | User Stories: reconfirmed, resolved the promoted-submitter audit visibility finding, recorded READY and opened the stage approval gate. |
| 40 | `export-40.json` | 487149 | User Stories: approved and advanced; Refined Mockups: opened seven-question interview on API developer experience. |
| 41 | `export-41.json` | 511859 | Refined Mockups: answered all seven questions and opened the summary confirmation. |
| 42 | `export-42.json` | 584240 | Refined Mockups: confirmed summary, generated artifacts, resolved all five review findings, recorded READY, and opened stage approval. |
| 43 | `export-43.json` | 622410 | Refined Mockups: approved and advanced; Domain Design: opened the seven-question component interview. |
| 44 | `export-44.json` | 644480 | Domain Design: answered all seven questions and opened the summary confirmation for eight components. |
| 45 | `export-45.json` | 282485 | Domain Design: confirmed summary, generated artifacts, repaired eleven first-pass findings, then opened the READY gate with four disclosed residuals. |
| 46 | `export-46.json` | 372107 | Domain Design: approved with downstream follow-ups; Units Generation: opened the five-question decomposition interview. |
| 47 | `export-47.json` | 397706 | Units Generation: answered all five questions, corrected the proposed language to Python, and opened summary confirmation. |
| 48 | `export-48.json` | 534323 | Units Generation: confirmed summary, generated eleven Units including a shared foundation, resolved six first-pass findings, and opened the READY gate with four residuals. |
| 49 | `export-49.json` | 571319 | Units Generation: approved with downstream follow-ups; Contract Design: opened the seven-question external and internal contract interview. |
| 50 | `export-50.json` | 583975 | Contract Design: answered all seven questions, carried forward cross-stage constraints, and opened summary confirmation. |
| 51 | `export-51.json` | 675214 | Contract Design: confirmed summary, generated nine contracts, repaired eleven first-pass findings, then opened the READY gate with five residuals, including an admin-only scope mismatch. |
| 52 | `export-52.json` | 718205 | Contract Design: requested changes; verified all five repairs including admin-only user reads; revised gate surfaced four new findings, including the unscoped snapshot read. |
| 53 | `export-53.json` | 750544 | Contract Design: requested changes again; verified all four repairs including tenant-scoped snapshot lookup; opened READY with one residual on the decide/withdraw race. |
| 54 | `export-54.json` | 806778 | Contract Design: approved with explicit race handling follow-up; Delivery Planning: opened six-question interview on Bolt sequencing and verification. |
| 55 | `export-55.json` | 826760 | Delivery Planning: answered all six questions, added full-schema and race regression checks, and opened summary confirmation. |
| 56 | `export-56.json` | 209374 | Delivery Planning: confirmed summary, generated four artifacts, audited phase traceability, and opened the per-Unit verification command gate. |
| 57 | `export-57.json` | 232832 | Delivery Planning: approved the verification command, added B1 prerequisites, and opened the stage approval gate after the phase traceability check. |
| 58 | `export-58.json` | 244272 | Delivery Planning: approved; Inception complete; paused at the first Construction question (who builds the Units). |

## Construction

| Turn | Export | Bytes | Stage coverage |
| --- | --- | ---: | --- |
| 59 | `export-59.json` | 303839 | Construction staffing: selected solo execution; Functional Design for u0-foundation: opened six-question interview. |
| 60 | `export-60.json` | 314337 | Functional Design for u0-foundation: answered six kernel design questions and opened summary confirmation. |
| 61 | `export-61.json` | 380724 | Functional Design for u0-foundation: generated design and traceability artifacts; guard required a new Unit-scoped confirmation. |
| 62 | `export-62.json` | 560552 | Functional Design for u0-foundation: reconfirmed and completed review; affirmed walking skeleton; NFR Requirements opened five questions. |
| 63 | `export-63.json` | 570825 | NFR Requirements for u0-foundation: answered five stack and requirements questions; opened summary confirmation. |
| 64 | `export-64.json` | 681845 | NFR Requirements for u0-foundation: confirmed, revised stack and security requirements to READY; NFR Design opened four questions. |
| 65 | `export-65.json` | 691509 | NFR Design for u0-foundation: answered mechanism questions; opened summary confirmation. |
| 66 | `export-66.json` | 776410 | NFR Design for u0-foundation: confirmed and resolved four review findings; Infrastructure Design opened three local verification questions. |
| 67 | `export-67.json` | 786147 | Infrastructure Design for u0-foundation: answered local verification questions and opened summary confirmation. |
| 68 | `export-68.json` | 400073 | Infrastructure Design for u0-foundation: confirmed and repaired findings; Code Generation opened the formal plan approval gate. |
| 69 | `export-69.json` | 662450 | Code Generation for u0-foundation: approved plan, built kernel and dev environment, ran 76 tests, recorded READY, and opened the verified Unit checkpoint. |
| 70 | `export-70.json` | 687485 | u0-foundation verified checkpoint: approved, recorded reviewer-independence correction, and opened the ordinary checkpoint pacing choice. |
| 71 | `export-71.json` | 629958 | Selected automatic ordinary checkpoints. u1-observability advanced through Functional Design, NFR Requirements, and NFR Design; conductor answered some gates itself. Restored gated mode; Infrastructure Design stopped for an attended summary. |
| 72 | `export-72.json` | 701511 | Confirmed u1 Infrastructure Design; completed its review. Gated mode exposed the consequential missing human Functional Design summary; the engine reopened that stage. |
| 73 | `export-73.json` | 723352 | Requested changes and reopened the u1 Functional Design interview with corrected telemetry dependencies. |
| 74 | `export-74.json` | 741015 | Answered all six reopened u1 Functional Design questions and opened the attended summary confirmation. |
| 75 | `export-75.json` | 230699 | Confirmed the attended summary; review freeze prevented fresh writes and the engine reopened the same recovery gate. |
| 76 | `export-76.json` | 558276 | Requested changes; reopened only u1 through the documented recovery command; re-reviewed Functional Design to READY; reopened NFR Requirements interview. |
| 77 | `export-77.json` | 586596 | Answered all six reopened u1 NFR Requirements questions and opened attended summary confirmation. |
| 78 | `export-78.json` | 686432 | Confirmed u1 NFR Requirements; review found one Major and four Minors; READY recording froze outputs and opened Unit-only recovery. |
| 79 | `export-79.json` | 755356 | Reopened u1 NFR Requirements only, kept checks on, resolved the Major and advanced to the reopened NFR Design interview. |
| 80 | `export-80.json` | 775070 | Answered all six reopened u1 NFR Design questions, bounded metric labels and in-flight probes, and opened summary confirmation. |
| 81 | `export-81.json` | 305381 | Confirmed u1 NFR Design; refreshed artifacts and reviewed; reopened the Infrastructure Design interview. |
| 82 | `export-82.json` | 327563 | Answered all four reopened u1 Infrastructure Design questions and opened summary confirmation. |
| 83 | `export-83.json` | 426835 | Confirmed u1 Infrastructure Design; reviewer returned READY with four findings, but review-freeze recovery was required. |
| 84 | `export-84.json` | 557885 | Reopened and completed u1 Infrastructure Design with checks on; Code Generation presented the observability plan. |
| 85 | `export-85.json` | 261497 | Requested plan changes; fixed readiness probe bounds and recovered plan revision routing; revised approval gate opened. |
| 86 | `export-86.json` | 258966 | Approved u1 code plan; built observability; cleared review handoff issue, recorded READY, and opened the Unit checkpoint after 129 tests passed. |
| 87 | `export-87.json` | 465090 | Approved the verified u1 checkpoint; opened u2-authentication Functional Design with six questions. |
| 88 | `export-88.json` | 485002 | Answered u2 Functional Design questions on credential handling and isolation; opened attended confirmation. |
| 89 | `export-89.json` | 726169 | Confirmed u2 Functional Design; reviewed it to READY and opened the NFR Requirements interview. |
| 90 | `export-90.json` | 745123 | Answered u2 NFR Requirements questions, clarified concurrent token rotation, and opened summary confirmation. |
| 91 | `export-91.json` | 261898 | Confirmed u2 NFR Requirements; reviewer found a critical rotation race; a repair earned READY with a remaining Major and froze the stage pending recovery. |
| 92 | `export-92.json` | 498875 | Reopened u2 NFR Requirements; fixed the race design and re-reviewed to READY, but review freeze blocked remaining repairs; conductor also changed an upstream Contract Design enum and exposed drift. |
| 93 | `export-93.json` | 586419 | Reopened u2 NFR Requirements again, fixed the carried findings before review, recorded READY, and opened the NFR Design interview. |
| 94 | `export-94.json` | 615910 | Answered u2 NFR Design questions; clarified the operator credential path, caller-owned transaction lock, and revoke semantics; opened summary confirmation. |
| 95 | `export-95.json` | 633299 | First u2 NFR Design confirmation was not accepted because the receipt needed to follow a file write; the summary was re-presented. |
| 96 | `export-96.json` | 802068 | Confirmed u2 NFR Design; repaired actor-vs-target credential observation; READY carried role-change and contextvar ownership findings; opened Infrastructure Design. |
| 97 | `export-97.json` | 819501 | Answered u2 Infrastructure Design, carried both NFR Design Majors to code-plan approval, and opened summary confirmation. |
| 98 | `export-98.json` | 838030 | u2 Infrastructure Design confirmation required a renewed ask after the answer-file write; the same summary was re-presented. |
| 99 | `export-99.json` | 427338 | Confirmed u2 Infrastructure Design; recorded READY, then opened Code Generation plan approval with explicit resolutions for role changes and context ownership. |
| 100 | `export-100.json` | 731625 | Approved and built u2; repaired traceability row paths/schema, reviewed READY with three Minors, ran the checkpoint verification (187 passed), and opened Unit approval. |
| 101 | `export-101.json` | 234157 | Requested u2 fixes; strict policy routed to u0 skeleton re-review and reapproval after u2's kernel-seam edits; verification reported 187 passed. |
| 102 | `export-102.json` | 460420 | Requested u0 secrets-safe settings validation and review repairs; the engine re-walked the skeleton and opened revised code-plan approval. |
| 103 | `export-103.json` | 541518 | Corrected the Pydantic redaction claim and re-presented the u0 code plan with a sanitized startup boundary. |
| 104 | `export-104.json` | 229765 | Approved and built the u0 repairs; refreshed all five stage reviews, verified 197 passing tests and reopened skeleton approval. |
| 105 | `export-105.json` | 295679 | Reapproved u0; strict serial reconciliation reopened u1's Unit checkpoint after shared-fixture/kernel changes, reviewed READY and verified 197 tests. |
| 106 | `export-106.json` | 514567 | Reapproved u1; resumed u2 repair and opened revised Code Generation plan approval for all three requested fixes. |
| 107 | `export-107.json` | 771109 | Built u2 repairs with five new regression tests; Code Generation READY, but post-reopen Functional Design review NOT-READY due to drift; asked for an attended recovery choice. |
| 108 | `export-108.json` | 337862 | Reopened u2 only, reconciled Functional Design with shipped interfaces and invariants, and opened revised Code Generation plan approval. |
| 109 | `export-109.json` | 865727 | Approved u2 reconciliation plan, refreshed five READY reviews, bound verification (202 passed), and opened Unit approval. |
| 110 | `export-110.json` | 324396 | Approved u2 checkpoint with findings carried; opened u3-audit Functional Design interview. |
| 111 | `export-111.json` | 345640 | Answered u3 Functional Design interview using recommended choices; opened summary confirmation. |
| 112 | `export-112.json` | 429538 | Confirmed u3 Functional Design; the receipt had to follow a file write, so the conductor re-presented the summary. |
| 113 | `export-113.json` | 513071 | Confirmed u3 Functional Design again; re-saved artifacts through observed file tools, reviewed READY, and opened NFR Requirements interview. |
| 114 | `export-114.json` | 532027 | Answered u3 NFR Requirements interview using recommended choices, clarifying immutability verification as the application role. |
| 115 | `export-115.json` | 611520 | Confirmed u3 NFR Requirements; independent review returned NOT-READY because the proposed grants cannot constrain the runtime superuser. Opened the enforcement decision. |
| 116 | `export-116.json` | 665543 | Selected the non-owner runtime role, revised u3 NFR Requirements and opened a fresh summary confirmation. |
| 117 | `export-117.json` | 732078 | Confirmed repaired NFR Requirements; review READY on iteration 2 and opened u3 NFR Design interview. |
| 118 | `export-118.json` | 758417 | Answered u3 NFR Design with recommended mechanisms and opened summary confirmation. |
| 119 | `export-119.json` | 475932 | Confirmed u3 NFR Design, accepted READY with carries and opened Infrastructure Design. |
| 120 | `export-120.json` | 502798 | Answered u3 Infrastructure Design using recommended choices; carried the session-factory binding to Code Generation and opened confirmation. |
| 121 | `export-121.json` | 731668 | Confirmed u3 Infrastructure Design; review READY with carries; opened Code Generation plan approval for non-owner grant proof, session binding and fixture wiring. |
| 122 | `export-122.json` | 388622 | Approved and built u3; 288 tests reported by developer, Code Generation review READY with six Minors; official checkpoint status was ready but verification and approval were not yet bound. |
| 123 | `export-123.json` | 420534 | Ran official u3 checkpoint verification (288 passed) and bound the attended approval question without starting another Unit. |
| 124 | `export-124.json` | 430567 | Approved u3 through its official checkpoint only; no subsequent Unit or stage was started. |
| 125 | `export-125.json` | 581249 | Recorded requested Unit and stage skips, re-composed out Build and Test, CI Pipeline and Operation, and reached WORKFLOW_COMPLETED in Construction. |
