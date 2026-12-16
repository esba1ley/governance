---
date: 2026-12-15
author: esbailey
corrects: []
---

# Release v0.3.0

`ft/esbailey/status-no-remote-state` was merged into `develop` with
`--no-ff`. Then v0.3.0 was released the same way as
`20261216T070507Z-esbailey-release-v0-2-0`. It is a minor version because
`20261216T070749Z-esbailey-status-no-remote-state` changes what Claude
must do. Both branches are deleted. Nothing is pushed.

Changed:
- `develop` — merge `53ef175` brings in the feature. Merge `f160e79` brings
  the release back.
- `.bumpversion.cfg`, `.claude-plugin/plugin.json`, `README.md` —
  bump2version set `0.3.0`, in `44af111`.
- `main` — merge commit `3182baf`, with annotated tag `v0.3.0`.
- `.claude/STATUS.md` — rewritten for `develop`.

Verified:
- `claude plugin validate .` and `claude plugin validate
  .claude-plugin/plugin.json` pass with warnings. The `bin/` and icon
  warnings remain.
- `dash -n` and `sh -n` pass on every script in `bin/`.
- `bin/claude-status-check` reported the old Branch bullet stale after the
  merge (exit 1), as expected. It exits 0 after the rewrite.

Still open:
- Pushing `main`, `develop` and `v0.3.0`. The author decides.
- Update the installed plugin. The author does this.
- Moving `bin/` and adding an icon.
