# Loop state

All loop state lives in `.claude/bugloop/` at the repo root. It exists so the loop survives a compaction or interruption and can be resumed without redoing committed passes, and so the orchestrator can compare findings across iterations to detect stagnation.

Keep `.claude/bugloop/` out of version control so it never lands in a fix commit. Prefer adding it to `.git/info/exclude` — that ignores it locally without modifying any tracked file, so the clean-tree precondition stays satisfied. Only edit the tracked `.gitignore` if the user explicitly wants that, and if so, the orchestrator commits that one-line change as a setup commit *before* iteration 1, so it doesn't dirty the tree or get folded into a fix commit. (If the user wants the audit trail committed instead, skip the ignore entirely.)

## Directory layout

```
.claude/bugloop/
  status.md                 current iteration, phase, termination state
  log.md                    append-only event log
  iteration-01/
    review.md               Reviewer findings
    plan.md                 Planner fix plan
    implementation.md       Implementer report
  iteration-02/
    ...
```

Iteration folders are numbered zero-padded (`iteration-01`, `iteration-02`). A folder may contain only `review.md` — either because the loop terminated at that review, or because it's a confirming review (the independent second look before declaring solid; see SKILL.md termination). A review-only iteration consumes no fix pass against the cap.

## status.md

A small snapshot the orchestrator overwrites at each phase transition. This is the first thing to read on resume.

```markdown
# Bug-loop status

- iteration: 2
- phase: implement        # review | plan | implement | terminated
- block_severity: high
- max_iterations: 5
- scope: broad
- test_command: cargo test
- baseline_tests: green — 48 passed   # result of the pre-loop run (Precondition 4)
- state: running          # running | solid | cap_reached | halted | paused
- note: <one line if paused/halted — why>
```

## log.md

Append-only, one line per event. Never rewrite earlier lines (don't re-log on resume).

```
2026-05-29 14:02  iter 1  review     12 findings (2 high, 4 med, 6 low)
2026-05-29 14:09  iter 1  plan       6 steps
2026-05-29 14:25  iter 1  implement  green, commit a1b2c3d
2026-05-29 14:31  iter 2  review     5 findings (0 high, 2 med, 3 low) → solid
```

## review.md

```markdown
# Review — iteration 2

## Summary
- critical: 0
- high: 0
- medium: 2
- low: 3

## Findings

### F-07 · high · correctness
- location: src/parser.rs:142
- description: off-by-one drops the last record when input lacks a trailing newline
- why: silent data loss on a common input shape
- direction: include the final segment when the buffer doesn't end in '\n'

### F-08 · medium · maintainability
- location: src/parser.rs:88-130
- ...
```

Finding ids are stable strings (`F-01`, `F-02`, …) assigned per finding. When the orchestrator compares iterations, it matches on *description and location*, not id (each Reviewer numbers independently since it has no memory of prior reviews).

## plan.md

```markdown
# Fix plan — iteration 2

## Step 1 — F-07
- files: src/parser.rs
- change: append the trailing segment when input has no final newline
- risk: ensure empty input still yields zero records
- verify: add a test for no-trailing-newline input
```

## implementation.md

```markdown
# Implementation — iteration 2

- steps completed: 1, 2, 3
- test result: pass (cargo test — 48 passed)
- commit: a1b2c3d
- changes: <brief per-file summary>
- noticed but not fixed: <anything for the next review to catch>
```

## Severity scale

Used by the Reviewer and by the termination gate.

- **critical** — data loss, security hole, crash on common input, corruption. Fix immediately.
- **high** — wrong results, unhandled error path, race, security weakness in a real scenario.
- **medium** — bug on an uncommon path, notable perf issue, duplication that will cause a future bug.
- **low** — style, minor clarity, speculative or unproven concerns.

Default block severity is `high`: the loop runs while any critical/high finding remains, and reports medium/low as residual at the end.

## Resumption

On invocation, if `.claude/bugloop/status.md` exists and `state: running`:

1. Read `status.md` to learn the iteration and phase.
2. Read `log.md` to see what already happened (don't duplicate its entries).
3. Re-enter at the recorded phase:
   - `phase: review` and `review.md` missing → spawn the Reviewer.
   - `phase: review` and `review.md` present → run the termination check, then proceed.
   - `phase: plan` → spawn the Planner (or continue if `plan.md` exists and looks complete).
   - `phase: implement` → check git log / `implementation.md`: if the commit for this iteration exists, advance; otherwise spawn the Implementer.

Never restart from iteration 1 when state exists. If `state: paused` or `halted`, do not silently resume — report the recorded `note` to the user and ask how to proceed.
