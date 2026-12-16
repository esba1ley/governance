---
date: 2026-12-15
author: esbailey
corrects: []
---

# Release v0.4.0

At the author's go-ahead, the feature commit was amended to type `fix`
(`feat` is not among the allowed types), merged into `develop` with
`--no-ff` (`e97ddd0`), and released as v0.4.0 the same way as
`20261216T070858Z-esbailey-release-v0-3-0`. It is a minor version because
`20261216T071710Z-esbailey-status-drop-branch` changes what Claude must
do. `main`, `develop` and `v0.4.0` were pushed at the author's
go-ahead.

Changed:
- `.bumpversion.cfg`, `.claude-plugin/plugin.json`, `README.md` —
  bump2version set `0.4.0`, in `0a06470`.
- `main` — merge commit `d2330db`, with annotated tag `v0.4.0`.
- `develop` — the feature merge and the release merge-back.
- `.claude/STATUS.md` — rewritten for this entry.

Verified:
- After the feature merge, `bin/claude-status-check` exited 0 without a
  rewrite. This is the first merge into `develop` that did not leave
  `STATUS.md` stale.
- `claude plugin validate --strict` fails on both manifests with only the
  expected `bin/` warning (`20261216T071044Z-esbailey-claude-code-only`).
- `dash -n` and `sh -n` pass on every script in `bin/`.

Still open:
- Update the installed plugin to 0.4.0. The author does this.
- An icon, only if the plugin is submitted to the plugin directory.
