---
date: 2026-12-15
author: esbailey
corrects: []
---

# Require annotated release tags

The author chose annotated tags for releases, settling the tag-form
question left open in `20261216T070507Z-esbailey-release-v0-2-0`. The
README, Releasing, step 3 now gives the command, and the release
convention in `.claude/CLAUDE.md` says "annotated". `v0.1.0` stays
lightweight: it is pushed, and replacing a published tag would move it
under anyone who has fetched it. The README says it predates the rule. The
same edit rewrapped step 1, which the bump2version change had left with an
over-long line.

Changed:
- `README.md` — Releasing, steps 1 and 3.
- `.claude/CLAUDE.md` — the release bullet under Conventions.
- `.claude/STATUS.md` — rewritten.

Verified:
- `bin/claude-status-check` exits 0.
- Only documentation changed, so no script or validator check was rerun.

Still open:
- Update the installed plugin to 0.2.0. The author does this.
- Moving `bin/` and adding an icon.
- Pushing this commit to `origin/develop`.
