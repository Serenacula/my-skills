# Phase 2: Implementation

The mechanics of executing the impl plan.

## Entry conditions

Phase 2 only begins when:
- The `approved` marker exists in `.plan/impl/`.
- At least one work item has all its dependencies met (or no dependencies).

If neither holds, you're still in Phase 1 — don't start building.

## The build loop

```
   ┌──────────────────────────────────┐
   │  Pick an unblocked work item     │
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
   │  Run test strategy               │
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

## Building

Standard coding work. Write files into the module's expected path. The impl plan defined modules, not files; you choose file structure within the module as appropriate.

A few rules:

- **Stay within the work item's scope.** If you find yourself writing code that belongs to a different work item, stop. Either finish the current item without that code, or halt and revise the impl plan if the items need to merge or reorder.
- **Surface decisions.** If you make a non-trivial implementation decision (library choice, algorithmic approach, data structure) that wasn't in the spec, mention it briefly to the user. Don't bury it. They can object if they want different.
- **Don't quietly extend scope.** "While I'm here, I'll also add X" — only if X is in this work item or a clear bug fix. Otherwise, note it as a candidate work item and move on.

## Verification

Run the test strategy. The strategy was defined in Phase 1 and is the work item's definition of done.

If it passes: mark complete. If it fails: debug. If you can't get it to pass after reasonable effort, halt — see "Halt conditions" below. Do not loosen the test strategy to make it pass; if the strategy itself was wrong, halt and revise it through the user.

For work items that involve external systems (parsers, API integrations, scrapers), run the test strategy against real data — not just against a sample file that was current when you wrote the code. Selectors drift, APIs change, sites add bot protection. If the test strategy involves selectors or endpoints, verify them against a live or representative real response before marking the item complete. Assumption failures discovered here are reality gaps (see `spec-gaps.md`) — investigate and adjust, don't halt to the user.

## Marking complete

When the test strategy passes:

1. Move the work item file from `in_progress/` to `complete/`.
2. Update its frontmatter: `status: complete`, `completed: <ISO date>`.
3. Fill in the "Completion notes" section: what was actually built, paths of files produced, any deviations from the original work item description.
4. Append to `build_log.md`.
5. Regenerate `status.md`.
6. Pick the next item.

## Halt conditions

Halt and surface to the user when any of these occur. Don't push through.

### Spec gap

The spec doesn't say something the implementation needs to know. **First check whether it's actually a spec gap.** Most "gaps" mid-build are implementation decisions you should make yourself — see `references/spec-gaps.md` for the line. The spec defines product behavior; the implementation decides how to build it.

If it's genuinely a spec gap (user-facing behavior the spec didn't specify):
- Small gap: handle inline by writing to the planner's spec files (spec node's `questions/open/` and `decisions.md`).
- Large gap: tell the user, recommend bouncing to the planner skill.

In either case, the work item moves to `halted` status with the gap recorded in its halt log. When resolved, status returns to `in_progress`.

If it's not a spec gap — it's an implementation decision — don't halt. Make the call, note it in the work item's notes section if it's interesting, continue building.

### Plan failure

The impl plan is wrong. Examples:
- A dependency was missed and the work item can't actually be built without something not yet built.
- The module boundary doesn't work — the code naturally wants to span modules.
- The test strategy is impossible (e.g., relies on a service that turns out not to exist).
- The work item is much bigger than estimated and needs splitting.

Halt. Tell the user what's wrong, propose the impl plan revision, get approval, then revise. Plan revisions go through the user — never silent.

### Test failure that can't be debugged

You've tried, the tests aren't passing, you don't see the path forward. Halt and ask. Possibilities the user might suggest:
- Different approach.
- Looser test strategy (only with explicit approval).
- Abandon and replan.

### External setup missing

An env var, account, third-party service, or dev tool that should be present isn't. Halt, tell the user what's needed, wait. When set up, resume.

### User intervention

User says "stop" or "wait." Halt cleanly: save current state, log it, wait for direction.

## Resuming after a halt

When the halt condition is resolved:

1. Append to the work item's halt log: how it was resolved.
2. Move the work item back to `in_progress/` (it was already there during halt; the status field is what changes).
3. Log the resume event to `build_log.md`.
4. Continue building.

## Abandoning a work item

When a work item won't be completed (user decides against it, or a different approach replaces it entirely):

1. Move the work item file to `abandoned/`.
2. Status becomes `abandoned`.
3. Add the "Abandonment reason" section.
4. Update any other work items whose `depends_on` referenced this one — either remove the dep, or replace with whatever superseded it.
5. Log the abandonment.

Abandoned work items are preserved, not deleted. A future user request can restore one.

## Session resumption

When starting a session mid-build (context was reset, conversation was compacted, or a new session began):

1. Read `status.md` first — it identifies the current phase, which work item is in progress, and any halted items.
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
- Plan revisions
- User approvals

Don't log routine code edits — that's git's job. The build log is event-level.

## Common Phase 2 anti-patterns

- **Skipping verification.** Building without running the test strategy. The strategy is the definition of done; bypassing it means you don't actually know the work item is complete.
- **Silent plan revision.** Realizing the plan is wrong and just adapting. The plan is a living document but revisions go through the user.
- **Scope creep within a work item.** Doing extra "while you're there." Note it as a future item; stay scoped.
- **Pushing through halts.** Hoping the issue resolves itself if you keep building. It doesn't.
- **Verbose progress narration.** The user wants to see code, not paragraphs about what you're about to do. State the work item, build, verify, report. Brief.
- **Re-litigating spec decisions.** Spec is input. Don't re-decide. If the decision feels wrong, that's a spec issue, raise it as such.
- **Treating reality gaps as spec gaps.** If a selector doesn't match or an API returns unexpected data, investigate and adjust — don't halt and ask the user unless the investigation itself requires them (e.g., you need a sample from their authenticated browser session). See `spec-gaps.md` for when to investigate, when to ask, and when to halt.
- **Re-logging already-logged events on session resumption.** If the build log already shows "Started work item X," do not append another Started entry. Read `status.md` and `build_log.md` first, then continue without duplicating history.
