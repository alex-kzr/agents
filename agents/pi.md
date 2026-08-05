# Pi — Agent Profile

How Pi should use this repository when it is mounted into a project as `.agents/`. Pi has no dedicated adapter skill under `skills/autonomous-ai-agents/` yet — this profile covers the generic conventions shared by all agents in this repo until one is added.

## Discovering `.agents/`

- Look for an `.agents/` directory in the project root (symlink or junction into this repo).
- Read the project's own agent-instructions file (`AGENTS.md` or equivalent) first — it may list explicit skill paths to read, e.g. `.agents/skills/software-development/board-task-executor/SKILL.md`. Read those first.
- Without explicit paths, start from `.agents/skills/DESCRIPTION.md` and navigate down through catalog `DESCRIPTION.md` files to find relevant skills.

## Loading skills

- A skill is a directory with a `SKILL.md` (procedural instructions) plus optional `scripts/`, `references/`, `templates/`. Read the full `SKILL.md` before acting on it.
- `DESCRIPTION.md` files are navigation indexes only — use them to pick which `SKILL.md` to open next, not as instructions themselves.

## Project-specific skills

- Check `.agents/skills/project-skills/<project-code>/DESCRIPTION.md` when the task is tied to a known project under `../skills/project-skills/`.
- Project-specific skills take precedence over global skills covering the same concern.

## Task-board execution

- Follow [board-task-executor](../skills/software-development/board-task-executor/SKILL.md) against the target project's `docs/kanban.md`, `docs/plans/YYYY-MM-DD-feature-name.md`, and `docs/plans/tasks/{task-id}_{task-short-name}.md`.
- Move one task to "In Progress" at a time (unless the phase's Execution tag says `parallel`, `same-session`, or `whole-phase`), validate against Definition of Done, then move to "Done".
- If a lease convention is in use (`docs/.agents/locks/{task-id}.lock`), create it before starting a task and remove it on completion or when blocking back to "To Do".

## Delegating to subagents

- If Pi supports spawning subagents or child sessions, give each one a self-contained brief: project root, agents root, required skills to read first, plan/task/kanban files, execution mode, and the final report shape expected back (files changed, validation run, blockers).
- If Pi has no native delegation mechanism, treat tasks as strictly sequential within a single session and do not attempt to fan out parallel execution modes (`parallel`, `whole-phase: same-session`) that assume multiple concurrent sessions.

## Known limitations

- No Pi-specific adapter skill exists in this repository yet (unlike `codex`, `claude-code`, and `hermes-agent` under `skills/autonomous-ai-agents/`) — Pi-specific CLI flags, auth, and orchestration mechanics are not documented here. If Pi's capabilities diverge from the generic conventions above (e.g. its own delegation API, its own task-board tooling), add a `skills/autonomous-ai-agents/pi/SKILL.md` and update this profile to reference it.
- Until that adapter exists, do not assume Pi has features described in the Hermes, Codex, or Claude Code profiles (e.g. `delegate_task`, worktree-based parallel `codex exec`, or Claude Code's Agent/Task tool) — verify against Pi's own documentation before relying on them.
