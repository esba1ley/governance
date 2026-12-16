---
date: 2026-12-15
author: esbailey
corrects: []
---

# Release v0.2.0

The change in `20261216T065945Z-esbailey-status-as-of-in-body` changes
what Claude must do under `templates/rules/governance.md`. Under the
README, Releasing, that makes it at least a minor version, so it is
`v0.2.0`, not the `v0.1.1` first proposed. It went through GitFlow: branch
`rc/esbailey/v0.2.0` from `develop`, merge into `main` with `--no-ff`, tag
there, merge back into `develop`. The `rc` branch is deleted. Nothing is
pushed.

Changed:
- `.bumpversion.cfg` — new. bump2version now manages the version in
  `.claude-plugin/plugin.json` and the pinned-tag example in `README.md`.
- `.claude-plugin/plugin.json` — `version` is `0.2.0`.
- `README.md` — the pinned-tag example is `#v0.2.0`. Releasing step 1 uses
  `bump2version`.
- `.claude/CLAUDE.md` — the release convention names `bump2version`.
- `main` — merge commit `70d964a`, with annotated tag `v0.2.0`. It also
  carries `5aaafa6`, which had been on `main` untagged.
- `develop` — merge commit `9b879f1` brings the release back.

Verified:
- `claude plugin validate .` and `claude plugin validate
  .claude-plugin/plugin.json` pass, but only with warnings. `--strict`
  still fails on the two warnings in
  `20261216T070202Z-esbailey-status-as-of-in-body`.
- `dash -n` and `sh -n` pass on every script in `bin/`.
- `bin/claude-init code .` reports no drift.
- `bin/claude-status-check` exits 0 on the `STATUS.md` written here.

Still open:
- Pushing `main`, `develop` and `v0.2.0` to `origin`. The author decides.
- `v0.1.0` is a lightweight tag and `v0.2.0` an annotated one. The author
  decides which form the README, Releasing, should require.
- Moving `bin/` and adding an icon, as before.
