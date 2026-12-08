# S03 Day 1 — Architecture, Express and AWS

- Date: 2026-12-08; task S03-T02; handoff S03-H01; event EVT-S03-DAY1-0001.
- Learner-confirmed actual total: 120 minutes, including advanced review. No extra 60 minutes recorded; per-domain and per-block actual split unknown.
- Revised learner-approved planned window: December 8–12, 2026; budget 600 minutes unchanged. No backfill for December 7.
- Method: guided theory, supplied code reading, conceptual questions and illustrative simulations. No executed backend, PostgreSQL, or AWS; no resources provisioned. No independent verification.

## Guided observations

| Topic | Main | Advanced | Observation |
|---|---:|---:|---|
| Architecture (ARCH-01) | 9 | 9 | Shared use case, modular monolith reasoning; clarified monorepo vs deployment architecture. |
| Application layers (ARCH-01, BE-03) | 10 | 6 | Initially placed universal order limit in domain; later confused rule ownership and persistence. |
| Express (BE-04) | 9 | 10 | Correct 400 and skipped controller; confused console log with response body; correctly traced auth registration order. |
| Code reading (ARCH-01, BE-03, BE-04) | 7 | 7 | Identified architecture, validation and security concerns; missed composition root change, client price manipulation, atomicity and concurrent stock risk. |
| AWS (OPS-03) | 8 | 10 | Correct ECS/Fargate choice; later correctly distinguished ECR, ECS and ALB, recalled IAM/CloudWatch. |

Main mean 8.6/10; advanced mean 8.4/10; combined mean 8.5/10. Informal teaching scores, not calibrated independent assessments. All five planned topics covered; one of five planned days completed (20% schedule coverage), 120/600 minutes logged. No acceptance criterion passed independently.

## Annotated request path and decisions

Express JSON parser and route validation -> handler/controller -> CreateOrder application use case -> domain factory/rules and repository ports -> in-memory adapters in supplied example; PostgreSQL adapter discussed, not implemented or run. Composition root wires dependencies. Domain owns rules; infrastructure maps/persists domain objects; application initiates operations. Supplied example checks stock but does not reserve it; not consistent or production-ready. Authoritative pricing, atomic writes and concurrency risks explained, not verified. Conceptual AWS design ALB -> ECS Service on Fargate -> RDS PostgreSQL; ECR image registry, IAM and CloudWatch. No production deployment or ADR.

## Gap and anti-loop

GAP-S03-LAYER-OWNERSHIP (ARCH-01, related BE-03): learner initially attributed cancellation status rule to infrastructure, then selected application rather than infrastructure for SMTP-to-SES replacement, then proposed invoking business rules in repository. Two targeted explanations (cancel/save separation; adapter substitution and dependency direction); no independent exit passed. Local BLOCKED, no further same-root correction this sprint. D may assess eligible novel AC01 scenario without hints; G owns canonical changes. Hypothesis: conflation of domain object use by adapters with business-operation ownership. Existing DB and other historical gaps unchanged; DB-01 conditional Day 3 pilot and AC04 gate remain intact.

## Next

Day 2, December 9: S03-T03 backend patterns and business logic within approved scope. No restart of Day 1 or old SQL/NestJS/Node fundamentals. No separate handoff needed for C continuation.
