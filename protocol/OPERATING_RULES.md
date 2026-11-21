# OPERATING RULES v1.1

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

**Time is a budget, not a pass criterion.** Default planning example: 5 × 2 h = 10 h, **only when learner agrees to that availability**. Short tasks may consume 15–40 min; complex slices need a larger budget or narrower scope. Record planned vs actual time only when known.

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
