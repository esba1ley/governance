---
date: 2026-12-15
author: esbailey
supersedes:
  - 20261216T004936Z-esbailey-plan-and-status-lifecycle
  - 20261216T070749Z-esbailey-status-no-remote-state
superseded_by: []
---

# `STATUS.md` drops the Branch bullet

- **Concept:** Merging a feature branch into `develop` twice left the
  Branch bullet in `STATUS.md` naming the deleted branch, and each time a
  follow-up commit was needed to fix it. This is the same fault that
  `20261216T070749Z-esbailey-status-no-remote-state` fixed for pushes:
  `STATUS.md` is committed and travels with the branch, so a fact that
  git can change without editing the file goes stale.
- **Decision:**
  - Replaces the Branch bullet in
    `20261216T004936Z-esbailey-plan-and-status-lifecycle`. `STATUS.md`
    has four bullets: plan, last session, next, blocked on.
  - Replaces the rule in
    `20261216T070749Z-esbailey-status-no-remote-state` with a general one:
    `STATUS.md` holds nothing that a git operation other than committing
    it can change. That covers the current branch as well as remote state.
  - `claude-status-check` no longer compares a branch.
- **Reasoning:**
  - Git owns the current branch, and `STATUS.md` owns no facts. Claude
    Code already gives the current branch at session start, and
    `git status` gives it to anyone else.
  - Rewriting `STATUS.md` inside each merge commit would hold only when
    Claude did the merge. A pull request or a merge by hand would still
    leave the bullet stale. A git hook or merge driver would need setup in
    every clone.
  - The branch check only compared the bullet with git. Without the
    bullet there is nothing to check.
  - Projects already scaffolded keep their Branch bullet until they take
    the new template. The check ignores a bullet it does not parse.
  - A minor release, under the README, Releasing.
