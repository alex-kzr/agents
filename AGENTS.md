# AGENTS.md

## VERY IMPORTANT

- Be simple. Approach tasks in a simple, incremental way.
- Work incrementally ALWAYS. Small, simple steps. Validate and check each increment before moving on.
- Use LATEST APIs as of NOW
- Respond in English

## MANDATORY Code Style

- Do not overengineer. Do not program defensively. Use exception managers only when needed.
- Identify root cause before fixing issues. Prove with evidence, then fix.
- Work incrementally with small steps. Validate each increment.
- Use latest library APIs.
- Use `uv` as Python package manager. Always `uv run xxx` never `python3 xxx`, always `uv add xxx` never `pip install xxx`
- Favor clear, concise docstring comments. Be sparing with comments outside docstrings.
- Favor short modules, short methods and functions. Name things clearly.
- Never use emojis in code or in print statements or logging
- Keep README.md concise

## Important — debugging and fixing

- When troubleshooting problems, ALWAYS identify root cause BEFORE fixing
- Reproduce consistently
- PROVE THE PROBLEM FIRST — don't guess.
- Try one test at a time. Be methodical.
- Don't jump to conclusions. Don't apply workarounds.

## Repository structure
- The repository contains branches and folders organized by code changes.
- Start skill discovery from [skills/](skills/DESCRIPTION.md) unless the prompt already lists specific skill paths.
- If specific skill paths are listed in the prompt, read those first.
- Use `.agents/skills/project-skills/<project>/DESCRIPTION.md` for project-specific skills when the task is tied to a known project.
- Use `docs/kanban.md`, `docs/plans/*.md`, and `docs/plans/tasks/*.md` for task-board execution.
- Use `.agents/runtime/` for shared script runtimes when skill scripts require dependencies.
- Prefer relative paths from the project root in prompts and reports.
- See [agents/](agents/) for per-agent profiles (`codex.md`, `claude.md`, `hermes.md`, `pi.md`) covering
  discovery, skill loading, task-board execution, and subagent delegation specific to each agent.