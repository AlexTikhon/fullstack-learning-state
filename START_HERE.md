# START HERE — Full-Stack Learning State

**Snapshot version:** `0.1.53`  
**Status:** `SPRINT_IN_PROGRESS` — S04 original five-day guided learning complete; independent acceptance pending; both requested frontend study sessions ended and recorded separately pending A classification
**Last verified checkpoint:** Requested frontend Day 7 session ended after 90 confirmed minutes, four guided blocks covered; final integrated question NOT_RUN at learner stop request. 180 frontend minutes separate, 480 core unchanged, no independent checks
**Last event applied:** `EVT-S04-FE-DAY7-GUIDED-0001` (sequence 47)
**Log checkpoint:** line 47; inspect only subsequent lines for pending events during recovery.  
**Active sprint:** `S04` — IN_PROGRESS, Dec 14–18; 900 originally planned minutes, 480 core confirmed; core study completed Dec 19; 180 FE minutes separate pending A classification; independent review pending (originally Dec 19)
**Next action:** A reconcile both recorded frontend sessions and separate D review schedule. Final integrated guided question NOT_RUN; no automatic continuation. Original core budget and all gates preserved.

> This is the **entry point**, not a complete learning history. Read the relevant files linked below only when they exist. Do not treat a planned path as an existing file.

## 1. Purpose

Keep **Global Learning** (skills, career directions, long-term development) and **Interview Lab** (5-day interview-oriented engineering sprints) consistent across temporary ChatGPT conversations.

This private repository is the **source of truth for explicitly saved, verified state**. Chat history and model memory are context aids, not substitutes for current saved records.

## 2. Current confirmed agreements

- **ChatGPT configuration:** one project (`full-stack`), five role chats G/A/B/C/D, shared Project Instructions v1.1 (learner-confirmed; individual chat settings not independently inspected).

- **Target:** Senior Full-Stack Engineering; broad preparation, not exclusive to DevsData.
- **Time allocation:** 25% Frontend, 50% Backend, 25% System Design / Cloud / DevOps / QA.
- **Typical stack:** TypeScript, React/Next.js, Node.js/NestJS, PostgreSQL, Redis, Docker, Kubernetes, CI/CD, AWS; compare with GCP when appropriate.
- **Interview Lab roles:** A = Architect/Tech Lead; B = Frontend; C = Backend; D = Practice/Reviewer.
- **Cadence:** Five-day, interview-oriented sprints. One primary vertical-slice deliverable per sprint. From S04: 180 min/study day, 900 min/five-day sprint; SQL 30 min/day within budget; Balanced activity allocation 50/30/10/10. Adaptive learning methodology v1.2 approved in event 36.
- **Decision format:** Context → Decision → Risk/Alternatives → Test.
- **Skill levels:** L1 to L6, from fundamentals to system-level architecture. Exact pass criteria belong in `protocol/OPERATING_RULES.md`.
- **Dual priority:** business/interview importance + verified proficiency. Unknown proficiency must remain `UNKNOWN`.
- **Learning guardrails:** short diagnosis before teaching, targeted corrections, no automatic full-topic repetition, verify independently.
- **Existing application:** User already has a project. No new training application is selected or authorized yet.

These are planning decisions, **not evidence of technical mastery**.

## 3. Source-of-truth index

| Scope | File | State |
| --- | --- | --- |
| Repository purpose and overview | [README.md](README.md) | VERIFIED |
| Session recovery | `START_HERE.md` | THIS FILE |
| Operating protocol | [protocol/OPERATING_RULES.md](protocol/OPERATING_RULES.md) | VERIFIED — v1.2 ACTIVE |
| Skills and evidence | [global/SKILLS_REGISTRY.yaml](global/SKILLS_REGISTRY.yaml) | VERIFIED — G S02 VALIDATED; prior scoped levels retained |
| Long-term learning roadmap | [global/ROADMAP.md](global/ROADMAP.md) | VERIFIED — DECEMBER STRATEGY / v1.2 |
| Career directions | [global/CAREER_VECTORS.md](global/CAREER_VECTORS.md) | VERIFIED — PROVISIONAL FRONTEND-LED TRANSITION RECOMMENDATION |
| Active sprint | [interview-lab/ACTIVE_SPRINT.yaml](interview-lab/ACTIVE_SPRINT.yaml) | VERIFIED — S04 IN_PROGRESS |
| Archived S03 snapshot | [interview-lab/reports/S03_STATE.yaml](interview-lab/reports/S03_STATE.yaml) | VERIFIED — closed, learning completed; acceptance unverified |
| Archived S02 snapshot | [interview-lab/reports/S02_STATE.yaml](interview-lab/reports/S02_STATE.yaml) | VERIFIED — closed NOT_DELIVERED; G validation event 26 |
| Archived S01 snapshot | [interview-lab/reports/S01_STATE.yaml](interview-lab/reports/S01_STATE.yaml) | VERIFIED — exact pre-S02 state; later validation and F01 in separate events |
| Completed sprint reports | [interview-lab/reports/S01.md](interview-lab/reports/S01.md) | VERIFIED — S01 PARTIAL; [template](interview-lab/reports/SPRINT_REPORT_TEMPLATE.md) |
| Architecture decisions | [architecture/decisions/ADR_TEMPLATE.md](architecture/decisions/ADR_TEMPLATE.md) | VERIFIED TEMPLATE — no accepted decisions |
| Initial diagnostic evidence | [global/reports/P1_INITIAL_BASELINE_2026-11-22.md](global/reports/P1_INITIAL_BASELINE_2026-11-22.md) | VERIFIED — P1 BASELINE |
| F01 retrospective | [interview-lab/reports/F01.md](interview-lab/reports/F01.md) | VERIFIED — COMPLETED, 60 minutes |
| Supplementary Node.js study | [Node.js report](interview-lab/reports/NODEJS_2026-11-28_29.md) | VERIFIED — completed 2026-11-28–29; conceptual evidence only |
| Day 1 evidence | [S02 Day 1 report](interview-lab/reports/S02_DAY1.md) | VERIFIED — guided study only |
| Day 2 evidence | [S02 Day 2 report](interview-lab/reports/S02_DAY2.md) | VERIFIED — guided study only |
| Day 3 evidence | [S02 Day 3 report](interview-lab/reports/S02_DAY3.md) | VERIFIED — guided study only |
| Day 4 evidence and reviewer handoff | [S02 Day 4 report](interview-lab/reports/S02_DAY4.md) | VERIFIED — guided study only; architecture defense omitted |
| Day 5 guided revision | [S02 Day 5 revision](interview-lab/reports/S02_DAY5_REVISION.md) | VERIFIED — 60 minutes; 8/10 guided; independent review recorded in closure |
| S02 closure | [interview-lab/reports/S02.md](interview-lab/reports/S02.md) | VERIFIED — NOT_DELIVERED; G report-based validation complete |
| Wipro frontend preparation | [Wipro report](interview-lab/reports/WIPRO_FE_2026-12-05_06.md) | VERIFIED RECORD — learner-reported, approximately 300 minutes |
| S03 Day 1 evidence | [S03 Day 1 report](interview-lab/reports/S03_DAY1.md) | VERIFIED RECORD — guided study, 120 confirmed minutes |
| S03 Day 2 evidence | [S03 Day 2 report](interview-lab/reports/S03_DAY2.md) | VERIFIED RECORD — guided study, 120 confirmed minutes |
| S03 Day 3 evidence | [S03 Day 3 report](interview-lab/reports/S03_DAY3.md) | VERIFIED RECORD — guided study, 120 confirmed minutes; pilot NOT_RUN |
| S03 Day 4 evidence | [S03 Day 4 report](interview-lab/reports/S03_DAY4.md) | VERIFIED RECORD — guided study, 120 confirmed minutes |
| Supplementary Next.js study | [Next.js report](interview-lab/reports/NEXTJS_2026-12-12.md) | VERIFIED RECORD — 90 confirmed minutes; final conceptual 37/50 |
| Comprehensive backend diagnostic | [Dec 13 report](interview-lab/reports/BACKEND_DIAGNOSTIC_2026-12-13.md) | VERIFIED RECORD — 60 confirmed minutes, 175/290, no formal sprint acceptance or canonical promotion |
| S03 closure | [interview-lab/reports/S03.md](interview-lab/reports/S03.md) | VERIFIED — 5/5 study days; 0/6 acceptance |
| Event history | [logs/events.jsonl](logs/events.jsonl) | VERIFIED — 47 events, latest EVT-S04-FE-DAY7-GUIDED-0001 |

**Rule:** update this index only after a corresponding GitHub write has succeeded **and** the file has been read back.

## 4. Recovery steps for any new chat

1. Read this file from repository `AlexTikhon/fullstack-learning-state` on its default branch. Confirm current commit/source rather than guessing.
2. Identify the active domain (Global Learning, Architecture, FE, BE or Practice).
3. Read only its relevant VERIFIED files: current skills, sprint state, applicable ADRs. Do **not** ingest the entire historical event log by default.
4. Confirm `Last event applied` against new events when the event log exists. If there is a mismatch, do not silently overwrite state.
5. State: **known facts**, **unknown or unverified items**, **next permitted action**. Resume from the last confirmed checkpoint.
6. When files cannot be accessed, explicitly report the limitation. Do not fabricate recovered scores, levels, sprints, or decisions.

## 5. Current learning state

- **Skills Registry:** 26 required skills, weighted independent-probe coverage 79% (breadth, not readiness), reviewer-reported narrow L2 for DB-02/DB-03 validated by G against the S01 report. Original raw D answers not directly re-inspected. G validated S02 reviewer observations without new levels; coverage remains 79%. **No canonical target L4/L5 passed**, verified progress 0%, interview readiness UNKNOWN.
- **Sprint delivery progress:** S01 closed PARTIAL: revised conceptual CC01–CC05 2/5 passed (40%), 1/4 critical criteria passed. Original AC01–AC05 remain DEFERRED and unpassed; no PostgreSQL runtime implementation or integration tests executed. At least 360 learner-confirmed study minutes; Days 4–5 time UNKNOWN.
- **Interview readiness percentage:** not measured.
- **Open learning blockers:** DB-01, BE-07 committed-state assertions, DB-03 visibility, BE-01 I/O/CPU and cancellation, DI-token and API-error scoped exits BLOCKED; architecture defense DIAGNOSED. See S02 report; prior validated scoped levels remain unchanged.
- **Current work:** F01 completed on 2026-11-27, 60 learner-confirmed minutes; all topic clusters reviewed, DB-01 coached checkpoint 6/10, BE-07 check declined, ARCH-01 not independently assessed. No new verified levels. Combined S01 + F01 confirmed time 420 minutes; S01 days 4–5 unknown. See [F01 report](interview-lab/reports/F01.md).
- **Supplementary study:** Node.js, 2026-11-28–29, outside sprints; 40 graded conceptual tasks (246/400), final assessment 31/50. Runtime I/O/CPU distinction and promise cancellation remain open blockers; no independent implementation or canonical promotion. Actual minutes UNKNOWN. See [report](interview-lab/reports/NODEJS_2026-11-28_29.md).
- **Supplementary frontend study:** Wipro L1 React JS Developer interview preparation through December 5 and on December 6; approximately 300 learner-estimated minutes total, daily split unknown. JavaScript, React hooks/state, async search and recursive TypeScript tree; mixed guided practice, no independent promotion. Prior confirmed minimum 895 minutes remains separate from this estimate; combined recorded amount approximately 1195 minutes, exact total unknown. [Report](interview-lab/reports/WIPRO_FE_2026-12-05_06.md).
- **Career directions:** CV-01 remains long-term target; CV-03 recommended provisionally for near-term interview positioning; CV-05 exploratory. No formal target change, ranking or market study; learner approval required.
- **Roadmap:** v1.2 approved; S04 Dec 14–18 infrastructure/background workflow, S05 Dec 21–25 security/reliability, S06 candidate Dec 28–31 integrated design. Dates conditional on availability and scope approval. Prior DB-01 pilot NOT_RUN and must not be repeated; all prior scoped levels/gates retained.
- **Templates:** ADR and sprint-report templates verified; no accepted application ADR or completed sprint recorded.
- **Acceptance tests:** T1 integrity (10/10 checks), T2 event append and single materialization, T3 duplicate replay skipped without a write plus stale blob SHA rejected with HTTP 409, T4 recovery from intentionally paused multi-file sync at both event-only and event-plus-state stages. These were administrative tests; no skill or delivery metrics changed.
- **T5:** learner-provided fresh-chat report matched the verified pinned GitHub state; accepted in event `EVT-BOOTSTRAP-0003`. All five acceptance scenarios passed.
- **S02:** CLOSED NOT_DELIVERED: 0/6 conceptual criteria passed, five independent checks (5.6/10), AC04 deferred under DB-01 gate; two critical failed, one deferred. 475 confirmed minutes minimum (430 prior including revision + 45 assessment); exact total unknown. All four experiments NOT_RUN. Guided MCQ 44/68, not mastery. DB-01 independent exit consumed; no further S02 correction. Positive scoped CPU and shared-use-case observations accepted as reviewer-reported partial evidence by G; no L3+ or canonical promotion. [Closure report](interview-lab/reports/S02.md).
- **S03:** Approved 600-minute bounded architecture exercise, Express/TypeScript/Node/PostgreSQL and conceptual AWS. DB-01 pilot conditional (40 min including 5-min preflight, one D transfer); AC04 deferred pending relevant gates. No new application, paid cloud resources or broad remediation. S04 AWS continuation proposed only; G owns roadmap. Prior history preserved.
- **S03 Day 1:** Completed all five guided topics and advanced review; 120 confirmed minutes, guided mean 8.5/10. Schedule shifted to Dec 8–12. Local ARCH-01/BE-03 layer ownership gap BLOCKED after two corrections; no independent exit or runtime evidence. Acceptance 0/6, AC04 deferred; canonical metrics unchanged. Historical confirmed minimum increases from 895 to 1015 minutes; Wipro estimate remains separate.
- **S03 Day 2:** Completed five guided topics and advanced review; 120 confirmed minutes; guided mean 9.1/10 (main 8.8, advanced 9.4). Cumulative 240/600 minutes, two of five days (40% schedule coverage), mean 8.8/10. Repository parameter gap DIAGNOSED; local layer ownership remains BLOCKED; authoritative pricing local correction limit conservatively exhausted. No execution or independent verification; acceptance 0/6, AC04 deferred, canonical metrics unchanged. Historical confirmed minimum 1135 minutes; Wipro estimate separate.
- **S03 Day 3:** Guided consistency/reliability and advanced review complete; 120 confirmed minutes; main 8.4, advanced 8.2 (one UNKNOWN excluded), combined 8.3/10; three-day mean 8.63/10. Cumulative 360/600 minutes, 3/5 days (60% schedule coverage). Pilot NOT_RUN; runtime unavailability reported, no command output or preflight duration evidenced, no D transfer. SQS lifecycle and lease renewal local correction limits exhausted; Saga and fan-out gaps DIAGNOSED. Acceptance 0/6, AC04 deferred; no canonical changes. Historical confirmed minimum 1255 minutes; Wipro estimate separate.
- **S03 Day 4:** Guided production backend/AWS and advanced review complete; 120 confirmed minutes total, mean 7.4/10 (base 7.0, advanced 7.8), four-day mean 8.33. Cumulative 480/600, 4/5 days (80% schedule coverage); historical confirmed minimum 1375 minutes, Wipro estimate separate. No runtime or independent evidence; AWS official-doc verification not performed in session. Acceptance 0/6, AC04 deferred; canonical metrics unchanged.
- **S03 Day 5 — Next.js (Dec 12):** 90 confirmed minutes (120 planned), final same-session conceptual 37/50 (74%). Originally logged separately, reclassified as Day 5 by explicit learner confirmation in event 35; no duplicate minutes. All prior Next.js gaps preserved. No execution or independent sprint acceptance.
- **Comprehensive backend diagnostic (Dec 13):** learner chose separate S01–S03 conceptual review instead of formal S03-T06; 29 scored, one skipped, 175/290 (60.3%), 175/300 planned (58.3%), three scores >=8, no initial hints. 60 confirmed minutes outside sprint; historical confirmed minimum 1525 minutes (25h25), Wipro ~300 estimated separately. No runtime/implementation evidence, no canonical changes. Learner requests 30 minutes SQL per study day within sprint budget, practical testing essentials and full system design recheck after 2–3 sprints toward end of December. See [report](interview-lab/reports/BACKEND_DIAGNOSTIC_2026-12-13.md).
- **S03 closure:** learning phase COMPLETED, 5/5 days, 570/600 minutes (95% of budget). Original formal review omitted, five criteria unassessed and AC04 gated/deferred, 0/6 accepted; delivery NOT_DELIVERED. Dec 13 diagnostic remains separate (60 minutes, 175/290). Historical confirmed minimum remains 1525 minutes. No level changes. See [closure report](interview-lab/reports/S03.md).
- **Methodology v1.2:** decision-first adaptive engineering, independent complexity dimensions, non-compensatory assessment, real architecture exposure, retention/transfer, company-context modeling. Original mentor company taxonomy unavailable; do not invent. Optional exposure outside budget; CV/search workflow separate. Dec 13 diagnostic observations accepted for planning only; formal registry mapping pending, no canonical changes.
- **S04:** Guided conceptual workflow activated under section 14; 900 originally planned minutes, 5/5 core guided days completed, 480 confirmed minutes, 0/6 acceptance pending Saturday review. No executable delivery required; no app changes or paid cloud. S03-H02 and all prior blockers retained.
- **S04 Day 1 partial checkpoint:** 60 learner-confirmed minutes on Dec 14 (earlier 30 included); Blocks 1–2 guided coverage complete, Block 3 partial. Per-block/domain time unknown. No runtime, independent checks or canonical changes. Historical confirmed minimum increases to 1585 minutes; Wipro estimate separate. Primary documentation verification and StoryMe comparison pending. Resume Dec 15 without restarting; 120 minutes against Day 1 budget remain, schedule not yet revised. Event EVT-S04-DAY1-PAUSE-0001.
- **S04 Day 1 completion:** On Dec 16 learner confirmed another 60 minutes and coverage of all remaining Blocks 3–5 using supplied offline guide (no tests, code writing or runtime). Day 1 total 120/180 minutes, all five blocks covered; 60 minutes under planned budget. Primary technical docs and StoryMe README/case study consulted during guide preparation; supplied examples hypothetical and not executed. No new correction attempts, independent evidence or canonical changes. Confirmed historical minimum 1645 minutes (Wipro estimate separate); sprint 120/900 minutes, 780 minutes against original budget. Event EVT-S04-DAY1-COMPLETE-0001.
- **S04 Day 1 interactive review:** Learner clarified the Dec 16 60 minutes already logged in event 40 were for this interactive continuation, not a second additional session. PDF superseded as study modality. Retrospective guided sample: 17/27 (63%, 9 initial responses, 7/9 correct core/direction; equal 0–3 rubric, not mastery or readiness). Strengths: queue acceptance, provider bottleneck, S3/presigned URLs, frontend error/status distinction. Gaps: Compose command override (2 corrections, local limit exhausted), ALB vs worker lifecycle, Redis persistence/reconnect nuances. All five blocks covered; 120/900 actual minutes unchanged; no independent evidence, runtime or canonical changes. Event EVT-S04-DAY1-GUIDED-0001.
- **S04 Day 2:** Completed Dec 16; 120 learner-confirmed minutes (60 main + 60 advanced, separate from Day 1); all five blocks covered. Guided main 20/24 (83%), advanced 6/15 (40%), combined 26/39 (67%) across 13 topic groups; retrospective observations, not independent evidence or comparable mastery scores. Strong retry classification/amplification, job retention, completion state, checkpoint and provider idempotency reasoning; gaps in window functions (2 corrections), mass failed-job replay (2 explanations conservatively counted), immutable input snapshot and evolution metrics. No runtime, independent checks or canonical changes. All historical blockers preserved. Sprint 240/900 minutes, historical confirmed minimum 1765 minutes (Wipro estimate separate). Event EVT-S04-DAY2-COMPLETE-0001.
- **S04 Day 3:** Completed Dec 17; 120 learner-confirmed minutes, all five guided blocks covered. Retrospective guided sample 24/36 (67%, 12 grouped scenarios), not independent mastery or comparable growth metric. Covered read-only SQL plans/indexes; AWS ECS/Fargate, EC2, ECR, VPC, ALB, NAT, IAM, RDS, ElastiCache, S3 and CloudWatch; supplied task/service configurations, scaling, secrets and deployment failures; hypothetical BullMQ vs SQS migration and read replica design. Strengths in infrastructure decisions and troubleshooting; gaps in selectivity, query prioritization, provider-aware scaling, and migration triggers (S04 evolution-metrics correction limit now exhausted at 2). Official docs consulted. No execution, application changes, independent checks or canonical changes. All historical blockers preserved. Sprint 360/900 minutes, historical confirmed minimum 1885 minutes (Wipro estimate separate). Event EVT-S04-DAY3-COMPLETE-0001.
- **S04 Day 4:** Completed Dec 18; 90 learner-confirmed minutes (60 main, 30 advanced derived from confirmed total), all five blocks and advanced round covered. Guided main 22/36 (61%), advanced 7/18 (39%), combined 29/54 (54%) in 18 grouped scenarios; retrospective, unequal difficulty, not independent mastery. Covered pagination, percentiles, reliability/health, shutdown, circuit breakers, polling/SSE, state reconciliation, correlation, mock AI testing, operational metrics and admission control. Strengths in degradation, SSE reconnect and admission control; gaps in SQL and metric interpretation, correlation IDs, local/distributed state, per-run version freshness (two corrections; local limit exhausted), testing strategy. Primary docs consulted; no execution, application changes or independent/canonical changes. Historical gates retained. Sprint 450/900 minutes; historical confirmed minimum 1975 minutes (Wipro estimate separate). Event EVT-S04-DAY4-COMPLETE-0001.
- **S04 Day 5:** Completed Dec 19; 30 learner-confirmed minutes, all five blocks covered in abbreviated form. Guided sample 13/18 (72%, six grouped scenarios), retrospective not independent mastery. Read-only hourly reporting, database vs browser aggregation, published book vs new run, supplied generation workflow and adapters, worker separation, vertical/horizontal scaling, backward-compatible queue deployment. Primary AWS guidance consulted. No execution, app changes, independent checks or canonical changes. Core learning phase COMPLETED, 5/5 days, 480/900 minutes (420 below original plan). Historical confirmed minimum 2005 minutes (Wipro estimate separate). All historical gates retained. Event EVT-S04-DAY5-COMPLETE-0001.
- **Frontend extension requested:** Learner requests Dec 19 and Dec 20, informally Days 6–7, 120 minutes each, React, Next.js, TypeScript and frontend architecture. Handoff S04-H03 C→A to agree bounded scope/classification and B handoff, reconcile independent D review date and duration. 180 frontend minutes (90 each Dec 19 and Dec 20) separately recorded pending A classification; original five-day baseline unchanged.
- **Requested frontend Day 6 (Dec 19):** 90 learner-confirmed minutes (120 planned); four guided blocks completed, architecture walkthrough covered and final guided architecture question deferred by learner until after the second frontend day. React rendering/Fiber/concurrency, hooks/closures/Context/Zustand, advanced TypeScript and runtime validation, TanStack Query/cache/optimistic updates, dashboard architecture. Strengths in virtualization, memo references, functional updaters, Context splitting, TypeScript field allowlist, runtime validation and prefix invalidation; gaps in transition priority, exact closure result, shared-state ownership (two explanations conservatively counted), concrete generic types, narrowing and cache freshness timeline. No numeric score, runtime, independent evidence or canonical changes. Official React, Zustand, TypeScript and TanStack references consulted; Fiber internal model illustrative. Historical gates, including S04 state-version blocker, unchanged. Original S04 baseline 480/900; separate FE 90/240 requested, combined confirmed study 570 minutes related to S04 but classification pending. Historical confirmed minimum 2095 minutes; Wipro estimate separate. Event EVT-S04-FE-DAY6-GUIDED-0001.
- **Requested frontend Day 7 (Dec 20):** 90 learner-confirmed minutes (120 planned), four guided blocks completed: Next.js rendering/RSC/hydration, App Router/streaming/caching, FSD and modular architecture, Microfrontends/Module Federation. Final integrated guided question presented but learner stopped before answering (NOT_RUN, no score). Strengths: Client Component SSR, browser API access, parallel fetching direction, cache invalidation, client handler placement, isolated remote failure and modular monolith choice. Gaps: hydration versus refresh, streaming boundary placement, FSD layer responsibilities and dependency direction (two corrections, local limit exhausted), React singleton migration. Official documentation consulted; no runtime, application changes, independent checks or canonical updates. Both requested FE days ended, 180/240 confirmed minutes separate pending A classification, 660 minutes combined with 480/900 core; historical confirmed minimum 2185 minutes, Wipro estimate separate. Historical gates preserved. Event EVT-S04-FE-DAY7-GUIDED-0001.
- **Next action:** A reconciles both recorded frontend sessions and separate D review S04-T07. Final guided question NOT_RUN, no automatic continuation. Core delivery/acceptance still pending.

## 6. Safety and update rules

- Repository documentation, state, event summaries and future files must be in English. Chat explanations may follow the learner's preferred language.

- Never claim an update happened before GitHub confirms it; read back important writes.
- Prefer small, sequential, versioned changes. Avoid concurrent edits to the same file.
- Give events unique IDs and prevent double application once the event log exists.
- Preserve source and assessment method for skill evidence; self-report is not independent verification.
- Do not store credentials, tokens, secrets, or confidential source code in this knowledge store.
- **Update order after changes:** underlying file(s) → verify → refresh this snapshot/index.
- Follow the approved S04 scope. New application development or modifications still require a separate explicit agreement.


## 7. Latest format override (2026-12-14)

EVT-S04-LEARNING-FORMAT-0001: five guided weekdays (900 minutes), SQL 30 min/day, theory/code reading/best practices/architecture/clarifications; no assigned books/videos, learner-written code or formal independent weekday assessment. Saturday Dec 19 review separate, duration unknown. This overrides earlier S04 executable scope proposals and 50/30/10/10 activity allocation for the current format. A confirmed scope and activated S04 in event 38. No new evidence, levels, or blocker clearance. See Operating Rules section 14 and Roadmap section 12.
