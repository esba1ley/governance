# governance

Instructions for maintaining the `governance` Claude Code plugin. Overrides
global rules where they conflict. Governance rules are in
`rules/governance.md`; where the work stands is below.

@STATUS.md

## Two copies of the convention

This repository uses the convention it ships, so the convention exists here
twice:

- `templates/` is the product: what `claude-init` copies into other
  projects. Edit it to change the convention.
- `.claude/` is this repository's own design record, scaffolded from
  `templates/code/`. Edit it to record work on the plugin.

`.claude/rules/governance.md`, `.claude/decisions/README.md` and
`.claude/journal/README.md` are copies of their templates. After changing a
template, re-run `bin/claude-init code .` and take the change into `.claude/`
too, in the same commit. Its drift notes list any copy that differs.

## Build / Test
- No build step. The plugin is loaded from the source tree.
- Validate: `claude plugin validate . --strict` checks `marketplace.json`;
  `claude plugin validate .claude-plugin/plugin.json --strict` checks the
  manifest. Both fail on one expected warning: claude.ai refuses files in
  `bin/`. The plugin targets Claude Code only, so that warning stays; see
  `20261216T071044Z-esbailey-claude-code-only`. Any other warning is a real failure.
- Syntax: `for f in bin/*; do dash -n "$f" && sh -n "$f"; done`
- Try it: `claude --plugin-dir .` in a scratch repository. Scaffold the
  scratch repository with `bin/claude-init`; never point the scripts at a
  real project while testing.
- There is no automated test suite yet; see `ARCHITECTURE.md`, Testing.

## Conventions
- Scripts in `bin/` are POSIX `sh`: no arrays, `local`, `[[`, or
  `echo -e`. They need only git and POSIX utilities. Set `LC_ALL=C` at the
  top.
- Skills call scripts by `"${CLAUDE_PLUGIN_ROOT}/bin/<name>"`, never by bare
  name: a user's own PATH comes first and may hold another command of the
  same name.
- Nothing personal or organization-specific goes in `templates/`, `skills/`
  or `bin/`. Example users are `jdoe`, and example hosts use `example.com`.
- Every release bumps the version with `bump2version` and gets an
  annotated tag `v<version>`; see the README, Releasing.

## Entry Points
- `templates/rules/governance.md` — the convention itself, as Claude reads
  it in every scaffolded project.
- `bin/claude-entry` — entry naming and frontmatter, shared by
  `claude-decision` and `claude-journal`.
- `bin/claude-init`, `bin/claude-status-check` — scaffold and staleness
  check.
- `skills/*/SKILL.md` — the four slash commands.
