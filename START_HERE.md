# START HERE — Full-Stack Learning State

**Snapshot version:** `0.1.11`  
**Status:** `BASELINE_RECORDED` — P1 initial diagnostic saved; awaiting Architect-approved first sprint; no sprint started  
**Last verified checkpoint:** P1 initial baseline event and evidence materialized; T1–T5 passed  
**Last event applied:** `EVT-BASELINE-0001` (sequence 5; diagnostic evidence and registry materialization)  
**Log checkpoint:** line 5; inspect only subsequent lines for pending events during recovery.  
**Active sprint:** `NONE`  
**Next action:** A — review G baseline report; agree first sprint scope, actual availability, acceptance criteria and risks before implementation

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
| Active sprint | [interview-lab/ACTIVE_SPRINT.yaml](interview-lab/ACTIVE_SPRINT.yaml) | VERIFIED — NOT_STARTED |
| Completed sprint reports | [interview-lab/reports/SPRINT_REPORT_TEMPLATE.md](interview-lab/reports/SPRINT_REPORT_TEMPLATE.md) | VERIFIED TEMPLATE — no completed sprints |
| Architecture decisions | [architecture/decisions/ADR_TEMPLATE.md](architecture/decisions/ADR_TEMPLATE.md) | VERIFIED TEMPLATE — no accepted decisions |
| Initial diagnostic evidence | [global/reports/P1_INITIAL_BASELINE_2026-11-22.md](global/reports/P1_INITIAL_BASELINE_2026-11-22.md) | VERIFIED — P1 BASELINE |
| Event history | [logs/events.jsonl](logs/events.jsonl) | VERIFIED — 4 administrative events + 1 diagnostic event |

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
- **Sprint delivery progress:** not measured; sprint state initialized with no active sprint.
- **Interview readiness percentage:** not measured.
- **Open learning blockers:** not formally registered.
- **Current work:** P1 baseline diagnostic recorded by G in event `EVT-BASELINE-0001`; report `global/reports/P1_INITIAL_BASELINE_2026-11-22.md`. Handoff is ready for A sprint scoping; do not repeat diagnostic probes mechanically.
- **Career directions:** six candidate vectors defined; no specialization ranking or market study completed.
- **Roadmap:** provisional architectural blocks and sprint candidates remain; G recommends SQL/DB constraints, transaction correctness, and backend integration testing as first priorities. No sprint selected.
- **Templates:** ADR and sprint-report templates verified; no accepted application ADR or completed sprint recorded.
- **Acceptance tests:** T1 integrity (10/10 checks), T2 event append and single materialization, T3 duplicate replay skipped without a write plus stale blob SHA rejected with HTTP 409, T4 recovery from intentionally paused multi-file sync at both event-only and event-plus-state stages. These were administrative tests; no skill or delivery metrics changed.
- **T5:** learner-provided fresh-chat report matched the verified pinned GitHub state; accepted in event `EVT-BOOTSTRAP-0003`. All five acceptance scenarios passed.
- **Next action:** A reviews event `EVT-BASELINE-0001` and the P1 report, then proposes one bounded data-correctness sprint and agrees the learner's actual sprint availability, objective, constraints, risks and acceptance criteria. Start no implementation without agreement. The baseline budget was 120 minutes; the last learner-reported elapsed checkpoint was 97 minutes, not a verified final duration.

## 6. Safety and update rules

- Repository documentation, state, event summaries and future files must be in English. Chat explanations may follow the learner's preferred language.

- Never claim an update happened before GitHub confirms it; read back important writes.
- Prefer small, sequential, versioned changes. Avoid concurrent edits to the same file.
- Give events unique IDs and prevent double application once the event log exists.
- Preserve source and assessment method for skill evidence; self-report is not independent verification.
- Do not store credentials, tokens, secrets, or confidential source code in this knowledge store.
- **Update order after changes:** underlying file(s) → verify → refresh this snapshot/index.
- Do not start a sprint automatically; repository readiness is distinct from learning readiness.

