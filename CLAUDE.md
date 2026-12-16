# CLAUDE.md

Instructions for coding agents working in this repository. `AGENTS.md` is a
symlink to this file, so agents that read either name get the same rules.

## Language

All source code, code comments, commit messages, pull request titles and
descriptions, README, and other documentation in this repository must be
written in English, even when the user writes in another language (such as
Japanese). Chat replies to the user may follow the user's language.

## Merging pull requests

This repo is also reviewed by Codex (`chatgpt-codex-connector[bot]`). Never merge a
pull request until Codex has finished reviewing its current head commit:

- Codex keeps a summary comment on the PR (`<!-- codex-pull-request-review-summary -->`).
  Its `codex-review-state:v1` JSON must show `code_review.status` = `completed`,
  `code_review.commit_sha` matching the PR's current head, and
  `has_unresolved_findings` = `false`.
- Codex does not re-review on push. If the head has moved since its last review,
  comment `@codex review` on the PR and wait for the new result.
- Codex never approves. A 👍 reaction from it on the PR means it found nothing.
- Address or reply to every Codex finding before merging.

## Focused review before opening a pull request

`.claude/agents/` holds four read-only review subagents, each with one focus
and a checklist drawn from real bugs in this repo:

| Agent | Run it when the diff touches |
| --- | --- |
| `review-http-security` | server routes, response headers, CSP/nonce, Host check, auth, tickets, link/image rewriting, emitted HTML |
| `review-lifecycle` | server start/stop, token file, signals, the shared state mutex, file watching, reload, CLI start/stop/navigate ordering |
| `review-paths` | path resolution, canonicalization, symlinks, extension checks, path keys shared by CLI and server |
| `review-cli-behavior` | argument parsing, error messages, telling blueline from other servers, openers, herdr/terminal-browser |

Before opening a pull request that changes code, run in parallel every agent
whose focus the diff touches, give each the list of changed files, and fix or
answer each finding. Skip agents whose focus the diff does not touch. These
reviews come before Codex; Codex review stays the final gate before merging.
