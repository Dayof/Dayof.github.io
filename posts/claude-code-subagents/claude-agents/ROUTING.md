# Agent routing guide

Read the checklist before you delegate anything. The rest is reference.

## Checklist

1. **Do it yourself if it is small.** A quick edit, a doc fix, a one-off command, a search over fewer than 100 files, a bug you already understand.
2. **Pick the cheapest agent that can do the job** with the decision tree below.
3. **Brief it fully.** An agent knows only what the brief says.
4. **Choose the review level by risk, not by habit.** Review each task once. One rework round at most, then check the fix yourself.
5. **Run independent work in parallel**, and keep dependent work in order. Two agents never change the same files.
6. **Check the worker's claims, do not copy them.** Run its tests again and compare its file list with `git status`. Workers never commit.
7. **Paid, production and third-party actions are never an agent's.** They need the owner's clear approval for that action.
8. **Track tokens, never invent dollars.** Say "not measured" when it was not measured.
9. **An unverified finding is not a fact.** If a reviewer is recalling how something external behaves, check the real thing before changing code.
10. **Ask the owner only for decisions that are theirs:** scope, money, production, anything that cannot be undone. For the rest, pick the recommended default, say so and continue.

## Decision tree

1. Search across many files, read-only: `explorer`
2. Tests or checks that take over a minute: `tester`
3. A failure nobody can explain: `escalation`
4. A real plan, spec or audit file: `planner`
5. A substantial, well-bounded implementation: `worker`
6. An independent review: `reviewer`, plus a specialist when the table below says so

Not sure which one fits: give `complexity-router` one short brief and one question. It is not an analyst. If it has to read more than three files, use `explorer` or `planner`.

## Models and effort

| Agent | Model | Effort |
| --- | --- | --- |
| `security-reviewer`, `escalation` | Fable | high |
| `planner`, `reviewer`, `docs-reviewer` | Fable | medium |
| `worker` | Sonnet | high |
| `explorer`, `tester`, `complexity-router` | Haiku | medium |

No Fable on your plan? Run those five agents on Opus at high effort.

For an audit or an inventory, which is mostly reading, run `planner` on Sonnet at high effort.

## Review level by risk

| Change | Review |
| --- | --- |
| Tests only, mechanical edits, small doc fixes | None. Tests and lint are the check |
| A docs page or guide | `docs-reviewer` |
| UI, validation, non-critical code | `reviewer` |
| Migrations, routes, customer data, auth, payments | `reviewer` and `security-reviewer` |
| Any of the above that also ships docs | Add `docs-reviewer` |

## Brief template

- **Goal:** one sentence.
- **Read first, in order:** the project instructions, the spec section, the code files.
- **Scope:** what to change, which files it may touch, which it must not.
- **Rules that matter here:** test and format commands, memory or time limits, what counts as done.
- **Off limits:** commit, push, production, paid services, other agents' files.
- **Budget:** a rough token limit, and what to report if it runs out.
- **Report format:** files changed, exact commands and counts, anything blocked.

## Do not delegate

- Quick edits, including small doc fixes
- One-off commands
- Simple searches
- Bugs you already understand
- Anything paid, in production or on a third-party account
