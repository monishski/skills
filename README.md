# skills

Agent skills for front-end work and the git and pull-request workflow around it. They work with any agent that supports the [Agent Skills](https://skills.sh) format.

## Install

```sh
npx skills add monishski/skills                                   # all skills
npx skills add monishski/skills --skill react-components          # just one
```

## Skills

### Front-end

| Skill | What it covers |
| --- | --- |
| `react-components` | Component layout and order, early returns, state ownership, props, when to extract |
| `react-query-hooks` | Query and mutation hooks, query key factories, invalidation, loading/empty/error flags |
| `api-client` | An axios wrapper, a client that unwraps the API's response format, typed endpoint functions |
| `routing` | `get*Path` and `get*Url` helpers, query strings built with the page's own parsers, filters in the URL, active links |
| `typescript-style` | Helper naming and placement, constants, types without casts, control flow, comments |
| `tailwind-styling` | Primitives over raw elements, tokens over raw values, loading/empty/error visuals, pixel-parity checks |
| `next-route-handlers` | Next.js route handlers: `with*` middlewares, a response envelope, Zod, tenant scoping, list endpoints, Drizzle |
| `component-library` | Building a component library on headless libraries: composition, variants, tokens, stories |

### Git and pull requests

| Skill | What it covers |
| --- | --- |
| `branching-nomenclature` | Branch names: ticket or commit-type prefix, sync branches |
| `git-commit-messages` | Conventional commit format and how to split commits |
| `pull-request-conventions` | PR titles, drafts, labels and a short body template |
| `pull-request-comment-response` | Replying to review threads with a commit per thread |
