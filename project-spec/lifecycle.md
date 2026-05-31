# Lifecycle

Status transitions for questions and nodes, and what each transition implies.

## Question lifecycle

```
            ┌──────────┐
created →  │   open   │  ─────────────┐
            └────┬─────┘               │
                 │                     │
       answer ───┤                     │ no longer relevant
                 │                     │
                 ▼                     ▼
            ┌──────────┐         ┌──────────┐
            │ answered │         │ dropped  │
            └──────────┘         └──────────┘
                 │
       can't decide yet
                 │
                 ▼
            ┌──────────┐
            │ deferred │
            └──────────┘
                 │
       experiment / impl resolves it
                 │
                 ▼
              answered
              (or dropped)
```

### Transitions

- **open → answered**: user gave a usable answer. Move file to `answered/`. Update node `node.md` decisions section. Append to `decisions.md` if the answer constitutes a real decision (most do; trivial confirmations may not).
- **open → deferred**: the question genuinely can't be resolved without trying something first. Move to `deferred/`. Fill in "Drop / defer reason" with the specific experiment or implementation step that would resolve it. The deferred question does NOT block gating — implementation can proceed past deferred questions.
- **open → dropped**: the question is no longer relevant. This usually happens because another decision invalidated it. Move to `dropped/`. Fill in "Drop / defer reason" with which decision invalidated it (cite the question/decision id). The question's content is preserved so a future "let's revisit X" can recover it.
- **deferred → answered**: experiment ran, answer is now known. Same as open → answered.
- **deferred → dropped**: the question is no longer relevant either. Same drop rules.
- **answered → dropped**: rare but possible. The user changed direction and the previous answer is no longer the operative decision. Move to `dropped/`. The decision in `node.md` and `decisions.md` should also be marked superseded with a pointer to the new decision (do not delete the old entry).
- **dropped → open**: user explicitly resurrects it ("let's actually consider Postgres again"). Move back to `open/`. Note the resurrection in the question's body.

### Gating semantics

- Only `open` questions block gating.
- `deferred` does NOT block — the user has accepted that this can't be resolved yet.
- `dropped` does NOT block.
- `answered` does NOT block (obviously).

## Node lifecycle

```
            ┌──────────┐
created →  │ planning │
            └────┬─────┘
                 │
       all questions resolved or deferred,
       all children complete or atomic,
       no unexpanded scope
                 │
                 ▼
            ┌──────────┐
            │ complete │
            └────┬─────┘
                 │
       new question raised in this node
                 │
                 ▼
              planning  (loop back)
```

A node can also enter `dropped`:

```
       any state → dropped
       (subtree no longer relevant; cascade to descendants)
```

### Transitions

- **planning → complete**: all of the node's `open` questions are resolved or deferred; all children are `complete` or marked `atomic`; the node has no unexpanded scope. Update `status: complete` in frontmatter, regenerate `status.md`.
- **complete → planning**: a new open question gets attached to this node (e.g., implementation surfaced an unresolved decision). Drop back to planning, resolve it, return to complete.
- **\* → dropped**: the node is no longer part of the project. Cascade: all descendant nodes also become dropped, all their open questions become dropped. Update `decisions.md` with a single entry noting the subtree drop and reason. Preserve all content.
- **dropped → planning**: user resurrects the subtree. Walk the descendants, restore them to their pre-drop status. Note the resurrection.

## Cascade rules

When dropping a node:
- All descendant nodes → `dropped` (recursively).
- All `open` and `deferred` questions in dropped nodes → `dropped`.
- `answered` questions in dropped nodes stay `answered` but their decisions in `decisions.md` get a "superseded by subtree drop" annotation.
- Dependencies (`depends_on`) pointing into the dropped subtree should be reviewed: if a still-live node depends on a dropped node, that's a problem — flag it to the user before completing the drop.

When resurrecting a node:
- Do NOT auto-restore descendants to their old states. Walk through them with the user and confirm which parts of the subtree are coming back.

## When in doubt

- Prefer `deferred` over `dropped` if there's any chance the question will matter later. Dropping is for "we chose path A over path B, and B-specific questions are now irrelevant."
- Prefer asking the user before mass-dropping a large subtree. Mass-drops in service of a single answer are fine; mass-drops because you're guessing at the user's intent are not.
- A `deferred` question should always have a concrete trigger: "resolve after we benchmark X" or "decide once the prototype exists." If you can't name the trigger, it's probably still `open` and just needs to wait its turn.
