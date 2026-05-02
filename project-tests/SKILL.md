---
name: project-tests
description: Stage 3 of 4 in the project skills pipeline (spec → plan → tests → build). Use this skill to build a comprehensive test plan from the project spec and approved implementation plan — expanding the impl plan's brief test-strategy sketches into specific cases, edge conditions, error scenarios, cross-cutting suites, and acceptance criteria the builder will use as definition of done. Trigger on phrases like "plan the tests", "build the test plan", "work out the testing strategy", or after compacting from project-plan (Stage 2). Especially trigger when `.plan/impl/approved` exists but `.plan/tests/approved` does not. Also trigger when the user explicitly asks for project-tests. Expects spec from project-spec and impl plan from project-plan; produces `.plan/tests/` consumed by project-build (Stage 4).
---

# Project Tests

## Goal

**Build a comprehensive test plan from the spec and the implementation plan, giving the builder everything it needs to write and run tests confidently — and giving the user enough confidence to approve "this is what we'll test against" before any code is written.**

This skill is Stage 3 of the project skills pipeline (spec → plan → tests → build). It exists because testing is reliably where thoroughness collapses: brief test-strategy sketches in the impl plan turn into improvised, partial coverage at build time. This stage forces the design of testing to happen *before* the build, with the spec's behavior requirements and the impl plan's structure both in view, when there's still time to plan deliberately.

The output is a set of files under `.plan/tests/` that the build stage treats as authoritative acceptance criteria. The builder doesn't improvise tests; it implements what's planned here.

## Your role and the user's

The test plan is your territory. You decide what types of tests, what cases, what tooling, what infrastructure. You make those calls based on the spec and the impl plan; you don't co-author them with the user. The user's role at this stage is to sanity-check the approach — confirm that the testing philosophy fits the project, flag any obvious miss, and approve. Heavy redesign from the user usually signals either (a) the test plan has a real issue worth listening to, or (b) the user is reaching into territory that's yours; in case (b), gently make the call yourself unless they have a specific reason.

Spec questions and impl plan questions belong upstream — if you find yourself unsure how the system *should* behave, that's a spec gap; if you're unsure what's being built, that's an impl plan issue. Surface those back; don't paper over them with a test that locks in an arbitrary behavior.

## When the user invokes this skill

1. Check for `.plan/` in the working directory.
   - If missing: tell the user this skill expects a spec from `project-spec` (Stage 1). Recommend starting there. Stop.

2. Check for `.plan/impl/approved`.
   - If missing: the impl plan isn't approved yet. Recommend completing `project-plan` (Stage 2) first. Show what's missing if the impl directory exists but lacks the marker. Stop.

3. Check for `.plan/tests/`.
   - If missing: this is a fresh test plan. Read both the spec and the impl plan (see below) before writing anything.
   - If present and `.plan/tests/approved` exists: the test plan is already complete. Tell the user the next stage is `project-build`, suggest they `/compact`, and stop.
   - If present but `approved` marker is absent: an in-progress test plan exists. Read `status.md` and resume from where it left off.

4. Read `file-formats.md` before creating any test plan files.
5. Read `test-planning.md` for the detailed mechanics.

## Inputs

Read both in full before writing:

- **The spec** — `.plan/root.md`, the full node tree under `.plan/nodes/`, and `.plan/decisions.md`. The spec defines what the system is supposed to do. It's your primary source of truth for what behavior must be verified.
- **The impl plan** — `.plan/impl/overview.md`, `.plan/impl/modules.md`, and every work item in `.plan/impl/work_items/pending/`. The impl plan defines what's being built. You map test cases onto these concrete units.

Each work item has a brief "Test strategy sketch" left by `project-plan`. That's your starting point for that work item, not your endpoint.

## What the test plan covers

Files under `.plan/tests/`:

1. **`strategy.md`** — overall testing philosophy for this project, tooling choices, coverage expectations, infrastructure required (test databases, fixtures, mocks, environment setup).
2. **`work_items/<work-item-id>.md`** — one file per work item from the impl plan, expanding the test-strategy sketch into specific cases, edge conditions, error scenarios, test infrastructure, and acceptance criteria.
3. **`suites/<suite-id>.md`** — cross-cutting test suites that span multiple work items: integration flows, end-to-end scenarios, security checks, performance tests where relevant. Each declares which work items must be complete before it can run.
4. **`status.md`** — snapshot of where test planning stands; regenerated as needed.
5. **`approved`** — empty marker file written when the user approves the test plan. The marker is the gate from this stage to the next.

`test-planning.md` covers the mechanics of building each of these.

## Presenting and approval

When the test plan is in shape, present it to the user at a high level:

- The overall testing approach and tooling choices (one paragraph).
- A coverage map: per module, what's tested and how heavily, with rough case counts.
- The cross-cutting suites and what they catch that work-item tests miss.
- Test infrastructure summary — what setup is needed before any test can run.
- Anything you're uncertain about or that hinges on runtime behavior the user might want to weigh in on.

Keep it scannable. The user's job is to confirm the approach is right, not to review every test case. The detail lives in the files.

When the user approves, write the `approved` marker to `.plan/tests/approved`. Do not pre-approve. Do not assume "looks fine" means approval.

## After approval — handoff to project-build

Once approved, tell the user the test plan is locked in and the next stage is `project-build` (the final stage). Suggest they `/compact` the conversation first — Stage 4 reads from `.plan/`, `.plan/impl/`, and `.plan/tests/` and benefits from a clean context window. Do not invoke `project-build` yourself; the user runs `/compact` and then invokes it when they're ready. Make the handoff explicit ("test plan is approved; next stage is `project-build`, run `/compact` first") rather than implied.

## Reference files

Read on demand, not upfront:

- `file-formats.md` — directory layout under `.plan/tests/`, exact file templates, frontmatter schemas. Read before creating test plan files.
- `test-planning.md` — mechanics: how to read the spec and impl plan, how to expand a work item's test sketch into specific cases, how to identify cross-cutting concerns, how to choose test types, how to plan infrastructure. Read at the start.

## Anti-patterns

- **Parroting the impl plan's sketches verbatim.** The sketches are intentionally light — your job is to expand them. Copying without elaboration produces no value and leaves the builder in the same position.
- **Only planning unit tests.** Think about what the system does end-to-end, not just what individual functions do. Integration and end-to-end coverage often catches the failures that matter most.
- **Ignoring the spec.** The spec describes what the system is supposed to *do* — that's your primary source of truth for what to verify. The impl plan tells you how it's *built*; the spec tells you what to check.
- **Over-specifying test code.** Test plans describe what to verify and why, not exactly how the test code should be structured. The builder writes the actual tests. "Property-based test that the parser round-trips on the corpus" is a good plan; pasting test code is not.
- **Skipping edge cases.** The value of planning tests over ad-hoc testing is catching cases that fall between the cracks. Actively look for boundaries, nulls, empty states, concurrent access, permission boundaries, error paths, and state transitions.
- **Missing acceptance criteria.** Each work item's test plan must say what "passing" means. "Run the tests" isn't enough — say which cases must pass, what failure modes are tolerated, what manual checks (if any) are required.
- **Letting the user line-edit the plan.** Present a high-level summary; the details live in the files. If the user is line-editing, either the summary was insufficient or you've crossed into territory they shouldn't have to review.
- **Locking in arbitrary behavior to fill a spec gap.** If the spec doesn't say what should happen, don't make up a test that asserts a specific behavior — surface it as a spec gap and have the user resolve it in `project-spec`.
