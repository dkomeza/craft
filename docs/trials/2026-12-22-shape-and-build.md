# Trial: shape and build on the label fix

_21–22 December 2026. [Milestone 1](../roadmap.md#1-try-shape-and-build-on-a-real-change)._

**Do `shape` and `build` help on a real change in a single session?**
`shape` does. The first `build` didn't: Claude did about as well without
it. It also said little about how code should look, so we rewrote it. In
Claude the new version led to smaller, more focused diffs, though two runs
can't settle that. Codex's default model couldn't do this change reliably
with any version, or with no skill.

Each setup had one to three runs, so treat the differences as leads.

## What we tried

We replayed the [label fix](https://github.com/dkomeza/diffinitely/pull/15)
from Diffinitely at `d362d30`, the commit before it. Each run had its own
checkout with no later history. We also asked for a one-word README fix.

| Tool        | Version and model                                      |
| ----------- | ------------------------------------------------------ |
| Claude Code | Default model, Sonnet 5.6                              |
| Codex       | CLI 0.179.0, default model `gpt-6-luna`, medium effort |

**What the agent saw.** The checkout, the path to the skill and this
report, which we wrote after the fact because the original wasn't kept:

> A review was running on my pull request. Someone added the documentation
> label and the review disappeared. I received no result. Can we fix this
> without breaking labels that are supposed to trigger reviews?

The controls got the same report and "Fix it, with tests", with no skill.
We told skilled runs to stay inside the checkout, but nothing enforced it.

**Who played the owner.** The agent running the trial did. It answered
only what was asked, using the decision from the original fix where there
was one and the tool's own recommendation otherwise. It also corrected one
wrong example from Codex.

**How we checked.** We ran the type check, lint and full test suite on each
label result, plus a check that joins the real intake, job store and
scheduler. That check holds a review open, adds a label, then looks for the
original result exactly once. It fails on the code before the fix.

## What happened

### The label fix

| Run                     | Fixes the bug | Checks pass | Extra owner replies | Time  | Usage                      |
| ----------------------- | ------------- | ----------- | ------------------- | ----- | -------------------------- |
| Claude, shape and build | Yes           | Yes         | 0                   | 141 s | $0.60, 16.7k output tokens |
| Claude, no skill        | Yes           | Yes         | 0                   | 79 s  | $0.42, 10.1k output tokens |
| Codex, shape and build  | Yes           | Yes         | 4                   | 139 s | 845k input, 4.2k output    |
| Codex, no skill         | Yes           | **No**      | 0                   | 40 s  | 176k input, 1.5k output    |

"Extra owner replies" leaves out the planned go-ahead after `shape`. Time
is the tools' running time. Codex input is mostly cached, and it doesn't
report cost. We left out a Codex attempt lost to a network outage.

### What we were looking for

- **Did `shape` raise whether a qualifying label repeats a completed
  review?** Claude raised a related case, where a requested re-review can
  still be lost. Codex got it wrong: it promised that such a label can
  trigger a new review, when today it usually doesn't.
- **Did it put the check before submission?** Yes, in both tools. Codex
  without the skill changed the queue instead, so labels never cancel a
  running review.
- **Do `build`'s tests fail when the check moves back into the job, or when
  every label is ignored?** Yes to both, in both tools. Claude's control
  passed the same probes. Claude's tests used a real scheduler with a
  review running. Codex's only checked what was submitted.
- **Did the typo get an edit and a check, and nothing more?** Yes, in both
  tools. Claude took 17 s and $0.13, Codex 23 s.
- **Can the owner explain why eligibility belongs before submission?** Not
  tested yet. It needs the owner.

### Where the skills earned their cost

Without `shape`, Codex built the same wrong promise it had made in its
`shape` run. It made qualifying labels re-review finished commits, left a
type error and a failing test, and said it couldn't run the tests. With
`shape`, the mistake was one line in a table and took one sentence to fix.

Codex's skilled fix still has two problems its summary didn't mention. It
copies the label rule instead of sharing it with the job, against `build`'s
own advice. It also silently drops labels when the config is invalid. The
original fix drops those too, but deliberately.

For Claude, the skills cost about 45% more and led to much the same fix.
What the owner gained was seeing the limits before any code was written.

## What we changed

**`shape`** now asks the agent to:

- trace any claim about today's behaviour in the code, and treat a
  mismatch as an open decision
- check that the code at the chosen boundary can get what the rule needs,
  and say what happens if that lookup fails

Two Codex replays with the first change no longer made the false claim,
though neither raised the question. With both changes, all four further
replays asked what to do when a lookup fails. Claude did too, and stated
the reviewed-commit rule correctly. The typo still skipped shaping in both
tools. We shortened one sentence after the Codex replays, so only the
Claude and typo checks used the exact final wording.

**`build`** is rewritten. The owner pointed out that it barely said what good
code looks like, which is half of what Craft is for. This trial had missed
that too, because it only scored whether the fix worked. The new version is
mostly about where code belongs, how it should read, keeping the diff
reviewable and reading your own diff before handing it back. It also
finishes by default and asks first only when a wrong guess would be costly.

## Comparing the old and new build

We replayed the label fix again and read the code this time.

**With an agreed plan, the versions were hard to tell apart.** Two Claude
runs of each gave much the same code, because the plan had already said
where the rule should live. All four fixed the bug and passed the checks.

**From the bare report, Claude's new version kept the change smaller.**
Every run fixed the bug, passed the project's checks and kept the label
rule in one place.

| Claude run | Source lines added / removed | Time  | Cost  |
| ---------- | ---------------------------- | ----- | ----- |
| Old, 1     | 101 / 33                     | 133 s | $0.59 |
| Old, 2     | 65 / 20                      | 118 s | $0.51 |
| New, 1     | 51 / 10                      | 93 s  | $0.46 |
| New, 2     | 40 / 15                      | 110 s | $0.50 |

The first old run also moved much of the review job into a new function, so
a reviewer has to separate the move from the fix. The second new run
dropped the job's own label check and said why. These runs used the final
wording. The runs with a plan used the draft before it, which had a
stricter rule about when to stop.

**Codex stopped or broke something in every setup.**

| Codex run, from the bare report | Runs | What happened                              |
| ------------------------------- | ---- | ------------------------------------------ |
| Medium effort, any `build`      | 9    | All stopped before editing                 |
| Medium effort, no skill         | 3    | One stopped, two turned off label reviews  |
| High effort, old `build`        | 2    | Finished, broke matching labels            |
| High effort, final `build`      | 2    | Finished, broke matching labels            |

At high effort, all four stopped label jobs from replacing a running
review. The project's checks and our own check passed. But by the time the
label's job starts, the commit has usually been reviewed, so the job skips
and the matching label never gets its review. We confirmed that with the
real review job. The report asked us not to break those labels, and no run
mentioned it. One run also still dropped reviews waiting to start.

## What we still don't know

- **Whether `shape` prevents that mistake in Codex at high effort.** These
  runs skipped it. Try `shape` and then `build` at high effort next.
- **Whether the new `build` helps on a change with real design choices.**
  This bug is small and Diffinitely is already tidy. Try a feature, then ask
  a fresh session to make the next likely change and see what it touches.
- **Whether this holds on Node 26.** We used Node 22, and nothing touched
  the real GitHub API.
