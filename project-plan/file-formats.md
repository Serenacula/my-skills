# File Formats

Implementation plan and build state live under `.plan/impl/`, alongside the spec. This means a project's planner and builder state are co-located in `.plan/`.

## Directory layout

```
.plan/                       # spec lives at this level (from recursive-planner)
  ...                        # planner artifacts
  impl/
    overview.md              # high-level impl plan summary
    status.md                # current build status, regenerated as needed
    modules.md               # module layout: components, responsibilities, dep graph
    approved                 # empty marker file written when user approves the impl plan
    work_items/
      pending/               # work items not yet started, dependencies may or may not be met
      in_progress/           # at most one at a time (usually); halted items also live here
      complete/              # finished work items
    abandoned/               # abandoned work items, preserved with reason
    build_log.md             # append-only chronological log of build events
```

The `approved` marker is the gate between Phase 1 and Phase 2. If absent, builder is in Phase 1. If present, builder is in Phase 2. Deleting it intentionally (e.g., for a major impl plan revision) drops back to Phase 1.

## `overview.md`

```markdown
---
created: <ISO date>
updated: <ISO date>
spec_root: <root-node-id>
---

# Implementation Plan: <project name>

## Approach

<Two or three paragraphs on how we're going to build this. Build order at a high level, key strategic decisions about how the impl is organized. References specific spec decisions where relevant.>

## Modules

<One-line summary per module. Full detail in modules.md.>

- `<module-id>` — <one-line>

## Build phases

<If the build has natural phases — e.g., "first scaffold the data layer, then the service layer, then UI" — list them here. If it's just one continuous build, say so.>

## Open concerns

<Things you're worried about, areas where the plan feels weak, things to watch for during build.>
```

## `modules.md`

```markdown
---
updated: <ISO date>
---

# Modules

## `<module-id>`

**Responsibility:** <one paragraph>
**Implements spec nodes:** `<node-id>`, `<node-id>`
**Depends on modules:** `<module-id>`, `<module-id>`
**Path in repo:** `<expected directory or file glob>`

### Notes

<Anything specific about this module — design pattern choices, libraries, constraints inherited from spec.>

---

(repeat per module)
```

## Work item file

Path: `impl/work_items/<status>/<work-item-id>.md`

Work item id format: `<NNNN>-<slug>`, e.g. `0007-auth-login-handler`.

```markdown
---
id: <work-item-id>
status: pending | in_progress | halted | complete | abandoned
module: <module-id>
implements: [<spec-node-id>, ...]
depends_on: [<work-item-id>, ...]
created: <ISO date>
started: <ISO date or null>
completed: <ISO date or null>
---

# <Work item title>

## What this builds

<One paragraph: what functionality this work item produces. Concrete, not vague. References spec decisions.>

## Test strategy

<How we'll know it works. Required. May be:
- "Unit tests covering <cases>"
- "Manual smoke test: <steps>"
- "Integration test against <service>"
- Combination
Specify enough that a future session could verify the same way.>

## Notes

<Anything else: tricky aspects, non-obvious dependencies, things to watch for.>

## Halt log

<Filled in only if the work item halts. Each halt gets an entry:>

### <ISO date> — <halt reason category>

<Description of what halted us, what was needed, how it was resolved (if it was).>

## Completion notes

<What was actually built, paths of files produced, any deviations from the original plan.>

### Findings

<What turned out to be different from the Phase 1 assumptions. External system behaviors that differed from expectation (wrong selectors, unexpected API responses, AJAX-loaded content, etc.). Non-obvious decisions made at build time that aren't obvious from the code. Write "none" if everything went as planned.>
```

## Abandoned work item

Path: `impl/abandoned/<work-item-id>.md`

Same template as a regular work item, with `status: abandoned`, plus an additional section:

```markdown
## Abandonment reason

<Why this was abandoned. What replaced it (if anything). Whether resurrection is plausible.>
```

## `build_log.md`

Append-only. Captures the chronological story of the build. Entries are short.

```markdown
# Build Log

## <ISO date+time>

**Event:** Started work item `<id>` — <title>

---

## <ISO date+time>

**Event:** Halted work item `<id>` — spec gap

**Detail:** <one or two sentences on the gap>

---

## <ISO date+time>

**Event:** Resumed work item `<id>` after spec resolution `<spec-question-id>`

---

## <ISO date+time>

**Event:** Completed work item `<id>`

---
```

Event types include: `Started`, `Halted`, `Resumed`, `Completed`, `Abandoned`, `Plan revised`, `Module added`, `Module removed`, `Approved impl plan`.

## `status.md`

Regenerated, not append-only. A snapshot. **Session entry point:** when starting a new session, read this file first — it identifies the current phase and in-progress work item without having to parse the build log.

```markdown
# Build Status

_Last updated: <ISO date>_
_Phase:_ Implementation Planning | Implementation (approved)

## Modules

<Per-module status: which work items it contains, how many complete/pending/halted.>

## In progress

<List of in-progress work items including any halted ones, with halt reason summary.>

## Pending

<Count and brief list, sorted with unblocked items first.>

## Complete

<Count and brief list.>

## Abandoned

<Count summary.>

## Open spec issues blocking build

<If any work items are halted on spec gaps, list them here with the spec question ids that need to be resolved.>
```

## Composition with the planner's files

When the builder needs to record a spec gap that gets resolved inline (lightweight handling per `spec-gaps.md`), it writes to the planner's directories using the planner's formats — same question file template, same `decisions.md` entry format. The two skills share a single source of truth for spec state.

The builder never edits planner files for any other reason. Its writes are confined to:
- Adding a question to `nodes/<node-id>/questions/open/` when a gap is found
- Moving that question to `answered/` and writing into the node's `node.md` decisions section when resolved
- Appending to `decisions.md`

This keeps the formats consistent across both phases of the project's life.
