# File Formats

The implementation plan lives under `.plan/impl/`, alongside the spec produced by `project-spec`. Subsequent stages (`project-tests`, `project-build`) write to sibling directories (`.plan/tests/`, `.plan/impl/work_items/in_progress/` etc.) — those formats are documented in their respective skills. This file documents what `project-plan` itself creates and writes.

## Directory layout (planning-time)

```
.plan/                       # spec lives at this level (from project-spec)
  ...                        # spec artifacts
  impl/
    overview.md              # high-level impl plan summary
    modules.md               # module layout: components, responsibilities, dep graph
    status.md                # planning status, regenerated as needed
    approved                 # empty marker file written when user approves the impl plan
    work_items/
      pending/               # all work items live here at planning time
        <work-item-id>.md    # one file per work item
```

The `approved` marker is the gate from this stage to the next. While absent, the impl plan is still in progress and `project-plan` is the active stage. Once written, the impl plan is locked in and the next stage (`project-tests`) is unblocked. Deleting the marker intentionally (e.g., for a major impl plan revision) drops back to this stage.

When `project-build` runs later, it will add `work_items/in_progress/`, `work_items/complete/`, `abandoned/`, and `build_log.md` under `impl/` — those are not `project-plan`'s concern.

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

## Work item file (planning-time template)

Path at planning time: `impl/work_items/pending/<work-item-id>.md`

Work item id format: `<NNNN>-<slug>`, e.g. `0007-auth-login-handler`.

```markdown
---
id: <work-item-id>
status: pending
module: <module-id>
implements: [<spec-node-id>, ...]
depends_on: [<work-item-id>, ...]
created: <ISO date>
---

# <Work item title>

## What this builds

<One paragraph: what functionality this work item produces. Concrete, not vague. References spec decisions.>

## Test strategy sketch

<One or two lines describing the intended verification approach. The next stage (project-tests) will expand this into a comprehensive test plan with specific cases. Examples of a good sketch:
- "Unit tests covering the validation cases; integration test against the live X API."
- "Manual smoke test of the upload flow; assert the file appears in storage."
- "Property-based tests for the parser on a fuzz corpus."
Don't enumerate cases here — that's Stage 3's job. Just describe the shape.>

## Notes

<Anything else: tricky aspects, non-obvious dependencies, things to watch for.>
```

`project-build` will append additional sections to this file during the build (halt log, completion notes, findings) and will move the file between `pending/`, `in_progress/`, and `complete/` directories as state changes. Those additions are documented in `project-build`.

## `status.md` (planning-time)

Regenerated, not append-only. A snapshot of where impl planning stands.

```markdown
# Impl Plan Status

_Last updated: <ISO date>_
_Stage:_ project-plan (impl planning) | approved → next stage is project-tests

## Modules

<Per-module: how many work items, how many have all dependencies pending vs. ready.>

## Work items

<Count and brief list of all pending work items, grouped by module. Note items with no dependencies (will be early build candidates) and items with the most dependents (high-impact to plan well).>

## Open concerns

<Anything you want the user to confirm or push back on before approval.>

## Spec issues blocking planning

<If any work items can't be planned because of unresolved spec questions, list them here with the spec node and question id that needs to be resolved. The user may need to re-invoke project-spec.>
```

## Composition with project-spec's files

When `project-plan` encounters a spec gap that gets resolved inline (lightweight handling per `spec-gaps.md`), it writes to the spec directories using `project-spec`'s formats — same question file template, same `decisions.md` entry format. The two skills share a single source of truth for spec state.

`project-plan` never edits spec files for any other reason. Its writes to spec directories are confined to:
- Adding a question to `nodes/<node-id>/questions/open/` when a gap is found
- Moving that question to `answered/` and writing into the node's `node.md` decisions section when resolved
- Appending to `decisions.md`

For large gaps, do not handle inline — recommend bouncing back to `project-spec`. See `spec-gaps.md`.
