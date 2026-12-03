# CLAUDE.md

This repository is the `delivery` Claude Code plugin and its own marketplace (`delivery-tools`).
It contains only skills (Markdown), with no code, build or tests. `README.md` describes the pipeline.

## Layout

- `.claude-plugin/plugin.json`: the plugin manifest. Bump `version` on every release, otherwise
  installed copies don't update.
- `.claude-plugin/marketplace.json`: lists this repository (`"source": "./"`) as the plugin.
- `skills/<name>/SKILL.md`: one skill per pipeline step (`spec`, `design`, `plan`, `implement`,
  `close`), plus `board`. Skills are named after the action they perform, not a role. They are
  invoked as `/delivery:<name>`, so refer to them with that prefix.
- `skills/board/protocol.md`: the git-only task board, used by `board`, `implement` and `close`.
- `skills/plan/detail.md`: the plan skill's less common detail mode, read only when that mode is
  invoked. `skills/plan/examples/` holds a finished task file as a model.

## Rules for changing the skills

- Never hard-code `.claude/skills/...` paths. A skill refers to its own files with relative links
  or `${CLAUDE_SKILL_DIR}`, and to other skills' files with `${CLAUDE_PLUGIN_ROOT}/skills/...`.
  Template files are copied into users' repositories, where those variables aren't expanded, so
  templates refer to commands (`/delivery:board status`) instead of paths.
- Keep the approval rules intact: agents always write `status: draft` and never approve on their
  own initiative.
- The "Gate check" sections of `design` and `plan` are deliberately duplicated so
  each skill is self-contained. Keep their wording identical apart from the file they check and
  the work they hold back.
- `protocol.md` is the only description of task states and claim procedures. Other skills link to
  it instead of restating it, because restated copies drift.
- When changing `skills/board/protocol.md`, test the git commands against a local bare
  repository (`git init --bare`) with two clones acting as competing agents. Check that a second
  claim of the same task is rejected, and that a milestone claim creates either all branches or
  none. Never test against a real remote.
- Validate the plugin with `claude plugin validate .` before committing.
