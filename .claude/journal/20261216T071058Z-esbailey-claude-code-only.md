---
date: 2026-12-15
author: esbailey
corrects:
  - 20261216T070202Z-esbailey-status-as-of-in-body
  - 20261216T070507Z-esbailey-release-v0-2-0
---

# Keep `bin/`: the plugin targets Claude Code only

The author asked why `bin/` should move so that claude.ai accepts the
plugin. The answer was that it should not: the plugin cannot work on
claude.ai, and moving `bin/` would give up its PATH placement. The author
agreed; see `20261216T071044Z-esbailey-claude-code-only`. The work is on
`ft/esbailey/claude-code-only`, branched from `develop`.

Correction: the two entries listed under `corrects:` say `--strict` fails
on two warnings, `bin/` and the missing icon. Only the `bin/` warning
fails it. The icon finding comes from the plugin-directory checks, which
the validator says "do not change the result".

Changed:
- `.claude/decisions/20261216T071044Z-esbailey-claude-code-only` — new.
- `.claude/CLAUDE.md` — Build / Test names the expected `bin/` warning and
  treats any other warning as a real failure.
- `.claude/ARCHITECTURE.md` — Overview: the plugin targets Claude Code
  only. Marked fixed.
- `.claude/STATUS.md` — rewritten.

Verified:
- `claude plugin validate . --strict` reports one warning (`bin/`) and one
  plugin-directory warning (icon), and the validator says the second does
  not change the result.
- `bin/claude-status-check` exits 0.
- Only the design record changed, so no release is needed.

Still open:
- Merging into `develop` and pushing. The author decides.
- Adding an icon. It matters only if the plugin is submitted to the plugin
  directory.
- Update the installed plugin to 0.3.0. The author does this.
