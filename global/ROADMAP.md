# Global Learning Roadmap

**Version:** 0.1.3  
**Owner:** Global Learning  
**Status:** PAUSED_BY_LEARNER — S04 closed and reconciled; S05 not authorized  
**Primary target:** Senior Full-Stack Engineer  
**Current phase:** P1 baseline recorded; S01–S04 learning history retained; no evidence-gated phase advancement asserted.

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

## 9. Historical checkpoint after S02

Source: EVT-S02-CLOSE-0001, EVT-S02-GVALID-0001, interview-lab/reports/S02.md.

S01 CLOSED PARTIAL (2/5 conceptual, 0/5 original practical); F01 completed without new independent levels; S02 CLOSED NOT_DELIVERED (0/6, five checks mean 5.6/10, AC04 deferred). Minimum confirmed study time across S01/F01/S02: 895 minutes (360 + 60 + 475); exact total unknown. Registry coverage 79%, target verified progress 0%, readiness UNKNOWN. All prior scoped L2 retained; no level promotion. All blocker IDs and correction counts preserved in closed sprint state; no S03.

## 10. Two-sprint methodology and strategy review (2026-12-04)

All four planned S02 runtime experiments were NOT_RUN. Guided theory, code reading and quizzes did not establish exact state-prediction competence. The execution-first approach itself remains untested. Broad recognition versus exact state prediction is an observed pattern, not a proven cognitive cause. Do not equate failed acceptance with zero learning or compare unlike sprint criteria as evidence of regression.

Retain Senior Full-Stack as long-term development goal. Recommend frontend-led transition and near-term interview positioning based on reported professional experience, not verified market fit or a formal specialization decision. Do not authorize another broad backend sprint. Preserve 25/50/25 long-term planning allocation until learner agrees a revision.

### One proposed prerequisite pilot (not authorized)

- Focus: DB-01 relational ownership and exact state transition; one tiny parent/child schema with mandatory FK. No concurrency, NestJS, full app or mandatory independent code writing.
- Budget: 30–45 minutes total; maximum 5 minutes runtime preflight. Confirm actual disposable PostgreSQL with resettable fixture and observable query/error results before teaching. If unavailable, stop; no simulated substitute or quiz loop.
- Method: record prediction of row state and constraint outcome before each actual operation; execute supplied SQL; inspect real rows/error; explain discrepancy. One worked example with valid and invalid child insertion, followed by one unseen equivalent transfer case.
- Independent exit: learner states FK direction, expected success/rejection and exact final rows before execution, then explains observed result without hints; at least 8/10 and all critical predictions correct. Record SQL, before/after state, error, initial answer, assistance, time and result. Scoped L2 at most, not canonical mastery; no automatic removal of other gates.
- Stop after one independent transfer attempt or time cap. If failed, retain BLOCKED and escalate to G; no more repeated DB drills. If runtime absent mark NOT_RUN, not FAILED. Previous correction history remains intact.
- A agrees scope and availability; C facilitates actual observation; D independently assesses transfer; G validates evidence. No sprint creation. If pilot cannot run or fails, subsequent strategic review should consider a separate frontend-oriented objective rather than more backend repetition.


## 11. December strategy — approved methodology, 2026-12-13

Source: EVT-LEARNING-V12-0001, EVT-S03-CLOSE-0001, EVT-BACKEND-DIAG-20261213-0001. Operating Rules v1.2 supersedes the earlier candidate learning format. S03 learning phase completed 5/5 days, 570/600 minutes; original acceptance 0/6, formal review omitted, DB pilot NOT_RUN. Historical confirmed minimum 1525 minutes. Dec 13 separate diagnostic 175/290, 29 scored, one skipped, 60 minutes already included. G accepts report-based observations for planning, not canonical level promotion or formal S03 acceptance; raw answers not audited. Registry remains at its last applied evidence checkpoint (79% prior canonical coverage, 0% target progress, readiness UNKNOWN); diagnostic registry mapping remains separate work. Preserve all prior levels and blockers.

### Planned December sequence (scope approval required before each sprint)

| Period | Sprint | Budget | Focus | Candidate deliverable |
| --- | --- | ---: | --- | --- |
| Dec 14–18 | S04 | 900 min | Infrastructure, Docker, deployment, background processing | One reproducibly running bounded background workflow |
| Dec 21–25 | S05 | 900 min | API security, NestJS, production reliability | One protected operation with positive and negative tests |
| Dec 28–31 | S06 candidate | 720 min | Full-stack integration, architecture, system design | Integrated design and independent system-design assessment |

Total candidate budget 2520 minutes (42 hours), conditional on availability including holidays. Each study day 180 minutes including 30 minutes SQL. Follow activity allocations and adaptive decision/implementation/retention methods in Operating Rules v1.2. Keep career target and long-term domain allocation unchanged. No CV/application workflow redesign in this update.

### S04 planning brief for A

Choose one bounded background workflow, preferably from an existing application after review and approval, or a bounded exercise. Candidate: file processing or StoryMe-like job lifecycle. Confirm actual runtime and tools before selecting scope; no new application or paid cloud provisioning without separate approval. Compare synchronous request, local background processing and durable queue as applicable; choose based on concrete requirements, not prescribed complexity. Prefer a local executable API/worker with Docker/Compose and a failure/recovery observation; compare AWS deployment alternatives conceptually unless actual cloud work separately approved. One real engineering case study with verified link, related to the actual task (e.g. Amazon retries, overload or durable queues); select reading by relevance. Use illustrative company contexts without inventing the mentor's missing taxonomy.

Day 1 decision and contract; Day 2 implementation; Day 3 constrained challenge on one relevant backend mechanism; Day 4 integration/reproducible launch and failure checks; Day 5 independent modification, decision defense and method review. A defines measurable acceptance, ownership, prerequisites and risks; D distinguishes independently demonstrated code from supplied code. Do not retry P-DB01-S03 or reopen blocked DB exits; daily SQL uses eligible DB-02 scope only. If runtime unavailable, narrow or change objective rather than repeat broad theory. Retain all historical correction counts. S03-H02 gate remains for any further blocked DB prerequisite work.

No S04 is active yet. Learner approved methodology and daily budget, not an exact application modification or final sprint contract. A agrees the specific deliverable and availability before starting. Review learning efficiency after S04 with observed evidence, not assumed percentages. Formal system-design recheck after two subsequent sprints if feasible.

## 12. S04 guided-week adjustment — 2026-12-14

Source: EVT-S04-LEARNING-FORMAT-0001. Supersedes the S04 executable deliverable and weekday assessment plan in section 11; other roadmap topics remain candidates. Dec 14–18: 900 minutes guided study, no learner-written code, assigned books/videos or formal independent weekday checks. Dec 19: separate comprehensive independent review with D, duration not yet agreed. Candidate deliverable: one explained AI content-generation workflow (StoryMe-like example, not a claim about actual implementation), with annotated supplied code, deployment alternatives and failure reasoning. No application changes or actual deployment required. Daily SQL 30 minutes, eligible DB-02 scope only. Proposed sequence: Day 1 architecture and Docker; Day 2 queue/worker and backend microarchitecture; Day 3 AWS/deployment and Compose code reading; Day 4 failure scenarios and frontend status integration; Day 5 integrated walkthrough, best practices and guided clarification. A confirms bounded scope, specific conceptual criteria and role assignments before activation. Preserve all existing blockers and evidence; no L3+ claims from code reading or guided answers. Saturday review does not retroactively establish implementation evidence.

## 13. S04 closure reconciliation — 2026-12-22

Source: S04-H04, EVT-S04-CLOSE-0001, EVT-S04-RECONCILE-0001, EVT-S04-ECOMMERCE-LAB-0001, [S04 closure report](../interview-lab/reports/S04.md). G reconciliation: EVT-S04-GRECON-0001 (sequence 53). This section supersedes earlier prospective December scheduling and S04 review dates; they remain historical planning records.

S04 CLOSED at learner request. Guided core completed 5/5 days, 480/900 confirmed minutes; supplementary frontend 270 and separate e-commerce architecture lab 180 minutes outside core. Total confirmed related study 930 minutes; historical confirmed minimum 2455 minutes, Wipro estimate separate. React Round 2 Day 1 duration and actual domain allocation remain unknown. No additional minutes credited. Formal independent review OMITTED_BY_LEARNER / NOT_RUN; 0/6 accepted, all six unassessed (four critical), zero independently failed, delivery NOT_DELIVERED. No runtime, actual deployment or independent implementation evidence. No canonical registry changes: coverage 79%, target verified progress 0%, readiness UNKNOWN. Prior scoped levels, historical gaps and correction counts unchanged. Guided observations used for future planning only; no assessment or competency promotion.

Remaining planning priorities (not an assigned sprint or exercise):

- PostgreSQL/SQL: eligible read-only DB-02 scope only; no gate reopening.
- Docker/container lifecycle, networking, layers and readiness.
- Practical CI/CD and workflow execution (not independently assessed).
- AWS infrastructure and lifecycle.
- Distributed state and backward-compatible database migrations (conceptual observations only; prior DB gates unchanged).

Preserve all historical and S04 local blocker IDs, statuses, correction budgets and independent evidence requirements in the retained closed sprint snapshot and historical reports. S03-H02 unresolved: no DB-01 pilot repeat, no reopening DB-03 visibility, DB-04, BE-07 committed-state or other blocked roots without a separate eligible G decision. No new correction attempts or eligibility decision in this reconciliation. The original guided format and long-term 25/50/25 allocation remain unchanged, and no career-vector changes are made.

**Next permitted action:** wait for explicit learner resumption. No new exercises, assessments or S05 planning/activation authorized. Archive the closed active snapshot before replacing it in any future approved sprint.
