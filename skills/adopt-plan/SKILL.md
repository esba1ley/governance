---
description: Bring an approved plan into the repository as .claude/PLAN.md and record its approval as a decision. Only for projects that have .claude/rules/governance.md; never use it in any other project. Use immediately after the user approves a plan from plan mode, before implementing anything, or when the user asks to adopt, replace or abandon the plan of record.
argument-hint: "[plan-file]"
---

# Adopt the approved plan

Plan mode writes its plan outside the repository. This skill makes the
repository's copy the plan of record. See `.claude/rules/governance.md`,
"Plans".

## First, check that the project uses the convention

Look for `.claude/rules/governance.md` at the project root: the git top
level, or the working directory outside git. If it is missing, stop. Tell
the user the project is not set up for governance and that
`/governance:init` sets it up. Do not scaffold the project, write a decision
entry or create `PLAN.md`; the plan stays where plan mode wrote it.

## Steps

1. **Find the plan.** Use `$ARGUMENTS` if given. Otherwise use the plan file
   that plan mode named in this session. If neither is known, list the
   newest files in the plans directory (`plansDirectory` in settings; the
   default is `~/.claude/plans/`) and ask the user which one. Never adopt a
   plan the user has not approved.
2. **Check for a current plan.** If `.claude/PLAN.md` exists, stop and ask
   whether the new plan replaces it. If it does, the decision in step 3
   supersedes the current plan's approval entry, which `PLAN.md` cites on
   its first line.
3. **Record the approval.** Run
   `"${CLAUDE_PLUGIN_ROOT}/bin/claude-decision" <slug>` with a slug naming
   the plan, and fill in the entry:
   - **Concept:** the problem the plan addresses.
   - **Decision:** what the plan commits to: its scope, its steps in brief,
     and what is explicitly out of scope.
   - **Reasoning:** why this approach beat the alternatives considered in
     plan mode.
   - If it replaces a plan, list the old approval under `supersedes:` and
     add this entry's name to the old entry's `superseded_by:` list. That is
     the only edit allowed to the old entry.
4. **Write `.claude/PLAN.md`.** The first line is
   `Approved in <decision-entry-name>.` Then the plan as approved, unedited,
   except that each step gets a state marker (`TODO`, `DOING`, `DONE`,
   `DROPPED`) if it lacks one.
5. **Update `STATUS.md`'s Plan bullet** to name step 1 and the decision
   entry. The full rewrite waits for the end of the session.
6. Do not commit unless asked. If asked, commit the decision entry and
   `PLAN.md` together: the approval and the plan it approves belong in one
   commit.

## Abandoning or finishing a plan

- **Abandoned:** write a decision entry that supersedes the approval and
  says why, then delete `.claude/PLAN.md`.
- **Finished:** delete `.claude/PLAN.md` and record the finish in the
  session's journal entry. No decision entry is needed; finishing carries
  out the approval rather than replacing it.

Either way, git keeps the plan's history: `git log -- .claude/PLAN.md`.
