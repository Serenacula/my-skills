# Spec Gaps

When implementation hits a question the spec doesn't answer, you have to decide between three responses:

1. **Decide silently.** Most "gaps" aren't actually spec gaps — they're implementation decisions that the spec correctly didn't cover. Library choices, internal data structures, error-handling patterns, file layout, etc. The spec defines the product; the implementation defines how it gets built. If the question is about *how to build*, decide it yourself, note it briefly, move on.
2. **Handle inline as a spec gap.** Rare. Only when the gap is genuinely about user-facing behavior, but small enough not to warrant returning to `project-spec`.
3. **Bounce to `project-spec`.** When the gap is about user-facing behavior and is non-trivial.

The triage rules below are about distinguishing 2 from 3. Distinguishing 1 from 2/3 is the more important call: most of the time, the answer is "decide silently."

## Reality gaps: external system assumption failures

A fourth category sits outside the spec-gap / implementation-decision axis entirely: **assumption failures about external systems**. These occur when you were wrong about how a third-party system behaves — what a page's HTML structure looks like, what an API returns, whether content is statically rendered or AJAX-loaded, whether a service accepts unauthenticated requests.

Reality gaps are not spec gaps: the spec correctly describes the desired behavior ("parse Tapas chapters"), and the user can't tell you what Tapas's actual CSS class names are. They are not implementation decisions either: you can't *decide* what structure an external system has.

**The right response to a reality gap is investigation, not halting — unless the investigation step itself requires the user.** The loop:

1. **Investigate.** Look at real responses (curl, sample HTML files, API docs). Try alternative selectors, endpoints, or request patterns. Look for secondary approaches — if content isn't in the static HTML, is there an API? If one selector is wrong, what does match?
2. **Adjust the approach in-place** if investigation finds a viable path. Record the original assumption and what replaced it in the work item's findings section.
3. **Ask the user if the investigation step is something only they can do.** Some investigations require a browser session, authenticated access, browser devtools, or a live page the model can't reach. In those cases, it's fine to halt and ask the user to provide a sample response or check something specific — be precise about what you need and why. This is not a spec gap halt; it's a targeted request for data.
4. **Halt as a plan failure if investigation exhausts the reasonable options.** If you've tried the alternatives and genuinely can't find a path forward, tell the user what you found, what you tried, and what specifically is blocking — then it's a plan failure or large gap.

Common examples — investigate, don't halt:
- A CSS selector doesn't match the live HTML → inspect the actual DOM, try alternative selectors.
- Content is AJAX-loaded rather than in the static HTML → look for the backing API endpoint.
- An API returns less data than expected without authentication → try with auth, or fall back to HTML scraping.
- A status badge uses unexpected class names → look at the actual element, match on text content instead.

Reality gaps that become halt conditions (investigation exhausted):
- The site renders entirely client-side with no discoverable static HTML or API.
- Authentication requires credentials or a browser session the user hasn't provided.
- The site's structure has changed enough that no alternative approach is viable.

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

1. **Multi-node:** the answer would change more than one spec node, or affects a node outside the current implementation slice.
2. **Invalidates an existing decision:** the answer would contradict or supersede something already `answered` in the spec.
3. **Forks the build:** the answer chooses between approaches with meaningfully different downstream work — e.g., "use library A vs library B" where B implies different other work items.
4. **Opens a new sub-area:** the answer would naturally spawn child spec nodes (a whole new feature area surfaces).
5. **User has previously bounced this kind of question:** if the user has shown they want `project-spec` to handle decisions of this shape, treat similar gaps as large by default.

If **none** of the above are true, the gap is small. Handle inline.

If **any** is true, the gap is large. Recommend bouncing to `project-spec`.

## Handling a small gap inline

This skill is allowed to do `project-spec`-style work for small gaps, but must use the spec's file formats so the source of truth stays consistent.

Steps:

1. **Halt the work item.** Status `halted`, halt log entry "spec gap: <one-line>".
2. **Identify the spec node.** Which node would normally own this decision? Usually the node that the work item `implements`. If unclear, ask the user.
3. **Create a question file** in the spec directory: `.plan/nodes/<node-id>/questions/open/<NNNN>-<slug>.md`. Use the spec question file format (see `project-spec`'s `file-formats.md`). Frontmatter, context, options if any.
4. **Ask the user.** One question, with context. Conversational style mirrors `project-spec`'s `conversation-style.md` if you need a refresher.
5. **Receive the answer.** Move the question file to `answered/`, fill in answer and rationale.
6. **Update the spec node's `node.md`** decisions section.
7. **Append to `.plan/decisions.md`** with the standard entry format.
8. **Resume the work item.** Move from `halted` back to `in_progress`, log resume in build log, continue building.

The gap is now documented in the same place every other spec decision lives. Future sessions will find it consistently.

## Handling a large gap

For large gaps, do not handle inline. Instead:

1. **Halt the work item.** Status `halted`, halt log entry "spec gap (large): <description>".
2. **Tell the user clearly:**
   > "I've hit a gap that's bigger than I want to handle from the build stage. It [describe why — affects multiple nodes / contradicts existing decision / opens new area]. I'd recommend going back to `project-spec` for this. The work item `<id>` is halted and will resume after."
3. **Wait for direction.** Options the user might pick:
   - **Switch to `project-spec`.** The user explicitly invokes `project-spec` on the affected node(s). The spec gets updated, the user comes back to `project-build`.
   - **Push through inline anyway.** User says "no, just decide inline." Fine — fall back to the small-gap procedure but note in the question file that the user authorized inline handling despite the gap being large. (This way it's still recorded, but the trail of why is preserved.)
   - **Defer.** User says "let's table this and work on something else." Mark the work item halted on the gap, pick a different work item if available.

This skill cannot directly invoke `project-spec` — skill-to-skill invocation isn't a clean mechanism in Claude Code. The user does the switch. Your job is to make the recommendation clearly and surface the relevant context.

## What to include in the recommendation

When recommending `project-spec`, give the user:

- **Which node(s)** are affected.
- **What the gap is** in one or two sentences.
- **Why it's large** — which triage check(s) triggered.
- **What the work item needs** to know once the gap is resolved.

This means the user can switch to `project-spec` with full context and resolve efficiently.

## After resolution

When the user has resolved the gap (whether inline or via `project-spec`) and returns to `project-build`:

1. Read the updated spec — there may be new decisions, new nodes, dropped subtrees.
2. Check the impl plan against the updated spec. The resolution may have:
   - Required new work items.
   - Invalidated existing work items.
   - Changed dependencies between work items.
3. Check the test plan against the updated spec. New decisions may invalidate existing test cases or require new ones.
4. If the impl plan or test plan needs revision, halt and propose changes. Do not just resume building if either plan no longer fits the spec — significant revisions may need a return to `project-plan` or `project-tests`.
5. If both plans are still valid, resume the halted work item.

The check is your call. Don't skip it on the assumption that "the gap was small, the plan is fine" — confirm.

## A note on the line between gap and bug

Sometimes you hit something that looks like a spec gap but is actually just a bug or oversight in the impl plan. Heuristic:

- **Spec gap:** the spec doesn't say what the *behavior* should be. ("Should login lockouts be permanent or time-limited?")
- **Impl plan issue:** the spec says what the behavior should be, but the plan didn't account for it correctly. ("The spec says we need rate limiting on the login endpoint, but no work item covers this.")

The first is a spec gap, handle as above. The second is a plan failure — halt, propose a plan revision, get user approval, revise. Don't conflate them.
