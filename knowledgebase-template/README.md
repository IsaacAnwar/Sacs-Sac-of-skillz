# Knowledgebase template

An Obsidian vault structure for projects where AI agents do a lot of the work. It keeps raw sources, session logs, verified facts, decisions and ideas in separate folders with their own write rules, so mistakes don't compound from one session to the next. [0001-knowledgebase-structure](Project_Name/04-logic/decisions/0001-knowledgebase-structure.md) explains why, with sources.

## What's inside

```
Project_Name/
  AGENTS.md        rulebook for every agent (Claude Code, Codex, ...)
  CLAUDE.md        imports AGENTS.md for Claude Code
  CURRENT.md       present state, unknowns, next action
  index.md         catalog of every note, read first each session
  lint.md          Dataview health checks
  README.md        navigation inside Obsidian
  00-inbox/        unsorted captures
  01-sources/      raw material, never edited
  02-logs/         one file per day, append-only
  03-facts/        verified claims, each with a source
  04-logic/
    decisions/     numbered decisions, 0001 included
    design/        accepted design
    architecture/  code structure and constraints
    procedures/    tested how-tos
  05-ideas/        proposals, never cited as evidence
  06-entities/     hub notes
  99-archive/      superseded and retracted notes
  templates/       decision, entity, fact, idea, session
```

The `.gitkeep` files only keep the empty folders in Git. Obsidian hides them, and you can delete them once a folder has notes.

## Start a new project

1. Copy `Project_Name/` into your Obsidian vault and rename it, for example `Thesis_Project`.
2. Find and replace `Project_Name` with the new folder name in every file. Links use full paths like `[[Project_Name/CURRENT|CURRENT]]` because several projects can share one vault and have files with the same names.
3. Fill in the `<...>` placeholders in `AGENTS.md`, `CURRENT.md` and `README.md`.
4. In Obsidian, turn on the core Templates plugin and set its template folder to the project's `templates/`. Install the Dataview community plugin for `lint.md`.
5. If the project has a codebase, give it a `CLAUDE.md` that imports the rulebook with `@<absolute path to the project folder>/AGENTS.md`, and an `AGENTS.md` that tells other agents where the rulebook is.
6. Start a Claude Code session in the project folder. The first log entry becomes the `source` for decision 0001, so fill in that field and its dates.

## Adapting it

The rules are generic. A few defaults came from the first project and are worth checking:

- The timezone is Europe/Madrid.
- Agents ask before editing code until you say otherwise.
- Commits carry no AI attribution.

Project-specific rules go in `AGENTS.md`. There's a comment marking the spot under "Before writing a note".
