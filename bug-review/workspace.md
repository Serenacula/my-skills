# Workspace, formats, and the report

All review state lives in `.claude/bugreview/` at the repo root. It holds the per-lens findings, the merged candidate set, the verification evidence, and the final report. It exists so the review survives a compaction or interruption and can be resumed without re-running finished work, and so the orchestrator has the material to compile the report.

Keep `.claude/bugreview/` out of version control so it never lands in a commit or dirties the tree. Prefer `.git/info/exclude` (local, doesn't modify the tracked `.gitignore`). This skill never commits anything itself.

## Directory layout

```
.claude/bugreview/
  status.md                 phase, lenses run, config, state
  lenses/
    correctness.md          one file per lens — raw findings
    security.md
  candidates.md             merged, de-duplicated candidate findings (with source lenses)
  verification/
    F-03.md                 per-finding evidence (or batch files), one verdict each
    ...
  report.md                 the compiled deliverable
```

## status.md

A small snapshot the orchestrator overwrites at each phase transition; first thing to read on resume.

```markdown
# Bug-review status

- phase: verify            # review | verify | compile | done
- lenses: correctness, security/robustness
- scope: correctness + security + robustness
- verification: reproduce-where-possible
- build_test: cargo test    # how to run the repo, or "non-runnable"
- repo_git_clean: yes        # starting tree state, to confirm non-mutation at the end
- state: running            # running | done | paused
- note: <one line if paused — why>
```

## Lens file (`lenses/<lens>.md`)

```markdown
# Lens: correctness — findings

### F-01 · high · correctness
- location: src/parser.rs:142
- description: off-by-one drops the last record when input lacks a trailing newline
- why: silent data loss on a common input shape
- conditions: any input whose final line has no trailing '\n'
- direction: include the final segment when the buffer doesn't end in '\n'
```

Ids are per-lens (`F-01`…); the orchestrator renumbers on merge so the candidate set is unique.

## candidates.md

The merged set the Verifiers work from. Each candidate carries which lens(es) raised it — agreement is a useful prior, never a substitute for verification.

```markdown
# Candidate findings (merged)

### C-07 · high · correctness · lenses: correctness, security
- location: src/parser.rs:142
- description: off-by-one drops the last record when input lacks a trailing newline
- conditions: input whose final line has no trailing '\n'
```

## Verification record (`verification/<id>.md`)

```markdown
# C-07 — verdict: verified (reproduced)

- method: reproduced
- evidence: wrote .claude/bugreview/verification/c07_repro_test.rs exercising parse() on
  "a\nb" (no trailing newline); observed 1 record returned, expected 2.
  command: `cargo test --test c07_repro` → FAILED (assertion: 1 == 2)
- severity (confirmed): high
- notes: empty input still correctly yields 0 records; the bug is specifically the
  missing-final-newline case.
```

Verdict is one of **verified** / **unverified** / **refuted**. For `verified`, record the **method** (`reproduced` or `traced`) and concrete evidence. For `unverified`, record what was tried and why it's inconclusive. For `refuted`, record why it isn't a bug.

## report.md — the deliverable

The compiled report. Lead with the bottom line; separate proven from suspected; never let an unverified finding masquerade as confirmed.

```markdown
# Bug review — <repo> — <date>

## Summary
- lenses run: correctness, security/robustness
- verification: reproduce-where-possible (runnable repo)
- verified bugs: 3 (1 critical, 2 high) · unverified: 2 · refuted: 4
- repo left unmodified: yes (git tree clean, matches start)

## Verified bugs
Ranked by severity. Each is substantiated — a reader can re-check the evidence.

### V-1 · critical · correctness · src/parser.rs:142
- what: off-by-one drops the last record when input lacks a trailing newline
- impact: silent data loss on a common input shape
- evidence (reproduced): `cargo test --test c07_repro` → FAILED, returned 1 record, expected 2
- found by: correctness + security lenses
- suggested direction: include the final segment when the buffer doesn't end in '\n'

## Unverified (suspected, not confirmed)
Real-looking but not substantiated — listed so they aren't lost. Worth a human look.

### U-1 · medium · concurrency · src/cache.rs:88
- what: possible race on the shared map under concurrent writers
- why unverified: couldn't construct a deterministic repro; the path is plausible but timing-dependent

## Refuted (checked, not bugs)
Brief, so they aren't re-raised.
- src/io.rs:30 — "unhandled error" — the error is handled by the caller two frames up.

## Coverage notes
- examined: all of `src/`. Not examined: generated code in `src/gen/`, vendored deps.
- caveats: repo's own test suite was red at the `network` tests (pre-existing); reproductions avoided that area.
- areas a human should still eyeball: the unsafe block in `src/ffi.rs` (reasoned about, not exercised).
```

## Severity scale

- **critical** — data loss, security hole, crash on common input, corruption.
- **high** — wrong results, unhandled error path, race, security weakness in a real scenario.
- **medium** — bug on an uncommon path, notable resource issue.
- **low** — minor or speculative; include only if it's a genuine (if small) bug, not style.

## Resumption

On invocation, if `.claude/bugreview/status.md` exists with `state: running`, resume from `phase`:

- `phase: review` — run any lens whose `lenses/<lens>.md` is missing; skip those already written. When all lenses are present, merge into `candidates.md` and advance.
- `phase: verify` — verify only candidates without a `verification/<id>.md`; skip those already done.
- `phase: compile` — (re)build `report.md` from the verification records.

Don't re-run finished lenses or re-verify settled findings. If `state: paused`, report the `note` and ask how to proceed.
