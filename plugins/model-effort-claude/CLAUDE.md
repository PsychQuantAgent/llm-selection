# model-effort-claude

A skill-only plugin: `skills/model-effort-claude/SKILL.md` helps choose the Claude model and effort level for six situations. It moved here from `claude-code-logos`, where it was `model-effort` 0.1.0; its history before the move is in that repository (issue 11 there).

## Maintenance

- Facts about a model (prices, limits, effort levels, the API's default level) belong in `data/model_cards.csv` at the root of this repository. Do not write them into the skill again. `data/model_cards.csv` in this directory is a symbolic link to that file; Claude Code copies the file's content when it installs the plugin from GitHub, and skips the link when it installs from a local path.
- What only Claude Code decides stays in the skill: its own default levels, the aliases, the order in which it picks a level, and how subagents get a model. State the date and the Claude Code version, and bump the plugin's version when they change.
- Keep the evidence tags (`[docs]`, `[blog]`, `[measured]`, `[judgment]`). Where two sources disagree, list both.
- Keep machine-specific values out: no user's settings, account names, local paths or private plugin internals. This repository is public.
- The situations are a closed list. Add a situation only with its own entry, not by widening an existing one.
- The name: Claude Code reserves plugin names that begin with `claude-`, so the vendor comes last.
