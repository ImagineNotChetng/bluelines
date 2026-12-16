# CLAUDE.md

Instructions for coding agents working in this repository. `AGENTS.md` is a
symlink to this file, so agents that read either name get the same rules.

## Language

All source code, code comments, commit messages, pull request titles and
descriptions, README, and other documentation in this repository must be
written in English, even when the user writes in another language (such as
Japanese). Chat replies to the user may follow the user's language.

## Git worktrees

Use a dedicated worktree under `.worktrees/<name>` only when working in a
checkout that a human also uses (e.g. a local clone on the developer's machine).
In that case, never edit files, run builds, or commit directly on the primary
checkout (`main`):

- Before making changes, create a worktree from the latest `main` (or
  `origin/main`):
  ```sh
  git worktree add -b <branch> .worktrees/<name> main
  ```
- Perform all file edits, `cargo` commands, and `git` operations inside that
  worktree directory so the primary checkout stays clean on `main`.
- If your session already runs in its own disposable clone or container (e.g. a
  cloud session) or inside a dedicated linked worktree, work there directly; do
  not create a nested worktree.
- `.worktrees/` is listed in `.gitignore`; never commit anything under it.
- After the pull request is merged or abandoned, remove the worktree:
  ```sh
  git worktree remove .worktrees/<name>
  ```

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

`.claude/agents/` holds the shared review checklists and report formats.
Claude Code uses these files directly. Codex uses the same agent names in
`.codex/agents/` (TOML), and Antigravity uses them in `.agents/agents/`
(Markdown wrappers). Each wrapper instructs the reviewer to read the matching
file under `.claude/agents/`. Maintain the checklists in `.claude/agents/`
only.

| Agent | Run it when the diff touches |
| --- | --- |
| `review-http-security` | server routes, response headers, CSP/nonce, Host check, auth, tickets, which files a page may expose, emitted HTML |
| `review-lifecycle` | server start/stop, token file, signals, the shared state mutex, file watching, reload, waits and timeouts, CLI start/stop/navigate ordering |
| `review-paths` | path joining, normalization, symlinks, extension checks, path keys shared by CLI and server |
| `review-cli-behavior` | argument parsing, error messages, telling blueline from other servers, tickets the CLI mints, openers, per-tab intent |

Before opening a pull request that changes code:

1. Pick every agent whose focus the diff touches; skip the rest.
2. Dispatch them all in one message, so they run in parallel.
3. Give each the same self-contained context, since they cannot run
   `git diff` or see your conversation: the change's goal and linked issue,
   any intentional behavior changes, and the unified diff with context
   (`git diff main...HEAD`), not only the list of changed files.
4. Synthesize before acting: check each finding against the diff and the
   code, drop false positives, merge duplicates by root cause, and produce
   one severity-ordered list. Do not forward raw agent output to the user.
5. When two agents' suggestions conflict, prefer the one from the agent
   earlier in this order: `review-http-security`, `review-lifecycle`,
   `review-paths`, `review-cli-behavior`. Say in the PR which one you
   followed and why.
6. Fix each confirmed finding or note why it is left, then open the PR.

Codex review stays the final gate before merging.
