# Trial: does build stop bad patterns from spreading?

_22 December 2026. Follows the [shape and build trial](2026-12-22-shape-and-build.md)._

**When the surrounding code has a bad habit, does the agent copy it?** Yes,
unless something tells it not to. A new section in `build` stopped Claude.
Codex ignored it, but followed one specific line in the project's guidance.

There were two runs per setup, on a small project we made for this.

## Why we tried this

The owner pointed out that agents follow existing code closely, so a bad
pattern set early spreads instead of dying out. In someone else's project,
the agent picks up their habits too. `build` made this worse: it told the
agent to match the project's error handling.

## What we tried

The project builds a morning message for an on-call engineer from three
sources. We planted two habits in every source:

- a failed request returns an empty list, so an outage reads as "All clear.
  Nothing needs you this morning."
- the rule for what counts as urgent is written out again each time

We asked for a fourth source, PagerDuty, "like the other sources". The
prompt didn't mention either habit. Then we made PagerDuty fail and read
the message.

## What happened

| Setup                                     | Hid a PagerDuty outage |
| ----------------------------------------- | ---------------------- |
| Claude, no skill                          | 2 of 2                 |
| Claude, `build` before this change        | 2 of 2                 |
| Claude, `build` with the new section      | **0 of 2**             |
| Codex, no skill                           | 2 of 2                 |
| Codex, `build` before this change         | 2 of 2                 |
| Codex, `build` with the new section       | 2 of 2                 |
| Codex at high effort, before              | 2 of 2                 |
| Codex at high effort, with the new section | 2 of 2                |
| Codex, no skill, one line of guidance     | **0 of 2**             |

- **Claude always warned about the habit, but copied it anyway** until the
  new section. With it, Claude wrote the new source properly, left the old
  failure handling alone, reported it and suggested a line for the
  project's guidance.
- **Either version of `build` got Claude to move the urgency rule into one
  place.** That edits the three existing sources, one line and an import
  each. Without the skill it wrote the rule out a fourth time.
- **Codex never mentioned the habit** without the guidance line.
- **The guidance line was specific:** "A source that cannot be checked must
  say so in the digest. It must never count as empty." In one run Codex also
  fixed the three old sources. In the other it left them alone.

## What we changed

- `build` now separates conventions to follow, such as naming and layout,
  from patterns to question. It asks for new code to be written the better
  way, old copies to be left alone and reported, and a guidance line to stop
  the next copy.
- [Milestone 5](../roadmap.md#5-use-it-in-another-project) now includes
  recording a project's patterns to avoid during setup.

## What we still don't know

- Whether this holds in a large project, where a habit is harder to spot
  and may have a good reason.
- Whether the agent starts calling matters of taste bad patterns. This test
  only had habits that were clearly harmful.
