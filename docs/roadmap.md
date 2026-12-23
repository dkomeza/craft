# Roadmap

_Working plan, 21 December 2026. Built from
[What should we do with the time AI saves us?](ai-development-stack.md)
and [Portable development workflows](portable-development-workflows.md).
Those notes describe what we might build. This one decides the order._

Both notes propose more than we can try at once: new skills, a record of
work that survives sessions, a CLI, plugins and a different reviewer. They
also say how to begin. Try one real change with the tools we already have,
compare it against a single session and only build machinery once we've
seen the problem it solves.

So each milestone answers one question that the next depends on. It ends
with a trial on a real change. What we learn from the trial decides the
next step, even if that means changing this plan.

## How to use this roadmap

- **Work on the current focus.** If an idea doesn't belong to it, add it
  to the milestone where it fits or to [Not yet](#not-yet). If you think
  it should come first, change the order here before you build it.
- **Finish with a trial.** Run the milestone's trial and record it in
  `docs/trials/YYYY-MM-DD-<name>.md`. Say what we tried and which inputs
  the agent saw. Note what happened, along with tokens, cost, elapsed time
  and interruptions. Finish with what we're changing because of it.
- **Let the trial change the plan.** Update the status below. If a skill
  failed, fix the skill before moving on. If a principle misled us, revise
  the [manifesto](../MANIFEST.md) and keep the example that changed our
  minds.

## Where we are

**Current focus: [milestone 1](#1-try-shape-and-build-on-a-real-change)
and [D1](#d1-build-a-replay-set).** They don't depend on each other.

Milestone 1 has its [first trial](trials/2026-12-22-shape-and-build.md).
It led us to rewrite `build` around how code should look, and to
[test whether it copies bad patterns](trials/2026-12-22-copied-patterns.md).
A [third trial](trials/2026-12-23-pr-reading-page.md) used a real feature,
a page for reading PRs. It led to two changes in `shape`, but wasn't a fair
test of `build`.

Antigravity has replaced Codex as our second tool. Three things keep the
milestone open:

- `build` needs a fair test on a change with real design choices. Next, a
  fresh session makes the next change to the reading page.
- Antigravity hasn't built anything with the skills yet.
- The owner hasn't tried explaining a finished change yet.

| Piece                                                   | Status                      |
| ------------------------------------------------------- | --------------------------- |
| [Manifesto](../MANIFEST.md)                             | Draft                       |
| [Engineering philosophy](engineering-philosophy.md)     | Draft                       |
| [`shape`](../skills/shape/SKILL.md) skill               | Tried and revised           |
| [`build`](../skills/build/SKILL.md) skill               | Rewritten, early trial      |
| Everything below                                        | Not started                 |

## At a glance

| Milestone                          | Question it answers                                                         | Builds                               |
| ---------------------------------- | --------------------------------------------------------------------------- | ------------------------------------ |
| 1. Try shape and build             | Do the skills we have help on a real change in one session?                 | Nothing new: a trial and skill fixes |
| 2. Independent test design         | Does a designer who hasn't seen the fix catch what the implementer missed? | `design-tests` skill                 |
| 3. Hand off with a written record  | Can another tool continue from a record alone? What goes wrong without it?  | Record layout, `develop` skill       |
| 4. The `craft` CLI                 | Does enforcing transitions fix what went wrong in 3?                        | `start`, `status`, `next`, `complete` |
| 5. Use it in another project       | Does Craft start when someone just says "fix this bug"?                     | Plugins, setup, standing instruction |
| D1–D3. Diffinitely reviewer        | Does a focused review, then test evidence, find more of what matters?       | Replay set, review prompt changes    |

## 1. Try shape and build on a real change

**Question.** Do `shape` and `build` help on a real change, in a single
session, before we build anything around them?

**Trial.**

- Reconstruct Diffinitely before the
  [label fix](https://github.com/dkomeza/diffinitely/pull/15) in a
  disposable checkout. Give the agent only the author's report. Keep the
  fix, the PR discussion and the later tests out of its inputs.
- Run `shape`, then `build`, in one Claude Code session. Repeat in a second
  tool. That was Codex at first and is now Antigravity.
- Ask both tools for a typo-sized change to see whether the skills get out
  of the way.

**What we'll look for.**

- Did `shape` raise the open question of whether a qualifying label repeats
  a completed review? Did it place the eligibility check before queue
  submission, or give a better reason to put it elsewhere?
- Do `build`'s tests fail when we move the label check back into the job?
  Do they fail when we ignore every label?
- Can the owner explain why eligibility belongs before submission without
  reading the transcript?
- Did the typo get an edit and a check, and nothing more?

**Done when** both trials are recorded, the skills are fixed where they
failed and we have single-session numbers to compare against in
milestones 2 and 3.

## 2. Add independent test design

**Question.** Does a test designer who hasn't seen the solution catch
something that the implementer's own tests miss?

**Build.** A `design-tests` skill. It takes the promised behaviour and the
public interface and returns scenarios. `shape` already writes its
promised-behaviour section so it can be used verbatim. The designer
shouldn't be able to read the plan or the fix. If the host can't prevent
that, run it in a separate session with only the exported inputs.

**Trial.** Replay the label bug again. Carry `shape`'s promised behaviour
into a fresh session by hand. Compare its scenarios with the tests `build`
wrote in milestone 1. Did it propose holding a review open, delivering the
event and checking that the author receives the original result exactly
once?

**Done when** we know whether the separation earns its extra cost. If it
doesn't, fold whatever helped into `build` and skip the skill.

## 3. Hand off with a written record

**Question.** Can a second tool continue the work from a record alone?
What goes wrong when nothing enforces the process?

**Build.**

- A record layout in a Git-ignored `.craft/work/<id>/`. It holds the
  original request verbatim, decisions with their sources kept apart from
  assumptions and open questions, the specification, scenarios, plan and
  evidence. Evidence names the commands, outcomes, revision, patch
  identity for a dirty tree and the limits of each check. Add a small
  machine-readable state file.
- A `develop` coordinator skill. It checks for existing work, chooses a
  process proportionate to the risk, keeps the record and says what can
  start next.
- The standing instruction for a project's agent guidance, from
  [portable development workflows](portable-development-workflows.md#what-wed-share).

**Trial.** Replay the label bug as issue 42.

- Specify in Claude Code, close it and continue in Antigravity the next day.
- Interrupt a stage partway through and resume it.
- Change an agreed example mid-run.
- Make an ordinary "fix this bug" request and see whether `develop` starts
  without prompting.

**Done when** we have a list of the failures a tool would have prevented.
For example, stale evidence still counted, the test designer read the plan
or a stage was skipped. That list is the specification for milestone 4.
If it's empty, we don't need the CLI yet.

## 4. The `craft` CLI

**Question.** Does enforcing transitions fix the failures from milestone 3
without getting in the way?

**Build.** `craft start`, `status`, `next` and `complete` for a single
regression workflow, as proposed in
[the boundary between CLI and host](portable-development-workflows.md#the-boundary-between-cli-and-host).
Include only the checks that milestone 3 showed we need. Likely candidates
are input versions on each result, rejecting results from superseded
attempts and recording which code was actually tested.

**Trial.** Repeat the milestone 3 trials and the typo.

**Done when** the milestone 3 failures don't recur and the typo stays
cheap.

**Open decisions.** The CLI's language and runtime. Where workflow
definitions live.

## 5. Use it in another project

**Question.** Does Craft start when someone in a real project simply says
"fix this bug"?

**Build.** Plugins that package the same skills for each host. A one-time
setup that points the skills at the project's own vision, constraints,
decisions and test commands, and adds the standing instruction. Setup also
looks for bad patterns the code already repeats and, once the owner agrees,
adds a line to the project's guidance for each one. A
[trial](trials/2026-12-22-copied-patterns.md) found that agents copy them
otherwise. Install it in Diffinitely first.

**Trial.** Use it for ordinary work in Diffinitely in both hosts. Count
how often the workflow starts unprompted, how often it gets in the way and
what the owner still had to explain by hand.

**Done when** we'd choose to keep using it.

## Diffinitely reviewer track

This work happens in [Diffinitely](https://github.com/dkomeza/diffinitely),
alongside the milestones above. It follows
[what Diffinitely could do differently](ai-development-stack.md#what-diffinitely-could-do-differently).
Today's fail-safe approval rules stay in force throughout.

The [reading page](trials/2026-12-23-pr-reading-page.md) also belongs to
Diffinitely. It helps the owner read a PR and doesn't change the reviewer.
Its first version works but isn't merged yet.

### D1. Build a replay set

Collect 20–30 historical changes, including useful catches, important
misses, technically valid distractions and clean PRs. Reconstruct the
revision and context available at review time, and keep later fixes and
our verdicts out of the inputs. Set some examples aside for testing
prompt changes later. Run today's reviewer to get a baseline: which
consequential defects it found, unnecessary comments, mistaken requests
for changes, time and cost. This can start now.

### D2. Try a focused review

Start with the intended change, the contracts it touches and the few
failure scenarios most worth investigating. On follow-ups, look at new
behaviour, unresolved concerns and earlier conclusions the change
invalidates. Weigh likelihood, impact and confidence separately. Make
maintainability findings concrete. Compare with the D1 baseline one miss
at a time. A quieter reviewer that misses the most important regression
hasn't improved.

### D3. Supply test evidence

Give the reviewer evidence tied to the revision under review, published
with the PR or by CI. This depends on the evidence format from milestones
3 and 4. Measure whether the evidence lets the reviewer spend less effort
without missing more. Running PR code or mutations needs a separate test
environment, so leave that until the read-only version shows it's worth it.

## Later: come back after we ship

Once enough changes have gone through the workflow:

- A `revisit` skill that traces a common user action through the system.
  It records where understanding broke down and what could be removed, and
  feeds that into planning.
- A retrospective drawn from the trial records. Which bugs did we miss and
  where was review effort wasted? Where did complexity build up and what
  should change in the process?
- Periodically ask the owner to explain a recent change and find the rule
  they'd need to modify.

## Not yet

These come up in the notes. We'll build them when the condition on the
right is true.

| Idea                                   | When we'd reconsider                                                    |
| -------------------------------------- | ----------------------------------------------------------------------- |
| Workflows other than regression        | The regression workflow works in milestone 5.                           |
| Syncing work between machines or people | We need to hand work to a teammate and know what's safe to share.      |
| Execution adapters for specific runners | Native delegation proves too inconsistent in milestones 3–4.           |
| An MCP interface to the CLI            | Several hosts need a common interface to the CLI.                       |
| Several models per review              | One session demonstrably misses things a second would catch.           |

## Open decisions

These questions come from the notes. Each one is listed with the
milestone that needs an answer.

| Question                                                                                         | Needed by       |
| ------------------------------------------------------------------------------------------------ | --------------- |
| Which decisions need explicit human agreement before implementation? How does a reviewer recognise that agreement later? | Milestone 3     |
| What evidence would justify spending less review effort? What would invalidate it?               | D3              |
| When should a maintainability concern block a merge, and when should it start a wider discussion? | D2              |
| Should the reviewer approve, advise a human or decide based on risk?                             | D2–D3           |
| What belongs in the manifesto, and what is a repository-specific choice?                         | Every trial     |
| Which parts of the process are worth automating?                                                 | Milestone 3     |
