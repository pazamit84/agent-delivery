---
name: board
description: Show or manage the git-based task board of the delivery pipeline. Show every task's state (done, in progress, blocked, available, awaiting approval), find the next available task, or release a stale claim. Use when asked for task status, progress, what's next, who is working on what, or to release or unclaim a task. Claiming and implementing tasks is done by /delivery:developer.
argument-hint: "status | next | release <task-id> [--feature <slug>] [--milestone M#] [--base <branch>]"
---

# Task board

Arguments: $ARGUMENTS

Read [protocol.md](${CLAUDE_SKILL_DIR}/protocol.md) completely first, then carry out the procedure
the arguments ask for:

| Arguments | Procedure |
|-----------|-----------|
| *(empty)* or `status` | **Status** |
| `next` | **Next** |
| `release <task-id> --feature <slug>` | **Release** |

`--feature`, `--milestone` and `--base` narrow the procedure as the protocol describes.

## Rules

- This skill only reads the board and releases claims. It never claims a task, never marks a task
  done and never changes task files. If the user wants to work on a task, point them to
  `/delivery:developer`.
- Release deletes a branch on the shared remote. Only release when the user asked for it, and
  follow the protocol's check for work on the branch before deleting anything.
- Report what you found plainly. If a task file can't be read, say which one and why.
- The board only shows tasks that have task files. If the user asks about a milestone that has
  none, it may still be an outline in `plan.md`; it is detailed with
  `/delivery:tech-lead <slug> detail M#`.
