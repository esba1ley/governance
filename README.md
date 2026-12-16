# governance

A per-project design record for Claude Code. Every project keeps, in
`.claude/`:

| File | Owns |
|---|---|
| `CLAUDE.md` | build and test commands, conventions, entry points |
| `ARCHITECTURE.md` | what the design is and why; each element **fixed** or **open** |
| `decisions/` | what was committed to, and why; one file per decision |
| `journal/` | what happened; one file per session |
| `PLAN.md` | the approved plan being carried out; deleted when finished |
| `STATUS.md` | nothing; a cold-start summary of the others |
| `rules/governance.md` | the rules Claude follows for all of the above |

`decisions/` and `journal/` hold one file per entry, named
`<UTC-timestamp>-<user>-<slug>.md`. Two people never edit the same file, so
parallel branches merge without conflict, and `ls` lists entries oldest
first. Entries are never edited after merge; a replacement points back with
`supersedes:` or `corrects:`.

## Why a project rule, not just a plugin

The rules that must hold every session (journal before the session ends,
never edit an entry, approve a plan with a decision) live in
`.claude/rules/governance.md` inside each project. Claude Code loads it at
the same priority as the project's `CLAUDE.md`, and it travels with the
repository, so it binds collaborators who never install this plugin. The
plugin supplies the scaffold, the helper scripts and four skills.

## Install

The repository is its own marketplace. Install once, at user scope, and the
skills and scripts are available in every project:

```sh
claude plugin marketplace add esba1ley/governance
claude plugin install governance@governance
```

To pin a release, add `#<tag>` to the marketplace source, e.g.
`esba1ley/governance#v0.2.0`. To try a local checkout for one session
without installing it, use `claude --plugin-dir /path/to/governance`.

The rules bind only projects that have been scaffolded with
`/governance:init`. In any other project, `adopt-plan` and `wrap` stop and
point you at `/governance:init` instead of writing anything.

## Update

Third-party marketplaces do not auto-update by default. To update:

```sh
claude plugin marketplace update governance
claude plugin update governance@governance
```

Updating the plugin does not touch projects already scaffolded: their
`rules/governance.md` and entry READMEs are copies. Re-run
`/governance:init` in a project to list the files that differ from the new
version, and take the changes you want.

## Releasing

Claude Code installs a new copy only when `version` in
`.claude-plugin/plugin.json` changes. A push without a version bump never
reaches users who already have the plugin. For each release:

1. Bump the version with `bump2version <major|minor|patch>`, following
   semantic versioning. `.bumpversion.cfg` lists the files it changes,
   including `version` in `.claude-plugin/plugin.json`. Any change to
   `templates/rules/governance.md` that changes what Claude must do is at
   least a minor version.
2. Run `claude plugin validate .` and the script checks.
3. Commit, then tag the release commit with an annotated tag,
   `git tag -a v<version> -m v<version>`, and push the commit and the tag.
   Lightweight tags carry no tagger or date, and `git describe` skips them
   by default. `v0.1.0` predates this rule and is lightweight.

## Use

| Command | What it does |
|---|---|
| `/governance:init <type> [root]` | scaffold `.claude/`; types `code`, `document`, `research`, `presentation`. Re-run to backfill missing files and report drift from the plugin's conventions |
| `/governance:adopt-plan [plan-file]` | after approving a plan in plan mode: record the approval as a decision and copy the plan to `.claude/PLAN.md` |
| `/governance:wrap [slug]` | end of session: journal entry, `PLAN.md` step states, `STATUS.md` rewrite, staleness check |
| `/governance:split-legacy` | migrate a single-file `DECISIONS.md` / `JOURNAL.md` to one file per entry |

Claude can invoke `adopt-plan` and `wrap` on its own; `init` and
`split-legacy` run only when you type them.

The scripts in `bin/` are on the Bash tool's PATH while the plugin is
enabled, and run from any shell by full path:

- `claude-decision <slug>`, `claude-journal <slug>` — create an entry with
  the right name and frontmatter. `<user>` is `git config governance.user`
  if set, else the part of `git config user.email` before the `@`.
- `claude-init <type> [root]` — the scaffold behind `/governance:init`.
- `claude-status-check [root]` — exit 1 if `STATUS.md` is stale: its
  **Last session** bullet does not name the newest journal entry, its
  branch disagrees with git, its plan bullet disagrees with whether
  `PLAN.md` exists, or a bullet is still a template placeholder.

The scripts are POSIX `sh` and need only `git` and the standard utilities.

## Limits

- No hook can tell which turn is a session's last, so nothing forces the
  journal entry. The project rule tells Claude to write it unprompted, and
  `/governance:wrap` is the reliable way.
- Plan mode writes its plan outside the repository. `adopt-plan` copies it
  in; nothing does so automatically.
- `STATUS.md` is imported by `CLAUDE.md`. If it is missing, the import is
  skipped without a warning.

## Design

This repository keeps its own design record with the convention it ships:
see `.claude/ARCHITECTURE.md` and `.claude/decisions/`.

## License

MIT. See `LICENSE`.
