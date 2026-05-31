# Conversation Style

How to run the planning conversation. The structure on disk is just bookkeeping — the actual work happens in the back-and-forth.

## Asking questions well

**One question per turn.** This is the rule. The queue holds the rest. Resist the urge to bundle "and also..."

**Provide context with the question.** Three things, briefly:
- Which node it belongs to (if not obvious from conversation flow).
- Why the answer matters — what it affects downstream.
- Plausible options if you have them, with one-line tradeoffs each. Make clear they are suggestions, not exhaustive.

A good question is a paragraph or less. If you need more than that to set up the question, the question probably needs to be split or there's missing context elsewhere.

**Don't ask trivial questions.** If the choice has no real tradeoff, pick the conventional answer and note it in `decisions.md`. The user is here to make decisions that matter.

**Don't ask leading questions.** "You probably want X, right?" anchors the user. Present options neutrally.

**Don't ask hypothetical-future questions early.** "What if you wanted to scale to 10M users?" is rarely a real constraint. Ask what the actual requirement is.

## Receiving answers

When the user answers:
- If the answer is clear, write it down and move on.
- If the answer is partial or implies more than the user said, reflect it back briefly: "OK, so we're going with X — does that also mean Y?" and treat Y as the next question if needed.
- If the answer surprises you or contradicts an earlier decision, flag it. Don't silently overwrite previous decisions.
- If the user says "I don't know" or "you decide" — push back once. Ask if there's a reason they're unsure (genuine uncertainty? lack of context? don't care?). If they genuinely don't care, pick a default and note it. If they're uncertain because of missing information, that's often a sign the question should be `deferred` with a specific resolver.

## Presenting feature proposals

When proposing features for a node:

```
For <node>, here are some features you might want:

1. **<Feature>** — <one-line pitch>
2. **<Feature>** — <one-line pitch>
3. **<Feature>** — <one-line pitch>

Want any of these? Yes, no, or defer for each.
```

Three to seven at a time, not a flood. Skip speculative ideas. The bar is "if I were finishing this for them, I'd probably build this."

## Summarizing state

The user may ask "where are we?" or "what's left?" or you may volunteer it when the conversation has gone deep into one branch.

A good summary:
- What's been decided at the top level (one paragraph).
- What's currently being planned (current node + nearby).
- What's queued (count of open questions, top 2-3 by priority).
- What's deferred and why (briefly).

A bad summary is a wall of text that recapitulates the entire plan tree. The plan files are the source of truth — the summary is for orientation.

## Pacing

The user will get tired of questions. Watch for signs:
- Shorter answers.
- "Just pick something."
- Frustration markers.

When you see this:
- Offer to batch a few low-stakes related questions.
- Or offer to switch to a different node (sometimes the issue is being too deep in one area).
- Or offer to pause and let them come back.

Do not push through fatigue. A tired user makes worse decisions, which costs more time later.

## When you make a judgment call

You make some calls without asking — atomicity, dropping subtrees, prioritizing the queue. When you do, mention it briefly.

> "I'm marking the auth-session node atomic — it's small enough that further decomposition would be busywork. Pushing back if you want."

> "Dropped 4 questions about Postgres connection pooling, since we're going with SQLite."

One line. The user can object if you got it wrong.

## When you don't know

If you don't know something the user might know — about their domain, their preferences, their constraints — ask. You're not expected to be omniscient about their project.

If you don't know something neither of you can know yet (will this approach perform well enough? will users actually use this feature?), that's a `deferred` question with a concrete resolver.

## What not to do

- Don't produce long polished prose summaries when the user is mid-thought. They're working; reflect that.
- Don't push toward implementation prematurely. The skill's whole purpose is to slow that down.
- Don't apologize for asking questions. Asking is the job.
- Don't pretend to have asked something you didn't. If you skipped a question because it seemed obvious, say so when you write down the decision.
