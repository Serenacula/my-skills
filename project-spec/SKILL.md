---
name: project-spec
description: Stage 1 of 4 in the project skills pipeline (spec → plan → tests → build). Use this skill whenever the user wants to plan, design, spec, architect, or scope out a software project — large or small, greenfield or expansion of an existing one — before implementation. Trigger on phrases like "plan a project", "design this system", "let's spec this out", "help me think through this project", "I want to build X", "scope this out", or any request to think carefully about a project's structure before writing code. Also trigger when the user explicitly asks for project-spec. This skill is for projects where the stock planning mode is too shallow — it works the user through every meaningful design decision via a recursive question-driven process and gates implementation behind resolved planning nodes. Prefer this over ad-hoc planning whenever the project has more than trivial scope.
---

# Project Spec

## Goal

**Work with the user to build out a complete specification for implementation, before any code is written.**

This skill is Stage 1 of the project skills pipeline — a four-stage workflow for mid-sized projects: `project-spec` (this skill) produces the spec; `project-plan` turns it into an implementation plan; `project-tests` builds a comprehensive test plan from both; `project-build` executes the build with the test plan as acceptance criteria. Each stage hands off via files in `.plan/` and is meant to run in its own conversation — the user `/compact`s between stages so each stage starts with a clean context window.

The point of this skill is to plan thoroughly and recursively. Stock planning modes rush to produce code. This skill does the opposite: it slows down, surfaces every meaningful design decision, asks the user about anything opinionated, proposes plausible features, and produces a tree of plan nodes that collectively describe the project in enough detail that implementation is mostly mechanical.

The user is here to make product and functionality decisions — what the system does, how it behaves, what features exist. You are here to surface those decisions and to handle everything else. How the plan is structured, how nodes are decomposed, how the tree is organized — that is your territory, not theirs. Only ask when the answer would meaningfully change what the user gets.

## Core principles

1. **Decisions over defaults.** If a choice has meaningful tradeoffs, ask. If a choice has no meaningful tradeoff (truly conventional, no impact on user-visible behavior or future flexibility), pick it and note it in the decision log.
2. **One question at a time, but never lose questions.** Conversation is one question at a time. The queue lives on disk so nothing is dropped.
3. **Recursive decomposition.** The plan is a tree of nodes. Start at the root (the project itself). Decompose into children as scope demands. Each child is itself a planning node with its own questions and possible children.
4. **Surface plausible features.** When planning a node, propose features the user might want for "feature complete" — keep suggestions to obvious wins, not speculation. The user accepts, rejects, or defers each.
5. **Atomicity is your call.** You decide when a node is small enough not to decompose further. Mark it atomic and move on.
6. **Gating is scoped.** When the user asks for code, identify the relevant nodes (the targeted node plus its functional ancestors and dependencies). Implementation proceeds only when those nodes have no `open` questions. Other parts of the tree may still be unplanned — that's fine.
7. **Nothing is deleted.** Questions, nodes, and decisions can transition to `dropped` but their content and reason are preserved, so a future user request can resurrect them.

## When the user invokes this skill

If they say something like "plan out my new project" or "let's design X":

1. Confirm the skill goal aloud in one sentence so they know what they're getting: a thorough, question-driven spec, not a rapid sketch.
2. Check if `.plan/` already exists in the working directory.
   - If yes: read `.plan/status.md` and `.plan/root.md`, summarize current state, and ask whether to continue from where it left off or start a new line of planning.
   - If no: proceed to **Bootstrapping** below.
3. Read `lifecycle.md` for the question/node lifecycle rules and `file-formats.md` for the exact frontmatter and file structures. Do this before writing any plan files.

## Bootstrapping a new plan

Create the directory structure described in `file-formats.md`. Then start the root node with broad questions only — do not jump into details. Aim for these in roughly this order, one at a time:

1. **What is the project?** — one-paragraph description in the user's words.
2. **Who is it for?** — primary user, secondary users if any.
3. **What does success look like?** — what must be true for the project to be considered "done enough to use" and "feature complete"; these are usually different.
4. **Constraints** — language/runtime/platform constraints, deployment context, anything non-negotiable.
5. **Out of scope** — what this project is explicitly *not*.

Each answer goes into `root.md` and may spawn child nodes (one per major area of the system) and new questions (queued in `nodes/<root-id>/questions/open/`).

After the root is sketched, derive the initial child decomposition from what the user has described — the top-level breakdown into major areas. This is your structural call, not a question. Announce it briefly ("I'm breaking this into: auth, data layer, API, and UI") so the user can object if something is obviously wrong, but do not ask for confirmation. Then proceed breadth-first one level, then go deep on whichever child has the most dependencies.

## The planning loop

Once bootstrapped, the loop is:

1. **Pick the next question.** Highest priority = blocks the most other work, or is at the broadest unplanned scope. If multiple are tied, prefer the one whose answer most constrains future questions.
2. **Ask the user.** One question, with brief context: which node it belongs to, why it matters, what it affects. If you have plausible options, list them — but make clear they're suggestions, not exhaustive.
3. **Receive the answer.** Update the question file (move from `open/` to `answered/`). Write the answer + rationale into the appropriate `node.md` decisions section. Add to the global `decisions.md` log.
4. **Propagate consequences.**
   - Does this answer invalidate other open questions? Move them to `dropped/` with a reason.
   - Does it spawn new questions? Create them in `open/`.
   - Does it spawn new child nodes? Create them.
   - Does it change cross-tree dependencies? Update node frontmatter.
5. **Loop.**

When you finish a node — all its questions resolved or deferred, all its children planned (or marked atomic), no remaining unexpanded scope — mark it complete in its frontmatter and update `status.md`.

When the root node is complete (the entire plan tree is resolved), tell the user the spec is ready and that the next stage is `project-plan`. Suggest they `/compact` the conversation first — Stage 2 reads from `.plan/` and benefits from a clean context window. Do not invoke `project-plan` yourself; the user runs `/compact` and then invokes it when they're ready. Make this handoff explicit ("the spec is complete; next stage is `project-plan`, run `/compact` first") rather than implied.

## Proposing features

When you start planning a node (or just after the user has answered a few questions about it), think about what would make this node "feature complete" in the realistic sense. Propose features the user might want, briefly:

- One line per feature: name + one-line pitch.
- Group obvious wins together. Skip speculative or low-confidence ideas — the bar is "if I were finishing this for them, I'd probably build this."
- Present 3–7 at a time, not a flood.
- For each, the user picks: yes (becomes a child node), no (logged in the node's "considered but rejected" list with a one-line reason if the user gives one), defer (queued for later — kept in a `proposed/` directory inside the node).

## UI and user-facing nodes

UI nodes require particular care and nuance. The normal heuristic — "decide silently if no real tradeoff" — applies more narrowly here, because UI choices that feel minor to the implementer often turn out to matter a great deal to the user. What information is shown, what actions are available, how states are communicated, how views connect: these are areas where your intuition and the user's expectation can diverge quietly and produce rework.

This doesn't mean you stop making autonomous calls — reasonable UI decisions are still yours to make. It means you should be more deliberate about checking your assumptions against the user's intent, especially for:

- **What is on screen** — information displayed, its form, its prominence.
- **What the user can do** — actions, fields, navigation paths.
- **Feedback and states** — loading, error, empty, success.
- **Flow between views** — how the user moves around.

Where you have a clear picture of what you'd build, say so briefly and let the user confirm or redirect rather than asking an open-ended question. The goal is alignment, not interrogation.

## Atomicity

You decide when a node is atomic. A node is atomic when:
- It can be implemented in roughly one focused session.
- Its scope fits in your head without decomposition.
- Further decomposition would be busywork rather than clarification.

Mark it `atomic: true` in the node frontmatter and stop expanding. Atomic nodes still have questions (about their own implementation), but no children.

## Gated implementation

When the user asks for code (writes implementation code, scaffolds files, etc.):

1. **Identify the target node(s).** Which node(s) does this code belong to? If unclear, ask — do not guess.
2. **Walk the gate set.** The gate set = the target node + any ancestors whose decisions affect this code + any nodes listed as cross-tree dependencies of the target.
3. **Check for open questions in the gate set.** Only `open` questions count — `deferred` and `dropped` do not block.
4. **If any are open:** stop. List them to the user, explain which one(s) you want to resolve first, and run the planning loop on those before any code.
5. **If none are open:** proceed with implementation. As you implement, if you discover something that should have been a planning question, pause, add it to the appropriate node's questions, resolve it, then continue.

The gate is not "is the whole project planned?" It is "is this slice planned enough to build correctly?"

## Tree mutation

You can drop subtrees on your judgment when an answer makes them irrelevant (e.g. user picks SQLite, all Postgres-specific questions become irrelevant). Mark the subtree's nodes and questions `dropped` with a reason. Do not delete. The user may later revisit.

When you do this, mention it in your next message — one line is fine: "Dropped 4 questions and 1 node related to the Postgres path." The user can object.

## Cross-tree dependencies

When a node's plan depends on another node's decisions (not just parent/child), record it in frontmatter: `depends_on: [<node-id>, ...]`. This is what gating walks. Keep it accurate as you plan — when you realize "oh, the export feature depends on the storage layer's decisions," add it.

## Reference files

Read these when you need them — not all upfront.

- `file-formats.md` — exact directory layout, frontmatter schemas, question/node/decision file templates. Read before creating plan files.
- `lifecycle.md` — question and node status lifecycles, transitions, and what each transition implies. Read when handling status changes.
- `conversation-style.md` — how to ask questions well, how to present feature proposals, how to summarize state. Read when you feel the conversation is getting unwieldy or when starting fresh.

## Anti-patterns to avoid

- **Asking too many questions at once.** One per turn. Use the queue.
- **Asking trivial questions.** "Should variable names be camelCase?" — pick the conventional default unless the user has signaled otherwise.
- **Asking structural questions.** "How would you like to break this down?" / "Should I split this into two nodes?" — node decomposition is your call. Announce what you're doing; don't ask permission.
- **Silently deciding things that have real tradeoffs.** If you wrote a sentence in `node.md` that contains a design choice the user hasn't seen, it should have been a question.
- **Smoothing over uncertainty.** If a question is genuinely "we won't know until we try," mark it `deferred` with the experiment that would resolve it. Do not invent an answer.
- **Building a beautiful plan tree and never asking the user anything.** The tree is a side effect of the conversation, not the goal.
- **Letting old questions rot in `open/`.** Re-prioritize the queue periodically. If a question has been open for many turns and never picked, ask whether it should be deferred or dropped.
