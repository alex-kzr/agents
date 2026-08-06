# Claude (Claude Code CLI) — Agent Profile

How Claude Code should use this repository when it is mounted into a project as `.agents/`.

## Discovering `.agents/`

- Check the project root for an `.agents/` directory (symlink or junction into this repo).
- Read the project's own `AGENTS.md` / `CLAUDE.md` first — it may list explicit skill paths to read (e.g. `.agents/skills/software-development/board-task-executor/SKILL.md`). Read those first.
- If no explicit paths are given, start from `.agents/skills/DESCRIPTION.md` and navigate down through catalog `DESCRIPTION.md` files to find relevant skills.

## Loading skills

- A skill is a directory with a `SKILL.md` (procedural instructions) plus optional `scripts/`, `references/`, `templates/`. Read the `SKILL.md` in full before acting on it — do not guess behavior from the filename.
- `DESCRIPTION.md` files are navigation indexes only, not instructions — use them to decide which `SKILL.md` to open next.
- Prefer the Read tool on the exact relative path; do not re-derive paths from memory across turns.

## Project-specific skills

- Check `.agents/skills/project-skills/<project-code>/DESCRIPTION.md` when the task is tied to a known project in this repo's `../skills/project-skills/` tree.
- Project-specific skills take precedence over global skills when both apply to the same task.

## Task-board execution

- Use `docs/kanban.md`, `docs/plans/YYYY-MM-DD-feature-name.md`, and `docs/plans/tasks/{task-id}_{task-short-name}.md` in the target project (not in this repo) per [board-task-executor](../skills/software-development/board-task-executor/SKILL.md).
- Move a task to "In Progress" before editing, follow the Execution Mode tag on the phase (`separate`, `parallel`, `same-session`, `whole-phase`), and move to "Done" only after validating against the task's Definition of Done.
- If a lease/lock convention is in use (`docs/.agents/locks/{task-id}.lock`), create the lock before taking a task and remove it on completion or when blocking.

## Delegating to subagents

- Claude Code supports spawning subagents natively (the `Agent` tool / Task tool in this harness). Use it for parallelizable, independent task groups — one subagent per task, fresh context each time.
- When dispatching, give the subagent enough context to be self-contained: project root, agents root, required skills to read first, the plan/task/kanban files, the execution mode, and the final report you expect back (files changed, validation run, blockers).
- For coding work delegated to a separate Claude Code CLI process (rather than an in-session subagent), see [claude-code SKILL](../skills/autonomous-ai-agents/claude-code/SKILL.md) — print mode (`-p`) for one-shot tasks, tmux+PTY for interactive multi-turn sessions.
- Never reuse a subagent's context across unrelated tasks; pass all necessary context explicitly since subagents don't share this session's history.

## Known limitations

- Claude Code has no built-in cross-session memory of this repository between separate CLI invocations — every new session must re-discover `.agents/` from the project's `AGENTS.md`/`CLAUDE.md`.
- Print mode (`-p`) skips interactive dialogs, but bound it explicitly: there is **no `--max-turns` flag** — use `--max-budget-usd` (print mode only) and `--effort`, or an unbounded print-mode call can run away.
- No native gateway/messaging integration (unlike Hermes) — orchestration across multiple agents requires an external harness (tmux, a parent Claude session, or another orchestrator).
- No agent-team or dynamic-workflow surface appears in the CLI's own help; `--safe-mode` mentions "workflows" among the customizations it disables, which is the only trace. Do not build on either until a flag or subcommand is observed.

*Capability statements above were re-verified against Claude Code 2.1.223. Treat the version as a
recheck marker, not a pin — re-run `claude --help` before trusting a flag on a newer build.*
