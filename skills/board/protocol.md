# Task board protocol

The task board needs only git and the repository's `origin` remote. There is no tracker and no
script: you carry out these procedures yourself, exactly as written. Run every command from the
repository root.

## Where the state lives

| Concept | Where it lives |
|---------|----------------|
| Task definition, `milestone`, `depends_on` | Frontmatter of `docs/features/<slug>/tasks/T-###-*.md` |
| `status: todo \| done` | The task file's frontmatter **on the base branch**. This is the only status that is stored. |
| Plan approval | `status: approved` in `docs/features/<slug>/plan.md` **on the base branch** |
| Claimed / in progress | The remote branch `task/<slug>/<task-id>` exists |
| Milestone claim | The remote branch `milestone/<slug>/<M#>` exists |

Always read task files and `plan.md` from `origin/<base>`, never from your working tree, except in
**Mark done**, which edits the working tree.

## Base branch

1. If the user named a base branch, use it.
2. Otherwise run `git symbolic-ref --short refs/remotes/origin/HEAD` and drop the `origin/` prefix.
3. If that fails, use `main` if `git ls-remote --exit-code --heads origin main` succeeds, else
   `master` if the same check succeeds for `master`. If neither exists, stop and ask the user.

## Read the board

1. `git fetch origin "+refs/heads/<base>:refs/remotes/origin/<base>"`
2. List task files: `git ls-tree -r --name-only origin/<base> -- docs/features`. Keep only paths
   of the form `docs/features/<slug>/tasks/<name>.md`. If a feature was given, keep only that one.
3. Read each one with `git show "origin/<base>:<path>"`. Its frontmatter is between the first line
   `---` and the next `---`. Each line is `key: value`. `depends_on` is an inline list such as
   `[T-001, T-002]` or `[]`. If a file has no frontmatter or is missing `id`, `title`,
   `milestone`, `status` or `depends_on`, report the file and the problem and stop.
4. For each feature that has tasks, read `git show "origin/<base>:docs/features/<slug>/plan.md"`.
   The plan is approved only if the file exists and its frontmatter `status`, lower-cased and
   with any `# comment` removed, is exactly `approved`.
5. List claims: `git ls-remote --heads origin`. Each line ends with `refs/heads/<branch>`.

### State of a task

Check these in order and use the first one that applies:

1. **done:** its `status` is `done`.
2. **awaiting-approval:** its feature's `plan.md` is not approved.
3. **in-progress:** the branch `task/<slug>/<task-id>` exists on origin.
4. **blocked:** at least one task in `depends_on` (same feature) is not `done`. A dependency that
   doesn't exist counts as not done.
5. **available:** none of the above.

Sort tasks by feature, then milestone number, then task number (`M2` before `M10`, `T-9` before `T-10`).

## Status

Read the board, then print one row per task in sorted order with these columns: state, feature,
id, milestone, depends on (`-` if none), title. End with a count per state. If there are no task
files, say: "No tasks found on the base branch. Has the plan from /delivery:plan been merged?"

## Next

Read the board. The next task is the first **available** task in sorted order, optionally limited
to one feature or milestone. Report its feature, id, milestone, file and claim branch. If there is
none, say that nothing is available (everything is blocked, in progress or done).

## Claim a task

1. The working tree must be clean: `git status --porcelain --untracked-files=no` prints nothing.
   Otherwise stop and ask the user to commit or stash.
2. Read the board and choose the task:
   - **next:** the first available task (see Next). If there is none, report the board and stop.
   - **a specific task:** find it. If it is awaiting-approval, stop with: "Gate closed:
     `docs/features/<slug>/plan.md` is not approved on the base branch. The user must approve it
     and merge it." If it is in-progress, blocked (name the unfinished dependencies) or done, stop
     and say it can't be claimed.
3. Make a claim commit. It is empty (same tree as the base) and its message is unique, so no other
   agent's claim can ever be a fast-forward of yours:
   ```bash
   git commit-tree "origin/<base>^{tree}" -p "origin/<base>" -m "claim: <slug> <task-id>" -m "Claimed-By: <agent>" -m "Claimed-At: <current UTC time, ISO 8601 with seconds>"
   ```
   It prints the commit SHA. `<agent>` is the name you were given, else the `TASKBOARD_AGENT`
   environment variable, else the machine's hostname.
4. Push it as a **create-only** branch. The empty value after `:` in the lease means "this branch
   must not exist yet", so the remote rejects the push if anyone else already claimed the task:
   ```bash
   git push --atomic origin "--force-with-lease=refs/heads/task/<slug>/<task-id>:" "<sha>:refs/heads/task/<slug>/<task-id>"
   ```
5. **If the push is rejected,** another agent won. For **next**, go back to step 2 (read the board
   again) and try the next available task, up to 5 attempts in total. Then report that you lost
   every race. For a specific task, stop and report it.
6. **If the push succeeds,** run `git checkout -B task/<slug>/<task-id> <sha>`. You now own the
   task. Report the task file path.

Never create, rename or delete a claim branch any other way.

## Claim a milestone

1. Require a clean working tree, as in Claim a task.
2. Read the board for the feature. The milestone's **open tasks** are its tasks whose `status` is
   not `done`. If there are no tasks in the milestone, stop and say so. If none is open, report
   that the milestone is already done.
3. Refuse (and explain why) if any open task:
   - is awaiting-approval (use the same "Gate closed" message);
   - is in-progress (another agent has claimed it);
   - depends on a task **outside** the milestone that is not done.

   Also refuse if the open tasks have a dependency cycle among themselves.
4. Make one claim commit as in Claim a task, with the message `claim: <slug> <M#>`.
5. Push the milestone branch and every open task's branch in **one** atomic push, with one lease
   and one refspec per branch. Either all of them are created or none are:
   ```bash
   git push --atomic origin \
     "--force-with-lease=refs/heads/milestone/<slug>/<M#>:" \
     "--force-with-lease=refs/heads/task/<slug>/T-004:" \
     "--force-with-lease=refs/heads/task/<slug>/T-005:" \
     "<sha>:refs/heads/milestone/<slug>/<M#>" \
     "<sha>:refs/heads/task/<slug>/T-004" \
     "<sha>:refs/heads/task/<slug>/T-005"
   ```
6. If the push is rejected, another agent claimed part of the milestone. Report it and stop.
7. If it succeeds, run `git checkout -B milestone/<slug>/<M#> <sha>` and print the **execution
   order**: the open tasks in dependency order (a task always comes after the tasks it depends on;
   among tasks that are ready at the same time, lowest ID first), each with its file and title.

## Release

Use this for stale claims, for example when an agent died or a PR was closed without merging.

1. Check that `task/<slug>/<task-id>` exists in `git ls-remote --heads origin`. If not, say it is
   not claimed and stop.
2. Fetch the base branch (see Read the board, step 1) and the claim: `git fetch origin "refs/heads/task/<slug>/<task-id>"`.
3. Count its commits: `git rev-list --count "origin/<base>..FETCH_HEAD"`. If the count is more
   than 1, the branch holds real work beyond the claim commit. Show the user the commits
   (`git log --oneline "origin/<base>..FETCH_HEAD"`) and continue only if they explicitly say to
   discard them.
4. `git push origin --delete "task/<slug>/<task-id>"`, and report that the task is released.

## Mark done

In your working tree, edit the task file `docs/features/<slug>/tasks/<task-id>-*.md`: change the
first `status:` line in its frontmatter to `status: done`, and change nothing else. Commit it as
part of your PR. The task becomes done for everyone when the PR is merged into the base branch.
