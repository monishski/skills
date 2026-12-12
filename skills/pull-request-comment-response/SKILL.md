---
name: pull-request-comment-response
description: Address review comments on a PR. Use when responding to PR review feedback
---

# PR comment response

## Rules

- One commit per review thread where the concerns are separable — don't bundle threads into one commit. A file spanning two concerns goes with the more significant one, said so in the message.
- Push before replying — commit hashes in replies only resolve as links once pushed.
- Reply **once per thread** (not once per comment), in this format:
  ```
  [Authored by <Model>]

  See <commit-hash>

  - 1 to max 4 bullets of what was done
  ```
- Quote-reply (open with `> <the line being answered>`) in **main-conversation comments** — that tab is flat, so the quote is what ties a reply to what it answers. Inline review threads don't need it (the reply already sits under the comment); quote there only to single out one line in a long thread.
- Cite multiple hashes when a fix genuinely spans commits (`See <a> and <b>`).
- Changes **not** raised in any thread (requested verbally, or a wider-blast-radius rename) get a top-level PR comment in the same format.
- Use the reply to surface anything the reviewer should know but didn't ask — a knock-on test change, or why one instance was deliberately left alone.

