---
date: 2026-12-15
author: esbailey
supersedes: []
superseded_by: []
---

# The repository is its own marketplace, with explicit versions

- **Concept:** Installing a plugin at user scope needs a marketplace, and
  the plugin's `version` field decides when users receive an update.
- **Decision:**
  - **Layout:** `.claude-plugin/marketplace.json` beside `plugin.json`, with
    one plugin entry whose `source` is `"./"`. The marketplace and the
    plugin are both named `governance`, so users run
    `claude plugin install governance@governance`.
  - **Host:** `github.com/esba1ley/governance`, so users add it with the
    shorthand `esba1ley/governance`.
  - **Versions:** `version` in `plugin.json` is bumped, following semantic
    versioning, and the commit tagged `v<version>`, for every release. A
    change to `templates/rules/governance.md` that changes what Claude must
    do is at least a minor version.
  - **Scaffold guard:** `adopt-plan` and `wrap`, which Claude may invoke on
    its own, check for `.claude/rules/governance.md` first and stop without
    writing anything when it is missing.
- **Reasoning:**
  - A single repository that is its own marketplace is the smallest layout
    `claude plugin install` supports, and established plugins use it.
  - Claude Code installs a new copy only when the version changes. Without
    a `version`, the commit SHA is the version and every push reaches every
    user. Projects copy the rule text, so releases should be deliberate.
  - A user-scope install exposes the model-invocable skills in every
    project. Without the guard, Claude could start writing governance files
    into a project that never adopted the convention.
