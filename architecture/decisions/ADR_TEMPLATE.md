# ADR Template — Architecture Decision Record

**Template version:** 1.0.0  
**Record status:** TEMPLATE (not an accepted decision)

Copy this file to `ADR-NNN-short-title.md` using the next available unique ID. Do not count this template as an architecture decision or assessment.

Use the smallest useful record: one important decision, one business context, the main risk, a meaningful alternative and a verification method. Expand only when the decision warrants it.

## 1. Metadata

- **ADR ID:** TBD
- **Title:** TBD
- **Date:** TBD (ISO 8601)
- **Status:** PROPOSED / ACCEPTED / SUPERSEDED / REJECTED
- **Owner:** A — Architect / Tech Lead
- **Sprint / task reference:** NONE
- **Related skill IDs and target levels:** TBD
- **Source event ID:** NONE
- **Supersedes / superseded by:** NONE

## 2. Context

- Business outcome or user need:
- Current system and relevant boundaries:
- Functional and non-functional constraints:
- Known facts:
- Assumptions and unresolved questions:

State the actual constraints. Do not invent traffic, SLAs, budgets or employer architecture.

## 3. Decision

- Chosen approach:
- Why it fits the current business context:
- Affected contracts, modules, data or infrastructure:

## 4. Alternatives and trade-offs

| Option | Main benefit | Cost or limitation | Reason selected or rejected |
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

Compare at least one meaningful alternative when feasible. Include the simplest viable approach. Avoid choosing a technology solely because it is fashionable or appears on the learning roadmap.

## 5. Risks and verification

| Risk ID | Failure scenario / business impact | Mitigation | Test or observable evidence | Status |
| --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | UNKNOWN |

Identify the invariant or measurable outcome that matters. A planned test is not a passing test. Record evidence references only after execution or independent review.

## 6. Consequences and reconsideration

- Benefits expected:
- Complexity, operational cost or technical debt introduced:
- Rollback or migration approach (if relevant):
- Reconsideration trigger (e.g. measured load, security finding, changed requirement):

## 7. Interview defense

- Explain the decision in 60–90 seconds:
- Why not the main alternative?
- What could fail and how would you detect it?

Capture an independent answer or a reference to its assessment only when performed. Acceptance of an ADR alone does not verify a skill level.

## 8. Record and handoff

- Decision review outcome:
- Affected roles / follow-up task IDs:
- Evidence references:
- Event ID (`ADR_ACCEPTED` or other appropriate event):
- Related ADR references:

After acceptance, preserve the record. Supersede significant changes with a new ADR and link the previous decision. Follow the event → relevant state → recovery index write-and-verify order in [OPERATING_RULES.md](../../protocol/OPERATING_RULES.md).
