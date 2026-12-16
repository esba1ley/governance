---
description: Close a work session by writing its journal entry, updating step states in PLAN.md, and rewriting STATUS.md. Only for projects that have .claude/rules/governance.md; never use it in any other project. Use before the last turn of every session there, including sessions that settled nothing, or whenever the user asks to wrap up, log the session, or refresh the status.
argument-hint: "[journal-slug]"
---

# Wrap up the session

See `.claude/rules/governance.md`, "Ending a session".

## First, check that the project uses the convention

Look for `.claude/rules/governance.md` at the project root: the git top
level, or the working directory outside git. If it is missing, stop. Tell
the user the project is not set up for governance and that
`/governance:init` sets it up. Do not scaffold the project or write a
journal entry, `PLAN.md` or `STATUS.md`.

## Steps

Do them in order: `STATUS.md` cites the journal entry, so the entry comes
first.

1. **Journal entry.** Run `"${CLAUDE_PLUGIN_ROOT}/bin/claude-journal" <slug>`,
   using `$ARGUMENTS` as the slug if given, otherwise a short kebab-case
   summary of the session. Fill it in from the template in
   `.claude/journal/README.md`:
   - What was done, and what prompted it.
   - **Changed:** every file this session created, edited or deleted,
     including files outside `.claude/`. Check `git status` and
     `git diff --stat` rather than relying on memory.
   - **Verified:** how, including checks that failed or were skipped. Do not
     claim a check that was not run.
   - **Still open:** what is unresolved, and who decides it.
   - Cite decision entries by name; do not restate their reasoning. If this
     entry corrects an earlier one, list it under `corrects:` and say what
     was wrong. Never edit the earlier entry.
2. **Plan.** If `.claude/PLAN.md` exists, update the state marker of every
   step whose state changed. If the work showed a step to be wrong, missing
   or out of order, revise `PLAN.md` and say why in the journal entry. If
   the change alters what the plan commits to, it needs a decision that
   supersedes the approval; ask the user first. If the plan is finished,
   delete `PLAN.md` and say so in the journal entry.
3. **Status.** Rewrite `.claude/STATUS.md` from scratch, from git, `PLAN.md`,
   `decisions/` and the journal entry just written, following
   `rules/governance.md`, "Status". The **Last session** bullet names the
   new journal entry in backticks, first. Keep the five bullets short: cite
   owners rather than restating them.
4. **Check.** Run `"${CLAUDE_PLUGIN_ROOT}/bin/claude-status-check"`. It must
   exit 0. If it reports stale, fix `STATUS.md` and run it again.
5. Tell the user the journal entry's name, the plan position, and anything
   still open that is theirs to decide. Do not commit unless asked.
