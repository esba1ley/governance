# Architecture — governance

Steady-state description of the design: what it is and why. Mark each element
**fixed** (committed) or **open** (under discussion). Open elements become
fixed via an entry in `decisions/`.

## Overview

The plugin ships a convention, not a program. The convention is a per-project
design record in `.claude/`, with one owner for each kind of fact:

| File | Owns |
|---|---|
| `CLAUDE.md` | build and test commands, conventions, entry points |
| `ARCHITECTURE.md` | what the design is and why |
| `decisions/` | what was committed to, and why; one file per decision |
| `journal/` | what happened; one file per session |
| `PLAN.md` | the approved plan being carried out |
| `STATUS.md` | nothing; a cold-start summary of the others |

The plugin has two halves, split by how Claude Code loads them:

- **Always on:** `rules/governance.md`, written into each project by the
  scaffold. It loads every session at the priority of the project's
  `CLAUDE.md`, and it travels with the repository.
- **On demand:** the scaffold, entry scripts, staleness check and four
  skills, delivered by the plugin.

See `20261216T004935Z-esbailey-plugin-plus-project-rule`.
**[fixed]**

The plugin targets Claude Code only. It needs a local repository and a
shell, which claude.ai does not offer, so its scripts stay in `bin/`, on
the Bash tool's PATH. See `20261216T071044Z-esbailey-claude-code-only`. **[fixed]**

## Components

- **`templates/rules/governance.md`** — the convention as Claude reads it:
  which file owns what, entry rules, the plan lifecycle, the end-of-session
  duties, and how to read large files a slice at a time. About 800 words,
  paid in context by every session in every adopting project. **[fixed;
  length open]**
- **`templates/{code,document,research,presentation}/`** — per-type
  `CLAUDE.md` and `ARCHITECTURE.md`. Each `CLAUDE.md` imports `@STATUS.md`.
  See `20261216T004931Z-esbailey-archetype-scaffold`. **[fixed]**
- **`templates/STATUS.md`, `templates/{decisions,journal}/README.md`** —
  the status stub and the entry conventions with their templates. The
  READMEs also keep empty entry directories tracked. **[fixed]**
- **`bin/claude-entry`** (behind `claude-decision`, `claude-journal`) —
  builds `<UTC-timestamp>-<user>-<slug>.md` with its frontmatter, so no one
  types a timestamp. `<user>` is `git config governance.user`, else the
  local part of `user.email`. See
  `20261216T004933Z-esbailey-per-entry-logs` and
  `20261216T004934Z-esbailey-bidirectional-supersession`. **[fixed]**
- **`bin/claude-init`** — copies templates, never overwrites, and reports
  convention files that differ from the plugin's. Updating the plugin
  therefore never rewrites a project's rule; the project takes changes
  deliberately. **[fixed]**
- **`bin/claude-status-check`** — exits 1 when `STATUS.md` disagrees with
  what a command can check: the Last session bullet against the newest
  journal entry, the Branch bullet against git, the Plan bullet against
  whether `PLAN.md` exists, and unfilled template bullets. Prose is not
  checked. `STATUS.md` has no frontmatter, because the `@STATUS.md` import
  drops it. It holds no remote state, which a push changes and the check
  cannot see. See `20261216T004936Z-esbailey-plan-and-status-lifecycle`,
  `20261216T065945Z-esbailey-status-as-of-in-body` and
  `20261216T070749Z-esbailey-status-no-remote-state`. **[fixed]**
- **`skills/`** — `init` and `split-legacy` run only when the user types
  them. `adopt-plan` and `wrap` may also be invoked by Claude, and both
  stop in any project without `.claude/rules/governance.md`, because a
  user-scope install exposes them everywhere. See
  `20261216T004937Z-esbailey-self-hosted-marketplace`. **[fixed]**
- **`.claude-plugin/`** — `plugin.json`, and `marketplace.json` making the
  repository its own marketplace. **[fixed]**
- **`.claude/`** — this repository's own design record, scaffolded from
  `templates/code/`. Its convention files are copies of the templates and
  must be kept in step with them; `CLAUDE.md` says how. **[fixed]**

## Data Flow

- **Scaffold:** `templates/` → `claude-init` → a project's `.claude/`. One
  way only: nothing flows back, and re-running it adds missing files and
  reports drift.
- **A session:** Claude reads `CLAUDE.md`, which imports `STATUS.md`, plus
  `rules/governance.md`. It writes entries through `claude-entry`, and at
  the end writes a journal entry, then `PLAN.md` step states, then
  `STATUS.md` with its Last session bullet naming that entry.
- **A plan:** plan mode's file outside the repository → `adopt-plan` → an
  approval decision plus `.claude/PLAN.md` → deleted when finished, kept in
  git history.
- **A release:** version bump and tag here → `claude plugin update` on each
  user's machine → `claude-init` drift notes in each project.

## Key Choices

- **One file per entry, no sequence numbers.** Parallel branches never
  touch the same file. See `20261216T004933Z-esbailey-per-entry-logs`.
  **[fixed]**
- **Entries are immutable after merge,** except the one-line
  `superseded_by:` back-reference. See
  `20261216T004934Z-esbailey-bidirectional-supersession`. **[fixed]**
- **POSIX `sh` scripts,** needing only git and POSIX utilities. See
  `20261216T005446Z-esbailey-portable-scripts`. **[fixed]**
- **Explicit plugin versions,** bumped and tagged per release. See
  `20261216T004937Z-esbailey-self-hosted-marketplace`. **[fixed]**
- **MIT license.** See `20261216T004938Z-esbailey-mit-license`. **[fixed]**
- **No MCP scaffolding.** Server configuration varies too much across
  projects to template. Earlier scaffolds wrote an empty `mcp.json` and a
  root `.mcp.json` symlink; the plugin dropped them. No decision entry
  exists for this. **[open]**

## Testing

Checked by hand so far: shell syntax under `dash` and `sh`, the scripts'
error paths and drift reports in scratch repositories, manifest validation,
and headless `claude -p --plugin-dir` probes of import resolution, PATH,
`${CLAUDE_PLUGIN_ROOT}` substitution, skill visibility and the scaffold
guard. Not yet run end to end: `adopt-plan`, `wrap` and `split-legacy`.
Not yet run on Linux. No automated suite exists. **[open]**

## Known Limits

- No hook can identify a session's last turn, so nothing forces the journal
  entry; the rule asks for it and `/governance:wrap` performs it.
- Plan mode's filename is generated per session, so a plan cannot be written
  straight to `.claude/PLAN.md`.
- An `@` import of a missing file is skipped without a visible warning.
