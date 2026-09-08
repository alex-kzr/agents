# Hermes Agent — Agent Profile

How Hermes should use this repository when it is mounted into a project as `.agents/`.

## Discovering `.agents/`

- Look for an `.agents/` directory in the project root. Read the project's `AGENTS.md` first — Hermes should treat explicit skill paths listed there as the starting point.
- Without explicit paths, start from `.agents/skills/DESCRIPTION.md` and navigate down through catalog `DESCRIPTION.md` files.
- Hermes-installed skills under `$HERMES_HOME/skills/` are a separate namespace from this repository — this repo's skills are read directly by path (`.agents/skills/...`), not installed via `hermes skills install`.

## Loading skills

- Read the target `SKILL.md` in full via the `file` toolset before acting on it. `DESCRIPTION.md` files are navigation indexes, not instructions.
- Hermes's own in-session `/skill <name>` mechanism is for Hermes-native skills in `$HERMES_HOME/skills/`; it does not apply to this repo's skills, which are read as plain files under `.agents/`.

## Universal feature pipeline

- For a feature-pipeline operation, first read the portable [universal operator procedure](../skills/software-development/feature-pipeline/SKILL.md) directly by filesystem path. It defines the runner protocol, explicit anchors, adapters, state ownership, verification, and resume contract; do not pass this repository skill name to `/skill`.
- Then read the target project's `AGENTS.md`, project skill, and local operator supplement. For the `feature-pipeline` project, the project skill at `skills/project-skills/feature-pipeline/feature-pipeline/SKILL.md` supplies the checkout-specific anchors and profile, and `docs/agents/hermes-operator.md` supplies its concrete preflight and invocation examples. The project contract only specializes the universal procedure; it never replaces it.
- Preserve supported manual execution: `writing-plans` plus `board-task-executor` over the project's Markdown task files remains valid. That Markdown board is separate from Hermes native `hermes kanban` / `kanban_*` state.

## Project-specific skills

- Check `.agents/skills/project-skills/<project-code>/DESCRIPTION.md` when the task is tied to a known project in `../skills/project-skills/`.
- Project-specific skills take precedence over global skills covering the same concern.

## Task-board execution

- Follow [board-task-executor](../skills/software-development/board-task-executor/SKILL.md) against the target project's `docs/kanban.md`, `docs/plans/YYYY-MM-DD-feature-name.md`, and `docs/plans/tasks/{task-id}_{task-short-name}.md`.
- This is distinct from Hermes's own built-in `hermes kanban` / `kanban_*` toolset, which is a separate SQLite-backed multi-profile work queue for coordinating Hermes workers — do not conflate the two. When a task explicitly asks for `docs/kanban.md`-based execution, use the file-based board, not Hermes's native kanban system.
- If a lease convention is in use (`docs/.agents/locks/{task-id}.lock`), create it before moving a task to "In Progress" and remove it on "Done" or when blocking back to "To Do".

## Delegating to subagents

- Use `delegate_task` (Hermes-native, synchronous, isolated context) for quick parallel or sequential subtasks — see [delegation-patterns](../skills/software-development/delegation-patterns/SKILL.md) for batch, sequential, conditional, and multi-stage orchestration patterns.
- When dispatching a subagent onto board work, pack project root, agents root, required skills, the plan/task/kanban files, execution mode, and the expected final report shape into the `context` argument to `delegate_task`, so the child reads the required skills and task file before editing.
- For work that must outlive the current turn or process (long autonomous missions), spawn a separate `hermes` process (one-shot `hermes chat -q` or interactive via tmux) instead of `delegate_task` — see [hermes-agent SKILL](../skills/autonomous-ai-agents/hermes-agent/SKILL.md#spawning-additional-hermes-instances) for the tradeoffs and exact invocations.
- To delegate coding work to a different CLI agent, see [codex SKILL](../skills/autonomous-ai-agents/codex/SKILL.md) or [claude-code SKILL](../skills/autonomous-ai-agents/claude-code/SKILL.md).

## Known limitations

- `delegate_task` children are not durable — if the parent turn is interrupted, the child is cancelled; use `cronjob` or a background `terminal` call with `notify_on_complete` for anything that must survive interruption.
- Hermes's `delegation`, `cron`, and `kanban` subsystems are Hermes-specific APIs; other agents reading this repo's skills (Codex, Claude Code) cannot call them — orchestration guidance in `delegation-patterns` marks Hermes-only examples explicitly.
- Tool/skill changes only take effect on `/reset` (new session) — mid-conversation toolset changes are not picked up, which affects long-running board-execution sessions that need a newly-enabled tool.
