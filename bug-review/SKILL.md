---
name: bug-review
description: Produce a verified, compiled bug report for a repository by examining it through at least two independent review lenses and then independently verifying every candidate finding before it reaches the report. Review-only — it finds and confirms bugs, it never fixes them or modifies the repo. Trigger on phrases like "review this repo for bugs and verify them", "audit this codebase for bugs", "find and confirm real bugs without fixing", "produce a verified bug report", "do a thorough multi-pass bug review", or when the user explicitly asks for bug-review. Use when the user wants a trustworthy, evidence-backed inventory of bugs rather than an automated fixing pass (that's bug-loop).
---

# Bug Review

## Goal

**Produce a verified, compiled bug report for a repository. Examine the code through at least two independent review lenses, independently verify every candidate finding, then compile one report that separates what's proven from what's merely suspected. The agent invoking this skill is the orchestrator: it coordinates the lenses, the verification, and the compilation; it does not review or verify itself.**

This skill **only reviews**. It finds and confirms bugs and reports them with evidence — it never fixes them and never modifies the repository under review. If you want the findings fixed in a self-correcting loop, that's the sibling skill **bug-loop**; this one stops at a report you can trust.

Two ideas carry the design. **Distinct lenses** — different reviewers hunting different bug classes over the *whole* repo — surface more real bugs than one pass, and because they overlap rather than partition, they also give you a second pair of eyes on every line. **Independent verification** — a fresh agent that did not produce a finding tries to substantiate it — is what lets the final report say "verified" honestly instead of forwarding a reviewer's guesses.

## Judgment over procedure

You — the orchestrator — are trusted to run this well. This document gives you a default shape and a few firm invariants; everything between them is yours to decide (how many lenses, which ones, how to verify a given finding, how to parallelize, how much to report). Adapt the defaults to the repo in front of you.

A small number of things are load-bearing and must not bend, because the report stops being trustworthy without them:

- **At least two independent lenses, over the full repo.** Never fewer; never partition the codebase so a region gets only one look. This is the "distinct checks" guarantee — and the overlap is deliberate, because it's also what banks the second-pass coverage benefit.
- **Independent verification.** Every finding is examined by an agent that did *not* produce it. "Verified" means real evidence — a reproduction or a concrete, traced path — never assertion.
- **Non-mutating.** The repository under review is never changed. Verification artifacts live in `.claude/bugreview/`; any transient scaffolding a reproduction needs is removed afterward; the repo's tracked files are identical at the end to how they started.
- **Coordinate, don't do the work.** Every unit of work — reading code, finding bugs, reproducing them — belongs to a subagent. The orchestrator spawns, merges, and decides. (The one exception is reading across the workspace to judge coverage and stitch the report — diagnosis and compilation, not doing the work.)
- **Don't fake results.** Report verification status honestly — verified, unverified, refuted — and name the coverage gaps. Never inflate a finding's confidence or bury what you couldn't check to make the report look stronger.

Hold those firm; treat the rest as guidance.

## How it works

```
   ┌──────────── REVIEW ────────────┐
   │  lens A (e.g. correctness)      │   ≥2 independent lenses,
   │  lens B (e.g. security)         │   full repo each, in parallel
   │  …more if it earns its keep     │
   └────────────────┬────────────────┘
                     │  merge → candidate findings
                     ▼
              ┌─── VERIFY ───┐            a fresh agent that did not
              │ reproduce or │            produce the finding confirms,
              │ trace each   │            refutes, or can't substantiate
              └──────┬───────┘
                     │  verdict + evidence per finding
                     ▼
                 COMPILE → .claude/bugreview/report.md
        (verified · unverified · refuted · coverage notes)
```

It is linear — review, verify, compile — not a loop. There is no fixing and no convergence cap.

## Preconditions

1. **Locate how to build, run, and test the repo.** Verification is strongest when it can reproduce a bug, which usually means running code. Find the build/test commands and note them. A non-runnable repo (or one you can't build) is fine — verification falls back to code-path tracing — but say so, because it weakens the evidence.
2. **Note the git state, if any.** Git is *not* required (this skill doesn't commit). But if the repo is a git repository, record whether the tree is clean so you can confirm at the end that the review left it untouched. If it isn't under version control, be extra careful that reproduction scaffolding is written only inside `.claude/bugreview/` or a temp dir and cleaned up.
3. **Create the workspace.** Make `.claude/bugreview/` at the repo root and keep it out of version control (prefer `.git/info/exclude`, which doesn't modify a tracked file). See `workspace.md`.

If the user passed no configuration, state the defaults you're using in one line before starting (default lenses, verification approach, report location).

## The phases (default shape)

Follow this unless you have a reason not to.

1. **Review — spawn the lenses.** Spawn at least two Reviewer subagents in parallel, each given the **whole repo** but a **different mandate** (default: one correctness/logic/edge-cases lens, one security/robustness/resource lens — see "Lenses"). Each works cold and independently; none sees another's findings. Each writes its findings to `.claude/bugreview/lenses/<lens>.md`. The orchestrator merges them into `.claude/bugreview/candidates.md`: concatenate, de-duplicate by location+description, and record which lens(es) raised each (agreement across lenses is a useful prior, not a substitute for verification).
2. **Verify — substantiate each candidate.** Spawn one or more Verifier subagents, given the candidate findings (a batch each if parallelizing). A Verifier must not be the agent that produced the finding. For each candidate it returns a verdict — **verified** (with evidence), **unverified** (couldn't substantiate either way), or **refuted** (shown not to be a real bug) — and writes its evidence to `.claude/bugreview/verification/`. See "Verification" for method and the evidence bar.
3. **Compile — write the report.** The orchestrator assembles `.claude/bugreview/report.md` from the verification results: verified findings ranked by severity with their evidence, then unverified findings, then a brief refuted list, then coverage notes. This is the deliverable — see `workspace.md` for the template. Confirm the repo's tracked files are unchanged and say so in the report.

Keep yourself lightweight: spawn, read summaries, merge, decide. The heavy reading lives in the subagents so each gets clean, focused context.

## Lenses (the distinct checks)

A lens is a full-repo review pass with a particular mandate. The floor is **two**; the orchestrator chooses which and how many.

- **Default two:** *correctness* (logic errors, wrong results, unhandled edge cases, crashes, races, broken invariants) and *security/robustness* (injection, auth/authz gaps, unsafe input handling, secret exposure, resource leaks, unchecked failure paths).
- **Add more when it earns its keep:** a *concurrency* lens for heavily threaded code, a *data-integrity* lens for storage/serialization, a *protocol/API* lens for boundaries. Big or high-stakes repos justify more lenses or a redundant pass over the hottest area.
- **Do not partition.** Every lens reads the whole repo. Giving each lens a different *slice* would throw away the second-look benefit — a bug in one slice would then get only one reviewer. Distinct *mandates* over *overlapping* scope is the point. (On a very large repo where one agent can't hold it all, you may slice *within* a lens for capacity — but then run enough slices per lens that coverage stays whole, and keep at least two lenses over each region.)

This skill hunts **bugs**, not style. Maintainability or naming nits are out of scope unless they're a latent bug (e.g. duplication that has already drifted out of sync). If a reviewer surfaces pure style findings, drop them at merge.

## Verification

Verification is what makes the report trustworthy. The Verifier is a fresh agent re-examining a candidate it didn't produce, forming its own judgment rather than taking the reviewer's word.

- **Pick the method per finding — this is the Verifier's judgment.** When the repo is runnable and the bug is reproducible, **reproduce it**: construct a triggering input, or write and run a small failing test that demonstrates the bug. When reproduction isn't practical (non-runnable repo, hard-to-trigger condition, but a clear defect in the code path), **trace it**: follow the exact path and state the precise conditions under which it misbehaves. Both can earn "verified"; the report records *how* (`reproduced` vs `traced`) so the reader knows the strength.
- **The evidence bar.** "Verified" requires something concrete a reader could re-check: a failing test or command + observed output, or a specific path with the triggering conditions spelled out. A restated description is not evidence.
- **Three honest verdicts.** *Verified* — substantiated, with evidence and method. *Unverified* — genuinely couldn't confirm or deny (note what was tried, so it isn't silently dropped). *Refuted* — examined and shown not to be a bug (record briefly, so it isn't re-raised by a future review).
- **New bugs found while verifying.** A Verifier deep in the code may spot a related real bug. It may add it as a finding, held to the same evidence bar — but its primary job is the candidate set, not a fresh hunt.
- **Reproduction must not mutate the repo.** Repro tests and scratch files live under `.claude/bugreview/`; if a reproduction genuinely needs a file inside the project tree to run, remove it afterward and confirm the tree is clean. The non-mutating invariant holds even during verification.

## Configuration

Optional arguments; otherwise use the defaults:

- **lenses** (default: `correctness` + `security/robustness`) — which mandates to run, minimum two. Add or swap to fit the repo.
- **scope** (default: correctness + security + robustness) — what counts as a reportable bug. Narrow it (e.g. a security-only audit) when the user wants a focused pass.
- **verification** (default: `reproduce-where-possible`) — set to `trace-only` for a faster, execution-free pass on a non-runnable repo or when the user just wants analysis.
- **report location** (default: `.claude/bugreview/report.md`) — where the compiled report is written. The orchestrator should also summarize the report inline at the end.

## Reference files

Read on demand:

- `subagents.md` — the Reviewer (lens) and Verifier briefs, the independence rule, parallelization, and how to adapt the briefs.
- `workspace.md` — the `.claude/bugreview/` layout, the candidate/finding/verification formats, the severity scale, the final report template, and resumption.
