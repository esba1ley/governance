---
date: 2026-10-21
author: esbailey
supersedes: []
superseded_by: []
---

# One file per decision and per journal entry

- **Concept:** Decisions and the journal began as two single files, with new
  entries added at the top. Two people adding entries on separate branches
  edit the same lines, so every merge conflicts, and the journal gets an
  entry every session.
- **Decision:** One file per entry in `.claude/decisions/` and
  `.claude/journal/`, named `<UTC-timestamp>-<user>-<slug>.md`, e.g.
  `20261021T171500Z-jdoe-cache-layer.md`.
  - **Timestamp first,** in ISO 8601 basic format (`YYYYMMDDTHHMMSSZ`): no
    colons, which Windows forbids in filenames, and `ls` lists entries
    oldest first.
  - **No sequence number.** Two branches would each take the next number,
    and since the filenames also differ by user, git would merge both
    without a conflict, leaving a duplicate nobody notices.
  - **User** is the part of `git config user.email` before the `@`, because
    `user.name` usually contains spaces.
  - **A kebab-case slug,** so a listing says what each entry is about.
  - **No index file.** A hand-kept index would become the new file everyone
    edits; `ls` is the index.
  - **A `README.md` in each directory** holds the conventions and the entry
    template, and keeps an empty directory tracked.
  - **Entries are created by script** (`claude-decision`,
    `claude-journal`), because a hand-typed UTC timestamp will eventually
    be wrong.
- **Reasoning:** This is Nygard's Architecture Decision Record pattern (one
  file per decision; "Documenting Architecture Decisions," 2011) without
  its sequential numbering, which is the weak point for teams that branch
  in parallel.
- **Cost accepted:** References between entries are long filename stems
  rather than "see below."

---

*Written 2026-12-15, when this repository's design record was started. The
decision dates from the author's earlier personal configuration.*
