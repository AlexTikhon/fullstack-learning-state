# S02 Day 4 — 2026-12-03

Source: EVT-S02-DAY4-0001 (sequence 23); role C, backend_2; task S02-T05.
Status: teaching checkpoint closed with architecture defense omitted at learner request; no independent acceptance.

## Time and method
150 minutes planned; 90 minutes actual explicitly confirmed by learner. Cumulative S02 confirmed time at least 370 minutes (Days 1–2 lower bounds, Days 3–4 exact). Domain split unknown. Guided code reading, multiple-choice predictions and open assertion tasks only. No Jest, PostgreSQL, Docker or HTTP tests executed. All experiments NOT_RUN.

## Evidence
Multiple-choice question IDs: 1,2,4,5,6,7,8,9,10,12,13,14,15,16.
Answers: C,B,C,B,A,C,C,C,C,C,D,C,C,B.
Keys: C,B,C,B,B,C,C,B,C,C,B,C,C,B.
11/14 correct (78.6%); Q6, Q9, Q13 incorrect.
Teaching groups as reported: unit/integration and failure testing 3/3; mocking and coverage 3/4; test isolation 2/3; Unit of Work and error handling 1/2; reliability/regression 2/2 (Q16 grouped with isolation, Q10 with isolation, Q9 with isolation; Q14/Q15 reliability).
Open assertion tasks: 0/2 successful. Q3 coached mentor estimate 3/10: learner identified capacity concern and HTTP 409 but misread successful scenario and compared remaining with reservation count; expected 201, capacity 5, remaining 1, four reservations including new user 104. Q11 learner said "don't know"; supplied missing assertion remaining === 2 after duplicate rejection. No numeric score assigned to Q11. Both followed guided examples; not independent exit evidence.
Architecture defense offered and explicitly declined by learner: NOT_ASSESSED, not a failure score. No independent assessment, no verified level changes.

## Coverage
Unit vs integration vs API-level E2E; Jest lifecycle, NestJS testing module useValue, dependency mocks, AAA, assertions, spyOn, clear/reset/restore, error mapping, coverage limitations. Testcontainers example, migrations, isolated TRUNCATE + seed, separate schemas/databases, transaction-based isolation limitations. Duplicate reservation, committed-state checks and business invariant capacity = remaining + reservation count in the agreed model. Unit of Work mock tests, rollback failure, connection discard, exception propagation; forced failure after successful UPDATE, regression/mutation testing, boundary values, CI checks and parallel suite conflicts.
Examples are supplied and unexecuted; full application setup/migrations and production error handling not demonstrated. Concurrent test remains gated. Correct answers identify expected behavior, not runtime proof.

## Gaps and anti-loop
BE-07 committed-state assertion formulation: 0/2 open tasks; guided worked success/failure examples and before/after comparison supplied; no further same-method correction. Retain scoped BLOCKED; D independent AC05 only on a new scenario if learner agrees. Existing gap history preserved. BE-07 mock lifecycle (Q6 clear vs reset), test isolation/fixture state (Q9) DIAGNOSED; correct Q10 and Q16 show contextual recognition. BE-04 exception propagation recurring (Q13 rollback exception replaces original); prior correction limit preserved, no repeat course. DB-01, DB-03/DB-04 visibility/isolation, BE-01 I/O/CPU and cancellation remain blocked; DI tokens remain open. Prior validated narrow DB-02/DB-03 L2 unchanged.
ARCH-01 remains DIAGNOSED, Day 4 defense NOT_ASSESSED. AC06 independent check still pending, subject to learner willingness. AC04 DEFERRED pending DB-01 gate. All acceptance 0/6, independent checks 0; no canonical changes.

## Handoff C to D
S02-T06, Day 5, 120 minutes planned. Sources: events EVT-S02-DAY1-0001 through EVT-S02-DAY4-0001 and corresponding reports. Recover GitHub checkpoint; conduct approved novel conceptual scenarios, one at a time without hints before initial answer. AC01 single DB-01 independent exit; AC04 only if prerequisite established, otherwise deferred. AC02 NestJS DI/contract; AC03 supplied new runtime trace with execution limitation explicit; AC05 exact committed-state assertions; AC06 architecture defense if learner agrees. Record scope, assistance, score, critical errors, actual time and unexecuted experiments. 8/10 plus no critical error per criterion. Do not equate guided scores with independent verification. No mandatory coding. A coordinates closure and G validates eligible evidence. No automatic chat communication.
