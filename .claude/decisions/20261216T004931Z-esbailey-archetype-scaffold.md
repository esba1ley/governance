---
date: 2026-09-01
author: esbailey
supersedes: []
superseded_by: []
---

# Scaffold from per-type templates

- **Concept:** Every project needs the same `.claude/` files, but not every
  project is code. A document, a research study and a presentation have no
  lint command or entry points, and a code-shaped template forces empty
  sections onto them.
- **Decision:** A deterministic scaffold command, `claude-init <type>
  [root]`, backed by templates. Four types: `code`, `document`, `research`,
  `presentation`. `CLAUDE.md` and `ARCHITECTURE.md` vary by type; the
  convention files (`rules/governance.md`, both entry READMEs,
  `STATUS.md`) are shared. The type is required: the command lists valid
  types rather than guessing. It never overwrites an existing file, so it
  can be re-run to backfill.
- **Reasoning:** Scaffolding is mechanical, so spending model tokens on it
  per project buys nothing, and a script produces the same tree every time.
  Per-type templates keep each scaffold precise.

---

*Written 2026-12-15, when this repository's design record was started. The
decision dates from the author's earlier personal configuration, where the
scaffold was a zsh function; `20261216T005446Z-esbailey-portable-scripts`
covers the port. Re-running it to report drift was added in the plugin.*
