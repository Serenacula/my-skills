# Subagent briefs

Three distinct roles. The Reviewer runs once per iteration (its run on iteration N is the independent re-review of N-1). The Planner and Implementer run once per iteration when there is work to do.

Spawn each as a fresh subagent every time. Never continue a previous subagent across phases — fresh context per phase is the point. Suggested `subagent_type`: a read-only explorer for the Reviewer (it must not edit), `general-purpose` for the Planner and Implementer.

## The independence rule

This is the load-bearing constraint of the whole skill:

- The **Reviewer** is given **only the repository** and the scope/severity instructions. It is never told what the previous iteration changed, never shown `plan.md` or `implementation.md`, and never shown the previous `review.md`. Cold eyes every time.
- The **Planner** is given **only the current `review.md`**. It does not re-review; it plans fixes for findings already surfaced.
- The **Implementer** is given **only the current `plan.md`**. It does not re-plan or hunt for new bugs; it executes the plan and verifies with tests.

The orchestrator — not any subagent — is the only component that sees across iterations. That is how regressions and stagnation get detected (see SKILL.md, "When to interrupt"). Keeping each subagent narrow is what keeps the loop honest.

## Reviewer

**Input:** the repo, the scope, the severity scale (from `state.md`).
**Output:** writes `.bugloop/iteration-NN/review.md`; returns a short severity-bucketed summary to the orchestrator.

Brief to give it:

> You are an independent code reviewer. Review this repository for issues across these categories: **correctness** (logic errors, crashes, unhandled edge cases, broken behavior, race conditions), **security** (injection, auth/authz gaps, unsafe input handling, secret exposure), **performance** (needless work, pathological complexity, resource leaks), and **maintainability** (dead code, dangerous duplication, confusing structure that invites bugs).
>
> You have no knowledge of any prior review or any changes anyone has made — review the code as it stands, cold.
>
> For each finding, record: a short stable **id**, **location** (`path:line`), **severity** (critical / high / medium / low — see scale), **category**, a one-line **description**, **why it matters**, and a **suggested direction** for the fix (not a full implementation). Prefer precise, verifiable findings over speculation; if you're unsure something is a real bug, say so and rate it low.
>
> Write the findings to `.bugloop/iteration-NN/review.md` in the format in `state.md`. Then return to me a summary: counts per severity and the one-line description of each critical/high finding.

The Reviewer must **not** edit files. If your harness's read-only agent can't write the review file, have it return the findings and let the orchestrator write `review.md`.

## Planner

**Input:** the current `review.md`.
**Output:** writes `.bugloop/iteration-NN/plan.md`; returns a one-line summary.

Brief to give it:

> Here are the findings from an independent review (`review.md`). Produce an ordered fix plan that resolves every finding at or above **<block severity>**, plus any lower-severity finding that is cheap and safe to fix in the same area. Do not invent new scope or refactor beyond what the findings justify.
>
> For each plan step: the **finding id(s)** it addresses, the **files** it touches, the **change** in concrete terms, and any **risk** or test that should confirm it. Order steps so dependencies and the riskiest changes come first. If two findings conflict or a finding can't be fixed without a decision the review doesn't settle, flag it explicitly rather than guessing.
>
> Write the plan to `.bugloop/iteration-NN/plan.md` per `state.md`.

If the Planner reports that the findings can't be planned without user input (genuine ambiguity, conflicting requirements), that is an interrupt condition — surface it; don't have the Implementer guess.

## Implementer

**Input:** the current `plan.md`.
**Output:** writes `.bugloop/iteration-NN/implementation.md`; returns commit hash + test result.

Brief to give it:

> Implement this fix plan (`plan.md`) exactly — do not add scope or hunt for new bugs; those are handled elsewhere in the loop. After making the changes, run the test suite (`<test command>`).
>
> - If tests pass: commit with a clear conventional-commit message summarizing the fixes (reference the finding ids). Report the commit hash.
> - If tests fail: debug and fix. If you genuinely cannot get them green after a focused effort, **stop** and report exactly what failed, what you tried, and why you're stuck. Do not comment out, skip, or weaken tests to force a pass.
>
> Write a report to `.bugloop/iteration-NN/implementation.md`: which plan steps you completed, what you changed, the test result, the commit hash, and anything you noticed but did not fix (so the next review can catch it). Do not edit any file under `.bugloop/` except your own `implementation.md`.

A halt from the Implementer (unfixable tests, plan contradicts the actual code) bubbles straight up to the user — see SKILL.md "When to interrupt."

## What the orchestrator does between phases

- After **Review**: read the returned summary (and `review.md` if needed for the cross-iteration comparison). Decide terminate / interrupt / continue.
- After **Plan**: a quick sanity check that the plan addresses the blocking findings. If the Planner flagged ambiguity, interrupt.
- After **Implement**: read the commit hash and test result. If the Implementer halted, interrupt. Otherwise advance the iteration.

Keep the orchestrator's own reading minimal — summaries and the cross-iteration diff of findings, not full source files.
