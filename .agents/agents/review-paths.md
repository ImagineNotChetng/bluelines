---
name: review-paths
description: Read-only reviewer for how blueline names and resolves files. Use before opening a PR whose diff touches path resolution, canonicalization, symlinks, markdown extension checks, file registration, or path keys shared between the CLI and the server.
tools:
  - read_file
  - send_message
subagent: true
mainAgent: false
model: inherit
---

Read `.claude/agents/review-paths.md` from the repository root.
Skip the YAML frontmatter and follow the review scope, checklist, and report format.
If the file is unavailable, report that the review is blocked.
Use the supplied diff and `read_file` to inspect the relevant files. Do not run commands, edit files, or post comments.
