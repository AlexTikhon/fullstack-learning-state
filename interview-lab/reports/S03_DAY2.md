# S03 Day 2 — Backend Patterns and Business Logic

- Date: 2026-12-09; task S03-T03; event EVT-S03-DAY2-0001.
- Learner-confirmed actual total: 120 minutes, including advanced review. Actual domain and individual topic time split unknown.
- Method: guided explanations, supplied code reading, conceptual questions and illustrative simulations; no independent assessment, backend execution, PostgreSQL experiment, or AWS provisioning.

## Guided observations

| Topic | Main | Advanced | Observation |
|---|---:|---:|---|
| Dependency injection and lifetime (ARCH-01, BE-03) | 9 | 9 | Correct pool/service singleton and request context scope; identified shared mutable request-state risk; clarified use of existing method argument rather than new ID. |
| Repository and Data Mapper (ARCH-01, BE-03) | 8 | 8 | Recognized persistence mapping and database-side pagination; incorrectly proposed injecting mapper into Order entity and request pagination into constructor. Feedback: mapper in adapter; request parameters in method; push filter/sort/limit to database. |
| Tactical DDD (BE-03) | 10 | 10 | Correct Entity versus Value Object classification; correctly defended historical purchase price snapshot. Aggregate and domain events explained, not independently tested. |
| Business logic and patterns (BE-03, ARCH-01) | 7 | 10 | Recognized client price cannot be trusted but proposed price comparison/rejection without clearly selecting authoritative price; explained server-side pricing contract and optional expected-price alternative. Correctly chose Strategy interface and separate delivery algorithms; registry supplied by mentor. |
| AWS RDS (OPS-03) | 10 | 10 | Correct Multi-AZ/read replica/backup distinction; calculated 500 potential connections against 200 limit; chose RDS Proxy and rejected read replica as write scaling solution. Clarified customer config responsibilities and potential versus actual connection count. |

Main 44/50 (8.8/10); advanced 47/50 (9.4/10); combined 91/100 (9.1/10). Day 1 guided 8.5/10; equal-weight mean across both days 8.8/10. Informal teaching scores, not calibrated independent competency results. Five of five Day 2 topics covered. Two of five sprint days completed (40% schedule coverage), 240/600 confirmed minutes.

## Use-case design

CreateOrder receives customer identity fixture, product ID and quantity; obtains authoritative product price from ProductRepository; Order.create enforces quantity 1–100, EUR currency and EUR 5000 total limit using Money; preliminary stock check; OrderWriter.createAndReserve expresses atomic order/stock write contract; returns result DTO. Price is not taken from HTTP input. Historical unit price must remain stable even after catalog changes. Database adapter, concurrent stock protection, price freshness policy at commit and idempotency are not implemented or independently verified. Strict rejection of extra input fields is a proposed HTTP validation policy; actual middleware execution not demonstrated. Domain events and delivery strategies are illustrative conceptual extensions, not new implementation scope.

## Gaps and anti-loop

- GAP-S03-LAYER-OWNERSHIP remains BLOCKED with two prior corrections; mapper-in-entity mistake is a recurrence observation, not an additional correction cycle or independent exit. No reset or promotion.
- GAP-S03-REPOSITORY-PARAMS: request-specific pagination proposed as constructor dependency; feedback provided once, move to method and push filtering/sorting/limit into persistence. DI lifetime answers otherwise positive; root cause hypothesis, not verified. Do not repeat a course.
- GAP-S03-AUTHORITATIVE-PRICE: prior Day 1 code-review omission and Day 2 response did not clearly derive server price and total. Recognized untrusted client data; mentor clarified authoritative contract in Day 1 and Day 2. Conservatively treat two explanations as exhausted; local BLOCKED pending distinct eligible D assessment, no further same-root correction this sprint. Strategy answer does not verify pricing. Do not conflate with canonical skill failure.
- Existing DB-01, DB-03, BE-07 and other historical gates unchanged. No acceptance criterion independently passed; AC04 remains deferred. No canonical skill changes.

## Next

Day 3, 2026-12-10, S03-T04: conditional DB-01 pilot with real disposable PostgreSQL preflight at most 5 minutes, total pilot at most 40 minutes, one D transfer only. If unavailable or failed, stop and follow G gate; no simulation substitute. Candidate transaction/UoW/rollback and idempotency design plus conceptual SQS; preserve all other gates. No handoff yet except conditional D/G as required.
