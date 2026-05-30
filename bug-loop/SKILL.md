---
name: bug-loop
description: Iteratively harden a repository by looping fresh subagents through review → plan → fix → re-review until a fresh review surfaces no blocking issues or an iteration cap is hit. Each phase runs in its own subagent with focused context; the re-review is strictly independent so it cannot rubber-stamp its own fixes. Trigger on phrases like "review the repo for bugs and fix them in a loop", "keep finding and fixing bugs until it's solid", "harden this codebase", "run a bug-fixing loop", "self-correcting review loop", or when the user explicitly asks for bug-loop. Use when the user wants an autonomous, convergent debugging pass over a repo rather than a single one-shot review.
---

# Bug Loop

## Goal

**Drive a repository toward correctness by looping independent subagents through four phases — review, plan, implement, re-review — until a fresh review surfaces no blocking issues, or a hard iteration cap stops the loop. The agent invoking this skill is the orchestrator: it coordinates phases and checks termination; it does not do the reviewing or fixing itself.**

The whole point of delegating each phase to a fresh subagent is *context hygiene*: the reviewer reads the code cold, the planner sees only findings, the implementer sees only the plan, and the next reviewer sees only the repo — never what was just changed. That independence is what makes the loop converge honestly instead of an implementer marking its own homework.

## Judgment over procedure

You — the orchestrator — are trusted to run this well. This document gives you a default shape and a few firm invariants; everything between them is yours to decide. The defaults (iteration counts, severity thresholds, how a phase is briefed, when to commit, how much to report) are sensible starting points, not rails. Adapt them to the repo in front of you and to how the loop is actually going.

A small number of things are genuinely load-bearing and should not bend, because the loop stops being honest or safe without them:

- **Independence** — a re-review never sees what the previous pass changed.
- **You coordinate, the subagents do the work** — with the one exception of diagnosing the loop's own health (below).
- **Git safety** — don't run the loop over a dirty tree or without version control to fall back on.
- **Don't fake "clean"** — never weaken or skip tests, or suppress findings, to make a pass look greener than it is.

Hold those firm. Treat the rest as guidance, and exercise judgment freely — including reshaping the loop mid-run if the situation calls for it.

## How it works

```
        ┌──────────────────────────────────────────────┐
        │                                                │
        ▼                                                │
   ┌─────────┐    ┌────────┐    ┌───────────┐            │
   │ REVIEW  │──▶ │  PLAN  │──▶ │ IMPLEMENT │ ── commit ─┘
   │ (fresh) │    │        │    │ +tests    │
   └────┬────┘    └────────┘    └───────────┘
        │
        │ no blocking findings, or cap reached
        ▼
      SOLID — report
```

Every iteration **begins** with a review. The review of iteration N is, by construction, the independent re-review of iteration N-1's fixes. The termination check happens right after each review. So the very first review either finds work to do or declares the repo already clean.

## Preconditions

Check these before starting the loop. Each phase commits, so the target repo must be in a known-good git state.

1. **It is a git repository.** If not, stop and offer to `git init` — the loop relies on per-pass commits as checkpoints. Do not run the loop without git.
2. **The working tree is clean.** Run `git status`. If there are uncommitted changes, stop and ask the user to commit or stash first, so the loop's commits stay isolated and revertable.
3. **Tests are discoverable.** Identify how to run the test suite (e.g. `cargo test`, `npm test`, `pytest`). If you cannot find one, tell the user — the loop will still run but cannot use tests as a gate, which weakens the "clean" signal. Ask whether to proceed test-less or pause. If you do run test-less, don't let each Implementer reinvent throwaway validation every pass — have the first pass commit a persistent validation script and later passes extend it (see "Test-less targets" in `subagents.md`).
4. **The suite is green at the start.** If you found a test command, run it once before the loop to establish a baseline. If it's already red on the clean tree, stop and tell the user *which* tests fail — do not start the loop. Otherwise the first Implementer inherits pre-existing failures it didn't cause, and will either halt in confusion or wander outside its plan trying to fix them. Record the baseline result (e.g. `green — 48 passed`) in `status.md`.

## When the user invokes this skill

1. Verify preconditions above.
2. Check for an existing `.bugloop/` directory in the repo root.
   - If present with a `status.md` showing a loop in progress: **resume** from the recorded phase/iteration. Do not restart from iteration 1. See `state.md`.
   - If absent: this is a fresh run. Create `.bugloop/` and an iteration-1 folder.
3. Read `state.md` before creating or editing any loop-state files.
4. Read `subagents.md` for the brief to give each subagent. The briefs there are the baseline; you may tailor them to the repo and the situation (see "Adapting the briefs" in `subagents.md`) as long as you preserve the invariants they encode — independence, role boundaries, and output format.
5. Start the loop.

## The loop, in brief

This is the default shape of a run. Follow it unless you have a reason not to; the reasons are yours to weigh.

1. **Review.** Spawn a fresh Reviewer subagent (read-only, full broad scope). It writes `.bugloop/iteration-NN/review.md` and returns a severity-bucketed summary. The Reviewer is given **only the repo** — never the prior plan or implementation report.
2. **Terminate, interrupt, or continue?** Read the review summary and compare it against earlier iterations' findings.
   - If there are no findings at or above the **block severity** (default `high`):
     - If no fix pass has run yet this loop (the very first review came back clean) → the repo is **solid** as-is. Stop and report.
     - Otherwise a clean review is one stochastic sample, and it's reviewing code a previous pass just changed. Run **one confirming review** — another fresh, independent Reviewer — before declaring victory. If it's also clean → **solid**. If it surfaces blocking findings the first one missed, treat them as the current review and continue the loop. (Skip the confirming review only if the user explicitly opted for speed over certainty.)
   - Else if the number of **fix passes already completed** has reached **max iterations** (default `5`) → stop and report: cap reached with unresolved findings listed. (The cap counts plan+implement passes, not reviews; the terminating review doesn't consume one. See Configuration.)
   - Else if the loop looks unhealthy (stagnating, oscillating, a subagent stuck) → **interrupt** — see "Orchestrator role and when to interrupt".
   - Else continue.
3. **Plan.** Spawn a Planner subagent given **only `review.md`**. It writes `.bugloop/iteration-NN/plan.md` — an ordered fix plan addressing the blocking findings (and any lower-severity ones cheap to fix alongside).
4. **Implement.** Spawn an Implementer subagent given **only `plan.md`**. It makes the changes, runs the test suite, and on green commits with a clear message. It writes `.bugloop/iteration-NN/implementation.md` (what changed, test result, commit hash). If tests fail and it cannot fix them, it halts — see below.
5. **Advance.** Move to the next iteration, create its folder, update `status.md`, append to `log.md`, and go back to step 1 with a brand-new Reviewer.

Keep yourself lightweight through all of this: spawn, read the summary, update state, decide. The heavy reading and editing lives in the subagents so each gets clean, focused context — pulling whole source files into your own context to "double-check" defeats the design and fills the window. (Reading across iterations to judge the loop's health is the deliberate exception — see below.)

### Scaling out a phase

A phase doesn't have to be one subagent. When a single subagent would be stretched thin — a large repo, many independent modules, findings clustered in unrelated areas — fan the phase out across several, running in parallel where the work is independent. This is encouraged for big projects; use your judgment on when it earns its keep.

- **Review** parallelizes the most naturally: give each Reviewer a slice of the codebase (by module, directory, or concern), then merge their findings into the single `review.md`. The independence rule is per-Reviewer — none of them sees prior changes.
- **Implement** can parallelize too, but only across **non-overlapping files** — two subagents editing the same file will clobber each other, and concurrent commits race. Partition by area, or serialize the steps that touch shared code. When in doubt, keep implementation single-threaded; correctness beats speed here.
- **Plan** is usually one subagent, but a large finding set can be split by area and the plans concatenated.

However you fan out, the phase still produces the one artifact the next phase expects (`review.md`, `plan.md`, `implementation.md`) and still respects the invariants. Merging the parallel results into that artifact is the orchestrator's job — a coordination task, not "doing the work." See `subagents.md` for the mechanics.

### Scaling down for small targets

The full machinery — broad scope, five fix passes, multiple cold reviews — is disproportionate for a small target like a single script or a few hundred lines. Match the effort to the target. The invariants don't change (independence, role boundaries, git safety, no faked clean), but the dials should:

- **Fewer iterations.** A `max iterations` of 2–3 is plenty for a small target; convergence is usually fast and the cap is just a backstop.
- **Tighter scope.** Default to correctness (and security if it handles input) rather than full broad scope — maintainability findings on a 150-line script are mostly noise that keep the loop spinning.
- **No fan-out.** A single Reviewer/Planner/Implementer per phase. The one exception worth the tokens is a redundant first-iteration review on a high-stakes small target, to beat the coverage lottery (see `subagents.md`).
- **Proportionate reporting.** Still give the final status report, but keep it short.

When the user points the loop at something small, say in your one-line setup that you're running a scaled-down configuration and what it is, so the defaults aren't a surprise.

## Termination

The loop ends in exactly one of three ways, and you must say which:

- **Solid** — a fresh review (confirmed by a second independent review when any fix pass ran) found nothing at or above the block severity. The strongest outcome. **Solid means "no blocking findings," not "pristine"** — there will usually be medium/low findings still on the table. Don't let "solid" read as "done": state the residual count on the same line (e.g. "solid — 0 high, 2 medium and 6 low still open").
- **Cap reached** — `max iterations` fix passes ran and the latest review still has blocking findings. Report the remaining findings so the user can decide whether to raise the cap or intervene.
- **Halt** — a phase hit something it can't resolve (tests unfixable, plan contradicts reality, external setup missing). Surface specifics and stop; do not loop past a halt hoping it clears.

### Final report

However the loop ends, close with a written status report to the user — this is the payoff of the whole run, so make it genuinely informative, not a one-liner. Draw it from the per-iteration `review.md`/`implementation.md` files and `log.md`; you don't need to re-read source. Cover:

- **Outcome** — solid / cap reached / halted, in one line, with how many fix passes ran **and the residual finding count** (e.g. "solid after 2 passes — 2 medium, 6 low still open"). Never report a bare "solid" that could be misread as zero findings.
- **Fixed** — the bugs that were found and actually fixed, grouped or listed with a one-line description each and the severity they were rated. The user should be able to see what got better without reading the diffs.
- **Outstanding** — anything still open: blocking findings left unfixed at the cap, findings a phase couldn't resolve, and residual lower-severity findings the loop reported but deliberately didn't chase. Say why each is still open (below block severity / cap hit / halted on it).
- **Things to know** — anything the user should be aware of: risky or wide-reaching changes, places a fix was a workaround rather than a real solution, recurring findings, test-suite gaps that weakened the signal, decisions a subagent flagged as needing the user.
- **Commits** — the commit hash per fix pass, so the user can review or revert any individual pass.

If the run halted or was interrupted, lead with what blocked it and what you'd need from the user to continue.

## Orchestrator role and when to interrupt

The orchestrator coordinates; it does not review, plan, or implement. Every actual unit of work — reading the code, finding bugs, planning fixes, editing files, running tests, committing — belongs to a subagent. The orchestrator spawns them, reads their summaries, updates state, and decides what happens next. It must not "just quickly fix" a finding itself, write a plan step itself, or edit source to keep things moving. If a phase needs doing, a subagent does it.

**The one exception is the health of the loop itself.** The orchestrator is the only component that sees across iterations, so it owns judgment about whether the loop is actually working. For that — and only that — it may look directly: read the `review.md` files across iterations, read `log.md`, inspect `git log`/`git diff`, or run the test command to confirm a reported result. This is diagnosis, not doing the work. The orchestrator reads to *decide*, never to *fix*.

The orchestrator has both the right and the responsibility to **pause the loop and tell the user** whenever it judges that continuing won't help. Don't wait for the cap; surface a problem the moment you recognize it. Interrupt when:

- **Stagnation** — successive reviews surface the same findings (matched by description/location) with no net progress. The fixes aren't landing or aren't working.
- **Oscillation / regression** — a finding fixed in an earlier pass reappears in a later review, or each pass trades one bug for another. The loop is churning, not converging.
- **A subagent is stuck or looping** — an Implementer that keeps failing the same tests, a Planner that can't plan without a decision, a subagent that returns without real progress. If you can't unblock it by adjusting its brief (within the role rules), that's an interrupt.
- **You can't resolve it yourself** — the problem is outside what re-briefing a subagent can fix (environmental, a design decision the review can't settle, conflicting requirements, missing external setup).
- **Convergence looks unlikely before the cap** — your cross-iteration read says the remaining findings won't realistically clear in the passes left. Say so now rather than burning the cap.

When you interrupt: set `state: paused` (or `halted`) in `status.md` with a one-line `note`, then report to the user specifically — what you observed, across which iterations, what you think is happening, and what you'd need from them to continue (raise the cap, make a decision, fix the environment, take over a hard fix). Then stop. Do not push the loop forward on hope.

## Configuration

Optional arguments the user may pass; otherwise use the defaults:

- **max iterations** (default `5`) — hard cap on fix passes, where one fix pass is a single plan+implement cycle. Reviews are not counted, so a run can do up to `max iterations` fix passes plus the reviews that bracket them (including the final terminating review and any confirming review). The loop's safety net against thrashing.
- **block severity** (default `high`) — the threshold that keeps the loop running. Findings below it are reported but don't block termination. Set to `medium` for a more aggressive pass, `critical` for triage-only. This is what keeps a *broad*-scope review convergent: maintainability and style findings rarely hit zero, so the loop keys off severity, not raw count.
- **scope** (default `broad`) — what the Reviewer hunts: correctness, security, performance, and maintainability. Narrow it (e.g. correctness-only) for a faster, tighter loop.
- **commit** (default `on`) — commit after each green implement phase. Leave on unless the user wants a single squashed change at the end.

If the user gave none of these, state the defaults you're using in one line before starting.

## Reference files

Read on demand, not all upfront:

- `subagents.md` — the three subagent briefs (Reviewer, Planner, Implementer), their exact inputs/outputs, the independence rule, and copy-ready prompt templates. Read before spawning any subagent.
- `state.md` — the `.bugloop/` directory layout, file formats (`status.md`, `log.md`, `review.md`, `plan.md`, `implementation.md`), the severity scale, and resumption discipline. Read before touching loop state.

## Anti-patterns

- **Reviewing your own fixes.** Feeding the implementer's report or the fix plan into the next Reviewer. The re-review must be cold — repo only. This is the single most important rule; violating it is how the loop fools itself into declaring victory.
- **Doing the work in the orchestrator.** Reading and editing files yourself instead of delegating. The orchestrator coordinates; the subagents do. Pulling everything into your own context destroys the context-hygiene benefit and fills the window.
- **No cap, or ignoring it.** Letting the loop run unbounded "until perfect." Broad-scope reviews never hit zero findings; the severity gate and the cap are both required.
- **Looping on style.** Treating every low-severity nitpick as blocking. Report them; don't let them drive iterations.
- **Skipping tests or loosening them to pass.** A failing suite is a real signal. Don't comment out tests or weaken assertions to get a green commit — that's a halt, not a fix.
- **Restarting on resume.** Re-running from iteration 1 after a compaction or interruption instead of reading `status.md` and continuing. Re-doing committed passes wastes work and muddies history.
- **Verbose narration.** The user wants the loop to run and a crisp summary at the end, not a paragraph before each subagent. State the phase, spawn, report the result line, move on.
