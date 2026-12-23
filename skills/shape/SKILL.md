---
name: shape
description: Shape a feature, bug fix, or code change before editing. Use when a request includes a proposed fix to verify, unclear behaviour, product trade-offs, or non-trivial design choices.
---

# Shape a change before coding

Clarify the problem, check the premise against the codebase, agree on
observable behaviour, and compare the smallest viable approaches — without
modifying production code.

## Judge proportion first

Read the project's guidance and the relevant code before deciding how much
shaping this needs.

- If the request is small, unambiguous, reversible, and its premise holds up
  in the code, skip the rest of this skill: state what you verified in a
  few lines and offer to make the edit directly.
- Otherwise, work through the sections below. Do not edit code while shaping.

## 1. Separate the goal from the proposal, and question the premise

Preserve the original report or goal as stated. Do not rewrite it to match
a guessed mechanism.

If the request proposes a cause, location, or fix, verify it against the
actual code and existing product promises:

- **If it misses the goal or breaks another promise**, lead with a
  **Premise check**. Trace the concrete code path to show what would
  happen, explain what you would do instead, and note what context you may
  be missing from the owner.
- **If the premise fails completely** (for example, the issue does not occur
  where described or the goal is already met), stop after explaining what
  you found and ask how to proceed instead of drafting a full approach.
- **If it holds up**, confirm why in 1–2 sentences grounded in the code and
  move on. Do not straw-man a sound proposal into a naive version just to
  push back, and do not ask the owner to settle facts the codebase already
  answers.

If the request is one step of a bigger plan, find what the whole plan
depends on, such as whether anyone will want the result. If nobody has
tested that and this step won't, suggest the cheapest way to find out
first. A mock-up or one case done by hand is often enough.

## 2. Define the promised behaviour (solution-free)

Keep this section self-contained and free of internal files, symbols, or
the chosen implementation so an owner can judge it directly and an
independent test designer can use it verbatim without seeing the fix. Do
not refer back to code traces from the Premise check.

- **Who notices and what changes.** Name the user or caller affected, the
  existing promises that must stay intact, and any moment where someone
  returning to the product might hesitate or wonder whether it worked.
- **Concrete examples.** Use a compact table or short list of 3–5
  observable cases: an ordinary case, a boundary case where the outcome
  changes, and a failure or plausible shortcut worth catching. Express
  outcomes as what the user or caller observes; mark any outcome that
  depends on an open decision rather than baking your preference in.
  Before you say something happens today or stays the same, trace it in
  the code. If the code does something else, treat the difference as an
  open decision.
- **Facts, assumptions, and open decisions.**
  - Cite sources for settled facts and prior decisions (docs, issue, owner
    message, observed behaviour).
  - Label unverified assumptions explicitly so repetition cannot turn them
    into decisions.
  - Escalate an open question only when the answer changes a user-visible
    promise, shifts risk, or commits to a costly path. State the options in
    the owner's terms, your recommendation, the strongest alternative, and
    the cost of leaving things as they are. Decide routine, reversible
    details yourself.

## 3. Compare approaches (code-informed)

Ground the design in the codebase without repeating what you already wrote
above:

- **Where the decision has consequences.** Identify the boundary where
  acting too late or in the wrong place causes harm, and where the rule
  belongs so maintainers only change it once.
- **What the rule needs there.** Check that the code at that boundary can
  get every input the rule depends on. Name any lookup or dependency the
  change must add and say what happens if it fails, so approving the
  approach covers them too.
- **Smallest viable design.** Prefer the clearest direct edit over a new
  abstraction unless a rule is actively drifting across call sites or a
  weak boundary makes a costly mistake easy to express. State what you are
  deliberately leaving out.
- **Strongest alternative.** Name the main alternative and its trade-off.
  If an open product decision strongly shapes the design, keep this
  section brief and sketch how the options differ rather than designing one
  in full prematurely.
- **How we'll prove it works.** Say how to observe the promised examples
  (reproducing the failure first for a bug), name at least one plausible
  wrong implementation the checks should reject, and note what remains
  untested.

## Output structure

Keep the reply under about 600 words, so a maintainer can read it in a
minute or two. If it runs over, cut details you can decide yourself. Write
for someone who hasn't read the code or the design notes today: say what a
thing is before you use its internal name.

1. **Premise check** *(lead with this when a fix or diagnosis was proposed;
   1–2 sentences if sound, concrete trace if flawed; omit if none was
   proposed).*
2. **Promised behaviour** *(goal, UX notes, compact examples, facts vs.
   assumptions, open decisions).*
3. **Approach** *(boundary and rule home, smallest viable design,
   alternative, what's left out, verification plan and plausible mistake to
   catch).*

End with only the specific premise disagreement or open decisions that need
the owner's call — or, if everything is settled, ask whether to proceed.
