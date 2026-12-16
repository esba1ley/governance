---
date: 2026-12-15
author: esbailey
supersedes: []
superseded_by: [20261216T071710Z-esbailey-status-drop-branch]
---

# `STATUS.md` holds no remote state

- **Concept:** `STATUS.md` was written twice this session with facts that
  depended on the remote: "not pushed" and "one commit ahead of
  `origin/develop`". `STATUS.md` is committed before it is pushed, so the
  push itself made each one false. `claude-status-check` reads only the
  branch name, the Last session entry and whether `PLAN.md` exists, so it
  passed both times.
- **Decision:** Adds to the `STATUS.md` rules in
  `20261216T004936Z-esbailey-plan-and-status-lifecycle` and replaces none of
  them. `STATUS.md` holds nothing that a push, pull or fetch can change:
  no ahead or behind counts, no "not pushed", no remote branch positions.
  The rule is in `templates/rules/governance.md`, "Status".
- **Reasoning:**
  - The file describes the commit it is part of. Remote state is about
    what happens after that commit, so it cannot be true when written and
    still true once pushed.
  - Teaching the check to compare remote state would need a fetch, and the
    answer would differ between collaborators. `git status -sb` already
    gives that answer when someone asks.
  - A minor release, under the README, Releasing: it changes what Claude
    must do.
