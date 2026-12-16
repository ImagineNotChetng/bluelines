---
name: review-lifecycle
description: Read-only reviewer for blueline's process lifecycle and concurrency. Use before opening a PR whose diff touches server startup or shutdown, the token file, signal handling, the shared state mutex, file watching, SSE reload, or the CLI's start/stop/navigate sequencing.
tools:
  - read_file
  - send_message
subagent: true
mainAgent: false
model: inherit
---

Read `.claude/agents/review-lifecycle.md` from the repository root.
Skip the YAML frontmatter and follow the review scope, checklist, and report format.
If the file is unavailable, report that the review is blocked.
Use the supplied diff and `read_file` to inspect the relevant files. Do not run commands, edit files, or post comments.
