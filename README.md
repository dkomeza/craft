# Craft

What should we do with the time AI saves us?

Craft explores how to build products that do a few important things
exceptionally well. The goal is a product people love using and software
its owner can understand, trust and change.

**Start with the [Craft manifesto](MANIFEST.md).** It sets out eleven
principles for discussion. Our [engineering philosophy](docs/engineering-philosophy.md)
explains the reasoning behind them through examples.

## Where the ideas came from

- [What should we do with the time AI saves us?](docs/ai-development-stack.md)
  follows a disappearing pull request review from the author's report
  through specification, design, testing, simplification and review.
- [Portable development workflows](docs/portable-development-workflows.md)
  explores how people and agents could carry decisions and evidence
  between sessions and tools.

The [roadmap](docs/roadmap.md) turns both notes into an ordered plan:
what to try next, what each step should teach us and what can wait.

Both discussions began in [Diffinitely](https://github.com/dkomeza/diffinitely),
an independent GitHub PR reviewer and the proposed first place to try
these ideas.

## Skills

- [shape](skills/shape/SKILL.md) — check a request's premise against the
  codebase, agree on observable examples and open decisions, and compare
  the smallest viable approaches before editing code.
- [build](skills/build/SKILL.md) — write code that is easy to review and
  easy to change later: put each rule in one place, keep the diff focused,
  prove tests catch plausible mistakes and review your own work first.
