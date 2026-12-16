---
description: Scaffold or refresh a project's .claude/ governance files (CLAUDE.md, ARCHITECTURE.md, STATUS.md, decisions/, journal/, and the always-on rules/governance.md). Use when setting up a new project, adopting the convention in an existing one, or checking a project's copy of the convention for drift.
argument-hint: "<code|document|research|presentation> [project-root]"
disable-model-invocation: true
---

# Scaffold project governance

1. If `$ARGUMENTS` names no type, ask the user which one fits: `code`,
   `document`, `research` or `presentation`. Do not guess; the templates
   differ.
2. Run `"${CLAUDE_PLUGIN_ROOT}/bin/claude-init" $ARGUMENTS`. It never
   overwrites a file, so it is safe on a project that already has some of
   them.
3. Act on each `note:` line it prints:
   - A convention file that differs from the plugin's: show the user the
     `diff` it names and ask whether to take the plugin's version. Never
     overwrite one without asking; the project may have changed it on
     purpose.
   - `CLAUDE.md` not importing `STATUS.md`: offer to add the `@STATUS.md`
     line after the opening paragraph.
   - Legacy `DECISIONS.md` or `JOURNAL.md`: point the user at
     `/governance:split-legacy`. Do not split as part of this skill.
4. For each file created this run, fill in the `<placeholders>` in
   `CLAUDE.md` and `ARCHITECTURE.md` from what the repository shows: build
   files, the source layout, an existing README. Leave a placeholder where
   the repository does not answer it, and list those for the user. Mark
   every `ARCHITECTURE.md` element **open** unless the user says it is
   settled.
5. Check that git will track the new files: `git status --short .claude/`,
   and `git check-ignore -v` on any that do not appear.
6. Do not commit unless asked. If asked, commit only `.claude/` paths.

The session's journal entry and `STATUS.md` rewrite happen at the end of the
session as usual (`/governance:wrap`), not here.
