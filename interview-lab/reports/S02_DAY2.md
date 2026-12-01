# S02 Day 2 — 2026-12-01

Source: EVT-S02-DAY2-0001; role C, backend_2; task S02-T03.
Status: teaching checkpoint closed; independent acceptance not established.

## Time and method
120 minutes planned; learner explicitly reported 20 minutes remaining (100 elapsed) before final module walkthrough and architecture discussion. Final additional time unknown. No measured domain split.
Guided explanations, supplied NestJS/SQL code reading and simulated request flows only. No application changes, independent implementation, real HTTP calls, or PostgreSQL experiments.

## Evidence
Guided answers Q1–Q14: A,B,A,C,B,A,C,C,A,C,A,B,A,B.
Correct keys: B,B,B,C,B,C,C,C,B,C,B,B,B,B.
Correct Q2,Q4,Q5,Q7,Q8,Q10,Q12,Q14: 8/14 (57.1%).
Topic split: DI/scopes 3/5; DTO/validation 2/3; error handling/architecture 2/4; API reliability 0/1; transaction ownership 1/1.
Final architecture defense: coached mentor estimate 6/10. Learner correctly separated Controller, Application Service and Repository responsibilities and identified shared transaction client; confused singleton Pool with checked-out PoolClient, atomicity with concurrency, and tight versus loose coupling. Corrected with visual connection ownership example. Controller role expanded into inbound adapter, routing, request extraction, command mapping, use case invocation and HTTP response mapping.

## Coverage
Module registration, imports/exports, class and symbol DI tokens, custom provider registration (useClass/useValue/useFactory/useExisting), default/request/transient scopes, stateless services and cross-user leakage risk.
Request lifecycle, ParseIntPipe, class-based DTO runtime validation, whitelist/forbidNonWhitelisted/transform, mass assignment risk and business-rule boundaries.
GET/POST HTTP contracts, built-in exceptions, catch propagation, exception filters, interceptors, SQLSTATE mapping by constraint, domain errors and stable machine-readable error codes.
HTTP timeout after COMMIT, UNIQUE vs idempotency key (conceptual alternative, not a scope change).
Transaction ownership, shared PoolClient, Unit of Work, Prisma transaction client, TypeORM manager, abstraction trade-offs, end-to-end supplied module walkthrough.
Examples were abbreviated and unexecuted; missing full 404/409 mapping, positive eventId check, pool shutdown and rollback-error handling explicitly disclosed. No production readiness claim.

## Open gaps and anti-loop
BE-02: DI registration/token resolution (Q1/Q3 missed; Q2/Q4/Q5 correct); no full DI repetition.
BE-04: runtime validation timing (Q6 missed), exception propagation (Q9/Q11 missed; visual changed-method explanation, stop same-method questions), HTTP timeout vs DB commit (Q13 missed).
DB-03: Pool vs PoolClient and atomicity vs concurrency confused in coached architecture defense despite correct Q14; previously validated narrow L2 retained, no canonical downgrade or new verification. ARCH-01 still diagnosed.
DB-01 remains BLOCKED with prior history intact. Independent D exit NOT_RUN. AC04 deferred unless prerequisite independently established. No repeat SQL course. BE-07 and Node I/O/CPU and cancellation blockers unchanged.
All experiments NOT_RUN. Acceptance 0/6; independent checks 0; no verified level changes. Scores are teaching metrics, not interview readiness.

## Next permitted action
Day 3 S02-T04: one changed-method observable Node.js HTTP I/O vs synchronous CPU diagnostic, max 30 minutes for prior blocker; verify environment first. No repeat course or reset of history. If unavailable, code reading and NOT_RUN. Concurrent reservation experiment and AC04 gated by DB-01; use supplied code reading only while gate remains insufficient. Follow approved agenda and checkpoint actual confirmed time. No mandatory independent implementation.
