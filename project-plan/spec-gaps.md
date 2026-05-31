# Spec Gaps During Planning

When impl planning hits a question the spec doesn't answer, you have to decide between three responses:

1. **Decide silently.** Most "gaps" aren't actually spec gaps — they're implementation decisions that the spec correctly didn't cover. Library choices, internal data structures, error-handling patterns, file layout, etc. The spec defines the product; the implementation defines how it gets built. If the question is about *how to build*, decide it yourself, note it briefly, move on.
2. **Handle inline as a spec gap.** Rare during planning. Only when the gap is genuinely about user-facing behavior, but small enough not to warrant returning to `project-spec`.
3. **Bounce to `project-spec`.** When the gap is about user-facing behavior and is non-trivial. Most gaps surfaced at planning time fall here.

The triage rules below are about distinguishing 2 from 3. Distinguishing 1 from 2/3 is the more important call: most of the time, the answer is "decide silently."

(The build stage has an additional category, "reality gaps" — assumption failures about external systems. Those don't apply here. They're documented in `project-build`.)

## First check: is this actually a spec gap?

Before triaging gap size, check: *would the user-facing product be different depending on this answer?*

- "Should I use bcrypt or argon2 for password hashing?" — user-facing product is the same either way. Not a spec gap. Decide.
- "Should the login lockout be permanent or time-limited?" — user-facing product differs. Spec gap. Triage further.
- "Should I put the auth code in `src/auth/` or `src/services/auth/`?" — not a spec gap. Decide.
- "Should users be able to delete their accounts?" — spec gap. Triage further.
- "What's the connection pool size?" — depends. Performance-tunable, no user-facing impact at sane defaults: not a gap, decide. If the spec implies high-concurrency requirements that demand specific tuning: maybe a gap.

When in doubt, lean toward "decide silently" for anything that's purely about code organization, library selection, or internal mechanics. Lean toward "spec gap" only when it touches what the user would *see* or *experience* in the product.

## Triage: large vs small spec gap

For things that *are* spec gaps, run through these checks. **A gap is "large" if any is true:**

1. **Multi-node:** the answer would change more than one spec node, or affects a node outside the area you're currently planning.
2. **Invalidates an existing decision:** the answer would contradict or supersede something already `answered` in the spec.
3. **Forks the plan:** the answer chooses between approaches with meaningfully different downstream work — e.g., "use library A vs library B" where B implies different other work items.
4. **Opens a new sub-area:** the answer would naturally spawn child spec nodes (a whole new feature area surfaces).
5. **User has previously bounced this kind of question:** if the user has shown they want `project-spec` to handle decisions of this shape, treat similar gaps as large by default.

If **none** of the above are true, the gap is small. Handle inline.

If **any** is true, the gap is large. Recommend bouncing to `project-spec`.

In practice, most spec gaps surfaced during impl planning are large — by the time you're decomposing into work items, decisions about product behavior usually cross multiple spec nodes.

## Handling a small gap inline

This skill is allowed to do `project-spec`-style work for small gaps, but must use the spec file formats so the spec stays consistent.

Steps:

1. **Pause impl planning** for this branch of the spec tree. Other planning work can continue if it doesn't depend on the gap.
2. **Identify the spec node.** Which node would normally own this decision? Usually the node a related work item `implements`. If unclear, ask the user.
3. **Create a question file** in the spec's directory: `.plan/nodes/<node-id>/questions/open/<NNNN>-<slug>.md`. Use the spec question file format (see `project-spec`'s `file-formats.md`). Frontmatter, context, options if any.
4. **Ask the user.** One question, with context. Conversational style mirrors `project-spec`'s `conversation-style.md` if you need a refresher.
5. **Receive the answer.** Move the question file to `answered/`, fill in answer and rationale.
6. **Update the spec node's `node.md`** decisions section.
7. **Append to `.plan/decisions.md`** with the standard entry format.
8. **Resume impl planning** with the resolved decision in hand.

The gap is now documented in the same place every other spec decision lives. Future sessions will find it consistently.

## Handling a large gap

For large gaps, do not handle inline. Instead:

1. **Pause impl planning.** Note the gap in `status.md` under "Spec issues blocking planning" with a one-line description and the affected spec node(s).
2. **Tell the user clearly:**
   > "I've hit a gap in the spec that's bigger than I want to handle from this stage. It [describe why — affects multiple nodes / contradicts existing decision / opens new area]. I'd recommend going back to `project-spec` for this."
3. **Wait for direction.** Options the user might pick:
   - **Switch to `project-spec`.** The user explicitly invokes `project-spec` on the affected node(s). The spec gets updated, the user comes back to `project-plan`.
   - **Push through inline anyway.** User says "no, just decide inline." Fine — fall back to the small-gap procedure but note in the question file that the user authorized inline handling despite the gap being large. (This way it's still recorded, but the trail of why is preserved.)
   - **Defer the affected work items.** User says "let's plan around this for now." Mark the affected work items as blocked on the spec gap, plan the rest of the impl, and surface the blocker prominently when presenting the plan for approval.

This skill cannot directly invoke `project-spec` — skill-to-skill invocation isn't a clean mechanism in Claude Code. The user does the switch. Your job is to make the recommendation clearly and surface the relevant context.

## What to include in the recommendation

When recommending `project-spec`, give the user:

- **Which node(s)** are affected.
- **What the gap is** in one or two sentences.
- **Why it's large** — which triage check(s) triggered.
- **What the impl plan needs** to know once the gap is resolved (so `project-spec` can resolve efficiently).

## After resolution

When the user has resolved the gap (whether inline or via `project-spec`) and returns to `project-plan`:

1. Read the updated spec — there may be new decisions, new nodes, dropped subtrees.
2. Check the in-progress impl plan against the updated spec. The resolution may have:
   - Required new work items.
   - Invalidated existing pending work items.
   - Changed dependencies between work items.
3. If the impl plan needs revision, do that before continuing — don't leave inconsistencies for `project-build` to discover later.
4. Continue building out the impl plan from where you paused.

The check is your call. Don't skip it on the assumption that "the gap was small, the plan is fine" — confirm.
