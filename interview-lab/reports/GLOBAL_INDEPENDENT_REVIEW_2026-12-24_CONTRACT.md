# GIR-20261224 — A Coordination and D Assessment Contract

Date of preparation: 2026-12-23. Assessment date: 2026-12-24, learner starts manually.
Status: READY_FOR_D / NOT_STARTED. Standalone review; no active sprint.
Source G plan: [GLOBAL_INDEPENDENT_REVIEW_2026-12-24_PLAN.md](../../global/reports/GLOBAL_INDEPENDENT_REVIEW_2026-12-24_PLAN.md), EVT-GIR-20261224-PLAN-0001, snapshot 0.1.61, sequence 55.
Coordination event: EVT-GIR-20261224-COORD-0001 (sequence 56).
Handoffs: GIR-20261224-H01 G -> A (coordination complete), GIR-20261224-H02 G -> D (ready; D has not started), GIR-20261224-H03 A -> D (this contract).

## Scope and authorization

Learner requested a 180-minute global independent review covering React, Next.js, TypeScript, Node.js, NestJS, PostgreSQL, Redis, System Design, Docker, Kubernetes, AWS, CI/CD and Testing and subsequently instructed A to continue with G's plan. Use the requested 180 minutes and G's scope. Actual date/time availability and energy checked at session opening. No new independent review of blocked roots, no reopening S01-S04, no S05 planning/activation or application changes. No required learner-written code, runtime, deployment or provisioning; code reading, debugging prediction, read-only SQL reasoning and independent system design. No credit for planned time. Kubernetes is a short optional L1/L2 conceptual probe after required platform coverage if time permits, as specified by G; do not displace core scenarios or silently imply K8s coverage. GCP not required.

Read START_HERE.md, G plan, this contract, protocol/OPERATING_RULES.md §§5,7–10,13–14, global/SKILLS_REGISTRY.yaml, interview-lab/ACTIVE_SPRINT.yaml and source closure/diagnostic records. Previous assessments S01–S04, supplemental frontend and both E-commerce Labs inform scope and difficulty, not scores. Current historical confirmed minimum 2575 min; 79% canonical assessed coverage, 0% verified target progress, readiness UNKNOWN. No change here.

## Fixed budget and scenario groups

All times are caps, not inferred actual durations. Order may vary to reduce fatigue; 5-minute break near midpoint. Keep total 180 minutes, including summary. FE/BE/platform weights 25/50/25; 16 planned groups, equal weight within each domain. Each group receives one unseen main question with one failure or transfer follow-up if time. D constructs new exact code, data, configs and logs privately at session time, verifies expected outcomes before asking, and does not show scoring notes/answers until completion. The table below is a blueprint, not a question bank or answer key.

| Block | Minutes | Groups |
|---|---:|---:|
| Briefing and readiness | 5 | — |
| Frontend | 40 | 4 |
| Backend/database part 1 (SQL x3 + Node) | 40 | 4 |
| Break | 5 | — |
| Backend/database part 2 | 40 | 4 |
| Architecture/platform/QA | 40 | 4 |
| Findings and close | 10 | — |
| Total | 180 | 16 |

### FE — 4 x 10 min

| ID | Skills | Format and eligible scenario family | Observable criteria |
|---|---|---|---|
| FE1 | FE-01, FE-05 | React list/detail UI bug, new component excerpt and interaction trace, not a repeated stale-state/version/shared-store or FSD exercise. | Predict actual UI/render behavior; locate cause; give minimal defensible fix and regression/measurement idea. |
| FE2 | FE-02, FE-03 | Next.js public content freshness and loading/error behavior, supplied cache policy and navigation/request trace; no server/client-boundary exit, refresh isolation or NEXT_PUBLIC configuration repeat. | Explain request/render/cache behavior under stated assumptions; choose freshness/invalidation strategy; justify user impact and verification. |
| FE3 | FE-04, FE-05 | TypeScript discriminated union and form payload validation, new domain; interpret compiler/runtime behavior, accessibility case. | Explain type narrowing versus runtime validation; identify malformed input, correct handling and accessible feedback. |
| FE4 | FE-06, FE-03 | UI integration-test/debugging excerpt for failed or empty server response; new user journey. | Diagnose brittle assertion/mock or wrong async expectation; propose meaningful user-visible positive/negative test and appropriate mock boundary; avoid versioning/refresh gates. |

### BE/DB — 8 x 10 min (SQL 30 min)

| ID | Skills | Format and eligible scenario family | Observable criteria |
|---|---|---|---|
| DB1 | DB-02 | Read-only JOIN/aggregation report with small novel relation fixtures and concrete expected rows. No window function, NOT EXISTS, constraints or transaction experiment. | Trace join cardinality, grouping/filtering and returned result; distinguish a wrong result from merely inefficient query. |
| DB2 | DB-02 | Read-only query and supplied simplified EXPLAIN estimates; realistic selectivity/index/ordering trade-off. | Explain plan evidence, propose justified index candidate conceptually, account for costs, state what would be measured before changing anything. |
| DB3 | DB-02 | Read-only paginated/reporting query with deterministic order and timestamp ties, new data and contract, no mutation/concurrency exercise. | Predict returned page or ranking, explain stable ordering and scope/edge case; state verification using supplied rows. No window functions or exhausted roots. |
| BE1 | BE-01 | Node streaming/backpressure or bounded-memory diagnostic with a new trace. | Explain resource problem, identify relevant symptom and mitigation, propose observation; do not assess blocked I/O-vs-CPU or cancellation distinction. |
| BE2 | BE-02, BE-04 | Nest request lifecycle/interceptor/DTO mechanism from a fresh excerpt, no DI token resolution or catch/exception propagation retest. | Trace actual middleware/guard/interceptor/pipe/handler path relevant to excerpt; predict validation and response transformation; identify a diagnostic or test. |
| BE3 | BE-05 | Resource authorization in a new multi-user document/app endpoint; authenticated identity and ownership policy supplied. | Distinguish authentication from object authorization; fail closed, prevent unauthorized data disclosure, give positive and negative verification. No authoritative pricing, refresh isolation, token lifecycle or DB gate reopening. |
| BE4 | BE-06 | Redis/cache/queue failure trace for a new background workload, bounded transient retry and cache freshness/TTL. | Predict failure behavior, choose bounded retry/cache strategy, explain duplicate side-effect or stale-data risk and observability. Do not ask mass replay, SQS lifecycle or lease renewal. |
| BE5 | BE-07, QA-01 | Read-only service/provider contract and test isolation/code-reading scenario without database commit/rollback assertions. | Choose appropriate unit/integration boundaries; identify mock/fixture isolation defect; propose positive/negative test and observation. No exact committed-state tests or gated database experiments. |

### Architecture/platform/QA — 4 groups, 40 min

| ID | Minutes | Skills | Format and eligible scenario family | Observable criteria |
|---|---:|---|---|---|
| ARCH1 | 12 | ARCH-01, ARCH-02, QA-01 | Independent integrated design for a new commercial read-oriented workflow (not Stories, order/reservation, prior video or e-commerce examples). New business constraints and one failure. | Clarify NFRs, coherent data/request paths, alternative with trade-offs, failure/degradation and observable verification. Avoid blocked micro-layer ownership and architecture evolution-metrics roots; assess only eligible design scope. |
| OPS1 | 10 | OPS-01, OPS-05 | Docker/container networking/volume/lifecycle incident with unseen config fragment and logs. | Identify build/runtime/network or readiness cause from evidence; propose scoped remediation and observable check; no Compose CMD override. |
| OPS2 | 9 | OPS-02, QA-01 | CI/CD workflow excerpt and failed test/release trace; artifact identity, deployment gates and rollback. | Trace jobs/dependencies, isolate problem, protect release from failed checks, propose rollback and verification. Migration compatibility only conceptual if non-gated; no database execution or committed-state test. |
| OPS3 | 9 | OPS-03, OPS-05; optional OPS-04 | AWS network/service/identity and incident scenario, new topology; optional decomposition of Kubernetes workload/service/probes or IaC vs orchestration in remaining time. | Justify ingress/egress, resource access and least privilege, identify risk/observable signal and mitigation. Kubernetes only if core covered and time remains: explain essential distinct responsibilities in the stated configuration; record separately as optional observation, not extra scored group, not implementation. |

## Eligibility controls (hard exclusions)

G plan section 3 is controlling. Before asking, cross-check all BLOCKED/exhausted roots and attempts in closed ACTIVE_SPRINT and supplementary event evidence. Do not score a task testing those roots indirectly. Exclude S03-H02; DB-01 and P-DB01-S03 NOT_RUN, DB-03 visibility, DB-04 isolation/locking/concurrency, BE-07 exact committed-state assertions. Also exclude exhausted Node I/O/CPU and cancellation; Nest DI-token and exception propagation; layer ownership and authoritative pricing; SQS lifecycle and lease renewal; Compose CMD override; window functions and mass retries; architecture evolution metrics; FE FSD dependencies, shared-store ownership, per-run state version, refresh isolation, public build-time config, historical Dec 12 server/client boundary correction limit; R2 NOT EXISTS empty-set. Preserve exact historical counts, even if unknown. A scoped BLOCKED skill can have an unrelated eligible subtopic only per G plan. DIAGNOSED under two attempts may be sampled once in a genuinely new context unless gated. Prior passes not replayed without justified transfer/retention. If overlap discovered, record DEFERRED and substitute an eligible novel scenario within time; never count as failed or reset attempts. No new corrective teaching during exam.

## D rubric and close

One scenario is scored /10 using G rubric: correctness 0–4 (actual mechanism/result; major errors cap appropriately), independence 0–2.5 (unassisted full credit, minor nonessential aid partial, essential aid invalidates independent PASS), failure/edge handling 0–2 (0 none/incorrect, 1 partially reasoned, 2 concrete consequence and mitigation/verification), reasoning/communication 0–1.5 (0 unsupported, 0.75 partial, 1.5 clear justified decision). D predefines expected mechanism, critical violations, acceptable alternatives and scoring anchors for exact prompt. Clarifying requirements is not assistance. No score for unanswered/deferred/NOT_RUN; if partial actual initial answer exists, score only what is evidenced. Preserve initial answer before any feedback; essential hints separate coached response; no solution before sequence finishes. 8/10 plus no critical error for scoped PASS. Critical safety/correctness violations (e.g. unauthorized disclosure, material incorrect report presented as correct, unsafe release despite failed gate, critical failure handling absent) are explicitly identified per prompt in advance and cannot be compensated by averages. Do not turn excluded prerequisites into critical requirements.

Record per group: ID, primary domain, skill IDs, exact prompt/context and initial answer or faithful evidence excerpt, tested scope/level, rubric components, total, assistance, PASS/FAIL/DEFERRED/UNKNOWN, critical error and rationale, actual time if known, evidence reference. Optional K8s excluded from fixed 16-score formula and reported separately. Domain means and pass counts with scored/planned/eligible denominators; only if all 16 scored use 0.25 FE mean + 0.50 BE mean + 0.25 platform mean. No missing values imputed. Strong conceptual sample requires each fully tested core domain >=8, no critical failures or unassessed expected eligible criterion, independent failure/verification reasoning. Otherwise partial/reduced coverage as supported. Supplied code reading conceptual scope at most L2; independent design candidate level only per protocol and actual evidence. No L3+ implementation claims or global readiness percentage. Senior readiness NOT_ESTABLISHED if critical gates or required independent implementation/verification evidence remain unresolved. No automatic skill promotions.

During last 10 min discuss evidence, not teach. Report actual minutes (learner confirmation), fatigue/early-stop limitations, unassessed scope; record a separate review completion event/report following operating protocol only when done. Return evidence to G for independent validation and administrative status to A; retain S01–S04 closure and past delivery figures, no S05. No cross-chat automation; learner manually brings handoff to D. Learning remains paused outside the authorized standalone review.
