---
date: 2026-12-09
author: esbailey
supersedes: []
superseded_by: [20261216T065945Z-esbailey-status-as-of-in-body, 20261216T071710Z-esbailey-status-drop-branch]
---

# `PLAN.md` and `STATUS.md`: what they hold and when they change

- **Concept:** Two files were in use in projects but defined nowhere.
  `PLAN.md` was the plan from Claude Code's plan mode, kept in the
  repository and revised as implementation taught. `STATUS.md` was a quick
  way for a human or Claude to see where the work stood. In practice
  `STATUS.md` went stale quickly. One project needed a several-hundred-line
  project-specific checker to keep it honest, and its `STATUS.md` grew to
  restate facts that other files owned.
- **Decision:**
  - **`PLAN.md`** exists only while a plan is being carried out. It is the
    approved plan, copied from plan mode's file outside the repository.
    Its first line cites the decision entry that approved it. It is edited
    whenever the work shows a step to be wrong, missing or out of order,
    and it holds each step's state. There is one at a time; sub-plans are
    left to each project.
  - **Approving a plan is a decision.** A replacement or abandonment is a
    decision that supersedes the approval. Finishing is not; it carries
    the approval out.
  - **A finished plan is deleted.** Git keeps its history.
  - **`STATUS.md`** owns no facts. It has five short bullets (branch, plan,
    last session, next, blocked on) and cites the files that own the facts
    rather than restating them. Its `as_of:` frontmatter names the journal
    entry it was written against. It is rewritten at the end of each
    session, after the journal entry, and rewritten rather than merged on a
    conflict.
  - **`CLAUDE.md` imports `STATUS.md`** with `@STATUS.md`.
- **Reasoning:**
  - Plan mode writes to a generated filename outside the repository, where
    collaborators cannot see it. A `plansDirectory` setting exists, but
    the documentation does not say the filename can be fixed, so adopting
    a plan is an explicit copy (`/governance:adopt-plan`).
  - Approval is the moment a plan hardens into a commitment, which is what
    a decision entry records.
  - A finished plan left in the tree reads as live.
  - `as_of:` makes staleness checkable by a short generic script
    (`claude-status-check`) instead of a per-project tool. Keeping only
    cited summaries leaves it nothing to drift on except position.
  - Telling Claude to read `STATUS.md` every session costs the same tokens
    as importing it, and depends on Claude remembering. The import is
    deterministic, and it reaches collaborators without the plugin.
    `STATUS.md` stays a separate file because it changes every session and
    `CLAUDE.md` rarely does.

---

*Written 2026-12-15, when this repository's design record was started. The
decision was made on 2026-12-09 in the author's personal configuration
repository. The import and `as_of:` were accepted with the template drafts
on 2026-12-15.*
