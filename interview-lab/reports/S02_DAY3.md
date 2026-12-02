# S02 Day 3 — 2026-12-02

Source: EVT-S02-DAY3-0001 (sequence 22); role C, backend_2; task S02-T04.
Status: teaching checkpoint closed; no independent acceptance.

## Time and method
120 minutes planned; 90 minutes actual, explicitly confirmed as final by learner. Cumulative S02 confirmed time at least 280 minutes (Days 1 and 2 lower bounds, Day 3 exact). Domain split unknown. Guided examples, multiple-choice predictions and conceptual visual simulations only. Local Node availability not confirmed; PostgreSQL prerequisite gate remains blocked. No actual runtime trace or DB tests; all experiments NOT_RUN.

## Evidence
Q1–Q14 answers: B,C,C,C,B,C,C,B,A,D,B,C,B,B.
Keys: B,C,C,C,B,C,C,C,B,B,B,C,B,B.
11/14 correct (78.6%): Q1–Q7 and Q11–Q14 correct; Q8–Q10 incorrect.

| Scope | Correct |
| --- | --- |
| Node I/O vs CPU and worker architecture | 3/3 |
| Connection pool and diagnosis | 2/2 |
| External side effects and outbox | 2/2 |
| MVCC, rollback, atomicity vs isolation | 0/3 |
| Row locks, conditional update failure handling, deadlock, shared transactional client | 4/4 |

All questions followed teaching; not independent exit evidence. No separate architecture defense score today. No new verified level, no canonical downgrade or promotion.

## Coverage and limitations
Compared synchronous CPU blocking with timer-based asynchronous wait and PostgreSQL network I/O; async/await does not offload CPU work. Worker threads, chunking and background worker discussed as alternatives only. Reviewed Promise.all, pool bounds, pool exhaustion, missing release, pg_stat_activity, external calls inside transactions, dual write and transactional outbox.
Reviewed READ COMMITTED visibility, rollback, stale read/lost update, guarded UPDATE and rowCount, SELECT FOR UPDATE, lock wait versus deadlock and consistent lock ordering. Read supplied Unit of Work, repositories and service using a shared PoolClient. Examples abbreviated and unexecuted; missing full 404/409 mapping, specific constraint mapping, user check and rollback failure handling. Some conceptual discussion of deadlock and outbox went beyond core approved slice; no implementation, new contract, or scope expansion authorized. Do not treat those topics as additional acceptance criteria.

## Gaps and anti-loop
BE-01: 3/3 guided runtime answers positive, but no observable experiment and prior correction limit exhausted; retain BLOCKED for I/O/CPU independent exit; no repeat lecture. Cancellation blocker untouched.
DB-03/DB-04: learner predicted uncommitted value visible (Q8), rollback leaves updated value (Q9), and transactions run strictly sequentially (Q10). Hypothesis: conflates SQL execution, commit visibility and isolation. Two guided correction explanations used for visibility/rollback (two-connection visualization and explicit state-transition example); no further same-method loop. Mark scoped gap BLOCKED for independent verification, defer to D/G; Q12 correct rollback action after duplicate and Q14 correct shared client identification indicate contextual recognition, not stable mastery. Prior independently validated narrow DB-03 L2 retained; no standalone reassessment.
DB-01 remains BLOCKED; AC04 DEFERRED; no live concurrent experiment. Existing DI/API gaps unchanged. All acceptance criteria unpassed (0/6); independent checks 0; all experiments NOT_RUN. Guided code reading completed, not delivery verification.

## Next permitted action
Day 4 S02-T05, 2026-12-03: learner approved 150 minutes (original 120, +30). Revised sprint budget 630 minutes, original 600 retained in history; no change to technical scope, criteria or role assignments. Use added time for concrete test assertions and failure-case review, not repeat course. Suggested agenda: 25 min committed-state expectations, 55 min supplied integration test walkthrough/execution if environment permits, 35 min exact assertions/mock distinctions and failure cases, 25 min architecture defense, 10 min checkpoint. Keep live concurrent case gated on DB-01. No mandatory independent implementation. If environment unavailable, record NOT_RUN, predicted outcomes only. Day 5 D independent review remains planned for 120 minutes.
