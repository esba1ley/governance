---
date: 2026-12-09
author: esbailey
supersedes: []
superseded_by: []
---

# Ship the convention as a plugin plus a project rule

- **Concept:** Others wanted to adopt the convention, which lived in one
  person's user-level Claude Code configuration. A colleague who cloned one
  of those projects got the directories but none of the rules, which lived
  only on the author's machine. Two projects had also copied the same
  `CLAUDE.md` paragraphs and rule files by hand, and the copies had
  drifted. The first question was whether a skill would share it better.
- **Decision:** Two parts.
  - **A project rule, `.claude/rules/governance.md`,** carries everything
    that must hold every session. The scaffold writes it into each
    project, so it travels with the repository.
  - **A plugin** carries what is used on demand: the scaffold, the entry
    scripts, the templates and the skills.
- **Reasoning:**
  - A skill's body loads only when the user invokes it or Claude judges it
    relevant; only its description is always in context. The convention's
    core (journal before the last turn, never edit an entry) has to hold
    every session, so a skill alone cannot carry it.
  - Plugins cannot ship `CLAUDE.md` or rule files. A `SessionStart` hook
    could inject the text, but the documentation does not say what weight
    hook context carries against `CLAUDE.md`, and a hook reaches no one who
    skipped the install.
  - A rule in `.claude/rules/` loads at the priority of the project's
    `CLAUDE.md` and binds every collaborator, plugin or not.
- **Cost accepted:** The rule is about 800 words, paid in context by every
  session in every adopting project. A plugin update does not reach a
  project's copy of the rule; `claude-init` reports the drift and the
  project decides.

---

*Written 2026-12-15, when this repository's design record was started. The
decision was made on 2026-12-09 in the author's personal configuration
repository.*
