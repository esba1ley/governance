---
date: 2026-12-15
author: esbailey
corrects: []
---

# Move `STATUS.md`'s as-of mark out of the frontmatter

The author noticed that the `as_of:` field never reached Claude. The
`@STATUS.md` import in `CLAUDE.md` delivers the file without its
frontmatter. The imported text began at `# Status`, while the file on disk
opened with the `as_of:` block. The author had proposed a sixth bullet.
This session put the mark in the existing Last session bullet instead,
which already held the same entry name; see
`20261216T065945Z-esbailey-status-as-of-in-body`.

Changed:
- `bin/claude-status-check` — reads the entry from the first code span of
  the Last session bullet, else its first word, as it already did for the
  Branch bullet. With no such bullet it exits 2.
- `templates/STATUS.md`, `.claude/STATUS.md` — frontmatter removed.
- `templates/rules/governance.md`, `.claude/rules/governance.md` — Status
  section and step 3 of Ending a session name the Last session bullet. The
  rule says why the file has no frontmatter.
- `templates/journal/README.md`, `.claude/journal/README.md` — the
  same wording change.
- `skills/wrap/SKILL.md` — step 3 sets the Last session bullet instead of
  `as_of:`.
- `README.md` — the `claude-status-check` description.
- `.claude/ARCHITECTURE.md` — the `bin/claude-status-check` element and
  the session data flow.
- `.claude/decisions/20261216T065945Z-esbailey-status-as-of-in-body` —
  new. It replaces part of `20261216T004936Z-esbailey-plan-and-status-lifecycle`,
  whose `superseded_by:` now names it.

Verified:
- `dash -n` and `sh -n` pass on every script in `bin/`.
- `bin/claude-status-check` was run in a scratch repository on five
  cases, each with the expected exit status:
  - an unfilled template: stale (1)
  - `none` with no journal entries: current (0)
  - `none` after an entry exists: stale (1)
  - a matching code span: current (0)
  - a bullet stripped of its `**`: cannot tell (2)
- Re-running `bin/claude-init code .` reports no drift after the
  `.claude/` copies were updated.
- No `as_of` remains in the tree outside the two decision entries.
- This session was wrapped with the repository's own `bin/` scripts. The
  installed plugin is the cached 0.1.0 copy, whose status check still
  expects frontmatter and would exit 2 on the new `STATUS.md`.

Not verified:
- `claude plugin validate --strict` fails on both manifests, before and
  after this change, under Claude Code 2.1.345. It gives two warnings.
  First, claude.ai refuses a plugin with files in `bin/`, though Claude
  Code loads it. Second, the plugin has no icon. The previous session
  recorded these checks as passing.

Still open:
- Whether to move `bin/` so the plugin can be published on claude.ai, and
  whether to add an icon. Both are the author's to decide. A move would
  change every `${CLAUDE_PLUGIN_ROOT}/bin/` path in the skills.
- Projects scaffolded from 0.1.0 keep their `as_of:` frontmatter until they
  take the new rule. Once the plugin is updated, its status check exits 2
  on those files.
