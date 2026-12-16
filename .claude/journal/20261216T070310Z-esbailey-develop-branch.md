---
date: 2026-12-15
author: esbailey
corrects: []
---

# Create `develop`

`main` held two untagged commits, against the GitFlow rule that `main`
holds only tagged releases. At the author's request, `develop` was created
at `5aaafa6` and checked out. Creating it showed that `origin`
(`git@github.com:esba1ley/governance`) already exists and that `d58dbd4` is
on `origin/main`. The previous `STATUS.md` said there was no remote; that
was wrong, and `STATUS.md` is rewritten here from git.

Changed:
- `develop` — new branch at `5aaafa6`, not pushed.
- `.claude/STATUS.md` — Branch is now `develop`, with `origin` named.

Verified:
- `git log origin/main` shows `d58dbd4`, and `main` is one commit ahead of
  it.
- `bin/claude-status-check` exited 1 on the old Branch bullet. It exits 0
  after the rewrite.

Still open:
- `main` is one commit ahead of `origin/main` with `5aaafa6`, which is
  untagged. The author decides whether to tag it as a release or reset
  `main` back to `d58dbd4`.
- Moving `bin/` and adding an icon; see
  `20261216T070202Z-esbailey-status-as-of-in-body`.
