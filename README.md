# Agents Library

Shared agent operating layer. This repository is mounted into external
projects as `.agents/` (symlink or Windows junction), and agents such as
Codex, Claude, Pi, and Hermes read explicit paths under it, e.g.
`.agents/skills/software-development/board-task-executor/SKILL.md`.

## Structure

- `skills/` — reusable global skills and catalogs, organized by domain.
- `skills/project-skills/` — project-specific skills, grouped by project code.
- `runtime/` — shared Python/Node dependencies for skill scripts.
- `.prompts/` — reusable prompt drafts used to improve this repository.
- `agents/` — per-agent profiles (`codex.md`, `claude.md`, `hermes.md`, `pi.md`)
  describing how each agent should discover and use this repository.

Each catalog folder has a `DESCRIPTION.md` — a navigation index listing its
skills and sub-catalogs. Each skill is a self-contained directory with a
`SKILL.md` — executable procedural instructions for when and how to invoke
it — plus scripts, references, and templates.

The top-level index of all catalogs is at [`skills/DESCRIPTION.md`](skills/DESCRIPTION.md).
