# S03 Day 3 — Consistency and Reliability

- Date: 2026-12-10; task S03-T04; event EVT-S03-DAY3-0001.
- Learner-confirmed total: 120 minutes, including first 60 minutes and subsequent advanced review. Individual topic/domain and pilot preflight time unknown.
- Method: guided architecture, supplied TypeScript/SQL snippets, oral conceptual answers and illustrative simulations. No independent implementation, PostgreSQL execution, AWS provisioning or deployed measurements.

## Conditional DB-01 pilot

P-DB01-S03: NOT_RUN. The session assistant reported PostgreSQL/psql/Docker unavailable; no actual runtime or command output is evidenced in this chat. No SQL execution, fixture, independent D transfer or pilot pass. Actual preflight duration unknown. Stop condition applied; do not retry or substitute simulated assessment. DB-01 remains BLOCKED; prior two corrections and consumed S02 exit retained. G review required before additional prerequisite work; AC04 remains DEFERRED, other gates unchanged.

## Guided scores

| Main checkpoint | Score | Observation |
|---|---:|---|
| Transactions / Unit of Work | 9 | Identified email before commit risk; proposed sending after successful transaction. Mentor supplied crash gap and outbox. |
| Transactional Outbox | 10 | Identified repeat publication after crash between publish and mark; proposed stable event ID and idempotent consumer. |
| Idempotency / payments | 9 | Proposed payment key and persisted result; supplied processed-events schema not specific to payment attempts. Mentor explained stable provider key, unknown outcome and reconciliation. |
| SQS visibility | 7 | Recognized processing longer than visibility, idempotency and DLQ; incorrectly emphasized backlog rather than overlapping executions; omitted timeout adjustment. |
| SQS follow-up | 7 | Recognized deduplication and deletion after successful prior work; confused SQS push/pull and visibility expiry, omitted explicit DLQ answer. |

Main 42/50 = 8.4/10.

| Advanced checkpoint | Score | Observation |
|---|---:|---|
| Optimistic locking | 10 | Correct choice for long-lived edit form; initially treated separate fields as nonconflicting despite full PUT. Mentor explained lost update and PATCH alternative. |
| Outbox lease recovery | UNKNOWN | Learner explicitly did not know; no numerical score. Worked lease example supplied. |
| Heartbeat / lock renewal | 7 | Recognized owner, ID and expiry but not periodic renewal; explained afterward. |
| Distributed lock vs idempotency | 10 | Correctly identified released lock cannot prevent later duplicate charge; persistent result/provider key clarified. |
| Saga compensation | 7 | Correct refund and stock release; withdrew order cancellation and omitted local commit reason. |
| SNS/SQS fan-out | 7 | Incorrectly assumed one queue delivers event to each worker sequentially; selected SNS with independent consumers and isolation. |

Advanced 41/50 = 8.2/10 across five scored answers; UNKNOWN excluded. Day total 83/100 = 8.3/10; prior displayed 7.9/8.2 headline superseded by explicit arithmetic. Three-day equal-weight guided mean (8.5 + 9.1 + 8.3)/3 = 8.63/10. These are informal teaching scores, not independent competency measures; no invented topic mastery percentages.

## Candidate design and limits

One transaction-scoped client with UoW coordinates order, stock and outbox writes; external calls outside DB transaction. Outbox publication can repeat; idempotency must cover actual business effect, not merely an ID. API scoped key + request hash + durable result, provider-supported stable payment key and reconciliation for ambiguous timeout. Conceptual SQS pull, receipt handle, visibility extension, delete after success, bounded redrive and DLQ; SNS fan-out to separate queues. No actual broker or DB tested. Advanced review included conceptual conditional stock updates, optimistic/pessimistic locking, SKIP LOCKED claim/lease/token/heartbeat, Redis lock limitations, Saga compensation and EventBridge routing. These were illustrative architecture extensions chosen during teaching, including topics beyond the narrow original overview (advanced concurrency/payment); not approved implementation scope, no prerequisite remediation or independent advanced concurrency assessment. No claims of correctness from illustrative code.

## Anti-loop / next

- GAP-S03-SQS-LIFECYCLE (OPS-03): BLOCKED; 2 local feedback cycles conservatively recorded. Hypothesis: confuses pull-based receipt, visibility expiry and processing completion; initially predicted backlog rather than concurrent duplicate processing and later excluded visibility timeout from crash recovery. Two feedback cycles counted conservatively; no additional same-root correction this sprint. Distinct eligible D scenario only, no canonical promotion.
- GAP-S03-LEASE-RENEWAL (ARCH-01): BLOCKED; 2 local feedback cycles conservatively recorded. Lease recovery initially unknown; after explanation recognized owner and expiry but omitted periodic renewal. Worked lease example and heartbeat clarification exhaust local correction budget; no repeat this sprint.
- GAP-S03-SAGA-COMPENSATION (ARCH-01): DIAGNOSED; 1 local feedback cycles conservatively recorded. Recognized refund and release but withdrew cancellation of order and omitted why committed local transactions cannot be rolled back. One feedback supplied; retain for future eligible design review, no new microservice implementation.
- GAP-S03-SQS-FANOUT (OPS-03): DIAGNOSED; 1 local feedback cycles conservatively recorded. Initially assumed different workers on one queue receive same event sequentially; selected correct SNS plus separate queues alternative. One contrast supplied; no repeat quiz; eligible novel cloud design review only.
Prior blockers and independent levels unchanged. Day 3 guided session complete, pilot separately NOT_RUN. Three of five scheduled days, 360/600 minutes (60% schedule/time coverage); acceptance 0/6, AC04 deferred; canonical coverage 79%, verified target progress 0%, readiness UNKNOWN. Historical confirmed minimum 1255 minutes; Wipro estimate separate.

Handoff C -> G: S03-H02 / P-DB01-S03 / EVT-S03-DAY3-0001; review unavailable pilot and choose frontend-oriented strategic recommendation before additional prerequisite work; exit = explicit G decision preserving all gates. No automatic chat communication. Day 4 S03-T05 (Dec 11): graceful shutdown, new Express error/logging context, business-rule testing conceptual only, AWS deployment and decision defense. D Day 5 eligible scoped checks only.
