# Bug Review — Design & Rationale

This is the **spec and design history** for the bug-review skill: why it's shaped the way
it is and why each change was made. It is **not part of the skill** — `SKILL.md` doesn't
reference it, so it never loads at runtime. It's for the maintainer. If you change the
skill, add an Evolution Log entry; before removing something, check whether it's listed as
load-bearing first.

bug-review is a sibling of **bug-loop** and shares its philosophy and much of its
machinery. Where they overlap, this doc points to `../bug-loop/DESIGN.md` rather than
repeating the reasoning.

---

## 1. What the skill is for

The problem: you want a **trustworthy inventory of the bugs in a repo** — not an
automated fixing pass (that's bug-loop), and not a single one-shot review whose findings
are a mix of real bugs and confident-sounding guesses. You want to know *which findings
are actually real*, with evidence, and what was missed or left uncertain.

bug-review produces that: examine the repo through **at least two independent review
lenses**, **independently verify** every candidate finding, then **compile one report**
that separates verified bugs from suspected ones from refuted ones, and is honest about
coverage. It is linear (review → verify → compile), not a loop, and it never modifies the
repository.

## 2. Load-bearing decisions (don't remove without a deliberate replacement)

### 2.1 At least two independent lenses, over the full repo
The "distinct checks" requirement is a hard floor: two or more review passes, each with a
different mandate, each over the *whole* repo, never partitioned so a region gets only one
look. *Why two distinct mandates rather than one broad pass or two identical passes:* see
the Evolution Log E1 — distinct lenses catch different bug *classes*, and because they
overlap (not partition) they also bank the second-pass coverage benefit that pure
redundancy would buy. Partitioning is the specific thing to avoid, because it trades the
second look away.

### 2.2 Independent verification
Every finding is examined by an agent that did **not** produce it, and "verified" requires
real evidence — a reproduction, or a concrete traced path — not a restated assertion. This
is what lets the report claim "verified" honestly. A reviewer confirming its own finding is
marking its own homework; the independence is the signal.

### 2.3 Non-mutating
The repository under review is never changed. Verification artifacts (including repro
tests) live in `.claude/bugreview/`; any scaffolding that has to sit in the project tree to run is
removed afterward; tracked files are identical at the end. *Why:* a review you can run
without fear is more useful, and it removes the clean-tree/commit preconditions bug-loop
needs. It also means git is optional here.

### 2.4 Coordinate, don't do the work
Same principle as bug-loop (see `../bug-loop/DESIGN.md` §2.2): every unit of work belongs
to a subagent, for context hygiene. The orchestrator spawns, merges, and decides. The
exception here is reading across the workspace to judge coverage and stitch the report —
compilation, not doing the work.

### 2.5 Don't fake results
Report verification status honestly — verified / unverified / refuted — and name coverage
gaps. Never inflate confidence or bury what wasn't checked. The whole value is a report you
can trust; a dishonest one is worse than none.

## 3. Architecture (summary — see SKILL.md / workspace.md for detail)

- **Phases:** Review (≥2 cold lenses, parallel, full-repo) → Verify (independent agent
  substantiates each candidate) → Compile (orchestrator writes the report).
- **Lenses** default to *correctness* and *security/robustness*; the orchestrator may add
  more (concurrency, data-integrity, protocol) or a redundant hot-spot pass.
- **Verification** is flexible per finding: **reproduce** (run a triggering input / failing
  test) when the repo allows, **trace** (concrete code-path argument) otherwise. Both can
  earn "verified"; the report records which method.
- **Verdicts:** verified / unverified / refuted, each with evidence or a reason.
- **Workspace:** `.claude/bugreview/` holds lens files, the merged `candidates.md`, per-finding
  verification records, `status.md` for resume, and `report.md` (the deliverable).
- **Scope is bugs, not style.** Maintainability/naming nits are dropped at merge unless
  they're a latent bug.

## 4. Evolution log

### E1 — Initial skill, from a design Q&A
Created in one session as a review-only variant of bug-loop. The user's request: *"a
version of this skill that only performs the review step… using agents to perform in-depth
reviews for a repo for bugs, in a way that verifies the bugs, and includes at least two
distinct checks. Then compiles the result at the end."* Three design forks were resolved
with the user before building:

- **What the "two distinct checks" are → distinct lenses over the full (overlapping) repo.**
  The user leaned toward distinct lenses but noted, correctly, that redundancy/overlap also
  finds bugs a first pass misses. The resolution captures both: the dichotomy was false.
  *Distinct lenses* catch different bug classes (a correctness pass and a security pass hunt
  different things and surface largely disjoint findings — high value per pass). *Redundancy*
  mitigates the review **coverage lottery** — an LLM review is non-deterministic, so a second
  look catches real bugs the first missed (established in bug-loop, see
  `../bug-loop/DESIGN.md` E6). The key insight: **distinct lenses give the redundancy for
  free as long as scope overlaps rather than partitions** — both reviewers still pass over
  every line, just with different mandates. So the design mandates distinct mandates *and*
  forbids partitioning. Pure redundancy (same brief twice) was rejected as the default
  because it has lower value-per-pass (diminishing returns); the orchestrator may still add a
  redundant hot-spot pass when budget and stakes justify it. The verification stage also adds
  another independent look at every candidate, so redundancy is layered in downstream too.

- **How rigorously findings are verified → flexible, orchestrator's judgment per finding.**
  The user: *"Reproduce where possible and bug tracing both have value, and I think some
  flexibility for the orchestrator would be useful here."* So verification isn't a single
  fixed method: the Verifier reproduces (writes/runs a failing test, constructs a triggering
  input) when the repo is runnable and the bug is reproducible, and traces (concrete
  code-path argument) when it isn't. Both can earn "verified," and the report records the
  method so the reader knows the evidence strength. Findings that can't be substantiated are
  reported as *unverified* rather than dropped or inflated. This fits the judgment-over-
  procedure ethos: give the capable model the call, hold the evidence bar firm.

- **Name → `bug-review`** (chosen by the user over bug-hunt / bug-audit / verified-review).

Other decisions made during the build, with reasoning:
- **Linear, not a loop.** No plan/implement/cap/convergence — the deliverable is a report,
  not a fixed repo. That's the whole distinction from bug-loop.
- **Verifier independent of the reviewer, but not "cold" to the finding.** The Verifier is
  *given* the candidate (it needs to know what to check) but must confirm by its own
  reproduction or trace. The independence that matters is "didn't produce it," not "hasn't
  seen it" — different from the Reviewer's strict cold-eyes.
- **Verifier may add a new bug it stumbles on**, held to the same evidence bar, but its
  primary job stays the candidate set — to avoid an unbounded fresh hunt inside verification.
- **Built lean from the start**, applying bug-loop's E7 lesson: one canonical statement of
  each invariant plus pointers, no anti-patterns restatement section, reference material
  (formats, briefs) kept at length because it's data the model consumes.

### E2 — Move the workspace under `.claude/`
Immediately after E1, the workspace was renamed from `.bugreview/` to `.claude/bugreview/`
at the user's request (the same rename applied to bug-loop's `.bugloop/` → `.claude/bugloop/`),
to namespace it under `.claude/` rather than the repo root. Purely a path change; the
non-mutation invariant and VCS-exclude guidance are unaffected. The original `.bugreview/`
name (commit `d1944e5`) is recorded here for provenance.

## 5. Open questions / deferred decisions

- **Report output format.** Currently a single `report.md`. Inline PR comments, or emitting
  a failing-test suite that demonstrates the verified bugs as a committable artifact, were
  considered and deferred — they'd be a natural extension if wanted.
- **Verified-by-trace vs verified-by-reproduction as one bucket.** Both currently count as
  "verified" with the method recorded. If trace-only proves too weak in practice, a future
  version could make them separate confidence tiers in the summary.
- **Relationship to bug-loop.** bug-loop could, in principle, call bug-review as its review
  phase. Not wired up; left as a possible future consolidation.

## 6. How to maintain this document

- One Evolution Log entry per meaningful change, written as intent ("why"), not just what.
- When a change resolves an Open Question, move it into the Evolution Log with the decision.
- Treat §2 as the safety net: before weakening anything there, write down what replaces the
  property it protected.
- Prefer one canonical statement plus pointers over restating a rule in every section
  (the lesson from bug-loop's E7).
