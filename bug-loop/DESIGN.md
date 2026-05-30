# Bug Loop — Design & Rationale

This document is the **spec and design history** for the bug-loop skill. It records
*why* the skill is shaped the way it is and *why* each significant change was made
over time. It is deliberately **not part of the skill** — `SKILL.md` does not
reference it, so it is never loaded into the orchestrator's context at runtime. It
exists for the maintainer (and future-me) to understand intent before changing the
skill, so that a later edit doesn't quietly undo a decision that was made on purpose.

If you change the skill, add an entry to the Evolution Log below. If you find
yourself about to remove something, check whether it's listed as load-bearing first.

---

## 1. What the skill is for

The problem: a one-shot code review finds *some* bugs, you fix them, and you're left
not knowing whether the fixes are good or whether new ones crept in. Re-reviewing your
own fresh changes is unreliable — the same context that produced the fix tends to bless
it.

The skill drives a repository toward correctness by **looping independent subagents**
through four phases — review → plan → implement → re-review — until a fresh review finds
nothing at or above a blocking severity, or an iteration cap stops it. The agent that
invokes the skill is an **orchestrator**: it coordinates phases and judges the loop's
health; it does not review or fix anything itself.

The single idea that makes this more than "review in a while-loop" is that **iteration
N's review _is_ the independent re-review of iteration N-1's fixes** — performed by a
fresh subagent that has never seen what changed. That structural independence is what
lets the loop converge honestly instead of marking its own homework.

---

## 2. Load-bearing decisions (do not remove without a deliberate replacement)

These are the invariants the whole design rests on. Everything else is a tunable
default. The skill states these as the few things that "should not bend."

### 2.1 Independence of the re-review
The Reviewer is given **only the repository** — never the prior `review.md`, `plan.md`,
or `implementation.md`, and never a description of what changed. Cold eyes every time.

*Why:* this is the entire value proposition. An implementer (or a reviewer primed with
the fix) will rationalise its own work. A cold reviewer reviewing the same code can and
does surface bugs the previous pass missed — this was observed in a real run (see
Evolution Log, field feedback: iteration 2's cold reviewer caught a name-collision bug
iteration 1 missed on essentially the same script).

*Known leak channels we explicitly close* (added after review — see §4): the
`.claude/bugloop/` directory on disk (holds every prior artifact) and git history
(`git log`/`git diff`, where commit messages spell out the last pass's changes by
finding id). The Reviewer brief forbids reading both. Independence is leaky by default;
it has to be actively defended.

### 2.2 The orchestrator coordinates; subagents do the work
Every unit of work — reading code, finding bugs, planning, editing, testing, committing
— belongs to a subagent. The orchestrator spawns, reads summaries, updates state, and
decides.

*Why:* **context hygiene.** Each subagent gets clean, focused context (the reviewer sees
code, the planner sees findings, the implementer sees the plan). If the orchestrator
pulls source files into its own context to "double-check," it both fills the window and
destroys the independence the design is built on.

*The one deliberate exception:* the orchestrator may read across iterations
(`review.md` files, `log.md`, `git log`/`git diff`, run the test command) **to diagnose
the loop's health** — stagnation, oscillation, a stuck subagent. It reads to *decide*,
never to *fix*. The orchestrator is the only component that sees across iterations, so
cross-iteration judgment is necessarily its job.

### 2.3 Git safety
Don't run over a dirty tree or without version control. Each phase commits, so per-pass
commits act as checkpoints the user can review or revert individually.

*Why:* the loop makes autonomous, multi-pass changes. Without isolated, revertable
commits there is no safe rollback and no audit trail.

### 2.4 Don't fake "clean"
Never weaken, skip, or comment out tests, and never suppress findings, to make a pass
look greener than it is. A failing suite is a real signal — that's a halt, not a fix.

*Why:* the whole point is an honest convergence signal. Faking green defeats it silently.

---

## 3. Architecture (summary — see SKILL.md for the operational detail)

- **Phases:** Review (fresh, read-only) → Plan (sees only `review.md`) → Implement
  (sees only `plan.md`, runs tests, commits on green) → re-review (next iteration's
  Review).
- **Artifacts per iteration**, under `.claude/bugloop/iteration-NN/`: `review.md`, `plan.md`,
  `implementation.md`. Plus top-level `status.md` (resume snapshot) and `log.md`
  (append-only event log).
- **Termination, exactly one of:** *Solid* (fresh review, confirmed by a second when a
  fix pass ran, finds nothing blocking), *Cap reached* (max fix passes, blocking
  findings remain), *Halt* (a phase hit something unresolvable).
- **Severity gate:** the loop runs while any finding at/above the block severity
  (default `high`) remains. Lower-severity findings are reported as residual, not chased.
- **State survives compaction:** `status.md` + `log.md` let a resumed session re-enter
  at the recorded phase rather than restarting from iteration 1.

### Why severity-gated termination + a hard cap
A *broad*-scope review (correctness + security + performance + maintainability) never
reaches zero findings — there's always another maintainability nit. So the loop can't
key off raw finding count or it would never stop. It keys off **severity**: run while
anything blocking remains. The **cap** is the independent backstop against thrashing
(stagnation/oscillation that the severity gate alone wouldn't catch). Both are required;
neither alone is sufficient.

---

## 4. Evolution log

Chronological record of intent. Every entry is sourced from the conversation that
produced it: E1–E4 from the original design session (2026-05-29, transcript
`d97e8e15`), E5–E6 from the review-and-hardening session (`59614e91`). Where a change
was driven by something the user explicitly asked for, that's noted as the intent —
those are the decisions most worth preserving, because the *what* in the diff doesn't
reveal them.

### E1 — Initial skill (`ca2532c`, root)
The user's brief was concrete and is worth quoting as the seed of everything: *"use a
sub-agent to review a repo for bugs, then a subagent to create a plan to fix those bugs,
then a subagent to implement the plan, then another subagent to review the code for bugs
again, and keep the loop going until it is solid."* The root commit turned that into the
four-phase loop, the independence rule, the orchestrator/subagent split, git safety, the
severity-gated termination with a hard cap, and the `.claude/bugloop/` state files.

Design decisions made during the build (some proposed and confirmed, some asked for
mid-stream), with their reasoning:

- **Severity-gated termination, not finding-count.** A broad-scope review never reaches
  zero findings, so "until solid" had to mean "no findings at/above a block severity,"
  with a hard iteration cap as the backstop. This is what makes "keep going until solid"
  actually terminate.
- **Per-pass tests + commits.** Tests gate each commit; each pass is a revertable
  checkpoint. (The "until solid" framing also seeded the "clean" language that E5 later
  had to walk back — *solid* never meant *zero findings*, but the early wording blurred
  that.)
- **The orchestrator never does the work itself**, with **one exception: diagnosing the
  loop's own health.** This wasn't in the first draft — the user added it as two
  follow-up points during the build, and it became the "Orchestrator role and when to
  interrupt" section. The orchestrator may read across iterations purely to *decide*
  (stagnation, oscillation, a stuck subagent) and has the duty to pause and tell the user
  the moment continuing won't help.
- **Read-only explorer assumption.** The initial write assumed the harness had a
  read-only "explorer" subagent for reviews. This assumption was flagged even at creation
  and proved wrong in the field — corrected in E6.

### E2 — Adapting the briefs (`7fb81b1`)
Prompted directly by the user: *"it's probably also worth giving the orchestrator some
power to adjust the prompts of the subagents if it feels necessary or would be helpful."*
The first draft had said, in effect, "don't improvise the briefs" — too rigid. Added the
"Adapting the briefs" section to `subagents.md`: the orchestrator may tailor a subagent's
prompt to fit the repo (language, test command, hot areas), respond to the loop's history
(a recurring finding, a known workaround), unblock a stuck subagent, and fold in user
config — **as long as it never crosses** independence, role boundaries, or output
contracts.

*Intent:* give the orchestrator a concrete, bounded lever to fit each phase to the repo.
Re-briefing a subagent is its first move before escalating to interrupting the user; the
invariants mark the line tailoring must not cross. This latitude was generalised into the
stated "judgment over procedure" principle immediately after (E3).

### E3 — Judgment over procedure, made explicit (`33acb74`)
Prompted by the user, and this is the load-bearing rationale for the skill's whole tone,
so it's worth recording verbatim: *"I'd like to make sure the orchestrator has the
freedom to be flexible. It will generally be at least sonnet, and models generally
perform worse when overly prescribed, so I'd like to avoid locking it down too much. It
has the responsibility to make judgement calls and adjust the task as it sees fit."*

The change added the "Judgment over procedure" section to `SKILL.md` and softened the
loop's tone from a numbered procedure (`iteration += 1`, "go to step 1") to "here's the
default shape, adapt it." It also isolated the four genuinely load-bearing invariants in
one place so they stand apart from the adjustable mechanics.

*Intent:* the reason is **not** merely that fixed procedure is brittle across repos — it's
a deliberate stance that **a capable model (Sonnet or better) performs worse when
over-prescribed**, so the skill should hand it judgment and protect only the few things
the loop genuinely can't survive losing. This is the principle that should govern any
future edit: when tempted to add a rule, check whether you're constraining something
load-bearing or just over-specifying something the orchestrator should decide. (E2 had
already opened brief-tailoring; this generalised that stance into a stated principle.)

### E4 — Parallel fan-out (`8838266`)
Prompted by the user: *"I'd also like to explicitly give it permission to use multiple
subagents where it thinks it would be helpful, such as in larger projects."* Allowed a
phase to run as several subagents in parallel ("Scaling out a phase"): slice Reviewers by
area/concern, partition Implementers across non-overlapping files, merge results back into
the single per-phase artifact.

*Intent:* scale to big codebases without abandoning the invariants — and, consistent with
E3, framed as a *permission and judgment call* ("use your judgment on when it earns its
keep"), not a mandate. Crucially, merging the parallel outputs is orchestrator
**coordination**, not "doing the work" — the same as reading one subagent's summary, just
stitched — so it doesn't violate 2.2. (The original fan-out text carried the
"distinct files, no race" commit advice that E5 later corrected.)

### E5 — Review-driven hardening (`af5d6bf`)
A structured self-review of the skill surfaced nine issues. Acted on most; deliberately
left one to judgment. The concrete fixes:

1. **Closed the `.claude/bugloop/` independence leak.** The Reviewer brief now forbids reading
   the `.claude/bugloop/` directory. This was the most serious hole: artifacts sit in the repo
   root, so a cold reviewer scanning the tree would read the prior review and the list of
   what just changed. Independence was leaky by default.
2. **Closed the git-history leak.** The Reviewer brief now forbids using `git log`/`git
   diff`/`git show` to infer recent changes — commit messages reference finding ids and
   describe the fixes, which is exactly what a cold reviewer must not see. (Tension
   acknowledged: per-pass commits are the checkpoint mechanism *and* a leak channel; we
   keep the commits and forbid the reviewer from mining them.)
3. **Baseline test run before the loop.** New precondition: run the suite once up front
   and refuse to start if it's already red, recording the baseline in `status.md`.
   *Why:* otherwise the first Implementer inherits pre-existing failures it didn't cause
   and either halts in confusion or wanders outside its plan.
4. **Fixed the parallel-commit race.** Earlier advice ("distinct files, no race") was
   wrong — concurrent commits race on `.git/index.lock` regardless of which files each
   touches. Now: implementers don't self-commit; the orchestrator makes one commit after
   all return green, or each gets its own worktree.
5. **`.gitignore` handling.** Prefer `.git/info/exclude` (untracked, doesn't dirty the
   tree) over editing tracked `.gitignore`; if `.gitignore` is edited, the orchestrator
   commits it as a setup commit before iteration 1. *Why:* the clean-tree precondition
   would otherwise be violated by our own ignore edit, or it'd get folded into a fix
   commit.
6. **Confirming review before declaring Solid.** A clean review *after a fix pass* is one
   stochastic sample reviewing just-changed code, so it now triggers one more independent
   review before victory. A clean *first* review (nothing changed yet) declares Solid
   directly. *Decision:* implemented as **default-on, skippable** if the user opts for
   speed. (See Open Questions — opt-in vs opt-out is unsettled.)
7. **Cap-counting clarity.** Made explicit that the cap counts plan+implement passes, not
   reviews; the terminating/confirming reviews don't consume a pass.
8. **(Deliberately NOT done) Stagnation detection.** The review suggested prescribing a
   concrete list of conditions that "count as" stagnation. **Rejected on purpose:**
   detecting whether the loop is genuinely stuck is exactly the cross-iteration judgment
   the orchestrator is trusted to exercise (2.2's exception). A hard checklist would
   replace judgment with a brittle rule. The skill keeps stagnation/oscillation as
   orchestrator judgment with examples, not a definition.
9. **Final report / framing.** Added a structured end-of-run status report (outcome,
   fixed, outstanding, things-to-know, commits) and stopped describing the end state as
   the codebase coming back "clean" (it comes back *below block severity*).

### E6 — Field-feedback refinements (`9f2c102`)
After a real run against a ~150-line bash script, the test model wrote a meta-review.
Its points, and how each was handled:

1. **Reviewer agent type was self-contradictory.** The skill had suggested a "read-only
   explorer" subagent, but such agents skim excerpts and miss content past their read
   window — the opposite of a thorough review. *Fix:* recommend `general-purpose` for all
   three roles and enforce the Reviewer's no-edit constraint via its **brief**, not via a
   weak agent type.
2. **Test-less mode rebuilt validation from scratch every pass** (slow, unauditable, the
   orchestrator had to trust the implementer's word). *Fix:* in test-less mode the first
   Implementer commits a persistent validation script (e.g. `tests/run.sh`) recorded as
   the `test_command`; later passes extend it. Validation becomes incremental, committed,
   and directly re-runnable by the orchestrator.
3. **"Solid" was being read as "pristine."** It only means no *blocking* findings. *Fix:*
   the residual medium/low count is now mandatory on the outcome line and in the report.
4. **First-pass coverage lottery.** A single LLM review is non-deterministic; iteration 1
   can miss a real bug. *Fix (as guidance, not a config knob):* optionally run redundant
   reviewers over the *same full scope* and merge, most valuable on iteration 1; treat
   the first finding set as an incomplete floor. (See Open Questions.)
5. **Planner made architectural choices invisibly** (picked one of the review's suggested
   directions with no record). *Fix:* the Planner now records which approach it chose and
   one line of why, **inside `plan.md`** — chosen over a separate `decisions.md` to keep
   the machinery light. (See Open Questions.)
6. **Borderline mediums got "fixed" needlessly.** *Fix:* the Planner brief now says a
   finding the review itself calls borderline/minor doesn't earn a code change just for
   being on the list — leave it as residual.
7. **Brief-leak from the orchestrator's own framing.** The tester primed each Reviewer
   with a paragraph describing intended behavior — biasing the cold review and, repeated
   identically each pass, acting as a soft shared-context channel. *Fix:* a caution in
   "Adapting the briefs" — inject durable facts only; let the Reviewer infer intent from
   code/tests, or point it at the spec/README rather than narrating intent.
8. **No "small target" mode** — full machinery is disproportionate for a small script.
   *Fix:* a "Scaling down" section (fewer iterations, correctness-focused scope, no
   fan-out) complementing "Scaling out," invariants unchanged.

### E7 — Trim redundancy to match the skill's own ethos
An overall review observed that the skill had grown to ~396 lines and was stating its
core rules five-to-seven times each (independence ×7, coordinate-don't-do-the-work ×5).
That repetition is itself a mild contradiction of E3's principle: hammering a capable
model with the same rule repeatedly signals distrust and is the over-prescriptive
register the skill is supposed to avoid. A **conservative** trim followed (the framing
and all reference material were already sound, so this targeted redundancy only, not
thoroughness):

- **Removed the Anti-patterns section.** Of its seven bullets, five were verbatim
  restatements of rules stated elsewhere (independence, coordinate-don't-work, cap
  required, don't-fake-clean, don't-restart-on-resume). The two with unique behavioral
  content were folded in: "verbose narration" into the loop's lightweight-orchestrator
  paragraph, "looping on style" into the `block severity` config bullet.
- **De-duplicated coordinate-don't-do-the-work.** The point-of-use reminder in the loop
  now references the canonical "Orchestrator role and when to interrupt" section instead
  of re-explaining the health-check exception.
- **Fixed two content gaps found while reading:** the confirming review (E5/#6) had no
  home in the state model — it's now specified as a review-only iteration that consumes
  no fix pass and resumes cleanly; and a stray "clean" (the wording E5 had walked back
  elsewhere) was corrected to "solid (no blocking findings)."

*Intent:* shorter **and** more faithful to E3 — no information was lost, only repetition.
Reference material (`state.md` formats, the copy-ready briefs) was deliberately left at
length: it's data the model consumes, not over-prescription of judgment. The guard for
future edits: prefer one clear canonical statement plus pointers over restating a rule in
every section that touches it.

### E8 — Move the workspace under `.claude/`
The loop's state directory was renamed from `.bugloop/` to `.claude/bugloop/` at the
user's request, to namespace it under the conventional `.claude/` directory rather than
litter the repo root. Purely a path change — no behavioural difference. The VCS-exclude
guidance (`.git/info/exclude`) and the independence rule (the Reviewer must ignore the
workspace directory) carry over unchanged to the new path. This doc and the skill files
use `.claude/bugloop/` throughout; the original `.bugloop/` name is recorded here for
provenance, since earlier entries (E4, E5) describe changes that landed under the old name.

### E9 — Surface Planner approach choices in the final report
A follow-up review caught a loose end from E5/#5: the Planner now records which approach it
took and why, inline in `plan.md`, but the Final Report's "Things to know" never said to
surface that — so for anyone who reads only the report, the intent vanished. Added one
clause to the "Things to know" bullet: include any non-obvious approach choices the Planners
recorded. Closes the loop on E5/#5 — the decision is now captured *and* delivered.

---

## 5. Open questions / deferred decisions

Things considered but intentionally left unsettled. Listed so a future change can pick
them up knowingly rather than re-discovering them.

- **Confirming review: opt-out vs opt-in.** Currently default-on (run a second review
  before declaring Solid after a fix pass), skippable for speed. The alternative is
  default-off, opt-in. Trade-off: every successful run pays one extra full review pass vs.
  weaker termination confidence. Unresolved.
- **Architectural decisions: inline vs dedicated log.** Fork-in-the-road choices are
  currently captured inline in `plan.md`. A dedicated `decisions.md` would be more
  auditable on larger runs but adds an artifact and weight. Chose inline for now.
- **Redundant reviewers: guidance vs config knob.** Running N reviewers over the same
  scope is currently guidance the orchestrator spends where coverage matters. Could be
  promoted to an explicit `reviewers-per-iteration` configuration argument if it proves
  worth standardising.
- **Two-consecutive-clean as a hard rule.** The confirming review is a soft form of
  "require two clean reviews." Whether to make N-consecutive-clean a configurable,
  enforced termination requirement is open.

---

## 6. How to maintain this document

- One entry per meaningful change, appended to the Evolution Log, written as *intent*
  ("why") not just *what* — the diff already records the what.
- When a change resolves an Open Question, move it from §5 into the relevant Evolution
  Log entry with the decision and reasoning.
- Treat §2 (load-bearing decisions) as the safety net: before removing or weakening
  anything there, write down what replaces the property it was protecting.
