---
name: close
description: Close a delivered feature once every one of its tasks is merged. Replace docs/features/<feature-slug>/plan.md, the task files and architecture.md with a short decisions.md delivery record (what shipped, key decisions, where each part lives in the code, the PRs that delivered it, a pinned SHA for the full docs), and open a PR that removes the coordination files. Use when the user asks to close, finish, wrap up or clean up a delivered feature. This is step 5 of the pipeline, after every /delivery:implement task is merged.
argument-hint: <feature-slug>
---

# Close

Close a feature once every one of its tasks is merged. Remove the files that only coordinated the
work, keep what future work needs, and leave nothing in the repository that points at a deleted
file.

Arguments: $ARGUMENTS

If no slug was given, pick the feature that has a `plan.md` and whose tasks are all `done`. If
there are several, ask which one.

1. **Check that the feature is finished.** Run `git fetch origin`. Read the board for the feature
   with the **Read the board** procedure of
   [the task board protocol](${CLAUDE_PLUGIN_ROOT}/skills/board/protocol.md), and read `plan.md`
   from `origin/<base>`. If any milestone is still `outline`, any task isn't `done`, or a task in
   the task index has no task file, stop and report what's left.
2. **Pin the anchor.** Record `git rev-parse origin/<base>`: the last commit that has the full
   delivery docs. Every reference to a file you remove points to this SHA. On GitHub, use
   permalinks (`https://github.com/<owner>/<repo>/blob/<sha>/<path>`, built from the `origin`
   URL). Elsewhere, write `<path>` at `<sha>`.
3. **Collect the delivery record.** Find the merged PRs of the feature. With `gh`, run
   `gh pr list --state merged --limit 500 --json number,title,headRefName,mergedAt` and keep
   those whose `headRefName` starts with `task/<slug>/` or `milestone/<slug>/`. Without it, use
   `git log origin/<base> --grep "Task: <slug>/"`. Note follow-ups from the PRs' reviewer notes,
   and the highest task ID in the task index.
4. **Work on a new branch** `close/<slug>` from `origin/<base>`.
5. **Write `docs/features/<slug>/decisions.md`** with
   [templates/decisions.md](templates/decisions.md). Take the key decisions and rejected
   alternatives from `architecture.md`. For each lasting contract, find where it lives in the
   current code and point to it. Don't copy signatures, and say where the code ended up
   different from the design. If the project already keeps architecture decision records (for
   example `docs/adr/` or `docs/decisions/`), write each decision there in the project's format
   and link to it from `decisions.md`.
6. **Remove the coordination files** with `git rm`: `plan.md`, `plan-summary.md`, `tasks/`,
   `architecture.md` and `architecture-summary.md`. Keep `product.md` and `product-summary.md`
   unchanged: `/delivery:spec` reads them to spot overlapping features, and editing
   them would reset their approval. If the user wants to keep `architecture.md`, keep it and add
   this line under its title instead of removing it: `> Historical: the design approved before
   implementation. The code is authoritative; see decisions.md.`
7. **Check for dangling references.** Search the repository, outside `docs/features/<slug>/`, for
   the removed paths and for the feature's task IDs (for example `T-0` next to the slug, or
   `tasks/T-`). List each hit for the user: code comments and docs that rely on the removed files
   should be rewritten, but don't change code in this PR.
8. **Commit and open a PR** to the default branch. Write the commit message and the PR so they
   make sense once the files are gone: say what was removed, give the anchor SHA (with
   permalinks), list the delivered PRs and say where the decisions now live. Open the PR with the
   GitHub tools available to you, or give the user the branch to open it from. Never merge it
   yourself.
9. **Offer to delete leftover claim branches.** List the `task/<slug>/*` and `milestone/<slug>/*`
   branches in `git ls-remote --heads origin`. Every task is done, so they're leftovers, but
   deleting a remote branch can't be undone from here. Show the list, and run
   `git push origin --delete <branch> …` only if the user explicitly says to.
10. **Report** the PR link, the anchor SHA, what was kept and removed, and any references found
    in step 7.

Closing doesn't change any approval: the user reviews the close PR and merges it.
