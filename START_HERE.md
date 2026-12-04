# START HERE — Full-Stack Learning State

**Snapshot version:** `0.1.30`  
**Status:** `SPRINT_IN_PROGRESS` — S02 Day 5 guided revision completed; independent review pending
**Last verified checkpoint:** Day 5 guided revision, six blocks, 8/10 answers, 60 actual minutes confirmed and credited once toward learner-reported study-time debt; cumulative S02 minimum 430 minutes. No independent assessment.
**Last event applied:** `EVT-S02-DAY5-REVISION-0001` (sequence 24)
**Log checkpoint:** line 24; inspect only subsequent lines for pending events during recovery.  
**Active sprint:** `S02` — IN_PROGRESS; 430 confirmed minutes minimum / 630 revised planned (original 600); S01 remains CLOSED PARTIAL
**Next action:** D starts Day 5 S02-T06, 120 planned minutes, independent novel conceptual scenarios without hints before initial answer. AC01 single DB-01 exit; AC04 gated; AC05 committed-state assertions; AC06 pending learner willingness. A coordinates closure; G validates eligible evidence.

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
- **Cadence:** Five-day, interview-oriented sprints. One primary vertical-slice deliverable per sprint.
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
| Operating protocol | [protocol/OPERATING_RULES.md](protocol/OPERATING_RULES.md) | VERIFIED |
| Skills and evidence | [global/SKILLS_REGISTRY.yaml](global/SKILLS_REGISTRY.yaml) | VERIFIED — G S01 VALIDATED |
| Long-term learning roadmap | [global/ROADMAP.md](global/ROADMAP.md) | VERIFIED — S01 FOLLOW-UP UPDATED |
| Career directions | [global/CAREER_VECTORS.md](global/CAREER_VECTORS.md) | VERIFIED — EXPLORATION |
| Active sprint | [interview-lab/ACTIVE_SPRINT.yaml](interview-lab/ACTIVE_SPRINT.yaml) | VERIFIED — S02 IN_PROGRESS |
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
| Day 5 guided revision | [S02 Day 5 revision](interview-lab/reports/S02_DAY5_REVISION.md) | VERIFIED — 60 minutes; 8/10 guided; independent review pending |
| Event history | [logs/events.jsonl](logs/events.jsonl) | VERIFIED — 24 events, latest EVT-S02-DAY5-REVISION-0001 |

**Rule:** update this index only after a corresponding GitHub write has succeeded **and** the file has been read back.

## 4. Recovery steps for any new chat

1. Read this file from repository `AlexTikhon/fullstack-learning-state` on its default branch. Confirm current commit/source rather than guessing.
2. Identify the active domain (Global Learning, Architecture, FE, BE or Practice).
3. Read only its relevant VERIFIED files: current skills, sprint state, applicable ADRs. Do **not** ingest the entire historical event log by default.
4. Confirm `Last event applied` against new events when the event log exists. If there is a mismatch, do not silently overwrite state.
5. State: **known facts**, **unknown or unverified items**, **next permitted action**. Resume from the last confirmed checkpoint.
6. When files cannot be accessed, explicitly report the limitation. Do not fabricate recovered scores, levels, sprints, or decisions.

## 5. Current learning state

- **Skills Registry:** 26 required skills, weighted independent-probe coverage 79% (breadth, not readiness), reviewer-reported narrow L2 for DB-02/DB-03 validated by G against the S01 report. Original raw D answers not directly re-inspected. **No canonical target L4/L5 passed**, verified progress 0%, interview readiness UNKNOWN.
- **Sprint delivery progress:** S01 closed PARTIAL: revised conceptual CC01–CC05 2/5 passed (40%), 1/4 critical criteria passed. Original AC01–AC05 remain DEFERRED and unpassed; no PostgreSQL runtime implementation or integration tests executed. At least 360 learner-confirmed study minutes; Days 4–5 time UNKNOWN.
- **Interview readiness percentage:** not measured.
- **Open learning blockers:** DB-01 BLOCKED; BE-07 and ARCH-01 DIAGNOSED; see S01 and F01 reports.
- **Current work:** F01 completed on 2026-11-27, 60 learner-confirmed minutes; all topic clusters reviewed, DB-01 coached checkpoint 6/10, BE-07 check declined, ARCH-01 not independently assessed. No new verified levels. Combined S01 + F01 confirmed time 420 minutes; S01 days 4–5 unknown. See [F01 report](interview-lab/reports/F01.md).
- **Supplementary study:** Node.js, 2026-11-28–29, outside sprints; 40 graded conceptual tasks (246/400), final assessment 31/50. Runtime I/O/CPU distinction and promise cancellation remain open blockers; no independent implementation or canonical promotion. Actual minutes UNKNOWN. See [report](interview-lab/reports/NODEJS_2026-11-28_29.md).
- **Career directions:** six candidate vectors defined; no specialization ranking or market study completed.
- **Roadmap:** S01 closed PARTIAL; G roadmap remains unchanged. A approved S02 within the existing priorities; DB-01 changed-method prerequisite gate, BE-07 and architecture defense remain central. DB-02/DB-03 scoped L2 retained.
- **Templates:** ADR and sprint-report templates verified; no accepted application ADR or completed sprint recorded.
- **Acceptance tests:** T1 integrity (10/10 checks), T2 event append and single materialization, T3 duplicate replay skipped without a write plus stale blob SHA rejected with HTTP 409, T4 recovery from intentionally paused multi-file sync at both event-only and event-plus-state stages. These were administrative tests; no skill or delivery metrics changed.
- **T5:** learner-provided fresh-chat report matched the verified pinned GitHub state; accepted in event `EVT-BOOTSTRAP-0003`. All five acceptance scenarios passed.
- **S02:** Days 1–4 teaching checkpoints and Day 5 guided revision closed; 430 confirmed minutes minimum. Day 5 revision 8/10, six blocks, 60 actual minutes credited once toward learner-reported debt; weekly guided multiple-choice total 44/68, not mastery. JOIN/COUNT gap diagnosed and exception propagation recurred; existing blockers retained. Guided answers Day 1 6/16, Day 2 8/14, Day 3 11/14, Day 4 11/14 (multiple choice); Day 4 open assertions 0/2. Coached architecture Day 1 7/10, Day 2 6/10; Day 4 NOT_ASSESSED at learner request. BE-07 committed-state assertion gap BLOCKED; mock lifecycle and test isolation DIAGNOSED; exception propagation error recurred. DB-01, transaction visibility and runtime blockers retained; prior narrow DB-02/DB-03 L2 unchanged. AC04 deferred; all experiments NOT_RUN; acceptance 0/6; independent checks 0; no new canonical levels.
- **Next action:** D starts Day 5 S02-T06 using Day 4 handoff and Day 5 revision report; one novel scenario at a time, no initial hints, preserve prerequisite gate and record assistance; A closes and G validates eligible evidence.

## 6. Safety and update rules

- Repository documentation, state, event summaries and future files must be in English. Chat explanations may follow the learner's preferred language.

- Never claim an update happened before GitHub confirms it; read back important writes.
- Prefer small, sequential, versioned changes. Avoid concurrent edits to the same file.
- Give events unique IDs and prevent double application once the event log exists.
- Preserve source and assessment method for skill evidence; self-report is not independent verification.
- Do not store credentials, tokens, secrets, or confidential source code in this knowledge store.
- **Update order after changes:** underlying file(s) → verify → refresh this snapshot/index.
- Follow the approved S02 scope. New application development or modifications still require a separate explicit agreement.

