---
name: git-commit-messages
description: Commit message conventions. Use whenever writing a git commit.
---

# Git commit messages

## Format

```
<type>(<scope>): <message>
```

- `<type>` is one of: `build`, `bump`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test` (commitlint conventional types, plus `bump` for dependency bumps).
- `<scope>` is optional — a component or area, e.g. `(ButtonForm)`, `(scope-filters)`.
- If you add a `Co-Authored-By` trailer, name the model actually running this session — don't copy a stale one from an earlier commit.

## Rules

- Split work into logical commits, one concern each — a `feat` commit for the feature, a separate `fix` for unrelated polish.
- **Baby commits preferred**: split by layer within a feature — e.g. the endpoint/react-query hooks in one commit, the UI that consumes them in the next.
- When addressing PR review: one commit per review thread where separable.

## Examples

```
fix(scope-filters): disable filter chips with zero matches
feat(business-goals): add empty-state placeholder
test(templates): cover suggested-templates list
```

Bad: `fixed the chips` (no type).