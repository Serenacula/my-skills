# Implementation Planning Mechanics

The mechanics of producing the impl plan from the spec.

## Inputs

- `.plan/root.md` and the full spec node tree
- `.plan/decisions.md` — the global decision log; reread to refresh on what's settled
- `.plan/status.md` — to see what's complete, what's deferred, what's still open

If meaningful `open` questions exist in the spec on nodes the user wants to build, flag this and recommend resolving them in `project-spec` first. Do not start an impl plan around an under-specified spec.

## Outputs

Files under `.plan/impl/`:
- `overview.md`
- `modules.md`
- `work_items/pending/*.md` (initial set)
- `status.md`

The `approved` marker is NOT created until the user explicitly approves the plan.

## Walking the spec

Walk the spec tree starting from root. For each node, ask yourself:

1. **What functionality does this node describe?** Pull it from the node's purpose, scope, decisions.
2. **What modules does this functionality belong in?** A node may map to one module, share a module with siblings, or split across modules. The mapping is your judgment call.
3. **What work items does this node generate?** A work item is a unit of building that produces something testable. Examples: "set up the SQLite schema for users and sessions", "implement the login API handler", "add the password reset email flow."
4. **What does each work item depend on?** Other work items? External setup? Spec decisions in other parts of the tree?

Some nodes won't generate work items — they're organizational (e.g., a `core` node that just groups other nodes). That's fine. Skip them.

`deferred` spec nodes get included in the impl plan with their work items marked `status: pending` plus a note that the resolving experiment must happen first. Do not skip them — they need to be visible.

## Defining work items well

Good work items are:
- **Self-contained.** Buildable without halfway-finished other work items.
- **Testable.** Has a concrete way to verify success.
- **Right-sized.** Roughly half a day to a few days of focused work. Bigger means split it; much smaller means combine.
- **Tied to spec.** Has clear `implements: [...]` references. If you can't say which spec node it implements, the spec has a gap.
- **One instance per analogous item.** If a spec node describes N similar-but-independent things (parsers for N different websites, integrations for N third-party services, adapters for N data formats), create one work item per instance — even though they're the same shape of work. Each has independent bugs, independent external behavior, and independent verification. Bundling means a problem with instance 4 blocks the verified-working instances 1–3 from being marked complete. "All parsers done" can be a milestone or parent note; each parser is a work item.

Bad work items:
- **"Build the auth system."** Too big. Split into login, registration, password reset, session management, etc.
- **"Add error handling."** Too vague and crosscutting. Either fold error handling into the work items it belongs to, or define what specifically the error handling work item produces.
- **"Polish the UI."** Not testable. Define what specific changes constitute "polish."
- **No `implements` reference.** Means it's coming from somewhere other than the spec, which is a problem.

## Sketching the test strategy

Every work item has a test strategy sketch. **This is a sketch, not a full plan** — the next stage (`project-tests`) will expand it into specific cases, edge conditions, and acceptance criteria. Your job here is to capture the *shape* of how the work item will be verified, in one or two lines.

Good sketches:

- "Unit tests on the validation logic; integration test against the live Stripe sandbox to confirm webhook handling."
- "Manual smoke test: run the dev server, log in with the test credentials, confirm session cookie is set."
- "Property-based tests on the parser using a fuzz corpus; integration test against a real Tapas chapter URL."

Don't enumerate every case here. Don't list every error condition. Don't prescribe specific test names. That's `project-tests`'s job, and doing it now both wastes effort (you'll re-derive it with more context in Stage 3) and constrains the test planner unnecessarily.

The sketch is required, not optional. If you can't sketch how a work item will be verified, the work item itself is probably under-defined — split or reshape it until the sketch is obvious.

## Module decomposition

The module layout is the coarse architecture: what components exist, what's in each one, what depends on what. It's not the file structure (files come later, during build).

Modules tend to fall out of spec node groupings, but not always 1:1. Common patterns:

- **One spec node = one module.** Most common. Direct mapping when the spec node is a substantial functional area.
- **Multiple spec nodes folded into one module.** When several small nodes share concerns and would feel artificial as separate modules.
- **One spec node split into multiple modules.** When a node is large and naturally splits along technical lines (e.g., a "checkout" spec node might split into checkout-API, checkout-UI, checkout-payment-integration modules).
- **Cross-cutting modules.** Some modules don't map cleanly to any single spec node — they support many. Logging, config, shared types. That's fine; just be honest that they're cross-cutting.

Capture the dependencies between modules. This becomes the constraint structure for build ordering.

## Presenting the plan to the user

When the impl plan is in initial shape, present it for approval. The user's role here is to **sanity-check, not co-author.** They're confirming that the plan correctly translates their spec into something buildable, and that you haven't accidentally crossed into product-design territory in places they should have been consulted.

The presentation should let the user:

- See the module layout at a glance.
- See the work item list, grouped by module.
- See the dependency structure (which work items unblock others).
- See test strategies summarized.
- See open concerns you've flagged.

Expect minimal back-and-forth at this stage. Common legitimate feedback:
- "You missed a work item for spec node Y."
- "This work item is implementing something I didn't actually want — recheck the spec."
- "You made a product-level decision here that I should have been asked about." (This is the signal you crossed the line — bounce that decision back to `project-spec` properly.)

Feedback that should be rare or absent:
- Detailed module restructuring (your call, not theirs).
- Test strategy tweaks (your call).
- Build order changes (your call, unless they have a strong preference).

If the user starts heavily redesigning the impl plan, that's a sign either (a) the impl plan has serious issues — listen and revise, or (b) the user is reaching into territory that's yours — gently note that and offer to make the call yourself unless they have a specific reason.

Iterate only as needed. When the user approves, create the `approved` marker file in `.plan/impl/` and update `status.md` accordingly.

Do not pre-approve. Do not assume "looks fine" means approval. Wait for explicit go-ahead.

## What's yours to decide vs what's the user's

The impl plan is the model's territory. The spec is the user's. This stage is about translating the user's design into a buildable structure — that translation is implementation work, not design work, and should not be bouncing decisions back to the user.

**Decide silently** (make the call, record it, move on):
- Module boundaries and how spec nodes map to modules
- Work item granularity and splitting
- Dependency graph between work items
- Build order
- Test strategy *shape* — unit vs integration vs manual smoke, the high-level approach (`project-tests` will pick the specific cases)
- Library and framework choices that aren't called out in the spec, when there's an obvious conventional choice for the project's context
- Internal data structures, algorithms, error-handling patterns
- File and directory structure within modules
- Naming conventions
- Whether something needs scaffolding/setup as its own work item vs folded into another

**Bounce to the user** (this is a spec issue, not an impl issue):
- A user-visible behavior the spec doesn't specify. Login lockouts: temporary or permanent? Spec didn't say. Bounce.
- A choice between approaches with meaningfully different *user-facing* implications. SQLite vs Postgres affects ops; the user might care. Bounce.
- A feature area the spec implies but doesn't actually cover. Spec mentions "user accounts" but never says whether email verification is required. Bounce.
- Anything where you'd be guessing what the user wants in their product, vs deciding how to build what they asked for.

When in doubt, look at the line: *would the user-facing product be different depending on this answer?* If yes, bounce. If no — if it's purely about how the code is organized to deliver the same product — decide silently.

For bouncing during impl planning, the same triage in `spec-gaps.md` applies. Spec gaps surfaced at this stage are usually large gaps (decisions about product behavior almost always cross spec nodes), so the typical recommendation is back to `project-spec`.

## Common anti-patterns

- **Bouncing implementation decisions to the user.** "Should we use a factory pattern or dependency injection?" — the user doesn't care. Decide. The user is here to decide what the product does, not how it's built.
- **Re-deriving spec decisions.** Inverse of the above. If a spec decision exists, treat it as input. Don't re-litigate.
- **Over-detailing.** Don't sketch function signatures. Don't write file paths. Don't enumerate every error case. The impl plan is structure, not code.
- **Under-detailing.** "We'll figure out the modules during build" defeats the purpose. The plan exists so the build is coherent.
- **Optimistic dependency graphs.** If you're not sure something is independent, assume it depends. Wrong-way dependencies cause halts mid-build.
- **Writing a full test plan in the work item.** Sketch the strategy in one or two lines; `project-tests` builds the comprehensive plan. Doing it here both wastes effort and constrains Stage 3 unnecessarily.
- **Bundling analogous-but-independent items.** "Build parsers for 6 sites" as a single work item. Each site is independent — its selectors, its API, its authentication, its quirks. A single work item for all of them means: (a) it can't be marked complete until all 6 work, (b) a reality gap on site 4 blocks sites 1–3 from closing, (c) the build history is useless for understanding what was done when. If the spec groups them, that's fine — create one work item per instance anyway, noting they all implement the same spec node.
