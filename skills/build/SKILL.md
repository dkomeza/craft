---
name: build
description: Write a code change that is easy to review and easy to change later. Use to implement a feature, fix or refactor whose behaviour is clear or already agreed. Covers where code belongs, how it should read, a focused diff and tests that catch real mistakes. Shape the change first when behaviour is unclear, trade-offs are open or a proposed fix needs checking.
---

# Build a change

Working code is half the job. A reviewer should be able to follow the
change without asking you about it, and the next person should be able to
extend it without understanding the whole system first. Write for both of
them from the first line.

## Finish the change

Read the project's guidance and the code involved, then carry the change
through to working, tested code.

- **Small and clear:** for a wording fix or an isolated correction, make
  the edit, check it and report in a line or two. Skip the rest.
- **Settle details yourself.** You'll find missing inputs, extra wiring and
  choices between designs. Look for the answer in the code, take the
  simplest option that keeps today's promises and mention it in your reply.
- **Ask first only when a wrong guess would be costly:** the answer would
  break a promise to users, shift risk or be hard to undo, and neither the
  request nor the code settles it. Give the owner concrete options.

## 1. Decide where the code belongs

Code in the wrong place stays hard to change however well it reads.

- **Follow the path that exists today.** Trace it from the entry point to
  the effect. Put a decision before the point where it has consequences.
- **Look for the rule before you write it.** If the codebase already
  decides this somewhere, use that. If a second place now needs it, move it
  somewhere both can call, in this change. Never leave two copies that have
  to agree. Keep two rules apart when they only happen to match today.
- **Follow conventions, question patterns.** Match the project's layout,
  naming, formatting and tools. Before you copy how nearby code *works*,
  apply the test below.
- **Try the next likely change in your head.** Which files would someone
  touch to add another case or adjust the rule? If the answer is several
  that must stay in step, choose a better home. Don't build that next
  change now.

### Don't spread a bad pattern

The nearest file is an example, not a standard. A pattern can be everywhere
because it was copied, and your copy makes it look even more like the rule.
Before you repeat one, ask whether you'd defend it in review if this were
the first time it appeared. Watch for code that hides failures, repeats a
rule, weakens types or leaves nobody owning the state.

If you wouldn't defend it:

- **Write the new code the better way,** and keep the point where it meets
  the old code small and clear.
- **Leave the existing copies alone** unless this change depends on them. If
  the old pattern would make your change wrong, fix that part and say so.
- **Tell the owner.** Say where the pattern is, what it could cost and which
  example to follow from now on. Suggest a line for the project's guidance
  so the next person or agent doesn't copy the old one.

If the project chose the pattern on purpose, follow it and raise your
concern. If it's only a matter of taste, follow the project.

## 2. Write code people can follow

**Keep the ordinary path visible.** A function should read in the order
you'd explain it. Return early when the remaining work doesn't apply, and
nest only when it shows what belongs together. Break up a function when a
reader has to hold several unrelated things in mind. Don't scatter one
idea across a chain of tiny helpers.

**Separate deciding from doing.** Put the rule in a function that takes
plain values and returns an answer. Leave network calls, storage and
clocks to its caller. The rule can then be read and tested on its own.

**Name what matters.** Use the language of the problem and include the
distinction a reader could get wrong: `reviewedSha` or `headSha` instead of
`sha`, `timeoutMs` instead of `t`. If you'd have to explain a name, change
the name.

**Make wrong states hard to write.** Give failure, timeout and "nothing
found" different types or outcomes. Avoid boolean arguments that callers
can't read and optional fields that are only valid in certain
combinations.

**Make state and failure explicit.** One place owns each piece of state.
Side effects are visible from the function's name or signature. Decide what
happens when an operation fails halfway, and never swallow an error to keep
the code tidy.

**Make abstractions earn their place.** Start with direct code. Add a
layer, option or interface only when it lets callers stop thinking about
something today. One caller and a guess about the future aren't enough.

**Comment on why.** Record a constraint or decision the code can't show.
Delete comments that repeat the line below them.

For example, this works, but a reader can't tell a clean review from one
that never finished, or test the rule without GitHub:

```ts
async function finish(sha: string, findings: Finding[]) {
  if (findings.filter((f) => f.level > 2 && !f.done).length === 0) {
    await github.approve(sha);
  } else {
    await github.requestChanges(sha, findings);
  }
}
```

Here the rule has a name and a home, and a timeout can't pass for approval:

```ts
type ReviewOutcome =
  | { kind: "completed"; reviewedSha: string; findings: Finding[] }
  | { kind: "timedOut"; reviewedSha: string };

function verdictFor(outcome: ReviewOutcome): Verdict {
  if (outcome.kind === "timedOut") return "incomplete";
  return outcome.findings.some(isUnresolvedBlocker)
    ? "changesRequested"
    : "approved";
}

async function publishReview(outcome: ReviewOutcome) {
  await github.postReview(outcome.reviewedSha, verdictFor(outcome));
}
```

It's longer, and that's fine. Aim for less to work out, not fewer lines.

## 3. Keep the change reviewable

- **One purpose.** Every changed line should serve the request. Mention
  unrelated problems in your reply instead of fixing them here.
- **Separate moving from changing.** When you need to restructure first, do
  it as a step that keeps behaviour the same. If you're committing, give it
  its own commit.
- **Split what's too big to review.** Suggest parts that each work and make
  sense alone. Don't shrink a diff by packing more into each line.

## 4. Give tests a chance to prove you wrong

- **Test what the user or caller observes,** at the boundary where the
  promise holds. Use real local components where the risk lies in how they
  work together, and fakes for external services.
- **For a bug, watch the test fail first.** If you can't reproduce it, say
  why.
- **Try a plausible mistake** for each important rule: weaken it, move it
  too late or take the obvious shortcut. Check that a test fails for the
  right reason, then restore the code.
- **Keep them readable.** A refactor that keeps the behaviour should leave
  them passing. Merge tests that add no confidence.

## 5. Review your own diff

Once it works, read the whole diff as someone who has never seen the task.
Fix what you find:

- Can you follow the ordinary case from input to outcome in one pass?
- Does any rule, condition or constant now exist in two places?
- Would you have to explain a name, branch or parameter in your reply?
  Make the code say it instead.
- Did you copy anything from nearby code that you wouldn't defend on its own?
- What can go without losing a real boundary or a test? Look for wrappers,
  options, leftovers and unused paths.
- Could the next person make a mistake here that a type or a better
  boundary would prevent?

Then rerun the tests, type check and lint on the final code. If the usual
command isn't available, run the tools behind it directly.

## Your reply

Keep it short enough that the owner could explain the change afterwards:

1. **What changed:** the new behaviour, where the rule lives and why there.
   Point the reviewer to the part that most deserves their attention.
2. **How you know:** what you checked on the final code and the mistake the
   tests caught.
3. **What to know:** design trade-offs, anything untested, and problems or
   bad patterns you left alone. Skip it if there are none.
