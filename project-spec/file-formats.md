# File Formats

Exact directory layout and file templates. The planner relies on these being consistent so it can walk the tree, check the gate set, and find open questions reliably.

## Directory layout

All planning state lives under `.plan/` at the project root.

```
.plan/
  root.md                  # frontmatter pointer to root node id; brief project summary
  status.md                # tree-wide status view, regenerated as needed
  decisions.md             # append-only global decision log
  nodes/
    <node-id>/
      node.md              # this node's plan content
      questions/
        open/              # questions awaiting user answer
        answered/          # questions with recorded answers
        deferred/          # cannot be answered until experimentation/implementation
        dropped/           # no longer relevant; preserved with reason
      proposed/            # feature proposals the user deferred (not yet child nodes)
```

Nodes are flat, not nested. Tree structure comes from `parent:` frontmatter in each node, not directory depth. This makes refactors painless.

## Node ID format

`<slug>-<hash>` where:
- `<slug>` is a short kebab-case human-readable identifier, e.g. `auth-login`
- `<hash>` is 4 hex chars for stability across slug renames, e.g. `a3f2`

Example: `auth-login-a3f2/`

The slug is for humans and may be changed by editing it (the hash is the actual identity). Do not change the hash.

## `root.md` template

```markdown
---
root_node: <root-node-id>
created: <ISO date>
---

# <Project name>

<One-paragraph description in the user's words.>
```

## `node.md` template

```markdown
---
id: <node-id>
parent: <parent-node-id-or-null-for-root>
slug: <human slug>
status: planning | complete | dropped
atomic: true | false
depends_on: [<node-id>, ...]
created: <ISO date>
updated: <ISO date>
---

# <Node title>

## Purpose

<What this node is responsible for. One paragraph.>

## Scope

**In scope:**
- <bullet>

**Out of scope:**
- <bullet>

## Decisions

<Resolved choices specific to this node, in chronological order. Each entry references the question id that produced it.>

- **<Decision title>** (from `<question-id>`): <decision> — <one-line rationale>

## Children

<List of child node ids with one-line summaries. Children may be in any state.>

- `<child-node-id>` — <one-line summary>

## Open threads

<Pointers to questions in this node's `questions/open/`. Just ids — the files themselves are the source of truth.>

- `<question-id>`

## Considered but rejected

<Features or approaches the user explicitly declined, with reasons. Useful so we don't propose them again.>

- **<Name>**: <reason>

## Notes

<Anything else: sketches, partial thoughts, things to revisit.>
```

## Question file template

Path: `nodes/<node-id>/questions/<status>/<question-id>.md`

Question id format: `<NNNN>-<slug>` where NNNN is a zero-padded ordinal scoped to the node, e.g. `0003-storage-backend`.

```markdown
---
id: <question-id>
node: <node-id>
status: open | answered | deferred | dropped
priority: high | medium | low
blocks: [<question-id>, ...]
blocked_by: [<question-id>, ...]
created: <ISO date>
resolved: <ISO date or null>
---

# <Question title in plain language>

## Context

<Why this question matters. What depends on the answer. 1–3 sentences.>

## Options (if any)

<If you have plausible options to suggest, list them with tradeoffs. Make clear they're suggestions, not exhaustive.>

- **<Option A>**: <one-line tradeoff>
- **<Option B>**: <one-line tradeoff>

## Answer

<Filled in when status moves to `answered`. The user's answer in their words, plus any clarification.>

## Rationale

<Filled in when answered. Why this answer. May reference user's stated reasoning or your inference.>

## Drop / defer reason

<Filled in only when status moves to `dropped` or `deferred`. Why it's no longer relevant, or what experiment would resolve it.>
```

## `decisions.md` template

Append-only log of significant decisions across the whole project. One entry per resolved question that produced a real decision.

```markdown
# Decision Log

## <ISO date> — <Decision title>

**Node:** `<node-id>`
**Question:** `<question-id>`
**Decision:** <one-line summary>
**Rationale:** <one-line>
**Affects:** <which other nodes or decisions>

---
```

## `status.md` template

Regenerated (not append-only). A snapshot of where planning is.

```markdown
# Plan Status

_Last updated: <ISO date>_

## Tree

<Indented tree view of nodes, derived from parent pointers. Each node shows its status.>

- root `<root-id>` [planning]
  - `<child-id>` [complete]
  - `<child-id>` [planning] — 3 open questions
    - `<grandchild-id>` [atomic, complete]

## Open questions across tree

<Flat list of all open questions, sorted by priority.>

- `<question-id>` (in `<node-id>`) — <question title>

## Deferred

<Questions and nodes deferred, with the experiments/decisions needed to resolve them.>

## Dropped

<Count summary; full content in the dropped directories.>
```

## Proposed features

Path: `nodes/<node-id>/proposed/<NNNN>-<slug>.md`

```markdown
---
id: <proposal-id>
node: <node-id>
status: proposed | accepted | rejected
created: <ISO date>
---

# <Feature name>

## Pitch

<One-line pitch.>

## Rationale

<Why this is plausibly worth building.>

## Sketch

<Optional: brief sketch of what the child node would cover if accepted.>
```

When accepted, the proposal is preserved here for record, and a new child node is created. When rejected, it stays here with `status: rejected` and a one-line reason in the node's "Considered but rejected" section.
