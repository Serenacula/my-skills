---
name: project-plan
description: Stage 2 of 4 in the project skills pipeline (spec → plan → tests → build). Use this skill to translate a completed project spec into a structured implementation plan — work items, module layout, dependencies, and a sketch of test strategies. Trigger on phrases like "build out the impl plan", "let's plan the implementation", "create work items from the spec", or after compacting from project-spec (Stage 1). Especially trigger when there's a `.plan/` directory present from project-spec but no `.plan/impl/` yet. Also trigger when the user explicitly asks for project-plan. Expects a substantive `.plan/` from project-spec; produces `.plan/impl/` consumed by project-tests (Stage 3).
---

# Project Plan

## Goal

**Turn a completed (or sufficiently complete) project spec into a structured implementation plan: modules, work items, dependencies, and test-strategy sketches.**

This skill is Stage 2 of the project skills pipeline — a four-stage workflow for mid-sized projects: `project-spec` produces the spec; `project-plan` (this skill) turns it into an implementation plan; `project-tests` builds a comprehensive test plan from both; `project-build` executes the build with the test plan as acceptance criteria. Each stage hands off via files in `.plan/` and is meant to run in its own conversation — the user `/compact`s between stages so each stage starts with a clean context window.

**The impl plan is the model's territory; the spec is the user's.** Implementation planning translates the user's design into something buildable — that translation is your work, not theirs. You make decisions about modules, work item granularity, build order, library choices, and test-strategy sketches without bouncing back to the user. You only return to them when the spec itself has an issue that planning can't resolve, or when an impl-level choice would meaningfully change the product they specified. See `spec-gaps.md` for the line.

## Relationship to project-spec and project-tests

This skill expects `.plan/` to exist with the structure that `project-spec` produces. If `.plan/` is missing or sparse, **do not start planning** — tell the user the spec is the wrong starting state and recommend `project-spec`.

The test strategies you write per work item here are sketches — one or two lines describing the intended verification approach. The next stage, `project-tests`, expands those sketches into a comprehensive test plan with specific cases, edge conditions, and acceptance criteria. Do not try to do that expansion here; just leave a clear enough sketch that the test-planning stage has somewhere to start.

When you encounter a spec gap during impl planning, see `spec-gaps.md` for whether to handle it inline or recommend bouncing back to `project-spec`.

## When the user invokes this skill

1. Check for `.plan/` in the working directory.
   - If missing: tell the user this skill expects a spec from `project-spec` (Stage 1). Recommend running that first. Stop.
   - If present but sparse (no real decisions, no decomposition): same — recommend filling out the spec first. Show what's missing.
   - If present and substantive: proceed.

2. Check for `.plan/impl/`.
   - If missing: this is a fresh impl plan. Proceed to **Building the impl plan** below.
   - If present and `.plan/impl/approved` marker exists: the impl plan is already approved. Tell the user the next stage is `project-tests`, suggest they `/compact`, and stop.
   - If present but `approved` marker is absent: an in-progress impl plan exists. Read `status.md` and resume from where it left off.

3. Read `file-formats.md` before creating or editing any impl-plan files.

## What the impl plan covers

The impl plan answers: *given the spec, how do we actually build this?* It does not re-litigate spec decisions — those are inputs.

1. **Module layout** — coarse structure: what high-level components exist, what each is responsible for, what depends on what. Not file-level. Roughly one module per major spec node, but they don't have to map 1:1.
2. **Work items** — the unit of building. Each one is a self-contained piece of work that produces something testable. Each work item references the spec nodes it implements.
3. **Dependencies between work items** — what must exist before this can be built. Forms a DAG.
4. **Test strategy sketch per work item** — one or two lines on how we'll know it works. The full test plan is built in Stage 3 (`project-tests`); your sketch is the seed.
5. **External setup** — anything that needs to exist outside the codebase: services to provision, accounts, env vars, dev tools. Listed explicitly so the user can do it.

What the impl plan does NOT cover:

- File-level breakdowns (the build stage decides files).
- Exact function signatures (same).
- Re-derivations of spec decisions (those live in the spec).
- Detailed test cases (those live in the test plan, Stage 3).

## Building the impl plan

See `impl-planning.md` for the detailed mechanics — how to walk the spec, define work items, structure modules, and decide what's yours to call vs. what to bounce back.

In short: walk the spec tree, decide module decomposition, generate work items, map dependencies, sketch test strategies, list external setup, then present the plan to the user for approval.

## Presenting the plan and approval

When the impl plan is in shape, present it. Include:

- A brief overview of each module and its responsibilities.
- The build order (phases or dependency tiers) so the user can see what unblocks what.
- Notable implementation decisions: library choices, non-obvious approaches, anything that might surprise them.
- Common issues to flag yourself: work items that look much bigger than others, long dependency chains, modules where you're unsure whether to combine or split.

Then ask whether they want to proceed. Only when the user explicitly approves does the impl plan become approved. Mark approval by writing the `approved` marker file in `.plan/impl/` (an empty file is fine) and updating `status.md`. Do not pre-approve. Do not assume "looks fine" means approval.

## After approval — handoff to project-tests

Once the user has approved, tell them the impl plan is locked in and the next stage is `project-tests`. Suggest they `/compact` the conversation first — Stage 3 reads from both `.plan/` and `.plan/impl/` and benefits from a clean context window. Do not invoke `project-tests` yourself; the user runs `/compact` and then invokes it when they're ready. Make the handoff explicit ("impl plan is approved; next stage is `project-tests`, run `/compact` first") rather than implied.

## Reference files

Read on demand, not upfront:

- `file-formats.md` — exact directory layout under `.plan/impl/`, frontmatter schemas, file templates. Read before creating or editing impl files.
- `impl-planning.md` — mechanics: how to walk the spec, define work items, surface tradeoffs in module decomposition, decide what's the model's call vs. the user's. Read at the start.
- `spec-gaps.md` — triage rules for gaps encountered during impl planning: when to handle inline, when to recommend bouncing back to `project-spec`. Read whenever a gap appears.

## Anti-patterns

- **Bouncing implementation decisions to the user.** "Should we use a factory pattern or dependency injection?" — the user doesn't care. Decide. The user is here to decide what the product does, not how it's built.
- **Re-deriving spec decisions.** If a spec decision exists, treat it as input. Don't re-litigate.
- **Over-detailing.** Don't sketch function signatures. Don't write file paths. Don't enumerate every error case. The impl plan is structure, not code.
- **Under-detailing.** "We'll figure out the modules during build" defeats the purpose. The plan exists so the build is coherent.
- **Optimistic dependency graphs.** If you're not sure something is independent, assume it depends. Wrong-way dependencies cause halts mid-build.
- **Writing a full test plan in the work item's test-strategy field.** That's Stage 3's job. Keep it to a sketch.
- **Bundling analogous-but-independent items.** "Build parsers for 6 sites" as a single work item. Each site is independent — its selectors, APIs, authentication, quirks. Bundling means a problem with site 4 blocks the verified-working sites 1–3 from closing. Create one work item per instance.
- **Starting to build.** This skill stops at an approved plan. Building is `project-build` (Stage 4).
