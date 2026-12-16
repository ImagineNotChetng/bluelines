---
name: review-http-security
description: Read-only reviewer for blueline's render server HTTP surface. Use before opening a PR whose diff touches src/server.rs request handling, src/auth.rs, response headers, the CSP and nonce, Host checks, tickets and view keys, link and image rewriting, or the HTML the server emits.
tools:
  - read_file
  - send_message
subagent: true
mainAgent: false
model: inherit
---

Read `.claude/agents/review-http-security.md` from the repository root.
Skip the YAML frontmatter and follow the review scope, checklist, and report format.
If the file is unavailable, report that the review is blocked.
Use the supplied diff and `read_file` to inspect the relevant files. Do not run commands, edit files, or post comments.
