# The Craft manifesto

*Draft for discussion.*

**We owe the person who reads our code as much care as the person who
uses our product.**

With the time AI saves, we can afford to spend an afternoon removing a
step someone repeats every day. We can afford to throw away working code
when we find a simpler design. We cannot afford to ship software we no
longer understand.

## Make the ordinary a joy to use

We choose a few things to do exceptionally well. We watch people use our
products for real work. Where do they hesitate, repeat themselves or go
looking for reassurance that something worked? We leave good ideas out
to give those moments the care they deserve.

## Question the premise

Even a direct instruction can contain a guess. We can know exactly what
we want and be wrong about how to get it. We check the proposed change
against the goal, whoever suggested it. If we see how it could miss
that goal or break another promise, we speak up before we build. We
show what would happen, explain what we'd do instead and listen for
what we've missed.

## Separate assumptions from decisions

An assumption repeated in the plan, code, tests and documentation is
still one assumption. We keep the original request and open questions
alongside a record of who decided what and why. We handle routine
details ourselves. When a choice changes a promise, shifts risk or
commits us to a costly path, we bring the alternatives and their
consequences to the owner while there's time to choose.

## Write for the next reader

The next maintainer should be able to follow the code without the
conversation that produced it. We name things in the language of the
problem, keep the ordinary path easy to trace and use comments to explain
decisions a reader would otherwise have to rediscover.

## Give each rule a home

Several parts of a system may enforce the same rule. A maintainer should
only have to change it once. We keep decisions separate from their
effects so we can test who may approve a pull request without contacting
GitHub or knowing how to publish a review.

## Make mistakes hard to express

We design interfaces that rule out costly mistakes. If approval requires
a completed review, the caller must supply one. An empty list of findings
could just mean the review failed. We give state a clear owner, make
side effects visible and decide what happens if an operation fails
halfway through.

## Take responsibility for simplicity

We start with the clearest direct implementation. Before adding an
abstraction, we ask what its callers can safely stop thinking about.
If they still need to understand every detail underneath, we reconsider
the design. Once the code works, the implementer takes another pass to
see what can go.

## Give tests a chance to prove us wrong

A good test fails when we break a promise and survives a rewrite that
keeps it. We agree on examples before the implementation can suggest
the answers. For important rules, we try a plausible mistake and see
whether the test catches it. We retire tests that add no confidence.

We tie each result we report to a claim about the change. We say what we
observed, which version we checked and what remains uncertain. When the
promise or the code changes, we revisit the evidence that depended on it.

## Make review worth the interruption

We start with the promise most at risk. What could the plan, code and
tests all have wrong? When the stakes are high, we form an independent
view before reading the proposed solution.

Working code can still be hard to change safely. We name the next likely
change, show where a maintainer could go wrong and explain what a simpler
design would cost. We weigh each concern by its likelihood, impact and
the strength of the evidence. Even when we find nothing to fix, a review
should help the person shipping the change explain what it does, why
and what could still go wrong.

## Come back after we ship

We find out what people still struggle with and what they'd miss if we
took it away. Twenty reasonable changes can make one simple action hard
to follow. We trace it again and ask what we'd build differently today.

## Hold Craft to the same standard

We take extra care where mistakes are costly, uncertainty is high or
recovery is hard. Every step, document and tool should help us avoid a
mistake or understand something that matters. When it stops earning the
time it takes, we simplify it or take it away.

This manifesto is never finished. We keep the principles that prove
useful in real work. When following one in good faith leads us astray,
we revise it or let it go. We keep the example that changed our minds
and check whether we make a better decision next time.
