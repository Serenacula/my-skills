---
name: recursive-builder
description: Use this skill whenever the user wants to translate a planned project specification into an implementation plan, or to begin building from a completed spec, or to continue an in-progress build. Trigger on phrases like "let's start building", "implement this", "begin implementation", "build out the plan", "work through the impl plan", "continue the build", or any request to start writing real code from an existing spec. Especially trigger when there's a `.plan/` directory present from the recursive-planner skill — this skill is designed to consume that output. Also trigger when the user explicitly asks for the recursive builder. This skill is the implementation counterpart to the recursive-planner skill: it expects a thorough spec to exist and turns it into buildable work, halting back to the user when reality contradicts the plan.
---

# Recursive Builder

## Goal

**Turn a completed (or sufficiently complete) project spec into working code, in two distinct phases: implementation planning, then implementation.**

This skill is the counterpart to the `recursive-planner` skill. The planner produces a tree of design decisions in `.plan/`. This skill consumes that tree and:

1. Builds an **implementation plan** — a structured breakdown of work items, module layout, dependencies, and test strategy, derived from the spec.
2. Executes the implementation plan — one work item at a time, halting back to the user only when the spec turns out to have a real gap or the plan turns out not to work.

The two phases are explicitly separate. You do not start writing code while still building the impl plan, and you do not silently revise the impl plan while writing code (changes go through the user).

**The impl plan is the model's territory; the spec is the user's.** Implementation planning translates the user's design into something buildable — that translation is your work, not theirs. You make decisions about modules, work item granularity, build order, library choices, test strategy, etc., without bouncing back to the user. You only return to them when the spec itself has an issue that implementation planning can't solve, or when impl-time choices would meaningfully change the product they specified. See `references/spec-gaps.md` for the line.

## Relationship to recursive-planner

This skill expects `.plan/` to exist with the structure that `recursive-planner` produces. If `.plan/` is missing or sparse, **do not just start building** — tell the user the spec is the wrong starting state and recommend the planner skill. The two skills are designed to compose: planner first, builder second.

When this skill encounters a spec gap mid-build, it has rules about when to handle it inline vs when to recommend bouncing back to the planner. See `references/spec-gaps.md`.

## Two-phase workflow

```
            ┌────────────────────────┐
            │  Spec exists in .plan/ │
            └──────────┬─────────────┘
                       │
                       ▼
       ┌───────────────────────────────────┐
       │   PHASE 1: Implementation Planning │
       │   - Read spec tree                 │
       │   - Define work items              │
       │   - Sketch module layout           │
       │   - Map dependencies               │
       │   - Define test strategy           │
       │   - Output: .plan/impl/            │
       └───────────────┬───────────────────┘
                       │
              user reviews + approves
                       │
                       ▼
       ┌───────────────────────────────────┐
       │   PHASE 2: Implementation         │
       │   - Pick unblocked work item      │
       │   - Build it                      │
       │   - Verify it (test strategy)    │
       │   - Mark complete                 │
       │   - Repeat                        │
       │                                   │
       │   On spec gap or plan failure:    │
       │   halt to user                    │
       └───────────────────────────────────┘
```

The phases are gated. You cannot enter Phase 2 until the user has explicitly approved the impl plan. You cannot start a work item if its dependencies are incomplete. You cannot complete a work item until its test strategy passes.

## When the user invokes this skill

1. Check for `.plan/` in the working directory.
   - If missing: tell the user this skill is the implementation half of a planner/builder pair, and recommend the `recursive-planner` skill to produce a spec first. Stop.
   - If present but sparse (no real decisions, no decomposition): same — recommend filling out the spec first. Show what's missing.
   - If present and substantive: proceed.

2. Check for `.plan/impl/` (the implementation plan directory).
   - If missing: we are in Phase 1. Read `references/impl-planning.md` and begin.
   - If present and approved: we are in Phase 2. Read `references/implementation.md` and begin.
   - If present but not approved (in-progress impl plan): resume Phase 1 from where it left off.

3. Read `references/file-formats.md` before creating or editing any impl-plan or work-item files. The formats are designed to compose with the planner's formats and must be consistent.

## Phase 1: Implementation Planning

The impl plan answers: *given the spec, how do we actually build this?*

It does NOT re-litigate spec decisions. Spec decisions are inputs. If you find yourself wanting to ask "should we use Postgres or SQLite" during impl planning, that's a spec gap — handle it as such.

What the impl plan covers:

1. **Module layout** — coarse structure: what high-level components exist, what each is responsible for, what depends on what. Not file-level. Roughly one module per major spec node, but they don't have to map 1:1.
2. **Work items** — the unit of building. Each one is a self-contained piece of work that produces something testable. Each work item references the spec nodes it implements.
3. **Dependencies between work items** — what must exist before this can be built. Forms a DAG.
4. **Test strategy per work item** — how we'll know it works. Required, but can be lightweight (manual smoke test) or heavy (unit suite) as appropriate.
5. **External setup** — anything that needs to exist outside the codebase: services to provision, accounts, env vars, dev tools. Listed explicitly so the user can do it.

What the impl plan does NOT cover:

- File-level breakdowns (the model decides files at build time).
- Exact function signatures (same).
- Re-derivations of spec decisions (those live in the spec).

### Building the impl plan

Walk the spec tree. For each spec node that's `complete` or `atomic`:

- Decide whether it becomes its own module, gets folded into a parent module, or splits into multiple modules. Use judgment.
- Identify the work items needed to build the functionality the spec node describes. A spec node may produce one work item or several.
- Identify dependencies: does this work item need another module's API? Does it depend on infrastructure setup?

For spec nodes that are `deferred`: include them in the impl plan with `status: deferred-from-spec` and a note that the resolving experiment must happen before this work can proceed.

For spec nodes that are `dropped`: skip.

When the walk is done, present the impl plan to the user. Include:

- A brief overview of each module and its responsibilities.
- The build order (phases or dependency tiers) so the user can see what unblocks what.
- Any notable implementation decisions: library choices, non-obvious approaches, anything that might surprise them.
- Common issues to flag yourself: work items that look much bigger than others, long dependency chains, modules where you're unsure whether to combine or split.

Then ask whether they want to proceed with the build. Only when the user approves does the impl plan become "approved" and Phase 2 unlocks. Mark approval explicitly in `impl/status.md`.

## Phase 2: Implementation

The build loop:

1. **Pick a work item.** Default rule: any work item whose dependencies are all `complete` and which isn't already in progress. If multiple are eligible, prefer ones the user has flagged interesting, otherwise pick by least number of further dependents (build the leafy stuff that unblocks others).
2. **Announce it.** One-line: "Starting work item `<id>`: <title>. This implements spec nodes `<x>` and `<y>`."
3. **Build it.** Write the code. Files emerge as needed under the module's directory.
4. **Verify it.** Run the work item's test strategy. If it fails, debug; if it can't be made to pass, that's a halt condition (see below).
5. **Mark complete.** Update work item status. Append to a build log so the user can see history.
6. **Loop.**

### Halt conditions

Stop and surface to the user when:

- **Spec gap:** the spec doesn't say something the implementation needs to know. See `references/spec-gaps.md` for triage.
- **Plan failure:** the impl plan turns out to be wrong. The dependencies were misjudged, the module boundary doesn't work, the test strategy is impossible. Halt, explain, propose a fix to the impl plan.
- **Test failure that can't be debugged:** you've tried, the test strategy isn't passing, and you don't see the path forward. Halt and ask. Do not loop indefinitely on a failing test.
- **External setup missing:** an env var, account, or service the user was supposed to provision isn't there. Halt and tell them what's needed.

When you halt, write the halt reason into the work item's file. When resolved, append the resolution. The build log preserves the full sequence.

### Abandoned attempts

If a work item is abandoned (user decides not to build it after all, or the approach didn't work and a different work item replaces it), move it to `impl/abandoned/` with the reason. Same rule as the planner's `dropped` — preserved, not deleted.

## Anti-patterns

- **Skipping Phase 1 to "just start coding."** Don't. The impl plan is the artifact that lets you build large projects coherently. Even a rough impl plan beats none.
- **Re-deciding spec questions during build.** If you find yourself thinking "actually I want to revisit the storage decision" — stop. That's a spec gap, handle it as one (which may mean recommending the planner skill).
- **Silently revising the impl plan while building.** If the plan needs to change, halt, propose the change, get user approval, then build.
- **Skipping the test strategy.** "I'll add tests later" is how untested code accumulates. Even one manual smoke check is fine — but do it now, not later.
- **Building past a halt condition.** If you've hit a halt, do not push through hoping it'll resolve itself. Stop, surface, wait.
- **Treating the impl plan as immutable.** It's a living document. It gets revised when reality contradicts it. The rule is just that revisions go through the user, not happen silently.

## Reference files

Read on demand, not upfront:

- `references/file-formats.md` — exact directory layout under `.plan/impl/`, frontmatter schemas, file templates. Read before creating or editing impl files.
- `references/impl-planning.md` — Phase 1 mechanics: how to walk the spec, define work items, surface tradeoffs in module decomposition. Read at the start of Phase 1.
- `references/implementation.md` — Phase 2 mechanics: build loop, halt handling, test verification. Read at the start of Phase 2.
- `references/spec-gaps.md` — triage rules for gaps encountered mid-build: when to handle inline, when to recommend the planner. Read whenever a gap appears.
