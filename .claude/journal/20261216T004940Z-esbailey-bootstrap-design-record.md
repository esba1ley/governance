---
date: 2026-12-15
author: esbailey
corrects: []
---

# Start the repository and its design record

The plugin was designed and built over 2026-12-09 to 2026-12-15 in the
author's personal configuration repository, then moved into this directory.
This session made it a repository of its own: it added the license and
author details, then used the plugin's own scaffold to create this design
record and backfilled the decisions made before the repository existed.

Changed:
- `.git/` — `git init -b main`, with repo-local `user.email` set to
  `esbailey@me.com`. Nothing committed yet.
- `LICENSE` — new. MIT, copyright Erik S. Bailey; see
  `20261216T004938Z-esbailey-mit-license`.
- `.claude-plugin/plugin.json` — `author` now has name, email and URL. Adds
  `"license": "MIT"`.
- `README.md` — new Design and License sections.
- `.gitignore` — new. Ignores `.DS_Store` and
  `.claude/settings.local.json`.
- `.claude/` — scaffolded by `bin/claude-init code .`, so the scaffold's
  first real use was on this repository.
  - `CLAUDE.md` — filled in. It explains how the convention exists here
    twice: `templates/` is the product, and `.claude/` is this repository's
    record.
  - `ARCHITECTURE.md` — filled in.
  - `STATUS.md` — filled in.
- `.claude/decisions/` — eight entries, all backfilled. Each `date:` is
  when the decision was actually made, so it can be earlier than the
  filename timestamp; each footer says so:
  - `20261216T004931Z-esbailey-archetype-scaffold`
  - `20261216T004933Z-esbailey-per-entry-logs`
  - `20261216T004934Z-esbailey-bidirectional-supersession`
  - `20261216T004935Z-esbailey-plugin-plus-project-rule`
  - `20261216T004936Z-esbailey-plan-and-status-lifecycle`
  - `20261216T004937Z-esbailey-self-hosted-marketplace`
  - `20261216T004938Z-esbailey-mit-license`
  - `20261216T005446Z-esbailey-portable-scripts`

Verified:
- `claude plugin validate --strict` passes on `marketplace.json` and on
  `plugin.json`.
- Every script passes `dash -n` and `sh -n`.
- Re-running `bin/claude-init code .` printed no drift notes, so the three
  convention files in `.claude/` match `templates/`.
- `bin/claude-status-check` exits 0 on the `STATUS.md` written at the end of
  this session.
- A case-insensitive grep of the tree for organization, project and
  personal identifiers found only the copyright line, the `plugin.json`
  author, and filename stems carrying the `esbailey` author token. The
  only other match was "permission" in the license, matched by a search
  term.

Not verified:
- Installing from the marketplace, locally or from GitHub. The GitHub
  repository is not created yet.
- End-to-end runs of `adopt-plan`, `wrap` and `split-legacy`.
- Linux.

Still open:
- The first commit and the push to `github.com/esba1ley/governance`, then
  the `v0.1.0` tag. Waiting on the author.
- No decision covers dropping MCP scaffolding; `ARCHITECTURE.md` marks it
  open.
- No automated tests; `ARCHITECTURE.md`, Testing.
- The rule's length, about 800 words.
