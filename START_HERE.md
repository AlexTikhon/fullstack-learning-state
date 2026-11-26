# START HERE — Full-Stack Learning State

**Snapshot version:** `0.1.19`  
**Status:** `SPRINT_ACTIVE` — S01 Day 4 architecture practice complete, learner requested STOP; D independent assessment next  
**Last verified checkpoint:** Day 4 completed seven oral design tasks (6 scored: 4,7,8,6,5,6 /10; Redis unscored). Time for Day 4 unconfirmed. Original practical AC01–AC05 deferred, conceptual CC01–CC05 pending D.
**Last event applied:** `EVT-S01-DAY4-ARCH-0001` (sequence 13; Day 4 conceptual diagnostic only; registry unchanged)
**Log checkpoint:** line 13; inspect only subsequent lines for pending events during recovery.  
**Active sprint:** `S01` — Days 1–3 learner-confirmed 360 minutes total; Day 4 seven oral architecture tasks completed but elapsed study time UNKNOWN, not added.  
**Next action:** STOP additional C practice; when ready, D independent uncoached code-reading review of S01-CC01–CC05; separately obtain actual Day 4 minutes before recording time.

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
| Skills and evidence | [global/SKILLS_REGISTRY.yaml](global/SKILLS_REGISTRY.yaml) | VERIFIED — BASELINE_RECORDED |
| Long-term learning roadmap | [global/ROADMAP.md](global/ROADMAP.md) | VERIFIED — PROVISIONAL, P1 RECORDED |
| Career directions | [global/CAREER_VECTORS.md](global/CAREER_VECTORS.md) | VERIFIED — EXPLORATION |
| Active sprint | [interview-lab/ACTIVE_SPRINT.yaml](interview-lab/ACTIVE_SPRINT.yaml) | VERIFIED — S01 DAY 4 EXERCISES DONE, D REVIEW NEXT; 0/5 ACTIVE CONCEPTUAL ACCEPTANCE |
| Completed sprint reports | [interview-lab/reports/SPRINT_REPORT_TEMPLATE.md](interview-lab/reports/SPRINT_REPORT_TEMPLATE.md) | VERIFIED TEMPLATE — no completed sprints |
| Architecture decisions | [architecture/decisions/ADR_TEMPLATE.md](architecture/decisions/ADR_TEMPLATE.md) | VERIFIED TEMPLATE — no accepted decisions |
| Initial diagnostic evidence | [global/reports/P1_INITIAL_BASELINE_2026-11-22.md](global/reports/P1_INITIAL_BASELINE_2026-11-22.md) | VERIFIED — P1 BASELINE |
| Event history | [logs/events.jsonl](logs/events.jsonl) | VERIFIED — 4 administrative events + 1 diagnostic event + 1 sprint event + 2 learning checkpoints + 1 time correction + 1 scope revision |

**Rule:** update this index only after a corresponding GitHub write has succeeded **and** the file has been read back.

## 4. Recovery steps for any new chat

1. Read this file from repository `AlexTikhon/fullstack-learning-state` on its default branch. Confirm current commit/source rather than guessing.
2. Identify the active domain (Global Learning, Architecture, FE, BE or Practice).
3. Read only its relevant VERIFIED files: current skills, sprint state, applicable ADRs. Do **not** ingest the entire historical event log by default.
4. Confirm `Last event applied` against new events when the event log exists. If there is a mismatch, do not silently overwrite state.
5. State: **known facts**, **unknown or unverified items**, **next permitted action**. Resume from the last confirmed checkpoint.
6. When files cannot be accessed, explicitly report the limitation. Do not fabricate recovered scores, levels, sprints, or decisions.

## 5. Current learning state

- **Skills Registry:** 26 required skills, provisional weights totaling 100. Initial narrow independent L2 observations in 9 skills, 8 additional skills with material diagnostic gaps, DB-02 self-report only; other skills not assessed. **No skill meets its canonical target L4/L5 level.** Weighted initial-probe coverage is 74%, target-verified progress 0%; interview readiness remains unmeasured.
- **Sprint delivery progress:** S01 active; original AC01–AC05 explicitly deferred and unpassed, revised conceptual CC01–CC05 0/5 passed. No executable PostgreSQL evidence or accepted deliverable. Planned 600 minutes; 360 confirmed minutes for Days 1–3; Day 4 duration not yet confirmed.
- **Interview readiness percentage:** not measured.
- **Open learning blockers:** not formally registered.
- **Current work:** Day 4 architecture and seven oral scenario tasks completed, with Redis caching unscored and others scored 4/10 Aggregate boundaries, 7/10 API compatibility, 8/10 resilience, 6/10 tenant authorization, 5/10 DB migrations, 6/10 incident response. Gaps: DDD boundaries, Redis source of truth, tenant resource isolation, expand–contract migration, pool-saturation diagnosis. Day 4 elapsed minutes unknown. Prior Day 3 (120 learner-confirmed minutes): Jest/NestJS TestingModule, mocks versus real PostgreSQL, unit/integration/E2E, Testcontainers/isolation, async flaky tests, rollback assertions, failure injection and HTTP error mapping. Theory checks 13/15 after two initial errors and focused correct follow-ups. Day 3 extra targeted block addressed Pool versus PoolClient, Unit of Work, nested transactions and COMMIT owner. After one wrong new question, learner explained separate connection ownership and correctly predicted nested-transaction outcomes. DB-03 conceptual gap improved but awaits D uncoached exit. No authored or executed database tests, no L3+ skill verification. A-approved revised conceptual CC01–CC05 remain pending D independent review, original practical AC01–AC05 DEFERRED.
- **Career directions:** six candidate vectors defined; no specialization ranking or market study completed.
- **Roadmap:** S01 selected for DB-01, DB-02, DB-03, BE-07 (SQL, schema constraints, transaction/rollback, PostgreSQL integration tests). DB-04 concurrency deferred.
- **Templates:** ADR and sprint-report templates verified; no accepted application ADR or completed sprint recorded.
- **Acceptance tests:** T1 integrity (10/10 checks), T2 event append and single materialization, T3 duplicate replay skipped without a write plus stale blob SHA rejected with HTTP 409, T4 recovery from intentionally paused multi-file sync at both event-only and event-plus-state stages. These were administrative tests; no skill or delivery metrics changed.
- **T5:** learner-provided fresh-chat report matched the verified pinned GitHub state; accepted in event `EVT-BOOTSTRAP-0003`. All five acceptance scenarios passed.
- **Next action:** STOP per learner request after Day 4 seven architecture tasks. D independent unseen assessment of CC01–CC05 next. Record Day 4 minutes only on learner confirmation; no skill registry updates.

## 6. Safety and update rules

- Repository documentation, state, event summaries and future files must be in English. Chat explanations may follow the learner's preferred language.

- Never claim an update happened before GitHub confirms it; read back important writes.
- Prefer small, sequential, versioned changes. Avoid concurrent edits to the same file.
- Give events unique IDs and prevent double application once the event log exists.
- Preserve source and assessment method for skill evidence; self-report is not independent verification.
- Do not store credentials, tokens, secrets, or confidential source code in this knowledge store.
- **Update order after changes:** underlying file(s) → verify → refresh this snapshot/index.
- Follow the approved S01 scope. New application development or modifications still require a separate explicit agreement.

