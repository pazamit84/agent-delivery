---
feature: <feature-slug>
title: <Feature name>: Delivery Plan
status: draft
version: 1
architecture_version: <version of architecture.md this plan is based on>
updated: <YYYY-MM-DD>
---

# <Feature name>: Delivery Plan

> **Approval gate:** `status` stays `draft` until the user reviews this plan and its task files and
> approves them, either by setting `approved` themselves or by explicitly telling Claude to.
> Approving this plan approves every task file in `tasks/` and the outlines of milestones that
> aren't detailed yet. Detailing a milestone later is a change and needs a new approval.
> `/delivery:developer` (the task board) refuses to claim any task until then. Any later change to the
> plan or to a task's definition resets `status` to `draft` and needs a new approval.
> Developers setting a task's own `status: done` doesn't count as a change.

Based on [architecture.md](architecture.md) v<version> and [product.md](product.md) v<version>.
Task status is **not** tracked here. Run `/delivery:board status --feature <slug>` for live progress.

## Milestones
| ID | Goal | Exit criteria (ACs passing) | Demo | Tasks | Detail |
|----|------|-----------------------------|------|-------|--------|
| M1 | Walking skeleton: … | AC-1 | <how to show it works> | T-001 … T-004 | detailed |
| M2 | … | AC-2 | <how to show it works> | T-005 … T-008 | outline |

`detailed` milestones have task files in `tasks/`. `outline` milestones are planned here only.
Their task IDs are reserved, and nobody can claim them until they're detailed with
`/delivery:tech-lead <slug> detail M#` once the work they depend on is merged.

## Dependency graph
<Caption: arrows point from a dependency to the task that needs it.>
```mermaid
flowchart LR
  subgraph M1["M1: Walking skeleton"]
    T001["T-001 Create orders table"]
    T002["T-002 Order repository"]
    T003["T-003 GET /orders endpoint"]
  end
  T001 --> T002 --> T003
```

## Critical path
T-001 → T-002 → T-003 (<sum of sizes>)

## Parallel lanes
| Lane | Tasks | Can start after |
|------|-------|-----------------|
| A (data) | T-001, T-002 | immediately |
| B (UI) | T-005 | immediately (against stubbed contract from T-004) |

## Acceptance criteria coverage
| AC | Task(s) | Test level |
|----|---------|------------|
| AC-1 | T-003 | integration |

## Task index
Every task, outlined ones included. *Implements* lists the `architecture.md` §7 contracts the task
implements; each contract appears in exactly one row.

| ID | Title | Milestone | Size | Depends on | Implements |
|----|-------|-----------|------|------------|------------|
| T-001 | | M1 | S | — | §7.1 orders table |

## Risks to the plan
- <risk>: <mitigation, e.g. spike task T-00x first>
