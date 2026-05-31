# my-skills

A collection of [Claude Code](https://claude.com/claude-code) skills I use. Each top-level directory is one skill, and each skill is driven by its `SKILL.md` (plus supporting docs).

## What's a skill?

A skill is a self-contained instruction set Claude Code loads on demand. When a request matches a skill's `description`, Claude invokes it and follows the procedure in its `SKILL.md`. Skills let you package a repeatable workflow — a review process, a planning pipeline, a CLI's usage rules — so Claude runs it consistently instead of improvising each time.

## Installing

Clone the repo, then make the skills available to Claude Code. Skills live under `~/.claude/skills/` (global) or `.claude/skills/` inside a project.

```bash
git clone https://github.com/Serenacula/my-skills.git
```

Then either symlink the whole collection:

```bash
ln -s "$(pwd)/my-skills" ~/.claude/skills/my-skills
```

or copy individual skills you want into `~/.claude/skills/`.

## Skills

### Bug hunting

| Skill | What it does |
| --- | --- |
| **[bug-review](bug-review/)** | Produces a verified, evidence-backed bug report. Examines a repo through at least two independent review lenses, then independently verifies every candidate finding before it reaches the report. Review-only — it never modifies the repo. |
| **[bug-loop](bug-loop/)** | Drives a repo toward correctness by looping fresh subagents through review → plan → fix → re-review until a clean review or an iteration cap. Each phase runs in its own subagent so the re-review stays independent and can't rubber-stamp its own fixes. |

### Project pipeline

A four-stage workflow for mid-sized projects. Each stage hands off to the next via files in `.plan/`, and each is meant to run in its own conversation (`/compact` between stages so each starts with a clean context window).

| Stage | Skill | What it does |
| --- | --- | --- |
| 1 | **[project-spec](project-spec/)** | Works the user through every meaningful design decision via a recursive, question-driven process, producing a complete spec before any code is written. |
| 2 | **[project-plan](project-plan/)** | Translates the spec into a structured implementation plan — modules, work items, dependencies, and test-strategy sketches. |
| 3 | **[project-tests](project-tests/)** | Expands the plan's test sketches into a comprehensive test plan: specific cases, edge conditions, error scenarios, and acceptance criteria. |
| 4 | **[project-build](project-build/)** | Executes the implementation plan one work item at a time, with the test plan as acceptance criteria. Halts back to the user when reality contradicts the plan. |

### Tooling

| Skill | What it does |
| --- | --- |
| **[splitby](splitby/)** | Usage rules for the `splitby` CLI — a faster, regex-capable alternative to `cut` for splitting text by a delimiter and selecting fields, bytes, or characters. |

## Repo structure

This is a monorepo built by merging each skill's original standalone repository. Every skill's full commit history is preserved on its own `skill/<name>` branch, with `main` holding the combined working tree. To browse a single skill's history:

```bash
git log skill/bug-loop
```
