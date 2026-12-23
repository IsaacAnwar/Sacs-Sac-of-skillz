# Claude Code instructions

@AGENTS.md

The import above loads the full rulebook. Other agents, such as Codex, read `AGENTS.md` directly, so it is the only copy of the rules. Change rules there, not here.

Claude Code specifics:

- Claude Code loads this file only when it starts in this folder or below it. If the project has a codebase, its own `CLAUDE.md` should import this rulebook with `@<absolute path to this folder>/AGENTS.md`.
- Do not save project knowledge to Claude Code's auto-memory folder. This vault is the memory.
- Run the end-of-session routine from `AGENTS.md` before your final reply in any session that changed something.
