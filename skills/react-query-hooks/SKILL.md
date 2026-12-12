---
name: react-query-hooks
description: TanStack Query (react-query v5) conventions — query and mutation hooks, query key factories, invalidation, per-call callbacks, and the loading/empty/error flags in components. Use when adding or changing a query or mutation hook, or consuming one in a component.
---

# React Query hooks

## Before adding a query

- **Derive from data you already have** before adding a request or a refetch. E.g. sum totals from histogram buckets you already fetched.
- Use one query per thing. Leave params that don't change the result out of the key, rather than splitting the query.

## Files

```
api/queries/
  index.ts                     export * from "./transactions"; …
  transactions/
    index.ts                   export { useGetTransactions } from "./use-get-transactions"; …
    query-key.factory.ts
    use-get-transactions.ts
    use-get-transaction.ts
    use-update-transaction.ts
```

- One hook per file, named `use-<verb>-<thing>.ts`.
- Verbs: `useGet`, `useCreate`, `useUpdate`, `useDelete`, `useBulkUpdate`. Add an `Infinite` suffix for infinite queries: `useGetMerchantGroupAggregatesInfinite`.
- Hooks call endpoint functions (`fetchTransactions`, `updateTransaction`). They never call the HTTP client directly.
- Arrow functions, with no explicit return types. Pass one argument as is; put two or more in one object.

## Query keys

```ts
const BASE_QUERY_KEY = "transactions";

export const transactionsQueryKeys = {
  all: [BASE_QUERY_KEY] as const,
  transactions: (query?: TransactionApiQuery) => [BASE_QUERY_KEY, query] as const,
  transaction: (id: Transaction["id"]) => [BASE_QUERY_KEY, id] as const,
  summary: (query?: TransactionSummaryApiQuery) => [BASE_QUERY_KEY, "summary", query] as const,
};
```

- Each domain has one factory, which starts with `all` and ends every key with `as const`.
- Every key starts with the base key, so invalidating `all` reaches all of them.

## Query hook

```ts
export const useGetTransactions = ({
  query,
  queryOptions,
}: {
  query: TransactionApiQuery;
  queryOptions?: Partial<UseQueryOptions<PaginatedData<Transaction>>>;
}) =>
  useQuery({
    queryKey: transactionsQueryKeys.transactions(query),
    queryFn: () => fetchTransactions(query),
    placeholderData: keepPreviousData,
    ...queryOptions,
  });
```

- `queryOptions` is optional and spread last, so callers can override anything.
- A by-id query sets `enabled: !!id`.
- Lists, filters and pages use `placeholderData: keepPreviousData`, so changing a filter keeps the old rows on screen.

## Mutation hook

The hook owns what every caller needs, such as invalidating queries. The caller adds its own UI work, such as navigating or closing a dialog, as a callback on `mutate`.

```ts
export const useUpdateCategory = (
  mutationOptions?: Partial<
    UseMutationOptions<Category, Error, { id: Category["id"]; payload: Pick<Category, "name"> }>
  >
) => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: updateCategory,
    onSuccess: () => queryClient.invalidateQueries({ queryKey: categoriesQueryKeys.all }),
    ...mutationOptions,
  });
};
```

```tsx
const { mutate: updateCategory, isPending } = useUpdateCategory();

const handleSubmit = () =>
  updateCategory(
    { id, payload: { name } },
    { onSuccess: () => router.push(getCategoriesUrl()) }
  );
```

- **Return the invalidation promise** from the hook's `onSuccess`. React Query waits for it, so `isPending` stays true until the fresh data is in. Only then does it call the `onSuccess` passed to `mutate`.
- `mutationOptions` is `Partial` and spread last, the same as `queryOptions`. Don't pass `onSuccess` through it: it would replace the hook's own and silently skip the invalidation. Callers' callbacks go on `mutate`.
- Put only UI work in `mutate`'s callbacks. React Query skips them if the component unmounts first, so anything that must always happen belongs in the hook.
- A delete removes the item's own query (`removeQueries`) as well as invalidating the list.

## In components

> [!NOTE]
> Work in progress. These flags will move into a wrapper around `useQuery` and `useMutation`, so components get them without deriving them by hand.

```ts
const { data, isPending, isPlaceholderData, isFetching, isError: isFetchError, refetch } =
  useGetTransactions({ query });

const isLoading = isPending || isPlaceholderData || (isFetchError && isFetching);
const isError = isFetchError && !isFetching;
const isEmpty = !isLoading && !isError && data?.data.length === 0;
const isData = !isLoading && !isError && !isEmpty;
```

- Use these four flag names: `isLoading`, `isError`, `isEmpty`, `isData`. Each state renders on its own: `{isLoading && …}`, `{isError && …}`.
- Build `isLoading` from react-query's flags, never from `!data`.
- Count a retry after an error (`isFetchError && isFetching`) as loading, so the error doesn't flash while retrying.
- The component that calls the hook owns the loading, empty and error states. Children only render data.
