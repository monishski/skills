---
name: routing
description: Typed route helpers for apps whose router doesn't type routes itself (e.g. Next.js without typedRoutes) — one routing file with a get*Path and get*Url per page, query strings built with the page's own nuqs parsers, filters kept in the URL, and the active-link check. Use when adding a page, linking to one, navigating in code, or adding a filter, sort or page to the URL.
---

# Routing

This is for apps where the router doesn't type routes for you. If yours does (Next.js `typedRoutes`, TanStack Router), use that for paths. The search-params rule below still applies.

## One file, two helpers per page

Every route lives in `src/routing.ts`, grouped by page in the order the navigation shows them. Each page gets two helpers:

- `get<Page>Path`: where the page lives. A pathname with its path params, without a query string. Use it to **match** routes, e.g. active navigation.
- `get<Page>Url`: how to **link** to the page, with typed path params and search params. Use it in every `Link`, `router.push` and `redirect`.

```ts
export const getSettingsPath = () => "/settings";
export const getSettingsUrl = () => getSettingsPath();

export const getTransactionsPath = () => "/transactions";
export const getTransactionsUrl = (searchParams: TransactionsSearchParams = {}) =>
  serializeTransactionsSearchParams(getTransactionsPath(), searchParams);

export const getTransactionPath = (id: Transaction["id"]) => `${getTransactionsPath()}/${id}`;
export const getTransactionUrl = (id: Transaction["id"]) => getTransactionPath(id);
```

- Always write both, even when the Url just returns the Path. Then every link calls a Url and every match calls a Path, and nobody has to check which one a route has.
- Build child routes from the parent's Path (`${getTransactionsPath()}/${id}`), so renaming a section is one change.
- Type path params from the entity (`Transaction["id"]`), not `string`.
- Name list pages in the plural and detail pages in the singular (`getTransactionsUrl` / `getTransactionUrl`). Prefix actions with the verb: `getCreateCategoryUrl`.

## Never a hand-written route

```tsx
<Link href={getCategoryUrl(category.id)}>{category.name}</Link>   // ✅
router.push(getCategoriesUrl());                                   // ✅

<Link href={`/categories/${category.id}`}>{category.name}</Link>  // ❌
router.push("/categories");                                        // ❌
```

## Search params: one set of parsers for reading and writing

A page reads its search params with nuqs parsers. Its Url builds them with **the same parsers**, through `createSerializer`. Then the link and the page can't disagree about the format.

Keep the parsers in a `search-params.ts` next to the page, imported by both:

```ts
// app/transactions/search-params.ts
export const transactionsSearchParams = {
  categoryIds: parseAsArrayOf(parseAsString).withDefault([]),
  merchantGroupIds: parseAsArrayOf(parseAsString).withDefault([]),
};

export type TransactionsSearchParams = Partial<inferParserType<typeof transactionsSearchParams>>;
```

```ts
// routing.ts
const serializeTransactionsSearchParams = createSerializer(transactionsSearchParams);

export const getTransactionsUrl = (searchParams: TransactionsSearchParams = {}) =>
  serializeTransactionsSearchParams(getTransactionsPath(), searchParams);

getTransactionsUrl({ categoryIds: ["a", "b"] }); // "/transactions?categoryIds=a,b"
getTransactionsUrl();                            // "/transactions"
```

```ts
// The page
const [filters, setFilters] = useQueryStates(transactionsSearchParams);
```

- Default values are left out of the URL, and an unknown key is a type error.

```ts
// ❌ A second encoding the page doesn't read
const queryString = qs.stringify(searchParams, { arrayFormat: "repeat" });
return `${getTransactionsPath()}?${queryString}`;
// "/transactions?categoryIds=a&categoryIds=b": nuqs reads only "a".
// With no params it also leaves a stray "?".
```

## Filters in the URL

A page's filters, sort and page number live in its search params, so a view can be shared, bookmarked and restored with Back. Read and write them together with `useQueryStates` and the page's parsers.

- Anything that changes while typing (a search box) uses `history: "replace"`, so each keystroke doesn't add a history entry. Discrete choices (a filter, a sort, a page) push.
- Debounce typed values before they reach a query (about 300ms). The input shows the raw value; the query gets the debounced one.
- Changing a filter or the sort resets the page, by setting it to `null` in the same update.

```ts
const [{ page, ...filters }, setQueryStates] = useQueryStates(transactionsSearchParams, {
  history: "push",
});

const setFilters = (values: Partial<typeof filters>) => setQueryStates({ ...values, page: null });

const debouncedSearch = useDebouncedValue({ value: filters.search });
```

```ts
// transactionsSearchParams
search: parseAsString.withDefault("").withOptions({ history: "replace" }),
```

- State that only one component reads and nobody would share (a list's own search box, an open menu) stays in `useState`.

## Active navigation

Navigation items use the Path. An item is active on its own page and on any page under it:

```tsx
const pathname = usePathname();

const isActive = pathname === item.href || pathname.startsWith(`${item.href}/`);
```

- Compare whole segments. `startsWith(item.href)` alone would mark `/transactions` active on `/transactions-archive`.
- The home path (`/`) only matches exactly, or it would be active everywhere.
