# skills

Agent skills for git and pull-request workflow. They work with any agent that supports the [Agent Skills](https://skills.sh) format.

## Install

```sh
npx skills add monishski/skills                                   # all skills
npx skills add monishski/skills --skill git-commit-messages       # just one
```

## Skills

| Skill | What it covers |
| --- | --- |
| `branching-nomenclature` | Branch names: ticket or commit-type prefix, sync branches |
| `git-commit-messages` | Conventional commit format and how to split commits |
| `pull-request-conventions` | PR titles, drafts, labels and a short body template |
| `pull-request-comment-response` | Replying to review threads with a commit per thread |
