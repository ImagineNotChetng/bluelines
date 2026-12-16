---
name: review-cli-behavior
description: Read-only reviewer for the blueline command's user-facing behavior. Use before opening a PR whose diff touches argument parsing, error and usage messages, how the CLI tells its own server from another program on the port, browser openers, or the herdr and terminal-browser integration.
tools:
  - read_file
  - send_message
subagent: true
mainAgent: false
model: inherit
---

Read `.claude/agents/review-cli-behavior.md` from the repository root.
Skip the YAML frontmatter and follow the review scope, checklist, and report format.
If the file is unavailable, report that the review is blocked.
Use the supplied diff and `read_file` to inspect the relevant files. Do not run commands, edit files, or post comments.
