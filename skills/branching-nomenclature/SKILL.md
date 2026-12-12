---
name: branching-nomenclature
description: Branch naming conventions. Use whenever creating or renaming a git branch.
---

# Branching nomenclature

## Rules

- With a ticket, prefix with the ticket ID: `<ticket-id>/<short-kebab-description>`. E.g. `abc-123/add-empty-state`.
- Without a ticket, prefix with the commit type: `<type>/<short-kebab-description>`, same types as commit messages (`build`, `bump`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`). E.g. `bump/vite-8`, `fix/audit-override`.
- Keep the whole branch name lowercase, ticket ID included; kebab-case description, ≤ ~25 chars
- Main→feature merge-backs: `sync/<feature>-with-main-changes-<DDMMYYYY>-<HHMM>` (date is DDMMYYYY, not ISO; time is 24-hour). E.g. `sync/table-card-with-main-changes-12122026-1430`. The merge gets its own reviewable PR, and the date and time keep repeated syncs from colliding.

