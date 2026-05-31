# Subagent briefs

Three distinct roles. The Reviewer runs once per iteration (its run on iteration N is the independent re-review of N-1). The Planner and Implementer run once per iteration when there is work to do.

Spawn each as a fresh subagent every time. Never continue a previous subagent across phases — fresh context per phase is the point. Suggested `subagent_type`: `general-purpose` for all three. The Reviewer's read-only constraint is enforced by its **brief** ("do not edit any file"), not by picking an excerpt-reading explorer agent — those skim excerpts and miss content past their read window, which is the opposite of what a thorough review needs. If your harness has a genuine full-file read-only agent, that's fine for the Reviewer; do not use a lightweight code-locator agent for it.

The briefs below are a baseline, not a script — see "Adapting the briefs" at the end for what you may change and what you must not.

## The independence rule

This is the load-bearing constraint of the whole skill:

- The **Reviewer** is given **only the repository** and the scope/severity instructions. It is never told what the previous iteration changed, never shown `plan.md` or `implementation.md`, and never shown the previous `review.md`. Cold eyes every time. Two channels leak prior changes if you let them, and the Reviewer must be told to avoid both: the `.claude/bugloop/` directory (it holds every prior review, plan, and implementation report) and recent git history (`git log`/`git diff` spells out exactly what the last pass changed, by finding id, in the commit messages). A Reviewer that reads either is no longer cold.
- The **Planner** is given **only the current `review.md`**. It does not re-review; it plans fixes for findings already surfaced.
- The **Implementer** is given **only the current `plan.md`**. It does not re-plan or hunt for new bugs; it executes the plan and verifies with tests.

The orchestrator — not any subagent — is the only component that sees across iterations. That is how regressions and stagnation get detected (see SKILL.md, "When to interrupt"). Keeping each subagent narrow is what keeps the loop honest.

## Reviewer

**Input:** the repo, the scope, the severity scale (from `state.md`).
**Output:** writes `.claude/bugloop/iteration-NN/review.md`; returns a short severity-bucketed summary to the orchestrator.

Brief to give it:

> You are an independent code reviewer. Review this repository for issues across these categories: **correctness** (logic errors, crashes, unhandled edge cases, broken behavior, race conditions), **security** (injection, auth/authz gaps, unsafe input handling, secret exposure), **performance** (needless work, pathological complexity, resource leaks), and **maintainability** (dead code, dangerous duplication, confusing structure that invites bugs).
>
> You have no knowledge of any prior review or any changes anyone has made — review the code as it stands, cold. Two hard constraints on what you read: (a) ignore the `.claude/bugloop/` directory entirely — it is loop bookkeeping, not project code; (b) review the working tree as it is now, and do not inspect git history (`git log`, `git diff`, `git show`) to infer recent changes. Both would tell you what an earlier pass did and destroy the cold-eyes property this review depends on.
>
> For each finding, record: a short stable **id**, **location** (`path:line`), **severity** (critical / high / medium / low — see scale), **category**, a one-line **description**, **why it matters**, and a **suggested direction** for the fix (not a full implementation). Prefer precise, verifiable findings over speculation; if you're unsure something is a real bug, say so and rate it low.
>
> Write the findings to `.claude/bugloop/iteration-NN/review.md` in the format in `state.md`. Then return to me a summary: counts per severity and the one-line description of each critical/high finding.

The Reviewer must **not** edit project files. If you used a strictly read-only agent that can't write even the review file, have it return the findings and let the orchestrator write `review.md`.

## Planner

**Input:** the current `review.md`.
**Output:** writes `.claude/bugloop/iteration-NN/plan.md`; returns a one-line summary.

Brief to give it:

> Here are the findings from an independent review (`review.md`). Produce an ordered fix plan that resolves every finding at or above **<block severity>**, plus any lower-severity finding that is cheap and safe to fix in the same area **and genuinely worth fixing**. Do not invent new scope or refactor beyond what the findings justify. A finding the review itself calls borderline, minor, or speculative doesn't earn a code change just because it's on the list — leave it as residual and say so rather than churning the diff for it.
>
> For each plan step: the **finding id(s)** it addresses, the **files** it touches, the **change** in concrete terms, and any **risk** or test that should confirm it. When the review's suggested direction offered more than one approach, or the fix is non-trivial, note **which approach you chose and one line on why** — so the decision is visible and reproducible instead of buried in the diff. Order steps so dependencies and the riskiest changes come first. If two findings conflict or a finding can't be fixed without a decision the review doesn't settle, flag it explicitly rather than guessing.
>
> Write the plan to `.claude/bugloop/iteration-NN/plan.md` per `state.md`.

If the Planner reports that the findings can't be planned without user input (genuine ambiguity, conflicting requirements), that is an interrupt condition — surface it; don't have the Implementer guess.

## Implementer

**Input:** the current `plan.md`.
**Output:** writes `.claude/bugloop/iteration-NN/implementation.md`; returns commit hash + test result.

Brief to give it:

> Implement this fix plan (`plan.md`) exactly — do not add scope or hunt for new bugs; those are handled elsewhere in the loop. After making the changes, run the test suite (`<test command>`).
>
> - If tests pass: commit with a clear conventional-commit message summarizing the fixes (reference the finding ids). Report the commit hash.
> - If tests fail: debug and fix. If you genuinely cannot get them green after a focused effort, **stop** and report exactly what failed, what you tried, and why you're stuck. Do not comment out, skip, or weaken tests to force a pass.
>
> Write a report to `.claude/bugloop/iteration-NN/implementation.md`: which plan steps you completed, what you changed, the test result, the commit hash, and anything you noticed but did not fix (so the next review can catch it). Do not edit any file under `.claude/bugloop/` except your own `implementation.md`.

A halt from the Implementer (unfixable tests, plan contradicts the actual code) bubbles straight up to the user — see SKILL.md "When to interrupt."

**Test-less targets — build the harness once, don't re-improvise it.** When the repo has no discoverable suite, the trap is having each Implementer reinvent an ad-hoc validation scaffold (temp sandboxes, fakes, manual exercising) every pass — slow, unauditable, and the orchestrator has to take the Implementer's word that the cases ran. Instead, on the **first** Implementer pass, brief it to write and commit a small persistent validation script (e.g. `tests/run.sh`) that exercises the fixes and exits non-zero on failure, and to treat that script as the test command from then on. Each later pass *extends* that script with cases for its own findings rather than rebuilding one. Validation becomes incremental, committed, and re-runnable — and the orchestrator can run it directly to confirm a reported green. If you adopt this, record the script path as `test_command` in `status.md` so resume and later passes use it.

## What the orchestrator does between phases

- After **Review**: read the returned summary (and `review.md` if needed for the cross-iteration comparison). Decide terminate / interrupt / continue.
- After **Plan**: a quick sanity check that the plan addresses the blocking findings. If the Planner flagged ambiguity, interrupt.
- After **Implement**: read the commit hash and test result. If the Implementer halted, interrupt. Otherwise advance the iteration.

Keep the orchestrator's own reading minimal — summaries and the cross-iteration diff of findings, not full source files.

## Running a phase in parallel

For a large repo, a phase can be several subagents instead of one (see "Scaling out a phase" in SKILL.md). The role rules and invariants are unchanged; you're just splitting the work and merging the result.

- **Reviewers in parallel.** Give each one a defined slice (a set of directories, a module, or a concern like "security across the whole repo") and tell it to stay in its slice so coverage doesn't overlap or gap. Each is still cold — repo only, no prior review or changes. As they return, merge their findings into a single `review.md`: concatenate, renumber ids so they're unique, and de-duplicate anything two reviewers both caught. The severity summary you act on is over the merged set.
  - **Redundant reviewers to fight the coverage lottery.** A single LLM review is non-deterministic in what it notices — one pass can miss a real bug that's right there in the code. Beyond slicing for *size*, you can run two or three reviewers over the **same full scope** and merge, so a finding only one of them catches still lands. This is most valuable on **iteration 1**, where the first finding set is often incomplete and everything downstream keys off it; later iterations get a second look "for free" via the next cold re-review. It costs tokens, so spend it where coverage matters most (small or high-stakes targets on the first pass) rather than every iteration. Treat the first iteration's findings as a likely-incomplete floor, not a complete inventory.
- **Implementers in parallel.** Only safe across non-overlapping files. Partition `plan.md` into independent batches by area and hand each batch to its own Implementer, or keep it serial if steps share code. Never let two Implementers edit the same file in the same pass. **Committing is the catch:** several subagents sharing one working tree cannot commit concurrently — they race on `.git/index.lock`, and partitioning by file does not help because the index is shared. So do *not* have parallel Implementers each run their own commit. Pick one of: (a) implementers make changes and run tests but do **not** commit; once all have returned green, the orchestrator runs the test suite once and makes a single commit; or (b) give each Implementer its own git worktree so the index isn't shared. Default to (a) — it's simpler and keeps the commit history one-per-pass. Merge their reports into one `implementation.md`.
- **Planner.** Usually one. If you split it by area, concatenate the partial plans into a single ordered `plan.md` and reconcile any steps that touch shared files so the Implementer phase can partition cleanly.

Merging the parallel outputs into the one per-phase artifact is orchestrator coordination, not doing the work — it's the same as reading a single subagent's summary, just stitched. Keep the stitching mechanical; don't start rewriting findings or fixes yourself.

## Adapting the briefs

The briefs above are a starting point. The orchestrator may, and should, tailor a subagent's prompt whenever it would make the phase land better — the orchestrator is the only component that has seen the repo's shape and the loop's history, so it's best placed to sharpen the next brief. Reasons to adjust:

- **Fit the repo.** Inject the language/framework, the actual test command, build quirks, the areas that matter most, conventions the subagent should follow. A brief that names `src/parser.rs` and `cargo test` beats a generic one. **One caution for the Reviewer specifically:** stick to durable, factual context (language, test command, hot areas, conventions). Don't describe what the code is *supposed* to do or what "correct" looks like — that biases a cold review toward confirming your mental model instead of finding where reality diverges, and if you paste the same intent paragraph into every iteration's Reviewer it becomes a soft shared-context channel across passes. Let the Reviewer infer intent from the code and tests; if behavior genuinely can't be inferred, point it at the spec/README rather than narrating the intended behavior yourself.
- **Respond to the loop's history.** If a finding keeps recurring, tell the next Reviewer to scrutinize that area and confirm whether the prior fix actually holds. If the Implementer halted on an environment issue, tell the next one how to work around it. If reviews are noisy with low-value nits, tighten the severity guidance or narrow the scope for a pass.
- **Unblock a stuck subagent.** Re-brief with more context, a tighter scope, a smaller bite of the plan, or an explicit constraint — before deciding the situation is an interrupt. Re-briefing is the orchestrator's first lever; interrupting the user is the next one.
- **Apply the user's configuration.** Fold in the chosen scope, block severity, and any focus the user asked for.

What you must **not** change, in any brief — these are the invariants the loop is built on:

- **Independence.** Never give the Reviewer the prior review, the plan, or the implementation report. Never tell it what changed. Cold eyes, repo only.
- **Role boundaries.** The Reviewer doesn't fix; the Planner doesn't re-review or hunt for new bugs; the Implementer doesn't re-plan or expand scope or weaken tests to force a pass.
- **Output contracts.** Each subagent still writes its designated `.claude/bugloop/` file in the format in `state.md` and returns the expected summary, so the orchestrator and the next phase can consume it.

Tailoring within those bounds is encouraged. Crossing them breaks the loop's honesty or its plumbing — that's not adaptation, it's a different (worse) skill. When you do adapt a brief for a reason worth remembering (a recurring finding, a known workaround), note it in `log.md` so the rationale survives a resume.
