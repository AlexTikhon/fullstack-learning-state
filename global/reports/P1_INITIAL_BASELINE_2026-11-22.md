# P1 — Initial Baseline Diagnostic Report

**Event:** `EVT-BASELINE-0001` (sequence 5)  
**Date:** 2026-11-22  
**Owner:** G — Global Learning Coordinator  
**Source:** Direct answers and code submitted by the learner during the P1 diagnostic chat, reviewed by G  
**Canonical registry:** `global/SKILLS_REGISTRY.yaml`  
**Status:** DIAGNOSTIC_RECORDED — handoff to A pending; no sprint created

## 1. Scope, time and methodological limits

- Agreed diagnostic budget: **120 minutes** (30 FE / 60 BE+DB / 30 architecture+platform+QA). These are intended allocation weights, **not measured actual by domain**.
- Learner explicitly reported **60 minutes elapsed**, and later **23 minutes remaining** out of 120 (i.e. 97 minutes elapsed **at that checkpoint**). No final elapsed-time confirmation was obtained. **Actual total study minutes remain UNKNOWN; do not record 120 or 97 as completed-session actual.**
- Format: one question at a time, short conceptual/applied probes, one bounded React code exercise with corrections, failure scenarios. Answers were given in the chat; no submitted repository implementation, executable test suite or external independent review was performed.
- Assessment rubric and L1–L6 semantics: `protocol/OPERATING_RULES.md`. Numerical marks quoted in the chat are **question-level feedback, not aggregate competency scores**.
- Evidence classifications below distinguish **independent initial answers**, **post-feedback answers**, and **self-reported nonknowledge**. A narrow independent L2 observation never means that the whole skill has met its registry target (usually L5).
- No target-level L4/L5 skill was demonstrated. Interview readiness remains UNKNOWN.

## 2. Independently demonstrated narrow L2 mechanisms

These are observed **L2 within explicitly bounded scopes**, not verification at the target level. The corresponding registry `verified_level: L2` must be read with this scope, assistance, and target-not-met condition.

| Evidence ID | Skill | Bounded independent evidence | Limit / not demonstrated |
| --- | --- | --- | --- |
| OBS-P1-001 | BE-01 | Correct order `A D C B`, identified microtasks vs timers; correctly reasoned that CPU-bound sync loop delays requests and mentioned a worker thread. | No independent runtime code, L3+ reliability or Node.js lifecycle. |
| OBS-P1-002 | FE-01 | Correctly predicted batched React updates give count 1 and identified functional `prev` update. | Follow-up immutable toggle implementation was incomplete, then corrected with guidance; L3 not demonstrated. |
| OBS-P1-003 | FE-02 | Independently recognized async App Router page as server-side, and proposed isolated `use client` cart for state and interactivity. | No implementation or production-level caching/performance proof. |
| OBS-P1-004 | FE-03 | Independently diagnosed stale search-response race and proposed AbortController plus debounce. | Two code submissions failed to return working cleanup and had error-handling issues; no independently passed L3 implementation. |
| OBS-P1-005 | BE-03 | Correctly assigned inventory business rule to Service rather than Controller/Repository. | Could not initially explain shared Service access from Worker; answered partially before coaching. |
| OBS-P1-006 | BE-06 | Independently proposed durable event ID and idempotent consumer for duplicate `OrderCreated` delivery. | Durability, atomic dedupe and external side effects not independently implemented; Outbox was explained after missed scenario. |
| OBS-P1-007 | ARCH-01 | Correctly identified room search, booking and preventing double booking as functional requirements, 10k concurrent users as nonfunctional. | Concurrency design and full NFR refinement not demonstrated. |
| OBS-P1-008 | OPS-02 | Proposed 10% canary, operational rollback, logs, fix and gradual redeploy. | Rollback-safe database migrations were not independently known. |
| OBS-P1-009 | QA-01 | Correctly preserved committed order despite email failure and proposed async queue/retry for notifications. | No independent E2E implementation or testing evidence. |

## 3. Independent probes with unresolved gaps (no independently verified level)

| Evidence ID | Skill | Observable response / why not passed | Follow-up |
| --- | --- | --- | --- |
| OBS-P1-010 | BE-02 | Identified constructor injection concept, but could not explain NestJS provider/module `exports` + `imports`; assumed manual `new` necessarily breaks app. | Short module-visibility/DI prerequisite before backend implementation. |
| OBS-P1-011 | BE-04 | Incorrectly chose 500 for invalid quantity; selected 404 after 400/404/500 explanation. | DTO validation and HTTP error categorization; do not claim independent L2 on the coached response. |
| OBS-P1-012 | DB-01 | Suggested idempotency key rather than DB-enforced uniqueness for two concurrent registrations. | Data constraints and uniqueness as invariant; learner had not learned UNIQUE yet. |
| OBS-P1-013 | DB-03 | Initially recognized connection split but did not independently establish transactional boundaries, rowCount handling or rollback behavior until examples were taught. | SQL write result checking, connection scope, rollback and invariant preservation. |
| OBS-P1-014 | DB-04 | Described sequential check/then booking; when challenged with simultaneous availability checks, explicitly did not know a PostgreSQL-level invariant/locking mechanism. | After DB-01/DB-03 foundations: isolation, locking and overlap prevention. |
| OBS-P1-015 | BE-05 | Knew other tenant's data must not be returned, but did not initially explain tenant-bound authorization; later identified trusted JWT/server lookup after explanation. | Tenant scoping, resource-level access control and negative tests. |
| OBS-P1-016 | BE-07 | Could not design a concurrent two-order integration test against real PostgreSQL; explicitly reported no prior integration-test experience. | DB-backed tests with concurrent requests and observable invariant assertions. |
| OBS-P1-017 | ARCH-02 | Proposed republishing events on restart, but without a durable record; `Transactional Outbox` was introduced by tutor. | Atomic persistence of event + business state, recovery and delivery semantics. |

**DB-02 (OBS-P1-018):** Learner explicitly declined the SQL JOIN question (`don't know sql`). This is an honest **self-reported knowledge gap**, not an independent attempted assessment of joins, aggregation, indexes or plans. Preserve DB-02 proficiency and level as UNKNOWN. Recommend a bounded SQL prerequisites diagnostic or foundational introduction; do not score as failure.

### Material code-evidence limitation: FE-03

- First independent snippet attempted `useEffect(async () => ...)`, an invalid cleanup pattern, and threw on cancellation. Feedback indicated incorrect asynchronous effect contract.
- Second submission moved async work into `load()` but did **not return** cleanup from `useEffect` and still threw in catch. A full corrected reference solution was then provided.
- **Two learner code submissions; one explicit targeted correction before the second, followed by a supplied solution.** No independent exit test after explanation. Do not reset the attempt history by changing chats. Follow anti-loop policy and use a **different** future task for verification.

## 4. Competency interpretation / metrics

- **9 skills** have narrow, independently demonstrated L2 mechanisms (OBS-P1-001..009), **none** at the canonical target level.
- **8 skills** had direct initial probes with material unverified areas (OBS-P1-010..017); do not infer an established root cause from one failure.
- **DB-02** has self-reported nonknowledge only, so is UNKNOWN rather than an independently failed exam.
- Remaining registry skills were not meaningfully assessed; keep UNKNOWN.
- `assessed_weight = 74` and `coverage_percent = 74` under the operating protocol's **any recorded independent assessment** definition (these are **brief probe coverage**, not depth or readiness). The 9 narrow L2 skills carry 39 weight, **below target**, and count **zero** toward whole-plan target verification.
- `target_verified_weight = 0`, `verified_progress_percent = 0`, `target_mastery_assessed_percent = 0`. These figures do **not** mean zero real ability; interview readiness is `null`.
- No independent L3+ full application or DB integration tests were produced. No sprint or study-time entry was created.

## 5. Risk-ranked gaps and prerequisites for A

1. **RED priority — database fundamentals and invariants:** DB-01, DB-02 (needs initial foundations), DB-03. Establish SQL SELECT/JOIN, INSERT/UPDATE, constraints, transactions, client connection scope and conditional writes before complex designs.
2. **RED priority — safe concurrent mutations:** DB-04 after DB-01/DB-03; double booking and overselling are currently unprotected in independent reasoning.
3. **High — backend integration testing:** BE-07, direct tests of data integrity and concurrency against PostgreSQL. This depends on bounded backend/data slice.
4. **Supporting — NestJS boundaries and API contracts:** BE-02, BE-04, plus BE-05 tenant isolation when introducing multi-tenant APIs.
5. **Targeted FE correction:** FE-03 effect cleanup/cancellation and error handling; no repeat of already coached Search solution. FE-01 immutable toggle L3 needs a new equivalent task only if selected.
6. **Maintain, do not reteach:** strong conceptual samples on BE-01 event loop, FE-02 server/client split, BE-06 idempotency, OPS-02 canary rollback, ARCH-01 requirement classification, QA-01 async notifications. These are **not** target-level mastery.

### Suggested first-sprint candidate (A decides)

One small **database correctness** vertical slice using an approved existing application or bounded interview exercise: e.g. validated persistence, explicit transaction/rollback, and PostgreSQL integration test for a critical invariant. Limit scope to availability and prerequisites. Do not auto-include concurrency at full L5 before foundational evidence. Do not create a new practice application.

Architect A must agree availability, business context, one deliverable, target skill IDs/levels, dependencies, acceptance tests, failure scenarios, and exit criteria **before** any sprint starts.

## 6. Handoff

**From:** G — Global Learning  
**To:** A — Architect / Tech Lead  
**Evidence event:** `EVT-BASELINE-0001`  
**Evidence IDs:** `OBS-P1-001` through `OBS-P1-018`  
**Canonical file:** `global/reports/P1_INITIAL_BASELINE_2026-11-22.md`  
**Status:** BASELINE_RECORDED, awaiting A planning; no active sprint.

A should read the report and current registry, agree remaining availability, and propose (not start automatically) one bounded first sprint centered on DB-01 / DB-03 with DB-02 fundamentals and BE-07 test evidence. DB-04 can follow if prerequisites are demonstrated. Do not repeat L2 probes already evidenced; do not promote coached examples. A must explicitly accept the scope before implementation.

## 7. Audit and consistency

The report is an assistant-authored diagnostic **summary of observed learner chat responses**. It is not a recording or independently rerun assessment. No code was executed, no outside review occurred, and no clinical, employment or other external personal facts are used. Exact chat-message URLs are not available in this repository. Persist this report and the canonical registry event once; future independent checks must cite their own source event IDs.
