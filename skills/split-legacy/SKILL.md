---
description: Split a legacy single-file .claude/DECISIONS.md or .claude/JOURNAL.md into one file per entry under decisions/ and journal/, preserving each entry's text and its original commit time.
disable-model-invocation: true
---

# Split legacy single-file logs

This deletes files that other branches may still edit, so confirm each gate
with the user before passing it.

## Gates

1. Ask whether anyone has open branches that edit `.claude/DECISIONS.md` or
   `.claude/JOURNAL.md`. Deleting them causes a modify/delete conflict on
   each such branch, so the split may need to wait.
2. Run `git status --porcelain`. Nothing may be staged, and the legacy files
   may have no uncommitted edits. Otherwise stop and say what is in the way.
3. Confirm the branch. Do the split on a branch that is not the default
   branch, unless the user says otherwise.

## Split

1. If `decisions/` or `journal/` is missing, run
   `"${CLAUDE_PLUGIN_ROOT}/bin/claude-init"` with the project's type first;
   it adds the directories and their `README.md` files without touching
   anything else.
2. Treat each top-level entry heading in a legacy file as one entry. Find
   the commit that added each heading with `git blame --porcelain` on that
   line, and convert its author time to UTC in the form `YYYYMMDDTHHMMSSZ`.
   An entry never committed gets the current UTC time instead.
3. Write one file per entry, named
   `<timestamp>-<user>-<slug>.md`. `<user>` is the part of the original
   commit's author email before the `@`, or `git config governance.user`
   when that is set; `<slug>` is a short kebab-case summary of the heading.
   Do not use `claude-decision` or `claude-journal` here: they stamp the
   current time, and these entries need their original time.
4. Each file holds frontmatter, then the entry's text copied unchanged:
   - Decisions: `date:` (the entry's own date if it states one, else the
     commit date), `author:`, `supersedes: []`, `superseded_by: []`.
   - Journal: `date:`, `author:`, `corrects: []`.
   - Fill the supersession lists only where the legacy text states the
     relationship explicitly.
5. Add a footer below a `---` rule in each file:
   `*Migrated <today> from .claude/<legacy file> (introduced in commit <hash>). Body unchanged.*`
   For an entry never committed, say so and say that the filename timestamp
   is the migration time. Where the body refers to "above", "below" or a
   neighboring entry, list each reference in the footer with the filename
   stem it meant. Do not edit the body to fix them.
6. Delete the legacy files.

## Verify

1. Check that every non-blank, non-heading line of each legacy file, from
   `git show HEAD:.claude/<legacy file>`, appears in some new file. Report
   any missing line, and do not commit around one.
2. Show the user the diff and this commit message:
   `refactor(governance): split decisions and journal into per-entry files`.
3. Commit only the new entry files, the `README.md` files and the deleted
   legacy files, as a commit containing nothing else.
