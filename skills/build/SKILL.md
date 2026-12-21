---
name: build
description: Implement a code change whose behaviour and approach are already settled or clear, with behaviour-first tests and a per-change simplification pass. Use after shaping or once open decisions are resolved; prefer shaping first when behaviour is unclear, trade-offs are open, or a proposed fix needs checking.
---

# Build a change

Implement the agreed behaviour directly and cleanly, prove the checks can
catch real mistakes, simplify the working result, and hand back evidence
the owner can trust.

## Check readiness and proportion first

Read the project's guidance, existing conventions, and the relevant code
before editing.

- **Unresolved decisions or flawed premise.** If a prior shaping pass left
  open product decisions, do not guess past them. If invoked directly
  without shaping on a non-trivial task whose user-visible behaviour is
  unclear or whose proposed fix looks flawed against the code, stop before
  editing, explain what you found in the code, and present the concrete
  options for the owner (or shape the change before coding). Handle
  routine, reversible implementation details yourself.
- **Small, clear, reversible edits.** If the change is minor, unambiguous,
  and its premise holds up in the code (for example, a wording fix or
  isolated one-line correction), skip the heavy steps below: make the
  edit, run only the checks that bear on it (such as reading a doc edit
  in context), and report concisely.

## 1. Anchor on observable behaviour first

Derive your checks from what the user or caller should observe, not from
the code you plan to write.

- **Bugs:** When the test setup allows it, write or run a failing check at
  the observable boundary *before* changing production code so you prove
  the check actually catches the defect. If you cannot reproduce it before
  editing, note why.
- **Boundary and substitutes:** Exercise the behaviour at the boundary
  where the promise holds (across collaborating components when the risk
  lives at their seam). Prefer real local components with controllable
  inputs, state, and time over mocks that merely encode the expected
  answer. Note what each substitute leaves untested.

## 2. Write the clearest direct implementation

Build the smallest direct solution that keeps the promised behaviour true
and leaves the next reader able to trace and change it safely.

- **Give each rule one home.** Keep decisions separate from side effects
  and external I/O so the rule is easy to read and test. Do not duplicate
  the same rule across call sites; conversely, keep two rules separate if
  they have different owners and different reasons to change.
- **Make mistakes hard to express.** Use types, return shapes, or explicit
  outcomes so failure, timeout, or partial completion cannot be confused
  with an empty success. Make state ownership, side effects, and
  partial-failure behaviour explicit.
- **Write for the next reader.** Name distinctions that matter in the
  language of the problem (for example, `reviewedSha` rather than `sha`
  when two commits could differ). Keep the ordinary path easy to trace
  with obvious decision scope, and use comments for *why* a decision
  exists rather than narrating *what* the code does.
- **Mind the user's moment.** Check user-facing messages, defaults, and
  status feedback so someone returning to the product can tell what
  happened without hunting through logs.
- **Stop on discovery.** If implementation uncovers a broken assumption,
  a broken existing promise, or a trade-off that shifts user-visible
  behaviour or risk, stop and bring the options back rather than silently
  inventing a fallback and baking it into code and tests.

## 3. Give tests a chance to prove us wrong

Passing tests only earn confidence when they would fail on plausible
mistakes.

- For each important rule you added or changed, ask: *what plausible
  wrong implementation or shortcut would the current tests still let
  through?*
- For high-risk rules or regressions, deliberately try a plausible mistake
  (such as weakening the new guard, moving it past the dangerous boundary,
  or taking an overly broad shortcut), confirm the relevant test fails for
  the expected reason, and then restore the fix. Never leave probe edits
  behind.
- Keep tests readable and focused on behaviour so a valid refactor leaves
  them intact. Remove or merge redundant tests that add no confidence.

## 4. Simplify what you built

Once the behaviour works and tests pass, take one deliberate pass over the
code and paths **this change touched** (save wider whole-system cleanup
for a dedicated revisit rather than mixing unrelated refactors into this
change).

Trace the ordinary case from input to outcome and ask:

- What layer, helper, branch, or option can be removed without losing a
  real boundary or testability?
- Is any rule split across two places where a future maintainer could
  update only one?
- Would you have to explain a variable, function, or condition in your
  handoff summary? If so, rename or restructure it in the code instead.
- Did any abstraction sneak in for a hypothetical future feature?

Apply the simplification, then **re-run the affected checks (and project
typecheck/lint checks if applicable) on the final code**. Do not report
earlier pre-simplification runs as final evidence.

## Output structure

Keep the final reply concise and owner-readable so the person shipping the
change can explain what it does, where the rule lives, and where
confidence ends:

1. **What changed & where the rule lives** *(behaviour change, the
   boundary/files owning the rule, any simplification made, and routine
   choices taken).*
2. **Verification** *(tie each check run on the final code to the claim it
   supports, omit routine runs that say nothing about that claim, note the
   failure-first reproduction or plausible mistake the tests rejected, and
   state what substitutes or gaps remain untested).*
3. **Notes or follow-ups** *(omit if none — flag only remaining risks,
   unanswered questions, or wider complexity noticed outside this change's
   scope).*
