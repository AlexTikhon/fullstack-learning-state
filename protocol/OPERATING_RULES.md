# OPERATING RULES v1.2 — Adaptive Senior Engineering & Career Lab

**Approved:** 2026-12-13; EVT-LEARNING-V12-0001 (sequence 36).

**Protocol status:** ACTIVE — consult `START_HERE.md` for current operational state.  
**Applies to:** one ChatGPT project (`full-stack`) with five role chats: G — Global Learning and A/B/C/D — Interview Lab. These are logical responsibility areas, not separate ChatGPT projects.  
**Authority:** this file defines operating rules; `START_HERE.md` indexes the latest *verified* state. If actual data conflicts with a rule, stop and reconcile rather than inventing a value.

## 1. Goal and boundaries

Prepare for **Senior Full-Stack Engineer** positions generally, not for a single employer. Working scope: React/Next.js/TypeScript, Node.js/NestJS, PostgreSQL, REST/GraphQL, Redis, Docker, Kubernetes, CI/CD, AWS and relevant GCP concepts. Technologies are **candidates**, not an obligation to use each one in every project.

Time allocation across several sprints (not every day): **25% FE / 50% BE / 25% System Design, Cloud, DevOps and QA**. Testing also belongs inside FE/BE work; avoid counting the same time twice.

Do **not** create a new practice application by default. The learner has an existing project; choose whether to reuse it only after explicitly reviewing it and agreeing the next slice.

**Primary output:** demonstrable interview competence, independently verified skills and an explained engineering decision. Shipping a feature alone does not prove mastery; passing a theory quiz alone does not prove implementation skill.

## 2. Responsibility and role boundaries

| Role or project | Owns | Does not own |
| --- | --- | --- |
| **G — Global Learning** | Canonical skills registry, learning gaps, career directions, long-term roadmap | Individual Interview Lab task execution |
| **Interview Lab — A / Architect** | Business context, architecture, priority, contracts, sprint scope, decision review | Claiming skill competence without evidence |
| **Interview Lab — B / FE engineer** | FE slice, integration, FE debugging, FE quality | Backend database architecture without a handoff |
| **Interview Lab — C / BE engineer** | BE slice, database, API, asynchronous processing, BE tests | Unilateral changes to cross-layer contracts |
| **Interview Lab — D / Practice & reviewer** | Independent checks, live coding, diagnosis, mock review | Long-term canonical skills registry |

Chats are **temporary work surfaces**, not independently synchronized agents. One learner switches roles. Do not imply that work, reading or cross-chat messaging happened automatically.

## 3. Five-day sprint contract

**One primary vertical slice per sprint** (WIP = 1). A slice can be a real feature of an existing application or a bounded interview exercise; do not require code changes when the agreed sprint is a system-design-only exercise.

- **Day 1 — Architect + diagnosis:** choose business outcome, constraints, 1–2 high-impact risks, required skills, baseline, acceptance criteria; assign FE/BE tasks.
- **Day 2 — BE delivery:** implement the minimum working backend path and validate core assumptions.
- **Day 3 — BE quality + FE integration:** guard invariants, test important failures; integrate the first end-to-end flow.
- **Day 4 — FE / Platform as required:** complete the vertical slice and run meaningful tests; Docker/CI/CD only when relevant.
- **Day 5 — independent interview review:** test without coaching, defend decisions, report evidence and gaps; plan next sprint.

**Time is a budget, not a pass criterion.** Current learner-approved budget: 180 minutes per study day, 900 minutes per five-day sprint; confirm availability for each sprint. SQL: 30 minutes per study day inside this budget. Historical budgets remain unchanged. Short tasks may consume 15–40 min; complex slices need a larger budget or narrower scope. Record planned vs actual time only when known.

Every sprint must specify: `sprint_id`, objective, business context, scope/non-goals, time budget, one deliverable, acceptance tests, targeted L-level, assigned roles, dependencies, risks and exit condition.

At budget overrun: **reduce noncritical scope, split remaining work, or carry it as an explicit debt**. Never mark a critical invariant as passed merely to close on day 5. Time allocations are targets over multiple sprints, not strict per-feature quotas.

## 4. Two independent colors

**Color 1 — IMPORTANCE** (based on target role, business risk and technical dependencies):

- `RED`: critical to a core business invariant, essential interview skill or prerequisite that blocks the slice.
- `YELLOW`: useful and important but not immediately blocking.
- `GREEN`: optional, low return for present goals.

**Color 2 — PROFICIENCY** (based on **independent evidence at the skill's target level**):

- `UNKNOWN`: insufficient verified evidence. Never automatically equate unknown with failure.
- `RED`: independent check reveals a material gap or critical failure.
- `YELLOW`: partially demonstrated; implementation or reasoning remains incomplete.
- `GREEN`: target-level check passed independently; link to evidence and timestamp. Retention may later need recheck.

Examples: `RED/RED` = urgent blocker; `RED/YELLOW` = high-impact focused practice; `RED/GREEN` = critical but proven, maintain only; `YELLOW/RED` = schedule after active dependencies unless it blocks the next slice; `GREEN/GREEN` = defer. **Always consider dependency and risk**, not only the color pair.

The initial importance of a technology is a *planning hypothesis*, to be reviewed against the actual job/project. Keep proficiency `UNKNOWN` until tested.

## 5. Levels L1–L6 — measurable exit criteria

| Level | Meaning | Minimum independent demonstration |
| --- | --- | --- |
| **L1 — Basic foundation** | Knows terms and purpose | Accurately defines a concept and identifies where it applies |
| **L2 — Working foundation** | Understands mechanism | Explains a simple example and expected behavior |
| **L3 — Mid-level implementation** | Can build a working solution | Implements an assigned bounded task without solution being supplied |
| **L4 — Strong implementation** | Handles production basics | Adds relevant validation, error handling, edge cases and tests |
| **L5 — Senior reasoning** | Can defend production trade-offs | Handles relevant failure/concurrency/security cases; explains alternatives, cost and verification |
| **L6 — System architecture** | Can reason across boundaries | Designs and defends a coherent system with NFRs, operational constraints, evolution and integration risks |

Target levels are selected **per skill and interview goal**, not universally L6: RED critical skills often L5; YELLOW often L4; optional topics may stop at L2–L3. Higher-level evidence may also substantiate lower requirements, but only if the task actually exercised them.

A completed explanation is not verification. For L3+ require an independently solved task/code/design with recorded evidence; for L5+ include risk and trade-off assessment. Mark scores as unverified if the learner received essential hints or a full solution.

## 6. Atomic thinking: Context → Decision → Risk → Test

For each nontrivial architecture choice record, briefly:

1. **Context:** business outcome, constraints, assumptions, what is unknown.
2. **Decision:** chosen solution and why it fits now.
3. **Risk / Alternatives:** most consequential failure, meaningful alternative and trade-off.
4. **Test:** what observation, test or metric would validate/refute it.

One decision and its main risk per teaching unit; expand only as necessary for L5/L6 or critical safety. Create a durable ADR for cross-module, expensive-to-reverse or significant risk decisions. Distinguish assumptions from facts about any employer or product.

## 7. Diagnosis, practice and anti-loop

**Before substantial teaching:** short baseline (usually 2 conceptual probes and 1 applied/failure-case exercise). Skip already demonstrated fundamentals. Tailor explanations to observed gaps.

**During learning:** explain only the missing concept, show one relevant worked example when needed, then request a *new independent task*. Prefer a real vertical-slice or interview-like question.

**Evaluation:** 0–10, suggested rubric: technical correctness 40%, independence 25%, failure/edge cases 20%, reasoning/communication 15%. Do not invent scores; adapt the rubric for theory-only L1/L2 checks. **8/10 is a useful default pass threshold, not sufficient if a critical invariant fails.** A passed check must document the tested scope, level, date and assistance.

**Anti-loop guard:**
- Do not reteach a full subject for one isolated error.
- Maximum **two targeted correction attempts for the same root cause in one sprint**; each attempt must change something material (example, method, prerequisite, constraint).
- After repeated failure: mark `BLOCKED`, record hypothesized root cause, choose a prerequisite diagnosis or change of method; do not send the learner back through the same A → BE → A cycle.
- A noncritical blocker can be scheduled later. A critical blocker prevents signing off that invariant, but not learning unrelated work.
- Close a gap only after a **different independent verification task**; a coached solution is not proof.
- Schedule occasional retention checks as **new brief challenges**, not duplicate lessons.

**Status vocabulary:** `UNKNOWN`, `DIAGNOSED`, `IN_PROGRESS`, `TARGETED_FIX`, `BLOCKED`, `VERIFIED`, `RECHECK_DUE`. A failed probe changes proficiency only for the assessed scope, not all adjacent technologies.

## 8. Metrics without fabricated percentages

A stable required-skill inventory with explicit weights is a prerequisite for meaningful aggregate percentages.

- **Coverage %** = weight of skills with a recorded independent assessment ÷ total required-skill weight × 100.
- **Target Mastery % (assessed subset)** = weight of assessed skills that passed their target levels ÷ total assessed-skill weight × 100. Display alongside Coverage so a high result on a tiny subset is not misleading.
- **Verified Progress % (whole plan)** = weight of skills verified at target level ÷ total required-skill weight × 100. Untested skills contribute zero verified progress, *not* a failing grade.
- **Sprint Delivery %** = accepted criteria ÷ total criteria × 100; optionally weighted, but define weights before the sprint.
- **Learning efficiency** = independent passes or accepted criteria per *logged* study hour. Do not infer hours from message timestamps.

Track scores/levels per skill, evidence, repeated root causes and actual-vs-budget time. **Interview readiness is not the same as coverage or delivery**: report it only when the evidence sample is sufficient and the evaluation model is stated.

## 9. Events, snapshots and GitHub consistency

The private GitHub repository is the **canonical record of explicitly saved, verified state**. ChatGPT chat history is not an event store.

Planned artifacts:
- `global/SKILLS_REGISTRY.yaml`: canonical skill states/evidence and targets.
- `interview-lab/ACTIVE_SPRINT.yaml` and `interview-lab/reports/`: sprint state and reports.
- `architecture/decisions/`: durable ADRs.
- `logs/events.jsonl`: *append-only in meaning* event history (one valid JSON object per line).
- `START_HERE.md`: compact, current recovery index — never a full transcript.

**Minimal event fields:** `event_id` (unique), `occurred_at` (ISO-8601), `type`, `source`, `subject_id`, `evidence_ref` (when assessed), `summary`; optionally `sprint_id`, `assessed_level`, `score`, `status`. Never invent assessment evidence. Exact machine-readable schemas are established when those files are initialized.

Event types may include `DIAGNOSTIC_COMPLETED`, `GAP_IDENTIFIED`, `TARGETED_FIX_COMPLETED`, `SKILL_VERIFIED`, `SPRINT_CLOSED`, `ADR_ACCEPTED`, `STATE_RECONCILED`.

**Write order (sequential):**
1. Read latest relevant files and note the GitHub blob SHA/commit; check for an existing `event_id`.
2. Add one new event (do not rewrite or silently erase historical events); when using GitHub's contents API the *file is physically updated*, but past lines remain intact.
3. Read back and verify the event, then update the relevant materialized state with source event reference.
4. Read back the materialized state, then update `START_HERE.md` last (snapshot/index) and verify.
5. If any step fails, report `PARTIALLY_SYNCED` and retain the pending event/required repair. Never claim a completed synchronization.

Do not write the same path concurrently; use the latest blob SHA for optimistic concurrency on updates. One event ID can be applied **at most once** to the canonical state; a replay must not increment progress again.

**Between-role handoff:** Interview Lab produces a compact evidence package at sprint close; Global Learning validates and applies it using the source event IDs. Do not copy whole chat histories or assume cross-chat automation.

## 10. New-chat recovery

1. Read `START_HERE.md` directly from GitHub; identify what paths are VERIFIED and what remains planned.
2. Read the relevant *current* state and related ADRs, not the entire `events.jsonl`.
3. If the event log exists, compare the last-applied event marker and check for pending events before mutating state.
4. Summarize **known**, **unverified**, **open blockers** and **next action** briefly.
5. Proceed with the assigned role. If GitHub is inaccessible or data conflicts, stop updates and disclose the gap; do not reconstruct precise levels from memory.

## 11. Security and data discipline

Never commit credentials, API tokens, sensitive personal data, confidential employer materials, or proprietary application code without authorization. A private repository reduces exposure but is **not** a reason to store secrets. Keep assessments concise, avoid unneeded personal data, and use clear source references.

## 12. Bootstrap acceptance checklist

Bootstrap acceptance completed on 2026-11-21 for the tested administrative scenarios. Evidence: event `EVT-BOOTSTRAP-0003` and its referenced fresh-chat report checkpoint. These tests do not imply automatic synchronization or exhaustive failure coverage.

- [x] `SKILLS_REGISTRY.yaml` exists with honest UNKNOWN initial status and an explicit schema.
- [x] `ACTIVE_SPRINT.yaml` exists (no invented sprint).
- [x] `events.jsonl` exists and accepts a valid uniquely identified test event.
- [x] A test event is written, verified, applied once, and reflected in the snapshot.
- [x] A brand-new chat can recover last confirmed state from `START_HERE.md` and referenced files.
- [x] A deliberately repeated event ID does **not** double-apply a result.
- [x] Failed/partial write handling is explicitly tested.

**Do not start the first five-day sprint until the necessary recovery and logging paths are working.**

## 13. Adaptive Engineering Lab — active from S04

### Decision and execution

One business problem and one primary deliverable per sprint. Before consequential choices, use a brief decision gate (normally five minutes): Context/assumptions → two or three realistic options → consequences/trade-offs → decision → implementation → evidence → reassessment trigger. Do not invent alternatives for trivial reversible choices. Use the existing Context/Decision/Risk/Test record and ADR policy. Teach the minimum prerequisite needed, then design, execute and observe. Never claim predicted or simulated output as real execution.

### Adaptive difficulty and non-compensatory assessment

Vary code, backend mechanisms, architecture, decision and operational complexity independently. Use Free Solution, Strength Challenge, Constraint Challenge and Integrated Challenge as appropriate; not mandatory sequential stages. A constraint must expose a relevant engineering mechanism, not create gratuitous difficulty. Strong code cannot compensate for a failed critical backend invariant. Preserve independently demonstrated strengths even if another dimension fails. Assess decision quality, implementation, backend mechanism, architecture and verification separately when exercised; untested dimensions remain UNKNOWN. L1–L6 definitions and canonical evidence rules remain unchanged. No promotion from assisted code or conceptual recognition alone.

### Time and workload

Balanced starting allocation across a five-day sprint: execution including SQL 50% (450 min: SQL 150, code/debugging/testing 300); judgment/architecture 30% (270); books/videos/case studies 10% (90); retention/independent assessment 10% (90). Total 900 min. SQL 30 min each study day. The existing FE/BE/cross-cutting 25/50/25 allocation is a separate long-term domain dimension, not additive. Adjust activity mix after evidence review, not by inventing efficiency percentages. Optional reading/listening outside computer time (suggested 20–40 min if desired) is voluntary and not included unless actual time is reported. Career search and CV workflow are separate; no new application campaign authorized by this protocol.

Brief readiness check when useful: available time, self-reported energy/concentration and workload. Adapt task intensity or end session when fatigued; record actual evidence and conditions without retroactively changing scores.

### Real architectures and company contexts

Choose one relevant real production case per sprint, with verified title/link, duration for video where available, and specific connection to the current problem. Prefer primary engineering sources such as Amazon Builders' Library/AWS re:Invent, Stripe, Netflix, Shopify, Uber and Cloudflare. Reading candidates: A Philosophy of Software Design, Designing Data-Intensive Applications, Release It!, Fundamentals of Software Architecture, Software Architecture: The Hard Parts. Select chapters by relevance rather than assign entire books. No claim that an unverified source was watched or researched.

Use Problem → Decision → Trade-off → Application. Compare microarchitecture, application architecture and global system design: identify what transfers, what can be removed at smaller scale, and what requirements would invalidate the simplified design. Revisit existing projects through AS-IS → alternatives → trade-offs → TO-BE; distinguish actual historical implementation from hypothetical improvements.

Provisional scenario mix (not time allocation): 50% representative company-context tasks, 30% learner's existing/past projects, 20% real architecture cases. The mentor's original two company types and four subtypes have not been recovered; do not fabricate them. Use explicitly illustrative commercial contexts until the taxonomy is supplied. This is task modeling, not a CV or application strategy.

### Retention, evidence and safeguards

Use Observe → Understand → Decide → Execute → Explain → Recall → Transfer. Schedule a brief new-context recall/transfer after several days or a later sprint, not duplicate quizzes. Do not claim neural changes or psychological diagnoses; measure observable recall, transfer, decisions and implementation. Respect all historical correction limits and BLOCKED states. No DB-01 pilot repeat, no simulated substitute, no reopening DB-03 visibility/DB-04/BE-07 committed-state gates without separate G eligibility decision. Daily SQL may use unrelated eligible DB-02 exercises; real database execution requires a verified runtime. If required runtime is unavailable, stop the affected exercise and narrow or rescope with A; do not replace execution with another theory course.

Review independent passes per logged hour, comparable retention/transfer checks, actual experiments vs planned, independent implementation ownership, acceptance and decision reasoning. Report numerators/denominators and limitations separately. No claimed percentage gain, readiness probability or efficiency prediction without adequate evidence. Review the method after S04 and adjust after learner agreement. Preserve the existing roles, repository write protocol and one-deliverable limit.

## 14. Guided study format — learner-approved 2026-12-14

Source: EVT-S04-LEARNING-FORMAT-0001 (sequence 37). This section overrides conflicting scheduling and execution requirements in sections 3, 7 and 13 for S04 and subsequent study weeks until revised by the learner; evidence standards and blocker restrictions remain unchanged.

Five weekdays, 180 minutes each, 900 minutes total. Keep 30 minutes/day of eligible SQL inside the budget. The remaining 150 minutes are guided theory, code walkthroughs, best practices, architecture/failure reasoning and clarification questions. No required learner-written code or application changes for now; supplied code may be inspected and explained. No scheduled books/videos or separate exposure blocks; learner studies those independently. Real architecture references remain integrated into teaching, not assigned reading. No formal independent weekday assessment; brief guided questions are allowed, and existing diagnostic evidence guides depth. A comprehensive independent review is planned for Saturday, Dec 19, outside the 900-minute weekday budget; duration to be agreed, D owns review. Do not equate guided study with independent implementation, runtime evidence or mastery. Preserve all historical gates and correction limits; no simulated substitute for blocked prerequisite experiments. A must agree revised scope and conceptual acceptance criteria before activation. No runtime-dependent delivery requirement or paid cloud provisioning under this guided scope.

Suggested (not rigid) daily split: SQL 30, theory/mechanisms 45, code reading/best practices 60, architecture/failure reasoning 30, guided clarification 15 minutes. Keep long-term domain allocation unchanged. No job search or CV activities in study budget.
