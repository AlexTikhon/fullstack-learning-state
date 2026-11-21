# Full-Stack Learning State

A unified, version-controlled repository for **learning state**, diagnostic assessments, architectural decisions, and Senior Full-Stack Engineer interview preparation results.

> **Purpose:** recover working context regardless of the length or lifetime of ChatGPT conversations. Chats are working interfaces; this private repository is the source of verified state.

## Two learning tracks

| Track | Responsibility | Time horizon |
| --- | --- | --- |
| **Global Learning** | Skills map, career directions, long-term learning plan, and verified competency levels | Weeks and months |
| **Interview Lab** | Five-day sprints, practical system design, frontend/backend implementation, and mock interviews | Five-day sprints |

Both tracks operate within one ChatGPT project, `full-stack`, with five role chats: **G — Global Learning**, and the four Interview Lab roles.

**Interview Lab** has four roles/chats: **A — Architect**, **B — Frontend**, **C — Backend**, **D — Practice/Reviewer**. These are learning roles, not automatically synchronized agents.

Initial time allocation: **25% Frontend / 50% Backend / 25% Architecture, Cloud, DevOps and Testing**. Adjust it based on diagnostic results.

## Principles

1. **Evidence over claims.** Studying theory does not establish mastery. Record L1–L6 levels only after verifiable results; keep self-assessments separate.
2. **Risk-driven learning.** Connect each architectural decision to its business context, alternatives, risks, and verification method.
3. **Two-color priority.** The first color represents importance to the goal; the second represents verified proficiency. Before assessment, the second value is `UNKNOWN`, not red.
4. **Vertical slices.** One primary deliverable per five-day sprint; avoid endless survey courses.
5. **Anti-loop.** When an error recurs, do not repeat the entire block: diagnose the specific gap, change the teaching method, and record the blocker.
6. **State ≠ history.** A compact current snapshot supports recovery; an append-only event log supports auditing. A new chat should not have to read the entire log.
7. **Verified writes.** Changes count as saved only after a successful write and verification in GitHub. Each imported event must have a unique ID to prevent double-counting.
8. **Data minimization.** Do not store API keys, passwords, personal secrets, private interview materials, or confidential code without an appropriate basis.

## Planned documents

| Path | Purpose |
| --- | --- |
| `START_HERE.md` | Entry point and current state references |
| `protocol/OPERATING_RULES.md` | Roles, levels, priorities, sprints, handoffs, and anti-loop rules |
| `global/SKILLS_REGISTRY.yaml` | Skills map, evidence, and gaps |
| `global/CAREER_VECTORS.md` | Career directions under consideration |
| `global/ROADMAP.md` | Strategic goals and dependencies |
| `interview-lab/ACTIVE_SPRINT.yaml` | Current sprint state |
| `interview-lab/reports/` | Completed sprint reports |
| `architecture/decisions/` | Architecture Decision Records |
| `logs/events.jsonl` | Significant learning events (JSON Lines) |

**Note:** This table describes the intended structure, not a guarantee that every file already exists. Documents are created and verified sequentially. See [START_HERE.md](START_HERE.md) for the actual setup status.

## Context recovery

1. Open `START_HERE.md`.
2. Read only the relevant current state (sprint, skills, decisions).
3. If a conflict or gap exists, consult the event log and Git history.
4. Resume from the last **verified** checkpoint without inventing intermediate progress.

## Status

- This repository is a private learning-state store.
- Baseline assessments and readiness percentages have **not been established**.
- No training application has been selected or created during setup.
- See [START_HERE.md](START_HERE.md) for the next learning action.
