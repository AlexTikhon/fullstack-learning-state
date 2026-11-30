# S02 Day 1 — 2026-11-30

Source: EVT-S02-DAY1-0001; role C, backend_2; task S02-T02.
Status: teaching checkpoint closed, acceptance not established.

## Time and method
120 minutes planned; 90 minutes explicitly confirmed elapsed before final architecture discussion and three additional worked examples. Additional time and final total unknown. No domain split measured; do not infer from timestamps. Learner requested stop and Day 2 next.
Guided visual examples, SQL predictions and supplied code reading only. No local PostgreSQL available; EXP01 NOT_RUN. No independent implementation or D assessment.

## Evidence
Guided answers Q1–Q16: C,A,C,C,A,A,C,C,A,A,A,D,B,A,C,A. Correct keys: B,A,B,C,A,C,C,C,B,B,B,B,B,B,B,C. Correct Q2,Q4,Q5,Q7,Q8,Q13: 6/16 (37.5%). This is a coached learning sample, not a mastery percentage.
Q1 invalid FK, Q3 nullable FK, Q6 zero-row guarded update, Q9 cascade does not adjust counter, Q10 INSERT without RETURNING, Q11 EXISTS outer result, Q12 COUNT bigint string, Q14 WHERE before grouping, Q15 inconsistent counter query, Q16 conflict ignored before COMMIT were incorrect.
Final architecture response: coached 7/10 mentor estimate; identified counter inconsistency and proposed updating both tables or computing availability; omitted explicit transaction, constraint limitations and concurrent overselling protection.

## Coverage and risks
Reviewed cardinality, mandatory FKs, composite UNIQUE, CHECK, row-local vs cross-row invariants, parameterized SQL, QueryResult, RETURNING, mapping, EXISTS, COUNT, CASE, COALESCE, HAVING, CTE, ON CONFLICT, computed vs stored counter.
Additional supplied examples: race/guarded UPDATE vs FOR UPDATE, PoolClient vs ORM transaction manager, lost update vs atomic decrement or optimistic version check. Examples not executed. No new application, contract change or accepted ADR.
DB-01 remains BLOCKED: two historical corrections preserved; changed-method visual/prediction fallback used, actual observation unavailable. Guided gate insufficient; independent D exit NOT_RUN, not an independent failure. No additional same-method correction; escalate foundational gap to G through sprint closure. AC04 deferred unless prerequisite independently established.
Additional gaps: SQL result interpretation (rows/rowCount/RETURNING/aggregate type), SQL logical execution, cross-row invariant and conflict/commit reasoning. Do not reopen entire SQL course. Previously validated scoped DB-02/DB-03 L2 unchanged; no canonical changes. ARCH-01 still diagnosed. BE-07 and Node runtime/cancellation blockers unchanged.
Teaching deviation: expanded SQL code reading instead of planned disposable DB execution; exact sub-block time unknown. No runtime proof. All four experiments remain NOT_RUN; 0/6 acceptance, zero independent checks. No independent level promotion.

## Next permitted action
Day 2, S02-T03, C: NestJS request path and DI tokens (25 min), GET/POST DTO code reading (30), HTTP validation/error mapping (35), transaction ownership (20), checkpoint (10). No mandatory code writing. Continue without repeating SQL diagnostics. Day 3 live concurrency remains gated.
