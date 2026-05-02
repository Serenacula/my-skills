# File Formats

Test plan state lives under `.plan/tests/`, alongside the spec (`project-spec`) and impl plan (`project-plan`). `project-build` reads from this directory but does not write to it.

## Directory layout

```
.plan/                          # spec from project-spec
  impl/                         # impl plan from project-plan (.plan/impl/approved must exist)
  tests/
    strategy.md                 # overall test strategy: philosophy, tooling, infrastructure
    status.md                   # planning snapshot, regenerated as needed
    approved                    # empty marker file written when user approves the test plan
    work_items/
      <work-item-id>.md         # one file per work item from impl/work_items/
    suites/
      <suite-id>.md             # cross-cutting test suites (integration, e2e, etc.)
```

Work item ids in `tests/work_items/` must match the ids used in `.plan/impl/work_items/` exactly. This 1:1 mapping is how `project-build` finds the test plan for each work item it builds.

The `approved` marker is the gate from this stage to `project-build`. Until it exists, `project-build` will refuse to start. Deleting it intentionally (e.g., for a major test plan revision after a spec change) drops back to this stage.

## `strategy.md`

```markdown
---
created: <ISO date>
updated: <ISO date>
spec_root: <root-node-id>
---

# Test Strategy: <project name>

## Philosophy

<One paragraph on the testing approach for this project — what we're optimizing for (regression safety, fast iteration, full coverage on critical paths, etc.), what tradeoffs we're making, and why. Reference what kind of system this is and what failure modes matter most.>

## Tooling

<Testing frameworks and libraries to use. Be specific: framework name, why chosen if it's not the conventional default for the language/runtime.>

- **Unit tests:** <framework>
- **Integration tests:** <framework or approach>
- **End-to-end:** <framework, or "manual" if appropriate>
- **Test runner:** <how to run the full suite — single command if possible>
- **Other:** <property-based, fuzzing, mutation testing, etc., if relevant>

## Infrastructure

<Test infrastructure required before any test can run:>

- <fixtures, factories, or test data setup>
- <test databases, ephemeral or persistent>
- <mocks/stubs for external dependencies, with rationale for which to mock vs. hit live>
- <environment variables or config>
- <test accounts, sandbox credentials>
- <containers, services, or other runtime dependencies>

## Coverage expectations

<What coverage looks like for this project — what's critical to test thoroughly, what's acceptable to test lightly or skip, and why. Numbers (line coverage thresholds, etc.) only if the project genuinely benefits from them; usually qualitative is fine.>

## Run order

<If test order matters — e.g., unit tests must pass before integration runs, suites run after all their work items complete — describe it. If order is flexible, say so.>

## CI considerations

<If the project has or will have CI: which tests run on every commit, which on PRs, which only on release. Skip this section if CI isn't planned.>
```

## Per-work-item test plan

Path: `tests/work_items/<work-item-id>.md`

```markdown
---
work_item: <work-item-id>
module: <module-id>
implements: [<spec-node-id>, ...]
updated: <ISO date>
---

# Tests: <work item title>

## What this verifies

<One paragraph: what behavior this test plan checks. Reference the spec nodes the work item implements and the specific behaviors from those nodes that need testing. This is "what should be true," not "how to test it.">

## Test cases

<Enumerated test cases. For each:>

### <Test case name>

**Type:** unit | integration | e2e | manual | property | other
**Setup:** <what needs to be in place before this test runs>
**Action:** <what to do / call / trigger / observe>
**Expect:** <what the correct outcome is — specific, not vague>

(Repeat per case. Cover happy path first, then boundaries, then error conditions, then anything else that matters.)

## Edge cases and boundaries

<Cases that are easy to miss, or are common blind spots for this kind of work item:
- Null / empty / missing inputs
- Boundary values (zero, max, just-over-max)
- Concurrent access if relevant
- Permission boundaries
- State transitions and invalid transitions
- Idempotency (if the operation should be idempotent)
- Large inputs, slow inputs
- Unicode / encoding edge cases for text-handling work
- Time-related edge cases (timezones, DST, leap seconds if applicable)

List the ones that matter for *this* work item. Don't list ones that don't apply.>

## Error conditions

<What should happen when things go wrong: invalid input, missing dependencies, external service failure, network errors, partial failures, timeouts. For each, the expected behavior — error type, message, recovery path — referencing spec decisions where they exist.>

## Test infrastructure

<Anything this work item's test plan specifically needs beyond the global strategy: specific fixtures, mock data, sandbox accounts, seeded state, external services in test mode. Skip this section if everything needed is already in the global strategy.>

## Acceptance criteria

<The definition of done for this work item, in terms of tests. Be specific:
- "All cases in 'Test cases' must pass."
- "All unit tests pass; the manual smoke test in case X is verified by the user."
- "All cases pass against the live staging Stripe sandbox."
If there's a tier (must-pass vs. nice-to-pass), say so.>
```

## Suite file

Path: `tests/suites/<suite-id>.md`

Suites cover behavior that spans multiple work items or modules — integration tests, end-to-end flows, security checks, etc. They run after their dependency work items are complete.

```markdown
---
id: <suite-id>
type: integration | e2e | performance | security | manual | other
depends_on_work_items: [<work-item-id>, ...]
updated: <ISO date>
---

# Test Suite: <suite title>

## What this covers

<What cross-cutting behavior this suite tests, and why a suite — what it catches that work-item tests miss. If this is just a sum of work-item tests, it shouldn't be a suite.>

## Prerequisites

<Which work items must be complete before this suite can run, with one-line reasons. The list must match the `depends_on_work_items` frontmatter.>

- `<work-item-id>` — <one-line reason this is a prereq>

## Test scenarios

### <Scenario name>

**Setup:** <state to establish before this scenario>
**Steps:** <sequence of actions, numbered if order matters>
**Expect:** <what the outcome should be — at the end, or at each step if order matters>

(Repeat per scenario.)

## Infrastructure

<Anything specific this suite needs: running services, test accounts, seeded data, browser/headless setup, network conditions.>

## Acceptance criteria

<What "passing" means for this suite. Usually all scenarios; sometimes only critical ones must pass while others are advisory.>
```

## `status.md`

Regenerated, not append-only. Snapshot of where test planning is.

```markdown
# Test Plan Status

_Last updated: <ISO date>_
_Stage:_ project-tests (test planning) | approved → next stage is project-build

## Coverage by module

<Per module from the impl plan: a one-line summary of testing approach and rough case count.>

- `<module-id>` — <approach>, <N cases across M work items>

## Work items

### Planned

<Work items that have a test plan file, with brief stats.>

- `<work-item-id>` — <type breakdown, e.g. "8 unit, 3 integration">

### Pending

<Work items from the impl plan that don't yet have a test plan file.>

- `<work-item-id>` — <work item title>

## Suites

<Cross-cutting suites planned, with their dependencies and current readiness.>

- `<suite-id>` — <type>, depends on: <work-item-ids>

## Open questions

<Anything uncertain about the test approach that should be resolved before approval. Could be tooling choices that depend on the user's preference, infrastructure decisions, or genuine spec/impl-plan gaps surfaced during test planning.>

## Spec or impl-plan issues surfaced

<If test planning surfaced a gap in the spec ("the spec doesn't say what should happen when X") or in the impl plan ("no work item covers Y"), list it here. Test planning often surfaces these because mapping behavior to verifiable cases forces precision.>
```

## Composition with project-spec's files

When `project-tests` surfaces a spec gap during planning (something the spec doesn't say but the test plan needs to assert), record it the same way the other stages do — write a question file under `.plan/nodes/<node-id>/questions/open/` using `project-spec`'s formats. Then halt the affected per-work-item test file and recommend the user invoke `project-spec` to resolve it.

`project-tests` does not edit other planning artifacts directly. If test planning reveals an impl plan issue (a missing work item, a wrong dependency), surface it; don't edit the impl plan from this skill. The user re-invokes `project-plan` if a revision is needed.
