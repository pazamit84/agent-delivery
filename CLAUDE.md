# CLAUDE.md

This repository is the `delivery` Claude Code plugin and its own marketplace (`delivery-tools`).
It contains only skills (Markdown), with no code, build or tests. `README.md` describes the pipeline.

## Layout

- `.claude-plugin/plugin.json`: the plugin manifest. Bump `version` on every release, otherwise
  installed copies don't update.
- `.claude-plugin/marketplace.json`: lists this repository (`"source": "./"`) as the plugin.
- `skills/<name>/SKILL.md`: one skill per pipeline role, plus `board`. Skills are invoked as
  `/delivery:<name>`, so refer to them with that prefix.
- `skills/board/protocol.md`: the git-only task board, used by `board` and `developer`.

## Rules for changing the skills

- Never hard-code `.claude/skills/...` paths. A skill refers to its own files with relative links
  or `${CLAUDE_SKILL_DIR}`, and to other skills' files with `${CLAUDE_PLUGIN_ROOT}/skills/...`.
  Template files are copied into users' repositories, where those variables aren't expanded, so
  templates refer to commands (`/delivery:board status`) instead of paths.
- Keep the approval rules intact: agents always write `status: draft` and never approve on their
  own initiative.
- When changing `skills/board/protocol.md`, test the git commands against a local bare
  repository (`git init --bare`) with two clones acting as competing agents. Check that a second
  claim of the same task is rejected, and that a milestone claim creates either all branches or
  none. Never test against a real remote.
- Validate the plugin with `claude plugin validate .` before committing.
