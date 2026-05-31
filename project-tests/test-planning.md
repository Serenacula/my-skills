# Test Planning Mechanics

How to build a comprehensive test plan from the spec and the approved implementation plan.

## Starting point: read both inputs

Before writing any test plan files, read both planning artifacts in full. Skipping this is the most common way test plans go wrong.

**Read the spec first.** `.plan/root.md`, the full node tree under `.plan/nodes/`, and `.plan/decisions.md`. Read them in this order:

1. `root.md` for the project's purpose and shape.
2. `decisions.md` for the cross-cutting decisions that constrain behavior — these are the highest-yield material for finding what must be tested.
3. The spec node tree, walking from root downward.

The spec is the canonical source for what behavior must hold. The decision log especially is gold: anything with a numeric threshold, a timing requirement, or a specific failure behavior is almost always worth a test case.

**Then read the impl plan.** `.plan/impl/overview.md`, `.plan/impl/modules.md`, then every work item in `.plan/impl/work_items/pending/`. The impl plan tells you the structure you'll be testing — modules, work items, dependencies, the brief test-strategy sketch left by `project-plan` for each item.

You're now in a position the build stage isn't: you have the *whole* picture in view and time to plan deliberately. Use it.

## Building the overall strategy

Write `strategy.md` first. It sets the context for everything else, and writing it forces you to decide testing-philosophy questions up front rather than implicitly via dozens of work-item plans.

Think through:

### What's the testing priority for this project?

Different kinds of systems have different testing priorities. A CLI tool needs strong end-to-end coverage; a library needs deep unit tests; a web service needs integration tests against real dependencies; a parser needs property-based tests on a corpus. Match the priority to what production failure would actually look like.

### What tooling fits?

Pick the conventional standard for the project's language and runtime. Don't reinvent. If you're picking something non-conventional, explain briefly why.

### What infrastructure is needed?

This is the part most often under-specified. Itemize everything the builder will need to set up before any test can run:

- Test databases, ephemeral or persistent, with migration strategy
- Seed data and fixtures
- Mocks vs. live calls for external dependencies — decide per dependency, not globally
- Sandbox accounts (Stripe test mode, AWS test account, etc.)
- Environment variables, configuration files
- Containers, services, runtime dependencies

If the user has to do anything in a UI (create a sandbox account, generate API keys), call it out explicitly so they know to do it before the build starts.

### What are coverage expectations?

Some modules deserve thorough coverage; some deserve light coverage; some are thin glue and don't need their own tests at all. Be explicit about which is which, and why. Numerical coverage targets only if the project genuinely benefits from them — usually qualitative is enough.

## Walking the impl plan: per-work-item test plans

For each work item in `.plan/impl/work_items/pending/`, create a corresponding file in `tests/work_items/<work-item-id>.md`. The id must match exactly — that's how the builder finds the test plan.

The impl plan's "Test strategy sketch" for that work item is your starting point, not your endpoint. Expand it.

### Start with the spec, not the impl

Before writing test cases for a work item, look up the spec nodes it `implements`. Read those nodes' "Decisions" sections and any related questions. The work item exists to deliver specific behaviors from the spec — those behaviors are what to verify, not the implementation as such.

If you find yourself testing the implementation rather than the behavior ("does this function call this other function with these arguments"), step back. That kind of test is fragile and gives false confidence. Test what the system *does*.

### Happy path first

What does "works correctly" look like for this work item? Write the happy-path case explicitly: setup, action, expected outcome. This is the foundation; everything else is variations on it.

### Then boundaries

For every input parameter, every state, every numeric threshold mentioned in the spec: what's the boundary? What's the value just inside, just outside? What's the empty / null / missing case? What's the maximum, and the value just past it?

Boundaries are the highest-yield bug-finders. Even simple work items usually have several worth testing.

### Then error conditions

What can go wrong externally or with bad input? For each failure mode, what should happen? Spec decisions about error behavior are gold here — if the spec says "lockouts are time-limited, 15 minutes," that's a test (lock, wait less than 15, still locked; lock, wait more than 15, unlocked).

If the spec doesn't say what should happen on a failure, that's a spec gap — surface it, don't paper over it with an arbitrary expectation.

### Then the cases that fall between

Common blind spots:

- **Empty / null / missing inputs** — does the system handle missing data gracefully?
- **State transitions** — if the spec describes states (active/inactive, draft/published), what happens at each transition? What about invalid transitions?
- **Permission boundaries** — does an unauthorized actor get rejected at the right point with the right error?
- **Idempotency** — if an operation is supposed to be idempotent, run it twice; results should match.
- **Concurrent access** — if multiple users or processes can interact with the same resource, what happens?
- **Time-related** — timezones, DST transitions, expiry boundaries, leap years if relevant.
- **Encoding / unicode** — for any text-handling code, multi-byte characters, RTL text, emoji, control characters.
- **Resource exhaustion** — large inputs, long-running calls, full disk, OOM.

Not all blind spots apply to every work item. Pick the ones that actually matter for *this* work item. Listing irrelevant ones dilutes the plan.

### Choosing test types

For each case, pick the appropriate type:

- **Unit** — testing a function or module in isolation. Fast, deterministic, good for logic-heavy code where inputs and outputs are clear. Cheap to write many.
- **Integration** — testing a module with real dependencies (real database, real file system, real external calls where feasible). Slower but catches interface mismatches that unit tests miss.
- **End-to-end** — testing a complete user-visible flow. Slowest, most realistic. Reserve for the critical paths that matter most.
- **Property-based** — for code with broad input domains (parsers, serializers, compressors), generate inputs and assert invariants. High leverage when applicable.
- **Manual** — where automation is impractical (browser interactions you can't easily automate, visual checks, one-time setup validation). Describe the steps precisely so a future session can re-execute consistently.

A work item doesn't need all types. Match types to what the work item actually does. A pure-logic function probably just needs unit tests. A scraper definitely needs integration tests against real HTML.

### Acceptance criteria

End every per-work-item plan with explicit acceptance criteria. "All cases must pass" is a fine answer if true. If some cases are advisory and others must-pass, say so. Vague acceptance ("the work item should work") defeats the point of having a plan.

## Identifying cross-cutting suites

After covering all work items, step back and look at the system as a whole. Are there behaviors that span multiple modules — that no single work item's tests will catch?

Common cross-cutting concerns:

- **Integration flows** — does module A correctly hand off to module B? Can a transaction proceed end-to-end across the whole system?
- **Authentication and authorization** — do permission checks apply consistently across all protected routes/operations?
- **Data consistency** — if multiple operations modify the same data, is the result consistent under concurrency?
- **Error propagation** — when a low-level component fails, does the error surface correctly at the top level with appropriate user-facing messaging?
- **Configuration and environment** — does the system behave correctly with production-like configuration, not just dev?
- **Performance baseline** — if the spec implies performance requirements, a baseline suite that fails if performance regresses meaningfully.
- **Security** — common-vulnerability checks (injection, auth bypass) where applicable.

Each cross-cutting concern that genuinely can't be tested within a single work item becomes a suite. Be honest about this — if work-item tests cover the behavior, a suite is redundant overhead.

A suite must declare its `depends_on_work_items`: which work items must be `complete` before the suite can run meaningfully. The builder uses this to know when to run each suite.

## Surfacing gaps and questions

Test planning often reveals issues in the upstream artifacts. When you encounter:

- **A spec gap** — the spec doesn't say what should happen in some case the test plan needs to assert. Don't make up an answer; surface it. Add a question file to `.plan/nodes/<node-id>/questions/open/` using the spec format, list it under "Spec or impl-plan issues surfaced" in `status.md`, and tell the user — they can resolve it inline (small) or invoke `project-spec` (large).
- **An impl plan issue** — a missing work item, a wrong dependency, an over-large work item. Don't edit the impl plan from here. Surface it and let the user decide whether to invoke `project-plan` for revisions.

Both kinds of gap are valuable findings — they're things the build stage would otherwise hit. Catching them now is much cheaper than catching them mid-build.

## Presenting the plan

Don't present every test case in the conversation — that's what the files are for. Present a high-level summary:

- **Approach** — testing philosophy and tooling, in one paragraph.
- **Coverage map** — per module, what's tested and how heavily, with rough case counts.
- **Cross-cutting suites** — what spans modules, what each catches.
- **Infrastructure summary** — what the builder needs set up before any test can run.
- **Open questions** — anything uncertain or that hinges on the user's preference.
- **Surfaced gaps** — anything the test plan can't lock in until the spec or impl plan is revised.

Keep it scannable. The user is sanity-checking, not co-authoring. If they're line-editing test cases, either your summary was insufficient or you crossed into territory that's yours to decide.
