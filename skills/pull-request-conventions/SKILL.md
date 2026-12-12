---
name: pull-request-conventions
description: Opening a pull request. Use whenever creating or updating a PR.
---

# Pull request conventions

## Rules

- Use the branch name as the title: `<ticket-id>/<short-kebab-description>` with a ticket, otherwise `<type>/<short-kebab-description>`, same types as commit messages (`build`, `bump`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`). E.g. `abc-123/add-empty-state`, `bump/vite-8`, `fix/audit-override`.
- Always open as **draft** (`draft: true`). Never un-draft; the author validates and marks ready themselves.
- Assignee: whoever is pushing — just make sure the PR is assigned.
- Reviewers: **ask who to add** if unsure — in independent projects (1 contributor) this is not required.
- Label: one per feature/epic. If it doesn't exist for the feature, ask the user what label to create — give a suggestion.
- Body: follow the repo's `.github/PULL_REQUEST_TEMPLATE.md` if it has one; otherwise template below with — 🎯 Main changes / 📸 Preview section markup.
- Description: **easy to read is the goal — don't overload the reviewer.** 3–15 bullet points preferred, 1–2 sentences each max. Tables, code snippets, and alerts (`> [!NOTE]`) are welcome when they make it clearer. Do not lose detail though, convey everything that is important
- Preview: just `⏳` until there's something to show.
- When editing an existing PR body: **never lose artifacts (videos/screenshots) in Preview.** Body updates replace the whole text — fetch the current body first and carry the Preview section over untouched.


```md
### 🎯 Main changes:

<bullet-points>

---

### 📸 Preview:

⏳
```

