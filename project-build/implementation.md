# Build Mechanics

The mechanics of executing the impl plan with the test plan as acceptance criteria.

## Entry conditions

The build only begins when:

- `.plan/impl/approved` exists.
- `.plan/tests/approved` exists.
- At least one work item has all its dependencies met (or no dependencies).

If any of these are missing, surface that and recommend the appropriate earlier stage.

## The build loop

```
   ┌──────────────────────────────────┐
   │  Pick an unblocked work item     │
   └────────────┬─────────────────────┘
                │
                ▼
   ┌──────────────────────────────────┐
   │  Read its test plan              │
   │  (.plan/tests/work_items/<id>.md)│
   └────────────┬─────────────────────┘
                │
                ▼
   ┌──────────────────────────────────┐
   │  Move to in_progress/, log start │
   └────────────┬─────────────────────┘
                │
                ▼
   ┌──────────────────────────────────┐
   │  Build the code                  │
   │  (write files, edit, refactor)   │
   └────────────┬─────────────────────┘
                │
                ▼
   ┌──────────────────────────────────┐
   │  Implement and run the test plan │
   └────────────┬─────────────────────┘
                │
        passes ─┼─ fails / blocked / gap
                │           │
                ▼           ▼
   ┌──────────────┐  ┌──────────────────┐
   │ Mark complete│  │ Halt, surface to │
   │ Log event    │  │ user             │
   └──────┬───────┘  └──────────────────┘
          │
          └──── back to top
```

## Picking a work item

Eligibility:

- Status `pending`.
- All `depends_on` work items have status `complete`.
- Not blocked on a `deferred` spec node whose experiment hasn't run.

If multiple are eligible, prefer:

1. Items the user has flagged as priority.
2. Items that unblock the most other work (fewest leaves above them).
3. Items in modules where work is already happening (locality of context).
4. Otherwise, lowest id.

Announce the choice in one line: which item, what it implements, key dependencies. Don't narrate at length — the user will want to see code soon.

## Reading the test plan first

Before writing any implementation code for a work item, read its test plan at `.plan/tests/work_items/<work-item-id>.md`. The test plan describes:

- What behavior must be verified (the cases).
- What edge cases and error conditions matter.
- What test infrastructure is needed (fixtures, mocks, seed data).
- The acceptance criteria for marking this work item complete.

Reading the test plan first shapes the implementation. If you build first and then look at the tests, you'll often find the code doesn't expose what the tests need to assert. Build with the tests in mind.

If the test plan is missing for an approved work item, that's a planning failure (Stage 3 missed an item). Halt and surface.

## Building

Standard coding work. Write files into the module's expected path. The impl plan defined modules, not files; you choose file structure within the module as appropriate.

A few rules:

- **Stay within the work item's scope.** If you find yourself writing code that belongs to a different work item, stop. Either finish the current item without that code, or halt and revise the impl plan if the items need to merge or reorder.
- **Surface decisions.** If you make a non-trivial implementation decision (library choice, algorithmic approach, data structure) that wasn't in the spec, mention it briefly to the user. Don't bury it. They can object if they want different.
- **Don't quietly extend scope.** "While I'm here, I'll also add X" — only if X is in this work item or a clear bug fix. Otherwise, note it as a candidate work item and move on.

## Verification

Implement and run the test plan. The test plan in `.plan/tests/work_items/<work-item-id>.md` is the work item's definition of done.

- Cover every case listed in the test plan. Don't drop cases for convenience.
- If a case turns out to be impossible, contradictory, or genuinely wrong, halt — see "Test plan failure" below. Do not silently substitute a weaker test or omit it.
- If you discover a missing case (something the test plan should have covered but didn't), add the test, note it under "Findings" in the work item's completion notes, and surface it after.

If all cases pass: mark complete. If they fail: debug. If you can't get them to pass after reasonable effort, halt — see "Halt conditions" below. Do not loosen the test plan to make it pass; if the test plan itself was wrong, halt and revise it through the user.

For work items that involve external systems (parsers, API integrations, scrapers), run the tests against real data — not just against a sample file that was current when you wrote the code. Selectors drift, APIs change, sites add bot protection. If the tests involve selectors or endpoints, verify them against a live or representative real response before marking the item complete. Assumption failures discovered here are reality gaps (see `spec-gaps.md`) — investigate and adjust, don't halt to the user.

## Cross-cutting suites

After completing a work item, check `.plan/tests/suites/` for any suite whose `depends_on_work_items` are now all satisfied. If a newly-eligible suite exists, run it before picking the next work item.

If a suite fails, halt and surface — a suite failure usually indicates a problem in how completed work items integrate, which may require revising one or more of them. Log the suite run (pass or fail) in `build_log.md` with event type `Suite run`.

## Marking complete

When the test plan passes:

1. Move the work item file from `in_progress/` to `complete/`.
2. Update its frontmatter: `status: complete`, `completed: <ISO date>`.
3. Fill in "Completion notes": what was actually built, paths of files produced, deviations from the original work item description.
4. Fill in "Findings": what differed from planning assumptions, non-obvious decisions, additions/changes to the test plan you made — or "none" if everything went as planned.
5. Append to `build_log.md`.
6. Regenerate `status.md`.
7. Run any newly-eligible cross-cutting suites.
8. Pick the next item.

## Halt conditions

Halt and surface to the user when any of these occur. Don't push through.

### Spec gap

The spec doesn't say something the implementation needs to know. **First check whether it's actually a spec gap.** Most "gaps" mid-build are implementation decisions you should make yourself — see `spec-gaps.md` for the line. The spec defines product behavior; the implementation decides how to build it.

If it's genuinely a spec gap (user-facing behavior the spec didn't specify):

- Small gap: handle inline by writing to the spec files (spec node's `questions/open/` and `decisions.md`).
- Large gap: tell the user, recommend bouncing to `project-spec`.

In either case, the work item moves to `halted` status with the gap recorded in its halt log. When resolved, status returns to `in_progress`.

If it's not a spec gap — it's an implementation decision — don't halt. Make the call, note it in the work item's notes section if it's interesting, continue building.

### Plan failure (impl plan)

The impl plan is wrong. Examples:

- A dependency was missed and the work item can't actually be built without something not yet built.
- The module boundary doesn't work — the code naturally wants to span modules.
- The work item is much bigger than estimated and needs splitting.

Halt. Tell the user what's wrong, propose the impl plan revision, get approval, then revise. Plan revisions go through the user — never silent. Significant impl plan revisions may also require revisiting the test plan, since work item structure changes invalidate the per-work-item test files.

### Test plan failure

A case in the test plan is impossible, contradictory, or wrong. Examples:

- The test depends on a fixture or service that turns out not to exist.
- The expected behavior in the test plan contradicts the spec.
- The test plan asserts something the spec doesn't actually require, and the user pushes back.

Halt. Tell the user what's wrong, propose a fix to the test plan, get approval, then revise. Do not silently weaken or drop the case.

### Test failure that can't be debugged

You've tried, the tests aren't passing, you don't see the path forward. Halt and ask. Possibilities the user might suggest:

- Different implementation approach.
- Adjusted test plan (only with explicit approval — that's a Stage 3 revision).
- Abandon the work item and replan.

### External setup missing

An env var, account, third-party service, or dev tool that should be present isn't. Halt, tell the user precisely what's needed, wait. When set up, resume.

### User intervention

User says "stop" or "wait." Halt cleanly: save current state, log it, wait for direction.

## Resuming after a halt

When the halt condition is resolved:

1. Append to the work item's halt log: how it was resolved.
2. Update the work item's status from `halted` back to `in_progress` (the file already lives in `in_progress/` during the halt).
3. Log the resume event to `build_log.md`.
4. Continue building.

## Abandoning a work item

When a work item won't be completed (user decides against it, or a different approach replaces it entirely):

1. Move the work item file to `abandoned/`.
2. Status becomes `abandoned`.
3. Add the "Abandonment reason" section.
4. Update any other work items whose `depends_on` referenced this one — either remove the dep, or replace with whatever superseded it.
5. Log the abandonment.
6. If the abandoned work item had a test plan file, leave it in place but note in the abandonment reason that it's no longer applicable. Future revisions to the impl/test plan may invalidate or repurpose it.

Abandoned work items are preserved, not deleted. A future user request can restore one.

## Session resumption

When starting a session mid-build (context was reset, conversation was compacted, or a new session began):

1. Read `status.md` first — it identifies the current state, which work item is in progress, and any halted items.
2. Read the tail of `build_log.md` to understand what happened recently.
3. **Do not re-log events already in the build log.** If the log shows "Started work item X," don't append another "Started" entry — continue from where the code is. The build log is append-only history; duplicate entries corrupt it.
4. If the in-progress work item's code state is unclear from the log, read the relevant source files to understand current state before continuing.

## Build log discipline

The build log is the chronological story of the project being built. Future you (or future Claude sessions) will read it to reconstruct context. Keep entries short but informative. Always log:

- Start of a work item
- Completion
- Halt (with category)
- Resume (with what resolved the halt)
- Abandonment
- Plan revisions (impl or test)
- Suite run (pass or fail)
- User approvals (e.g., approval of an impl-plan revision)

Don't log routine code edits — that's git's job. The build log is event-level.

## Common anti-patterns

- **Skipping verification.** Building without running the test plan. The test plan is the definition of done; bypassing it means you don't actually know the work item is complete.
- **Building before reading the test plan.** Leads to code that doesn't expose what the tests need to assert. Always read first.
- **Silent test plan revision.** Realizing a test plan case is wrong and just skipping it. Test plan revisions go through the user.
- **Silent impl plan revision.** Same idea: realizing the plan is wrong and adapting without surfacing. Halt and propose.
- **Scope creep within a work item.** Doing extra "while you're there." Note it as a future item; stay scoped.
- **Pushing through halts.** Hoping the issue resolves itself if you keep building. It doesn't.
- **Verbose progress narration.** The user wants to see code, not paragraphs about what you're about to do. State the work item, build, verify, report. Brief.
- **Re-litigating spec decisions.** Spec is input. Don't re-decide. If the decision feels wrong, that's a spec issue, raise it as such.
- **Treating reality gaps as spec gaps.** If a selector doesn't match or an API returns unexpected data, investigate and adjust — don't halt and ask the user unless the investigation itself requires them. See `spec-gaps.md`.
- **Re-logging already-logged events on session resumption.** If the build log already shows "Started work item X," do not append another Started entry. Read `status.md` and `build_log.md` first, then continue without duplicating history.
