---
date: 2026-12-15
author: esbailey
corrects: []
---

# Keep remote state out of `STATUS.md`

The author approved a rule against remote state in `STATUS.md`, after two
pushes this session made it false; see
`20261216T070749Z-esbailey-status-no-remote-state`. The work is on
`ft/esbailey/status-no-remote-state`, branched from `develop`.

Changed:
- `templates/rules/governance.md`, `.claude/rules/governance.md` — a new
  bullet under Status.
- `.claude/ARCHITECTURE.md` — the `bin/claude-status-check` element cites
  the new decision.
- `.claude/decisions/20261216T070749Z-esbailey-status-no-remote-state` —
  new.
- `.claude/STATUS.md` — rewritten under the new rule. "tracking
  `origin/develop`" and "pushed" are gone.

Verified:
- `bin/claude-init code .` reports no drift.
- `bin/claude-status-check` exits 0.
- No script changed, so no syntax or validator check was rerun.

Still open:
- Merging the branch into `develop`, and releasing it as v0.3.0. The
  author decides both.
- Update the installed plugin. The author does this.
- Moving `bin/` and adding an icon.
