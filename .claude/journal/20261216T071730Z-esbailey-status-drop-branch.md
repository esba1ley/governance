---
date: 2026-12-15
author: esbailey
corrects: []
---

# Drop the Branch bullet from `STATUS.md`

The author asked what to do about the Branch bullet going stale after each
merge into `develop`, an item left open in
`20261216T071153Z-esbailey-merge-claude-code-only`. The author approved
removing it; see `20261216T071710Z-esbailey-status-drop-branch`. The work
is on `ft/esbailey/status-drop-branch`, branched from `develop`.

Changed:
- `templates/STATUS.md` — the Branch bullet is removed.
- `templates/rules/governance.md`, `.claude/rules/governance.md` — Status
  lists four bullets, drops the branch from staleness, and replaces the
  push rule with the general one.
- `bin/claude-status-check` — the branch comparison is removed.
- `skills/wrap/SKILL.md` — "five bullets" is now "four".
- `README.md` — the `claude-status-check` description.
- `.claude/ARCHITECTURE.md` — the `bin/claude-status-check` element.
- `.claude/decisions/20261216T071710Z-esbailey-status-drop-branch` — new.
  `20261216T004936Z-esbailey-plan-and-status-lifecycle` and
  `20261216T070749Z-esbailey-status-no-remote-state` name it under
  `superseded_by:`.
- `.claude/STATUS.md` — rewritten without the Branch bullet.

Verified:
- `dash -n` and `sh -n` pass on every script in `bin/`.
- `bin/claude-init code .` reports no drift.
- In a scratch repository, `bin/claude-status-check`:
  - reports all four bullets of a fresh scaffold unfilled (exit 1)
  - accepts an old-format file whose Branch bullet names another branch
    (exit 0)
  - reports a Plan bullet of `none` stale when `PLAN.md` exists (exit 1)
- `bin/claude-status-check` exits 0 on this repository.

Still open:
- Merging into `develop` and releasing v0.4.0. The author decides.
- An icon, only if the plugin is submitted to the plugin directory.
