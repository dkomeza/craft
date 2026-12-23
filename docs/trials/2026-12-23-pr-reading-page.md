# Trial: a page for reading pull requests

_22–23 December 2026. [Milestone 1](../roadmap.md#1-try-shape-and-build-on-a-real-change)._

**Do `shape` and `build` help on a feature with real design choices?**
`shape` checked the code well but missed the question that mattered most:
would the owner want the result? A quick mock-up answered that. This wasn't
a fair test of `build`, so that question is still open.

## The feature

Reading a PR means jumping between files to find out what a function does
and who calls it. The feature is a page that shows the diff and explains
each name in a popup: what it does, what changed, why and where it's used.

Diffinitely's design note starts with a code index, a library that records
which code uses what. The page comes several steps later.

## Shaping it

We asked two tools to follow `shape` for "start with the first slice, the
code index". Each ran once, reading the same Diffinitely checkout.

| Tool                               | Time         | Length of reply |
| ---------------------------------- | ------------ | --------------- |
| Claude Code, Sonnet 5.6, medium    | about 1 min  | 5,500 characters |
| Antigravity, Gemini Neon, high     | about 3 min  | 15,300 characters |

We didn't record tokens or cost. Antigravity replaces Codex, which the
owner no longer has.

- **Both kept the index first.** Claude noticed that it saves no review time
  by itself and suggested a small command alongside it. Neither suggested
  checking whether the popups help before building what's under them, even
  though the design note mentions trying them by hand.
- **Each got a fact wrong.** Claude said the design note wasn't on `main`.
  Antigravity said the standard parser packages need a compiler.
- **Antigravity's reply was far too long** for something the owner should
  read in a minute or two.
- **Our own summary lost the owner completely.** It used names from the
  design note without saying what they were and asked for several decisions
  at once. Starting again in plain words, with one question, worked.

## Trying it by hand first

We made the page for one real PR, [bldc #122](https://github.com/CycleIQ/bldc/pull/122),
and wrote the popups by hand. The [mock-up](2026-12-23-pr-reading-page/pr-122-mockup.html)
took minutes. The owner said it was "pretty much what I wanted".

## Building it

The result is `pnpm page <PR link>`, on Diffinitely's `feat/pr-reading-page`
branch. Claude writes the popups. The command drops any code or quote that
doesn't match the real one, and a text search lists uses Claude missed.
There's no code index. We'll add one if the page misses too much without it.

It took 17 minutes in one session, with no questions to the owner.

| PR              | Time  | Cost  | Popups |
| --------------- | ----- | ----- | ------ |
| bldc #122       | 317 s | $1.41 | 57     |
| bldc #115       | 212 s | $1.20 | 39     |
| Diffinitely #15 | 87 s  | $0.50 | 11     |

The Diffinitely page used an earlier version of the instructions, which
explained fewer names. The owner looked at the results and accepted them.

**Why this doesn't test `build`.** The session had read the skill hours
earlier, while planning, and nobody asked it to follow it. There was no run
without the skill to compare against. The session also broke one of the
skill's rules: the first commit has 826 source lines, over Diffinitely's
limit of about 600, and should have been split.

## What we changed

- `shape` now asks whether the first step tests what the plan depends on,
  and suggests a cheaper way to find out when it doesn't.
- `shape` has a length limit, and asks for plain words before internal names.

We haven't rerun `shape` with these changes.

## What we still don't know

- **Whether the code is easy to change.** Ask a fresh session to make the
  next change to the page with `build`, and another without it. Compare
  what each one touches.
- **Whether Antigravity can build.** It has only shaped so far.
- **Whether the page saves time on an unfamiliar PR.** The owner hasn't used
  it for a real review yet.
- **Whether the explanations are right.** We checked several of the harder
  claims against the code and found no mistakes, but not every claim.
