# PeakMode: working rules

## Before changing anything
- Look first, then show the plan. Change nothing until the plan is approved.
- Don't push, merge or tag without asking.

## Branches, commits, PRs
- Work on a feature branch, never on main.
- Small commits, one change each. A commit that closes an issue says "Fixes #N".
- Open a PR at the end and watch CI until it finishes. Report the result.

## System changes
- Anything that changes system state must be reversible: captured in the snapshot
  before it is changed, and restored from it.
- It must be tested on a real machine before it counts as tested. Unit tests and
  fakes don't count.
- Anything not tested on a real machine is marked **Untested** in the README test table.
- Ask before each test cycle that boosts or restores.

## Issues, PRs, commits and docs
- Issue and PR texts contain no local paths, GUIDs, pids, user names or machine names.
- No em dashes in docs, commits or issues. Use a colon, a comma, parentheses or
  two sentences.
