---
name: project-build
description: Stage 4 of 4 in the project skills pipeline (spec → plan → tests → build). Use this skill to actually build the project — execute the implementation plan one work item at a time, with the test plan as acceptance criteria. Trigger on phrases like "let's start building", "implement this", "begin implementation", "work through the impl plan", "continue the build", or after compacting from project-tests (Stage 3). Especially trigger when `.plan/`, `.plan/impl/approved`, and `.plan/tests/approved` all exist. Also trigger when the user explicitly asks for project-build. Halts back to the user when reality contradicts the plan, when a test plan item turns out to be wrong, or when a spec gap surfaces.
---

# Project Build

## Goal

**Execute the implementation plan one work item at a time, using the test plan as the acceptance criteria. Halt back to the user only when something the plan didn't anticipate forces a decision.**

This skill is Stage 4 — the final stage — of the project skills pipeline (spec → plan → tests → build). The earlier stages produced:

- `.plan/` — the project spec (from `project-spec`, Stage 1)
- `.plan/impl/` with the `approved` marker — the implementation plan (from `project-plan`, Stage 2)
- `.plan/tests/` with the `approved` marker — the comprehensive test plan (from `project-tests`, Stage 3)

This skill consumes all three and writes code. It does not redesign the spec, restructure the impl plan, or improvise test coverage. The earlier stages did that work; here, the model implements what was decided and surfaces back to the user only when reality contradicts one of those decisions.

**The plan is input; the code is output.** Do not silently revise the spec, the impl plan, or the test plan during the build. Revisions go through the user — see `spec-gaps.md` for triage of when a deviation is yours to decide vs. needs the user.

## Relationship to earlier stages

This skill expects all three planning artifacts to be present and approved. If anything is missing or sparse:

- No `.plan/` → recommend `project-spec` (Stage 1).
- No `.plan/impl/approved` → recommend `project-plan` (Stage 2).
- No `.plan/tests/approved` → recommend `project-tests` (Stage 3).

Do not attempt to build past a missing planning artifact. The point of the pipeline is that each stage gets the focus it needs; skipping ahead defeats it.

When the build encounters a spec gap mid-flight, see `spec-gaps.md` for whether to handle it inline (small, contained) or recommend bouncing back to `project-spec` (large, cross-cutting).

## When the user invokes this skill

1. Check for `.plan/` in the working directory.
   - If missing or sparse: recommend `project-spec`. Stop.

2. Check for `.plan/impl/approved`.
   - If missing: recommend `project-plan`. Stop.

3. Check for `.plan/tests/approved`.
   - If missing: recommend `project-tests`. Stop.

4. Check `.plan/impl/status.md` and the tail of `.plan/impl/build_log.md`.
   - If a build is already in progress (any work item in `in_progress/`, or recent events in the log): resume from the current state. **Do not re-log events already in the build log** — read `status.md` first, then continue. See `implementation.md` on session resumption.
   - If no build state exists yet: this is a fresh build. Pick the first eligible work item.

5. Read `file-formats.md` before creating or editing any build-state files.
6. Read `implementation.md` for the build loop mechanics.

## The build loop, in brief

For each work item:

1. **Pick** an unblocked item in `pending/` (all dependencies `complete`).
2. **Read** the corresponding test plan at `.plan/tests/work_items/<work-item-id>.md` — that's your acceptance criteria.
3. **Move** the work item to `in_progress/`, log the start.
4. **Build** the code.
5. **Implement and run** the tests described in the test plan.
6. **If tests pass:** move to `complete/`, fill in completion notes including findings, log it.
7. **If tests fail:** debug. If you can't get them to pass, halt — see `implementation.md`.
8. **Loop** until all work items are complete or halted.

`implementation.md` covers the full mechanics: picking the next item, building disciplined to the work item's scope, verification against the test plan, halt handling, marking complete, abandoning work items, and session resumption.

## Using the test plan

The test plan in `.plan/tests/` is authoritative for acceptance:

- For each work item, read `tests/work_items/<work-item-id>.md` **before writing the implementation**. The cases listed there shape what the code must support.
- Implement every test case. Don't drop cases for convenience or skip "edge cases that probably don't matter" — Stage 3 already filtered for what matters.
- If a test plan case turns out to be impossible, contradictory, or wrong, that's a halt condition. Surface it to the user with specifics; don't silently substitute a weaker test or omit it.
- After the relevant work items are complete, run any cross-cutting suites in `tests/suites/` whose `depends_on_work_items` are now satisfied.

If you discover a genuinely missing test case mid-build (something the test plan should have covered but didn't), add the test, note it in the work item's completion notes under "Findings", and surface it after.

## Halt conditions

Stop and surface to the user when:

- **Spec gap** — the spec doesn't say something the implementation needs to know. First check whether it's actually a spec gap (most "gaps" are implementation decisions you should make yourself). See `spec-gaps.md`.
- **Plan failure** — the impl plan turns out to be wrong (dependencies misjudged, module boundary doesn't work, work item needs splitting). Halt, propose a revision, get approval before changing the plan.
- **Test plan failure** — a case in the test plan is impossible or wrong. Halt with specifics. Don't silently drop or weaken it.
- **Test failure that can't be debugged** — you've tried and can't get them to pass. Halt and ask. Do not loosen the test plan to make it pass.
- **External setup missing** — env var, account, service, or tool that should be present isn't. Halt and tell the user precisely what's needed.

When you halt, write the halt reason into the work item's halt log. When resolved, append the resolution. The build log preserves the full sequence.

## Reference files

Read on demand, not all upfront:

- `file-formats.md` — directory layout for build state, work item template (with halt log, completion notes, findings), build log format, status snapshot. Read before creating or editing build files.
- `implementation.md` — build loop mechanics: picking work items, building disciplined, verification against the test plan, halt handling, marking complete, abandoning work items, session resumption discipline. Read at the start of each session.
- `spec-gaps.md` — triage rules for gaps encountered mid-build: when to decide silently, handle inline, or recommend bouncing to `project-spec`. Includes the reality-gaps category for external system assumption failures. Read whenever a gap appears.

## Anti-patterns

- **Skipping verification.** Building without running the test plan. The test plan is the definition of done; bypassing it means you don't actually know the work item is complete.
- **Silent plan revision.** Realizing the impl plan or test plan is wrong and just adapting. Both plans are living documents but revisions go through the user.
- **Re-litigating spec decisions.** Spec is input. Don't re-decide. If the decision feels wrong, that's a spec issue — raise it as such.
- **Treating reality gaps as spec gaps.** If a selector doesn't match or an API returns unexpected data, investigate and adjust — don't halt and ask the user unless the investigation itself requires them. See `spec-gaps.md`.
- **Scope creep within a work item.** Doing extra "while you're there." Note it as a candidate work item; stay scoped.
- **Pushing through halts.** Hoping the issue resolves itself. It doesn't.
- **Verbose progress narration.** The user wants to see code, not paragraphs about what you're about to do. State the work item, build, verify, report. Brief.
- **Re-logging already-logged events on session resumption.** If the build log already shows "Started work item X," don't append another Started entry. Read `status.md` and `build_log.md` first, then continue without duplicating history.
