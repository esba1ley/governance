---
date: 2026-12-15
author: esbailey
supersedes: []
superseded_by: []
---

# POSIX `sh` scripts, with an explicit author token

- **Concept:** The scripts began as zsh: the scaffold as a function sourced
  from `~/.zshrc`, the entry helpers as `#!/bin/zsh` scripts. Adopters run
  other shells, and plugins ship executables, not functions to source. The
  author token in entry filenames also came only from `user.email`, so one
  author's email change mid-project changed the token on new entries.
- **Decision:**
  - Every script in `bin/` is POSIX `sh`, needing only git and POSIX
    utilities, with `LC_ALL=C` set so slug checks and globbing behave the
    same everywhere. `claude-init` becomes a script.
  - `git config governance.user` overrides the author token. Without it,
    the token is the part of `user.email` before the `@`. A token unsafe in
    a filename is refused.
  - `claude-entry` creates the file with `noclobber` set, so the existence
    check and the create are one step.
  - Skills call scripts by `${CLAUDE_PLUGIN_ROOT}` path, not by bare name.
- **Reasoning:** POSIX `sh` runs wherever Claude Code's Bash tool does.
  The override lets an author keep one stable token across email changes
  or pick one for a team. The plugin's `bin/` comes after the user's own
  PATH, so a bare name can resolve to an unrelated command of the same
  name; the full path cannot.
- **Not yet verified:** the scripts have run only under macOS `/bin/sh` and
  `dash`, not on Linux.
