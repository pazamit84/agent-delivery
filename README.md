# delivery: a multi-agent delivery pipeline for Claude Code

A Claude Code plugin that takes a feature from idea to merged pull requests through four roles.
Each role reads the previous one's output from `docs/features/<feature-slug>/` in your repository.

| Step | Command | Reads | Writes |
|------|---------|-------|--------|
| 1 | `/delivery:product-manager <idea>` | your idea, the codebase | `product.md` (requirements with IDs FR-n, NFR-n, AC-n) + `product-summary.md` |
| 2 | `/delivery:software-architect <slug>` | `product.md`, the codebase | `architecture.md` (design, contracts, mermaid diagrams) + `architecture-summary.md` |
| 3 | `/delivery:tech-lead <slug> [detail M#]` | `architecture.md`, `product.md`, the codebase | `plan.md` + `plan-summary.md` + `tasks/T-###-*.md` for the detailed milestones |
| 4 | `/delivery:developer [next \| T-### \| milestone M#]` | one task file | a branch and a pull request |
| 5 | `/delivery:tech-lead <slug> close` | the merged feature, its PRs, the code | `decisions.md`, and a PR that removes the plan, task files and architecture |

`/delivery:board [status | next | release <task-id> --feature <slug>]` shows the task board and
releases stale claims.

## Closing a feature

Plan and task files only coordinate the work. Once every task is merged, step 5 replaces them,
and `architecture.md`, with a short `decisions.md`: what shipped, the key decisions, where each
part lives in the code, the PRs that delivered it, and a pinned SHA where the full docs can still
be read. `product.md` stays, so later features can be checked for overlap. Because these files
are deleted, developers keep commit messages, PR descriptions and code free of bare references
to them. Task IDs go in a `Task: <slug>/T-004` commit trailer, and any links to delivery docs
are pinned to a commit SHA.

## Install

In any repository:

```
/plugin marketplace add pazamit84/agent-delivery
/plugin install delivery@delivery-tools
```

To give everyone who works on a repository the plugin automatically, commit this to its
`.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "delivery-tools": { "source": { "source": "github", "repo": "pazamit84/agent-delivery" } }
  },
  "enabledPlugins": { "delivery@delivery-tools": true }
}
```

Get new versions with `/plugin marketplace update delivery-tools`.

**Requirements:** git, and an `origin` remote that every agent can push to. The GitHub CLI (`gh`)
or a GitHub MCP server is used to open pull requests. Nothing else is needed.

## Approval gates

`product.md`, `architecture.md` and `plan.md` each carry `status:` in their frontmatter. Agents
always write `draft`. A document becomes `approved` when you edit it yourself, or when Claude sets
it after you **explicitly** confirm that you reviewed and approve it. Each next step refuses to run
until the previous document is approved. Silence, "just continue" or "looks good, but…" are not
approval. Editing an approved document resets it to `draft` (with a new `version`), so it must be
approved again.

Developers can only claim tasks once `plan.md` is approved **and merged into the default branch**.

## Summaries

Each of `product.md`, `architecture.md` and `plan.md` has a `*-summary.md` next to it: a 2–3
minute read for humans. It is derived from its source only, records the source's `version` as
`source_version`, and is rewritten whenever the source changes. If a summary and its source
disagree, the source wins.

## The task board

Task tracking uses git only, so several developer agents can work in parallel without a tracker:

- A task's status (`todo` or `done`) lives only in its task file's frontmatter on the default branch.
- A task is claimed when the remote branch `task/<slug>/<task-id>` exists. Claims are made with
  an atomic, create-only `git push`, so two agents can never take the same task.
- The developer's PR sets `status: done`, so merging it unblocks the tasks that depend on it.
- A milestone claim (`milestone/<slug>/M#`) claims all of its open tasks in one atomic push.

The full procedures are in [skills/board/protocol.md](skills/board/protocol.md). Task files are
self-contained: a developer agent reads only its task file and the code it points to. The tech
lead copies each contract verbatim into the one task that implements it. Tasks that depend on it
point to the merged code instead of carrying a second copy. For plans with more than two
milestones, only M1 gets task files at first. Later milestones are outlined in `plan.md` and
detailed with `/delivery:tech-lead <slug> detail M#` once the code they build on is merged, so their
file paths and patterns aren't guesses. Developers follow
[skills/developer/references/coding-standards.md](skills/developer/references/coding-standards.md).

## License

MIT
