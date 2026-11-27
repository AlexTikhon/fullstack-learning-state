# Global Learning Roadmap

**Version:** 0.1.2  
**Owner:** Global Learning  
**Status:** PROVISIONAL — initial baseline recorded; first sprint not yet selected  
**Primary target:** Senior Full-Stack Engineer  
**Current phase:** P1 — initial baseline recorded; awaiting Architect-approved sprint planning

This roadmap determines what to learn and why. It is not the active sprint backlog, a fixed-duration course, or a claim about the learner's current proficiency.

## 1. Operating model

- Use [SKILLS_REGISTRY.yaml](SKILLS_REGISTRY.yaml) for current verified levels, target levels, importance, proficiency, and evidence.
- Use [CAREER_VECTORS.md](CAREER_VECTORS.md) to evaluate alternative development directions.
- Use [OPERATING_RULES.md](../protocol/OPERATING_RULES.md) for diagnosis, pass criteria, role boundaries, anti-loop rules and metrics.
- Interview Lab owns actual five-day sprint scope and execution in [ACTIVE_SPRINT.yaml](../interview-lab/ACTIVE_SPRINT.yaml).
- Keep one primary development objective and at most one bounded exploratory diagnostic.
- Allocate study time across several sprints: 25% frontend, 50% backend/database, 25% architecture/platform/QA. Measure actual allocation only from logged time. Do not enforce the percentages on every day.
- Prefer an existing application or a bounded independent interview exercise. Review and agree the scope before changing an existing application. Do not create a new application just to satisfy the roadmap.

## 2. Architectural blocks and suggested dependency order

These blocks are planning units. A block may span multiple sprints; a sprint may exercise several blocks through a single vertical slice. The skill registry owns target levels and both colors. This table does not duplicate live proficiency.

| Block ID | Architectural block | Registry skills | Typical priority | Prerequisites or sequencing guidance |
| --- | --- | --- | --- | --- |
| BL-01 | Business requirements, quality attributes and module boundaries | ARCH-01, BE-03 | RED | None; establish context before choosing architecture |
| BL-02 | Runtime, TypeScript and NestJS foundations | BE-01, BE-02, FE-04 | RED | Diagnose foundations as needed; no mandatory beginner course |
| BL-03 | Relational model and query correctness | DB-01, DB-02 | RED | Data invariants from BL-01 |
| BL-04 | Transactions and concurrency | DB-03, DB-04 | RED | Relevant constraints, SQL and connection handling from BL-02/03 |
| BL-05 | API contracts and application services | BE-03, BE-04 | RED | Relevant BL-01/02; data access depends on BL-03 |
| BL-06 | Authentication, authorization and isolation | BE-05 | RED | Relevant model and API contracts; address before exposing protected data |
| BL-07 | React/Next.js integration | FE-01–FE-04 | RED | Agreed API contract or explicit mock contract; can begin before BE implementation completes |
| BL-08 | Background jobs, caching, retries and reliability | BE-06, ARCH-02 | RED | Relevant invariants, transaction boundaries and external failure scenarios |
| BL-09 | Testing and performance | FE-05, FE-06, BE-07, QA-01 | YELLOW* | Begin with first feature; verification of critical invariants is mandatory |
| BL-10 | Containers and delivery automation | OPS-01, OPS-02 | YELLOW | Runnable application or bounded deployment exercise |
| BL-11 | Cloud and operational reliability | OPS-03, OPS-05, ARCH-02 | YELLOW* | Relevant application, deployment contract and measurable operational requirements |
| BL-12 | Kubernetes and cloud portability | OPS-04, OPS-06 | YELLOW | Container fundamentals; use only when justified by learning or interview goals |

*Testing, observability, or recovery become RED when they protect a critical business invariant. Block priority is contextual; do not override canonical skill importance without recording the reason. For example, ARCH-02 retains its current registry target and importance even when used inside a YELLOW block.*

Dependencies are **task-specific gates**, not a requirement to master every preceding topic. A learner can use a tested mock API while the backend is still being implemented. A critical authorization or consistency failure cannot be bypassed when signing off the affected release.

## 3. Development phases and evidence gates

| Phase | Objective | Evidence required to exit |
| --- | --- | --- |
| P0 — Bootstrap | Establish reliable storage and recovery | Repository checklist complete; real fresh-chat recovery, duplicate protection and partial-write recovery checked |
| P1 — Baseline | Identify actual high-priority gaps without retesting everything | Independent baseline samples, recorded evidence and scope; choose first sprint from observed gaps |
| P2 — Core delivery | Build and defend a small application slice | Runnable bounded implementation, agreed API/data contract, relevant tests, independent L3/L4 check |
| P3 — Correctness and reliability | Handle critical failures, concurrency, security and external interactions | Independent failure-case tests and risk-driven decisions against selected RED skills, aiming at their registry targets |
| P4 — Production engineering | Deliver, observe, diagnose and recover an application | Reproducible build/deployment exercise, basic telemetry, rollback or recovery evidence, appropriate L3/L4 check |
| P5 — Consolidation | Demonstrate integrated interview performance and identify sustainable next steps | Independent mock interviews, targeted retention checks, updated skills evidence and review of career hypotheses |

Phases indicate the current emphasis, not a rigid waterfall. Testing starts in P2 or earlier; architecture continues throughout; cloud may be sampled before P4 if an interview requires it. Do not wait for all 26 skills to be mastered before starting practical work.

## 4. Candidate sprint backlog

Every row below is a **candidate**, not a started or scheduled sprint. Choose only one deliverable per five-day cycle. Adjust the task size to agreed availability and actual diagnostic evidence.

| Candidate | Bounded outcome | Main skills | Core risk / verification |
| --- | --- | --- | --- |
| C01 — Baseline slice | A runnable small API or independent code review, with an initial data/API contract | BE-01, BE-02, BE-04, DB-01, ARCH-01 | Wrong assumptions about foundations; independent diagnostic tasks |
| C02 — Persistent feature | Create/read/update a domain entity with validation and relational constraints | BE-02–BE-04, DB-01–DB-02, BE-07 | Invalid or inconsistent data; real DB integration checks |
| C03 — Safe state transition | A multi-operation write with rollback and a concurrent-request test | DB-03–DB-04, BE-03, BE-07 | Partial commit or lost update; deterministic failure/concurrency test |
| C04 — Protected feature | One authenticated, authorized user flow | BE-05, BE-04, FE-03, QA-01 | Unauthorized access; negative authorization tests |
| C05 — Reliable UI | One Next.js view/form consuming a typed API, with loading, errors and cache behavior | FE-01–FE-06, BE-04, QA-01 | Stale state or failed update; integration and E2E evidence |
| C06 — Async workflow | One retryable background operation with duplicate handling | BE-06, DB-03, ARCH-02 | Duplicate side effects; retry and failure-injection checks |
| C07 — Query and performance | Diagnose and improve one slow database or dashboard path | DB-02, FE-05, OPS-05 | Premature optimization; before/after measurement |
| C08 — Reproducible delivery | Containerized application plus a CI pipeline and deploy/rollback exercise | OPS-01–OPS-03, QA-01 | Broken or irreproducible release; pipeline evidence and recovery test |
| C09 — Operational diagnosis | Diagnose one synthetic or real incident; restore controlled service | OPS-04–OPS-06, ARCH-02 | Incorrect root cause or unsafe recovery; evidence from logs/probes/metrics |
| C10 — Senior mock | Independently defend an integrated design and debug a new problem | Select unresolved high-priority skills | Memorized answers without transfer; novel scenario and risk-based review |

Candidates deliberately overlap skills. Prior verified evidence determines whether a given candidate is needed, narrowed, or skipped. AI and engineering leadership are optional exploratory directions until dedicated competencies and evidence requirements are agreed.

## 5. Sprint selection algorithm

The Architect uses the latest registry and business/interview context at each sprint boundary:

1. Reconcile pending events and read the latest saved state. Never use an old chat summary to overwrite newer evidence.
2. Identify the immediate interview objective and technical prerequisites.
3. Diagnose relevant RED/UNKNOWN skills with a short bounded independent check; do not assume a gap from UNKNOWN alone.
4. Favor confirmed RED/RED blockers, then RED/YELLOW skills with high business or interview impact. Include dependencies that unlock the chosen slice.
5. If a fundamental prerequisite is missing, create a targeted learning ticket rather than restarting an entire course.
6. Select one primary deliverable that exercises the selected skills and can fit five days. Define acceptance criteria, target levels, role assignments, risks and a time budget before implementation.
7. Preserve interview practice: one independent mock/review on day five, even if delivery is partial.
8. At close, update evidence, carry explicit unresolved risks, and choose the next objective. Do not roll the same failed task into the next sprint without a changed method, prerequisite or evidence.

A hard interview deadline may justify a diagnostic-first sprint instead of feature development. Record the reason and maintain the same evidence requirements.

## 6. Learning tickets for foundational gaps

A ticket belongs to Global Learning only when a local targeted fix is insufficient or the gap affects several future slices. Use this minimal contract:

- Ticket ID and related registry skill ID.
- Source event ID, observed failure and root cause (UNKNOWN if not established).
- Blocking impact, prerequisite and exact missing concept.
- Time budget; one learning objective and one independent exit task.
- Return destination (the original Interview Lab task or a planned future sprint).
- Status and evidence reference.

The same root cause receives no more than two targeted corrections in one sprint. If still blocked, change the method or prerequisite, narrow scope, or defer unrelated work. Do not send the learner repeatedly between projects. The original sprint may close PARTIAL with the blocker documented.

## 7. Time horizons and review cadence

These are relative planning horizons, not promised outcomes or calendar deadlines.

| Horizon | Review goal |
| --- | --- |
| First five-day cycle after bootstrap | Establish a useful baseline and one bounded practice outcome |
| After two completed sprints | Review time allocation, repeated errors, evidence quality, next priorities and whether a career-vector diagnostic is warranted |
| Approximately one month of active study | Review weighted coverage, verified skills, real delivery outcomes and independence; revise candidate backlog |
| Approximately three months | Reassess the main career vector, technical prerequisites and role-specific interview readiness |
| Approximately six months | Revisit broader development direction, portfolio evidence, architecture and production engineering depth |

Actual workload, dates, phase advancement and career decisions depend on the learner's availability and verified outcomes. Do not assume uninterrupted study.

## 8. Progress and stop rules

Use the formulas in OPERATING_RULES.md. Never combine setup progress, feature completion, verified technical competency and interview readiness into one number.

- Skip active teaching once the relevant target-level independent evidence is recorded.
- Retention is checked with new, short tasks rather than repeated lectures.
- A critical failed criterion remains visible even if the sprint ends.
- When targets or weights change, version the inventory and record the rationale; previous percentages must be interpretable against their original denominator.
- Stop expanding the roadmap when the next actionable sprint is clear. New topics are added only for a justified interview requirement, business risk, prerequisite or agreed career direction.

## 9. Current state and next action

| Item | Current state |
| --- | --- |
| Primary goal | Senior Full-Stack interview preparation |
| Phase | S01 CLOSED PARTIAL; G VALIDATED S01 L2 EVIDENCE |
| Registry | 26 skills; 79% breadth of initial independent assessment; 0 target-level verifications |
| Newly scoped L2 verified | DB-02 (CC02 8/10) and DB-03 (CC03 9/10); reviewer-reported, raw Q&A unavailable for G reinspection |
| Unresolved | DB-01 constraints/FK direction, BE-07 real-DB success/rollback assertions, ARCH-01 decision-defense risk/alternative/test |
| Sprint S01 conceptual acceptance | 2/5 = 40%; critical 1/4; S01 closed PARTIAL |
| Original practical acceptance | 0/5; all five explicitly DEFERRED, not passed |
| Actual study time | 360 learner-confirmed minutes (Days 1–3); Days 4–5 unknown |
| Interview readiness | UNKNOWN |
| Active sprint | NONE; S02 not approved |
| Practice application | Not selected |

**Source:** `EVT-S01-CLOSE-0001`, `EVT-S01-GVALID-0001`, `interview-lab/reports/S01.md`. G accepted only limited reviewer-reported L2 results for DB-02/DB-03; no independent executable SQL or PostgreSQL-backed integration tests and no full target L4/L5 evidence. G verified report consistency, not raw Day-5 questions and answers. Do not inflate mastery or transfer planned 600 minutes into actual learning time.

**One narrow follow-up recommendation to A:** Start with the **DB-01 constraint-ownership blocker** using an unfamiliar, small schema code-reading case (FK direction, NOT NULL, UNIQUE and what an FK does not guarantee), changing the method after previous correction attempts. Require one uncoached exit scenario that identifies both database constraints and the remaining business invariant. Keep BE-07 and ARCH-01 as separate visible unresolved learning tickets, not simultaneous lessons. No new full SQL/NestJS course and no automatic S02. A must separately agree scope and time budget before practice.
