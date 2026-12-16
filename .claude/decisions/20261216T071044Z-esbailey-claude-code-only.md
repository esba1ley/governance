---
date: 2026-12-15
author: esbailey
supersedes: []
superseded_by: []
---

# The plugin targets Claude Code only; `bin/` stays

- **Concept:** `claude plugin validate` warns that claude.ai refuses a
  plugin with files in `bin/`, though Claude Code loads it. With `--strict`
  that warning fails validation. Moving the scripts out of `bin/` would
  clear it.
- **Decision:** The plugin targets Claude Code only. The scripts stay in
  `bin/`, and the warning is accepted. `--strict` validation is expected to
  fail on it, and on nothing else.
- **Reasoning:**
  - The plugin needs a local repository and a shell. Its skills run POSIX
    `sh` scripts that call `git` and write into `.claude/`. On claude.ai it
    would be accepted but would not work.
  - While the plugin is enabled, Claude Code puts `bin/` on the Bash tool's
    PATH. Moving the scripts would give that up, and every
    `${CLAUDE_PLUGIN_ROOT}/bin/` path in the skills and docs would change,
    all for a platform the plugin cannot serve.
