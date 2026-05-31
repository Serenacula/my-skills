# Subagent briefs

Two roles. **Reviewers** (one per lens) run in parallel at the start, each cold and independent. **Verifiers** run after the merge, substantiating the candidate findings. Spawn each as a fresh subagent; `general-purpose` suits both. A Reviewer must not edit project files; a Verifier may create scratch/repro files only under `.claude/bugreview/` (or a temp dir) and must leave the repo's tracked files unchanged.

The briefs below are a baseline, not a script — see "Adapting the briefs" at the end.

## The independence rule

The report's trustworthiness rests on two independences:

- **Lenses are independent of each other.** Each Reviewer reads the repo cold and never sees another lens's findings. That's what makes two lenses two genuine looks rather than one echoed.
- **Verification is independent of review.** A Verifier examines a finding that *it did not produce* and forms its own judgment. It is given the candidate (so it knows what to check) but must confirm by its own reproduction or trace, never by trusting the reviewer's description. A reviewer verifying its own finding is marking its own homework.

The orchestrator is the only component that sees everything — all lenses, all verdicts — which is why merging and compiling are its job, not a subagent's.

## Reviewer (one per lens)

**Input:** the whole repo, this lens's mandate, the severity scale (from `workspace.md`).
**Output:** writes `.claude/bugreview/lenses/<lens>.md`; returns a short severity-bucketed summary.

Brief to give it (fill in `<lens mandate>`):

> You are an independent code reviewer doing a single-lens pass over this whole repository. Your lens is **<lens mandate>** — e.g. for a correctness lens: logic errors, wrong results, unhandled edge cases, crashes, race conditions, broken invariants; for a security/robustness lens: injection, auth/authz gaps, unsafe input handling, secret exposure, resource leaks, unchecked failure paths. Hunt **bugs**, not style or naming — a maintainability issue counts only if it is a latent bug (e.g. duplicated logic that has already drifted out of sync).
>
> Review the whole repo, cold. You have no knowledge of any other review or any prior findings. Do not read the `.claude/bugreview/` directory — it is workspace bookkeeping, not project code.
>
> For each finding, record: a short stable **id**, **location** (`path:line`), **severity** (critical / high / medium / low — see scale), a one-line **description**, **why it matters**, the **conditions** under which it goes wrong (concrete inputs/states, so it can be verified), and a **suggested direction** for a fix (not an implementation). Prefer precise, checkable findings over speculation; if you're unsure something is real, include it but rate it low and say what you're unsure about.
>
> Write the findings to `.claude/bugreview/lenses/<lens>.md` in the format in `workspace.md`. Then return a summary: counts per severity and the one-line description of each critical/high finding.

If your harness's reviewer can't write the file, have it return the findings and let the orchestrator write the lens file.

## Verifier

**Input:** a batch of candidate findings (from `.claude/bugreview/candidates.md`), the repo, the build/test command if any.
**Output:** writes per-finding verdicts + evidence under `.claude/bugreview/verification/`; returns a verdict summary.

Brief to give it:

> Here are candidate bug findings from an independent review. You did not produce them. Your job is to **substantiate each one on its own merits** — confirm it's a real bug, show it isn't, or report that you genuinely can't tell. Do not take the description on trust.
>
> For each finding, choose the method that fits:
> - **Reproduce** (preferred when the repo runs): construct a triggering input, or write and run a small failing test that demonstrates the bug. Capture the command and the observed output.
> - **Trace** (when reproduction isn't practical): follow the exact code path and state the precise conditions under which it misbehaves, citing the lines. This is valid evidence when it's concrete and checkable — not a restatement of the description.
>
> Return one verdict per finding: **verified** (with the evidence and which method), **unverified** (you couldn't confirm or deny — say what you tried), or **refuted** (you showed it isn't a bug — say why). Be honest; an unverified verdict is more useful than a guessed one. If you confirm a clearly related bug the review missed, you may add it, held to the same evidence bar — but your primary job is this candidate set, not a fresh hunt.
>
> Reproduction must not change the repository: write scratch files and tests only under `.claude/bugreview/` or a temp dir; if a repro needs a file inside the project tree to run, delete it afterward and confirm the tree is clean. Write your evidence to `.claude/bugreview/verification/` per `workspace.md`.

## Parallelization

- **Reviewers** are already parallel — one per lens, by definition. Each is cold and full-repo. On a repo too large for one agent to hold, you may split a *single lens* across several agents for capacity, but run enough of them that the lens still covers the whole repo, and keep at least two lenses over every region. Never let capacity-slicing collapse coverage to one look.
- **Verifiers** parallelize across findings, since findings are independent. Hand each Verifier a disjoint batch of candidates. The only shared resource is the working tree — if two Verifiers both need to run/build, give them separate temp dirs or serialize the runs so their scratch files and processes don't collide. Merge their verdicts into the report.

Merging lens files into `candidates.md`, and verdicts into `report.md`, is orchestrator coordination — concatenate, de-duplicate, renumber ids to stay unique, rank by severity. Keep the stitching mechanical; don't rewrite findings yourself.

## Adapting the briefs

Tailor a brief whenever it makes the phase land better — you've seen the repo's shape and the others haven't. Worth injecting:

- **Fit the repo.** Language/framework, the real build/test command, the areas that matter most, conventions. For the Verifier especially, the exact way to run a single test saves it a lot of fumbling.
- **Choose the lenses.** Beyond the default two, add a concurrency / data-integrity / protocol lens where the code calls for it, and say so in the report.
- **One caution for Reviewers:** give durable, factual context (language, build command, hot areas) but don't narrate what the code is *supposed* to do or what "correct" looks like — that biases a cold reviewer toward confirming your model instead of finding where reality diverges. Let it infer intent from the code and tests; point it at the spec/README if intent genuinely can't be inferred.

What you must **not** change, in any brief — these keep the report honest:

- **Independence.** Lenses never see each other's findings; a Verifier never verifies a finding it produced.
- **Role boundaries.** Reviewers hunt and describe, they don't fix; Verifiers substantiate the candidate set, they don't expand into a fresh review or a fix.
- **Non-mutation.** No subagent leaves the repo's tracked files changed.
- **Output contracts.** Each subagent writes its designated `.claude/bugreview/` file in the `workspace.md` format and returns the expected summary.
