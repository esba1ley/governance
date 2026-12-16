---
date: 2026-12-15
author: esbailey
supersedes: [20261216T004936Z-esbailey-plan-and-status-lifecycle]
superseded_by: []
---

# `STATUS.md` marks its as-of entry in the Last session bullet

- **Concept:** `STATUS.md` named the journal entry it was written against
  in an `as_of:` frontmatter field. The `@STATUS.md` import in `CLAUDE.md`
  drops frontmatter, so Claude never saw the field. The rule telling Claude
  to compare it with the newest journal entry could not be followed from
  context; only `claude-status-check` could act on it.
- **Decision:** Replaces the `as_of:` frontmatter in
  `20261216T004936Z-esbailey-plan-and-status-lifecycle`; the rest of that
  entry stands. `STATUS.md` has no frontmatter. Its **Last session**
  bullet carries the mark: the first code span names the journal entry,
  or the bullet reads `none`. `claude-status-check` parses that bullet the
  way it already parses the Branch bullet.
- **Reasoning:**
  - Moving the mark into the body is the only way the import delivers it.
  - The Last session bullet already held the same entry name. A separate
    `As of:` line or a sixth bullet would put one fact in the file twice,
    free to drift apart.
  - The cost is that the script parses markdown emphasis rather than a
    `key: value` line, so a hand edit that drops the `**` breaks the
    check. It fails loudly (exit 2), not silently.
