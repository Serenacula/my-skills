# File Formats

`project-build` reads from three planning artifact directories and writes build state into a fourth. This file documents what `project-build` writes; the other skills document what they produce.

## Directory layout

```
.plan/                       # spec from project-spec — read only
  ...                        # spec node tree, decisions.md, etc.
  impl/                      # impl plan from project-plan
    overview.md              # — read only
    modules.md               # — read only
    approved                 # — read only (must exist before build)
    work_items/
      pending/               # work items not yet started — moved out as work begins
      in_progress/           # work items being built; halted items also live here
      complete/              # finished work items
    abandoned/               # abandoned work items, preserved with reason
    build_log.md             # append-only chronological log of build events
    status.md                # current build state, regenerated as needed
  tests/                     # test plan from project-tests — read only
    strategy.md
    approved
    work_items/<id>.md       # per-work-item test plan, read before building each item
    suites/<id>.md           # cross-cutting suites
```

`project-build` writes to: `impl/work_items/<status>/`, `impl/abandoned/`, `impl/build_log.md`, `impl/status.md`. It also moves the work item file between `pending/`, `in_progress/`, and `complete/` as state changes, and appends sections (halt log, completion notes, findings) to the work item file during the build.

`project-build` reads from but does not write to: `.plan/` (spec), `.plan/impl/overview.md`, `.plan/impl/modules.md`, `.plan/tests/`. The one exception is small spec gaps handled inline — those write to `.plan/nodes/.../questions/` using the spec format. See `spec-gaps.md`.

## Work item file (build-time additions)

Path: `impl/work_items/<status>/<work-item-id>.md`

The work item file already exists from `project-plan` with frontmatter, "What this builds", "Test strategy sketch", and "Notes" sections. `project-build` updates the frontmatter as state changes and appends the sections shown below.

Frontmatter at build time:

```yaml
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
```

Sections appended during the build (in addition to the planning-time sections):

```markdown
## Halt log

<Filled in only if the work item halts. Each halt gets an entry:>

### <ISO date> — <halt reason category>

<Description of what halted us, what was needed, how it was resolved (if it was).>

## Completion notes

<What was actually built, paths of files produced, any deviations from the original work item description.>

### Findings

<What turned out to be different from the planning assumptions. External system behaviors that differed from expectation (wrong selectors, unexpected API responses, AJAX-loaded content, etc.). Non-obvious decisions made at build time that aren't obvious from the code. Deviations from or additions to the test plan you discovered were necessary. Write "none" if everything went as planned.>
```

The "Test strategy sketch" from `project-plan` is left in place as historical context. The authoritative test source at build time is `.plan/tests/work_items/<work-item-id>.md` — that's what verification runs against.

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

Event types include: `Started`, `Halted`, `Resumed`, `Completed`, `Abandoned`, `Plan revised`, `Module added`, `Module removed`, `Suite run`.

## `status.md`

Regenerated, not append-only. A snapshot. **Session entry point:** when starting a new session, read this file first — it identifies the current state and in-progress work items without having to parse the build log.

```markdown
# Build Status

_Last updated: <ISO date>_
_Stage:_ project-build (active build)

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

## Cross-cutting suites

<For each suite in `.plan/tests/suites/`, whether its dependencies are now met and whether it has been run yet.>

## Open spec issues blocking build

<If any work items are halted on spec gaps, list them here with the spec question ids that need to be resolved.>
```

## Composition with project-spec's files

When `project-build` records a spec gap that gets resolved inline (lightweight handling per `spec-gaps.md`), it writes to the spec directories using `project-spec`'s formats — same question file template, same `decisions.md` entry format. This keeps the spec consistent.

`project-build` never edits spec files for any other reason. Its writes to spec directories are confined to:

- Adding a question to `.plan/nodes/<node-id>/questions/open/` when a small gap is found
- Moving that question to `answered/` and writing into the node's `node.md` decisions section when resolved
- Appending to `.plan/decisions.md`

Larger spec gaps go back to `project-spec`. The user does the switch.
