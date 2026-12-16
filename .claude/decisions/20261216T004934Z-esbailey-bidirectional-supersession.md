---
date: 2026-12-03
author: esbailey
supersedes: []
superseded_by: []
---

# Entries are immutable, except a back-reference to what supersedes them

- **Concept:** Entries are never edited after merge, so the record shows what
  was believed at the time. A decision that replaces an earlier one lists it
  under `supersedes:`. But nothing in the earlier entry says it was
  replaced, so a reader who finds the old decision first acts on it.
- **Decision:** One edit is allowed to a merged decision entry. When a new
  decision replaces it, in whole or in part, the new entry lists it under
  `supersedes:`, and in the same commit the old entry gets the new one's
  name added to its `superseded_by:` list. The old body stays as written;
  the new entry says which part it replaces. Journal entries carry only
  `corrects:`, and the corrected entry is not edited.
- **Reasoning:** Decisions are read as current guidance, so a reader needs
  the forward link from the old entry. Limiting the edit to one list in
  the frontmatter keeps the body unchanged and the conflict surface to one
  line, made by the person writing the superseding entry. A journal entry
  is never guidance; it records what happened, so the backward
  `corrects:` link is enough.

---

*Written 2026-12-15, when this repository's design record was started. The
decision dates from the author's earlier personal configuration.*
