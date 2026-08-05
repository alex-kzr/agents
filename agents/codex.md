# Codex (OpenAI Codex CLI) — Agent Profile

How Codex should use this repository when it is mounted into a project as `.agents/`.

## Discovering `.agents/`

- Look for an `.agents/` directory in the project root (symlink or junction into this repo).
- Read the project's `AGENTS.md` first for explicit skill paths — Codex conventionally reads `AGENTS.md` at startup. If paths are listed there, open those files directly.
- Otherwise start from `.agents/skills/DESCRIPTION.md` and walk down through catalog `DESCRIPTION.md` files to the relevant `SKILL.md`.

## Loading skills

- Treat each `SKILL.md` as the authoritative procedure for that task — read it fully before acting, don't infer behavior from the directory name.
- `DESCRIPTION.md` files are indexes for navigation only; they are not instructions to follow.
- Codex must run inside a git repository — confirm the project (and any scratch workdir used while reading skills) is a git repo before invoking file-modifying tools.

## Project-specific skills

- Check `.agents/skills/project-skills/<project-code>/DESCRIPTION.md` when the task belongs to a known project under `../skills/project-skills/`.
- Project-specific skills override global skills for the same concern.

## Task-board execution

- Follow [board-task-executor](../skills/software-development/board-task-executor/SKILL.md) against the target project's `docs/kanban.md`, `docs/plans/YYYY-MM-DD-feature-name.md`, and `docs/plans/tasks/{task-id}_{task-short-name}.md`.
- Move exactly one task to "In Progress" at a time unless the phase's Execution tag says otherwise, validate against Definition of Done, then move to "Done" and update the task file status.
- If a lease convention is in use (`docs/.agents/locks/{task-id}.lock`), create it before starting a task and remove it when the task reaches "Done" or is blocked back to "To Do".

## Delegating to subagents

- Codex CLI itself has no built-in subagent/delegation API — parallelism is achieved by running multiple independent `codex exec` processes, typically one per `git worktree`, and monitoring them (see [codex SKILL](../skills/autonomous-ai-agents/codex/SKILL.md)).
- When another agent (e.g. Hermes or Claude Code) delegates work TO Codex, it should pack the goal, scope, required skill reads, and expected final report into a single self-contained non-interactive prompt — Codex gets no follow-up turns to ask clarifying questions in `exec` mode.
- For batch/parallel issue fixing, use separate worktrees per task to avoid file conflicts; each `codex exec --full-auto` process should commit its own result.

## Known limitations

- No native subagent spawning or task board awareness inside a single Codex process — task-board discipline (moving cards, locks) must be driven externally or via an explicit prompt instructing Codex to do so.
- Requires a git repository; refuses to run in a plain directory, so scratch work needs `git init` first.
- Interactive/background invocations require a PTY (`pty=true`) — Codex hangs without one when driven from another agent's terminal tool.
- No persistent memory of this repository across separate `codex exec` invocations; each run re-reads `AGENTS.md` and any explicit skill paths passed in the prompt.
