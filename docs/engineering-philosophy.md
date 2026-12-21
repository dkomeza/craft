# Craft’s engineering philosophy

*Draft for discussion.*

**We owe the person who reads our code as much care as the person who
uses our product.**

Imagine pushing a fix to a pull request and coming back to the words
“Review complete.” Did that review include your fix? You open the
activity log, compare timestamps and make a guess.

Now imagine opening the code to answer the same question. You find
`publish(sha, result)`. Does `sha` identify the commit that triggered the
job, the one we checked out or the latest commit when the review ended?
They usually agree. Someone pushing a fix during a review is exactly when
the difference matters.

We'd spend the afternoon making the answer obvious in both places. Another
way to start a review can wait.

We can produce software faster than we can understand it. We can also
use that speed to try several designs for the same interaction, find an
example that breaks a rule we thought was clear or remove an abstraction
and see what gets harder.

The person responsible for shipping a product should be able to explain
what it will do, why that is the right trade-off and where our confidence
ends. The person maintaining it should be able to follow the behaviour
through the code and see how to change it. When either person is losing
that ability, we can afford to slow down.

We judge our work by four questions. Each needs its own evidence.

## Are we building the right thing?

### Start with the person who will notice

Before choosing a solution, understand who is trying to do what, what
gets in their way and why it matters. Learn which promises the product
already makes. Say what should change and what people must still be able
to rely on afterwards.

Choose the few things the product should do exceptionally well. A feature
we build in an afternoon can ask for people's attention for years. Before
adding it, ask who would benefit and what we'd leave unfinished to make
room for it. Be willing to leave a good idea out.

Consider a pull request author waiting for a review. Someone adds a
documentation label. The review disappears. Studying the queue can tell
us why it disappeared. The owner still has to decide **which events
should be allowed to interrupt a review already in progress.**

Use concrete examples to find the edges of a promise. Include an ordinary
case, a case where the answer should change and a failure somebody would
care about. An example that provokes disagreement before we write code
has already done useful work.

### Question the premise

Imagine the developer adds a suggestion to the
[report of the disappearing review](ai-development-stack.md#one-change-from-intent-to-review).

> Move the label check to the start of the new review job so an
> unrelated label can't interrupt my review.

An agent that has traced the [scheduler](ai-development-stack.md#where-the-decision-belongs)
knows something the developer may have missed. The most useful time to
share it is before writing the patch.

> By the time the new job starts, the queue may already have cancelled
> your review. If the new job exits immediately, you're still left
> without a result. I'd check whether the label and changed files
> qualify before submitting the job.

The developer might reply, “That customer still runs the old scheduler.”
Now we have a reason to check our own assumption. Trace the version they
run. If their suggestion holds up, say so and proceed.

### Keep decisions in the hands of the people who own them

An AI agent can guess how a failure should be handled, implement it, test
it and update the documentation. By evening the code, the tests and the
specification all agree. The person responsible for the product has never
been asked how it should behave.

Preserve the original request. Keep a decision and its rationale distinct
from an assumption we are testing or a question still open. A reader
should be able to trace a consequential decision to the person or policy
that settled it. Repeating an assumption across several documents or
sessions gives it no additional authority.

When plausible answers would change a promise, transfer risk to someone
else or commit the project to a costly direction, bring the choice back
while it is still cheap to change. Explain the consequences in the owner's
terms. Offer a recommendation, the strongest alternative and the cost of
leaving things as they are. Continue work that is independent of the answer.

Exercise judgment on routine, reversible details within the project's
constraints. Asking someone to approve every detail spends the attention
they need for the decisions that matter.

### Leave room to choose a different design

When someone asks us to explore a problem or plan a change, the useful
result may be a decision they are now equipped to make. Give them that
opportunity. Code we have already paid for can make an unsettled choice
feel inevitable.

Before committing to a design, describe the smallest change that could
solve the problem, what we could leave out and how we would discover we
were wrong. Sometimes a sketch settles the question. Sometimes we need
an experiment. Be clear about which question the experiment can answer
and what would make us throw it away.

## Is it a joy to use?

Aim for a mirror finish on the parts of the product people rely on most.
Use it to do real work, from the first step through to the result. Then
watch someone else do it without coaching them. Where do they hesitate,
repeat themselves or go looking for reassurance that it worked?

For the author returning to that pull request, the review could say
“Your latest change is still being reviewed.” When it finishes, the
author can see which change it covered and what still needs attention.
Getting that detail right saves a trip through the activity log every
time they push a fix.

Try the same task as a newcomer, as someone who does it fifty times a
day and as someone coming back after an interruption. A helpful default,
a quicker response or a mistake that's easy to undo can change how the
whole product feels. Sometimes the best improvement is a step we remove.

## Does it work as promised?

### Give the evidence a chance to disagree

Before becoming attached to a design, ask what we would observe if our
understanding were wrong. Derive expectations from the user's situation
and the public behaviour. When the risk warrants an independent challenge,
give someone the original problem and a chance to form an expectation
before seeing the proposed answer. Be candid about what they already knew.

Suppose the owner wants unrelated labels to leave a running review alone.
A test that observes *no new review* can pass while the author gets
nothing. Hold the original review open, deliver an unrelated label, then
let it finish. Did its result reach the author exactly once?

Suppose a safety label on a change to motor controls should qualify for
review. Try that combination too. A fix that ignores every label should
fail this case. Whether to repeat a completed review of the same commit
is a separate decision we can leave open.

Test at the boundary where the promise can be observed. Some rules fit in
a small calculation. Others only become visible when several components
interact. Make inputs, state and time controllable. Say where a substitute
stands in for something real and what that leaves untested.

### Earn confidence in the checks

Ask which plausible mistake a check would catch. For a regression, show
the failure on the old behaviour when possible. For an important rule,
try breaking it deliberately in a safe copy. See whether the check fails
for the reason we expected. A surprising pass is a reason to investigate.

Every test costs someone time to read, understand and maintain. Make the
behaviour it protects obvious. If a refactor leaves that behaviour intact,
the test should usually survive unchanged. Combine or remove tests that
add no confidence.

Tie each result we report to a claim about the change. Explain what we
checked, on which version, what we observed and where the evidence ends.
Leave out routine results that tell the reader nothing about that claim.
A passing test suite tells us little about the accuracy of a design note.

If the promise changes, revisit the expectations that followed from it.
If the code changes, recheck the affected behaviour on the version we
intend to ship. When a contradiction surfaces, take it back to the
assumption or decision that introduced it. Preserve what changed and why.

## Can we understand and change the code?

### Write for the next reader

While writing code we can lean on a conversation and half a dozen open
files. The next reader may have one bug report and half an hour. Can they
follow the ordinary path, find the decision that explains the behaviour
and see what else a change would affect?

Name the distinction that matters to the reader. In the review example,
`publish(reviewedSha, result)` tells us which commit we intend to use.
If the code passes `currentHeadSha` instead, we have a reason to stop
and ask what happens when someone pushes a fix.

A loop index called `i` is easy to follow when the whole loop fits in
view. A `t` that might mean the current time, an elapsed interval or a
timeout makes the reader decode every comparison. If an agent has to
explain that “`t` is the stop delay in ticks”, it's already proposed a
better name. Put `stop_delay_ticks` in the code where the next reader
will find it.

### Make the scope of a decision obvious

Consider a pedal sensor. When someone starts pedalling again, the first
forward pulse counts towards the start threshold. The gap across the
stop tells us nothing about their new cadence. **Count the pulse. Ignore
the gap.**

Here are two simplified C sketches of that part of bldc's pedal sensor
logic. Both receive a batch of forward pulses. A gap of zero means we
don't have a measured interval yet. Look for the two rules in this
compact version.

```c
void record(Pedals *s, Pulses p, uint32_t t) {
    if (p.count) {
        uint32_t dt = p.last_gap_ticks;
        if (dt && dt <= t) {
            if (s->period_ticks == 0) {
                s->period_ticks = dt;
            } else {
                smooth_period(s, dt);
            }
        }
        count_start_pulses(s, p.count);
    }
}
```

Which conditions govern that last call? We have to work back through
the closing braces to be sure. Try reading the same rule in the order
we'd explain it to someone.

```c
void record_forward_pulses(Pedals *pedals, Pulses pulses,
                           uint32_t stop_delay_ticks) {
    if (pulses.count == 0) {
        return;
    }

    count_start_pulses(pedals, pulses.count);

    // A gap across a stop tells us nothing about the new cadence.
    uint32_t gap_ticks = pulses.last_gap_ticks;
    if (gap_ticks == 0 || gap_ticks > stop_delay_ticks) {
        return;
    }

    if (pedals->period_ticks == 0) {
        pedals->period_ticks = gap_ticks;
    } else {
        smooth_period(pedals, gap_ticks);
    }
}
```

Moving the count earlier works here because the counter and the period
estimate are independent. Try one pulse after a gap of 501 ticks with a
stop delay of 500. The count should increase by one and the period
estimate should stay unchanged. Moving the gap check above the count
would lose the very pulse that starts the new sequence.

Keep a nested branch when it helps us see which actions belong together.
Use an early return when the remaining work truly doesn't apply. Give
an intermediate calculation a name when it explains a decision. A
comment can preserve the reason a long gap is special. These choices
save the reader work even when they cost the author a few more lines.

If a change is too large to review, reduce its scope. Shortening names,
packing several decisions into one expression or hiding them behind a
chain of tiny helpers leaves the reviewer with just as much to understand.

### Give each rule a home

Suppose we change which unresolved findings prevent approval. Where
would a maintainer make that edit? We should be able to pass a completed
review and its open threads to a function and check the verdict without
contacting GitHub. Posting the verdict is a separate operation.

Several paths may need the same rule. A fresh review and a reply that
resolves a thread should agree on what counts as blocking. Give that
definition one home. Conversely, two rules that happen to yield the same
answer today may have different owners and different reasons to change.
Ask whether changing one should necessarily change the other.

### Make mistakes hard to express

An empty list of findings could mean a review found no problems. It
could also be the initial value left behind when the reviewer timed out.
Design the approval function to accept a completed review. Give a timeout
its own outcome and a path that tells the author what happened. Now
every caller can see what it has to establish before asking for approval.

Make the owner of each state change clear. Suppose GitHub accepts a
review and the process stops before recording success locally. On restart,
which part of the system can tell whether the review was posted? What
identifies that particular attempt? A maintainer should be able to find
the answers before deciding whether it's safe to retry.

### The implementer owns simplicity

Every abstraction gives the next maintainer another concept to learn.
What problem does it solve today? What can its callers safely stop
thinking about? If they still need to read the implementation to use it
correctly, reconsider the boundary. Prefer the direct implementation
while it remains easy to understand and change.

Compare designs by tracing an ordinary use and the next likely change.
Where is the rule expressed? Who owns the state? At what point does a
decision have consequences? What would a maintainer have to remember to
change in two places?

In the review example, submitting a job can cancel the running review.
An eligibility check inside the job comes too late. Once we understand
that boundary, we can explain why the check belongs before submission
and why the parts that interpret the same rule should agree.

Once the behaviour works, take another pass. Remove an unnecessary layer,
make a hidden dependency explicit or give a rule one clear home. Keep
separation that protects a real boundary or makes an important failure
testable. Rerun the affected checks. Sometimes the version that is easier
to explain has more lines.

### Make review useful to the person shipping the change

Start with the promise most at risk. Look for an assumption shared by the
specification, the implementation and the tests. Let strong evidence free
attention for questions it cannot settle. Inspect consequential boundaries
such as permissions, concurrent changes and irreversible effects directly.

Explain a concern through a concrete consequence. Distinguish how likely
it is, how much it matters and how sure we are. For a maintainability
concern, describe the likely next change, where someone could go wrong
and what a simpler design would cost.

Consider this review of the compact pedal example.

> I had to trace three levels of nesting to see that we still count the
> first pulse after a stop. The next person adjusting the timeout could
> easily skip that pulse by returning early. Could we count it first and
> make the timeout apply only to the cadence estimate?

That gives the author a reason to improve working code and a behaviour
to protect. A rule about the maximum depth of nesting would miss both.

A finding should earn the attention it asks for. Knowing the likelihood
and consequences, would a maintainer want to act on it? A technically
correct observation can still be a poor reason to interrupt someone.
A useful review may raise a single question or find nothing that needs
changing.

Leave the owner able to explain the change in their own words, find the
rule behind it and decide whether the remaining uncertainty is acceptable.
Their difficulty following a change is feedback on our work. First try
a clearer explanation. If explaining one ordinary action still requires
a tour of the whole system, look again at the design.

### Reconsider the whole system

Twenty individually reasonable changes can make an ordinary action hard
to follow. Periodically trace one from start to finish. Which assumptions
have expired? Which abstractions still help? What would we build
differently today? Be willing to remove or replace working code when
doing so makes the system meaningfully easier to understand and change.

## Apply the same standard to our process

These are responsibilities we can share. One person can carry several.
A typo may need an edit and a quick check. A change to who can approve
work deserves a discussion of failure behaviour and an independent
challenge before implementation. The cost of being wrong, the uncertainty
and the difficulty of recovery should guide the effort.

Keep the knowledge that another person would otherwise have to guess.
The project owns its vision, vocabulary, constraints and durable decisions.
Someone taking over should be able to recover the intent, the open
questions, the work already done and the limits of the evidence without
reconstructing a conversation. A change of tool should preserve those
distinctions.

Return to changes after they ship. Where do people still get stuck?
What do they love enough to miss if we took it away? Which review
interrupted someone without helping? Use the answers to improve the
product and simplify the way we work.

Craft owes us the same explanation as any other design. For every extra
step, document or tool, we should be able to name the mistake it helps us
avoid or the understanding it gives someone. When it stops earning the
time it takes, simplify it or take it away.
