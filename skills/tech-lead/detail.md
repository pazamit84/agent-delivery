# Detail workflow

Use this for `/delivery:tech-lead <slug> detail M#`: turn an outlined milestone of an existing plan
into task files. The steps refer to the plan workflow and rules in [SKILL.md](SKILL.md).

1. **Start from the latest code.** Run `git fetch origin` and work on a new branch from the
   up-to-date default branch, so the code earlier milestones merged is in your working tree.
   Check the gate as in SKILL.md. Read `plan.md`: `M#` must be in it and marked `outline`, and
   `tasks/` must have no files for it. Otherwise stop and tell the user what you found.
2. **Absorb the design and the current code.** Read `architecture.md`, `product.md` and the
   milestone's rows in `plan.md`. Then read the code that earlier milestones produced and this
   milestone builds on. Take paths, names and patterns from the merged code, not from what the
   plan expected.
3. **Write the milestone's task files**, as in steps 3–4 of the plan workflow. Keep the reserved
   IDs. If a task has to be split, merged or dropped, give each new task a new ID, remove the
   old ID from the task index and update every `depends_on` that names it. Never reuse an ID.
   Also check for file collisions against earlier tasks that are still in progress.
4. **Update `plan.md`.** Mark the milestone `detailed` and update the task index, the graph, the
   critical path, the lanes and the coverage matrix. Set `status: draft`, bump `version` and set
   `updated`. This is a plan change, so it needs a new approval.
5. **Validate** as in step 6 of the plan workflow, then rewrite the summary (step 7).
6. **Hand off** as in step 8. Also tell the user to approve `plan.md` on the PR branch before
   merging: if a draft `plan.md` reaches the default branch, the board blocks every unclaimed task
   of the feature until the plan is approved again.
