---
name: next-route-handlers
description: Next.js App Router route handlers — composable with* middlewares, one response envelope, Zod validation, scoping every query to the signed-in tenant, list endpoints (paging, sort, search, filters) and Drizzle queries. Use when adding or changing a route handler or the query it runs.
metadata:
  internal: true
---

# Next.js route handlers

Pairs with `api-client`, which unwraps the same response envelope on the client.

## Files

```
app/api/
  categories/route.ts          GET (list), POST (create)
  categories/[id]/route.ts     GET, PUT, DELETE
lib/api/
  middlewares/                 withErrorHandling, withAuth, withAccount, MiddlewareResponse
  query/                       the list query schema builder and per-domain schemas
  types/response.ts            ApiResponse, PaginatedData
```

- One folder per resource. A sub-resource that isn't an id (`/transactions/summary`) is its own folder.

## Middlewares

Wrap every handler in a `with*` middleware. Each one does one check and adds one value to the handler's args, building on the one below it:

```ts
withErrorHandling  try/catch, and turns the handler's result into NextResponse.json with its status
withAuth           session → userId, else 401
withAccount        userId → accountId, else 404
```

```ts
export const withAuth = <Data, Context = unknown>(
  handler: (args: { request: NextRequest; context: Context; userId: string }) => Promise<ApiResponse<Data>>
) =>
  withErrorHandling<Data, Context>(async (request, context) => {
    const session = await auth.api.getSession({ headers: request.headers });
    if (!session) return MiddlewareResponse.unauthorized();

    return handler({ request, context, userId: session.user.id });
  });
```

- A requirement shared by several routes becomes a new `with*` on top of the last one, not a check pasted at the top of each route.

```ts
// ✅
export const GET = withAccount(async ({ accountId }) => { … });

// ❌
export const GET = withAuth(async ({ userId }) => {
  const account = await getAccount(userId);
  if (!account) return MiddlewareResponse.notFound();
  …
});
```

## Responses

Every route returns the same envelope, built with a `MiddlewareResponse` helper. Never call `NextResponse.json` in a route.

```ts
type ApiResponse<T> =
  | { status: number; success: true; data: T }
  | { status: number; success: false; error: string };

return MiddlewareResponse.success(category);     // 200
return MiddlewareResponse.created(category);     // 201
return MiddlewareResponse.notFound("Category not found");
return MiddlewareResponse.conflict("Category name already exists");
```

### Errors

- A validation error is a 400 with the validation message.
- Anything unexpected is a 500 with a generic message. Never send the raw error to the client.

```ts
// In withErrorHandling, the one place that calls NextResponse.json
} catch (error) {
  if (error instanceof ZodError) {
    return NextResponse.json(MiddlewareResponse.badRequest(z.prettifyError(error)), { status: 400 });
  }

  return NextResponse.json(MiddlewareResponse.internalServerError(), { status: 500 });
}
```

## A handler

```ts
export const PUT = withAccount<Category, { params: Promise<{ id: string }> }>(
  async ({ request, context: { params }, accountId }) => {
    const { id } = await params;
    const { name } = UpdateCategorySchema.parse(await request.json());

    const [category] = await db
      .update(categories)
      .set({ name })
      .where(and(eq(categories.id, id), eq(categories.accountId, accountId)))
      .returning();

    if (!category) return MiddlewareResponse.notFound("Category not found");

    return MiddlewareResponse.success(category);
  }
);
```

### Parse the body with a schema

```ts
// ✅
const { name } = UpdateCategorySchema.parse(await request.json());

// ❌ Hand-checked, and the type is still any
const { name } = await request.json();
if (!name) return MiddlewareResponse.badRequest("Name is required");
```

### Scope every query to the tenant

Every read and write filters by the signed-in tenant (account, user or organisation), **including updates and deletes by id**. An id alone lets one user change another's row.

```ts
// ✅
.where(and(eq(categories.id, id), eq(categories.accountId, accountId)))

// ❌
.where(eq(categories.id, id))
```

- When the scoped query returns no row, answer 404. Don't reveal whether the id exists for someone else.

## List endpoints

### One query shape, one schema builder

Every list takes the same query: `page`, `limit`, `sort`, `search` and `filters`. Build each endpoint's Zod schema from one shared builder, given the fields it allows:

```ts
export const TransactionsQuerySchema = createApiQuerySchema({
  sort: ["created", "amount", "merchant"],
  search: ["description", "notes"],
  filters: { numeric: ["amount"], date: ["created"], string: ["category"] },
});
```

- The schema sets the defaults (page 1, a limit, no sort), not the route.
- Send the query as a JSON body (`POST`), so nested filters keep their types.
- Split the files so the client never imports server code: the query **type** in a `client.ts`, the schema and column maps in a `server.ts`.
- Open ranges are optional `from` / `to`. No sentinel such as `Number.MAX_SAFE_INTEGER`.
- When every caller wants an opt-in flag, make it the default and drop the flag.

### Map fields to columns

Map every sortable, searchable and filterable field to its column in a typed record. Never interpolate a field name into SQL.

```ts
// ✅
export const transactionsSortFieldMap: Record<TransactionSortField, PgColumn> = {
  created: transactions.created,
  amount: transactions.amount,
  merchant: merchants.name,
};

const column = transactionsSortFieldMap[sort.by];

// ❌
sql.raw(`ORDER BY ${sort.by}`);
```

### Stable pages

- End every sort with a tie-break by `id`, so rows with equal values don't swap between pages.
- Run the count and the page in one `Promise.all`, with the same joins and `where`.
- Put the `where` for a view in one `get*Where` function, shared by the list, its count and any summary of the same rows.

```ts
const where = getTransactionsWhere({ accountId, search, filters });

const [[{ total }], rows] = await Promise.all([
  db.select({ total: count() }).from(transactions).where(and(...where)),
  db.select(columns).from(transactions).where(and(...where)).orderBy(...orderBy, asc(transactions.id)).limit(limit).offset(offset),
]);
```

### Server first

- Filter, sort and paginate on the server, even for short lists. Ask for a high limit rather than fetching everything and filtering on the client.
- Need a new field in a response? Extend the existing type (`PaginatedData<T>` gets a `grandTotal`) rather than wrapping it.

## Drizzle

- Prefer the SQL-like `db.select()` to the relational `db.query.*.findMany({ with })`, so every query reads the same way.
- Use `db.$count()` for a plain total.
- Use the aggregation helpers (`count`, `countDistinct`, `sum`, `avg`, `min`, `max`) over a raw `sql` template where they fit. Keep raw `sql` for what they can't express (`FILTER (WHERE …)`, `NULLS LAST`), and type it: ``sql<number>`…` ``.
- Escape user input in `ILIKE` patterns (`%`, `_`, `\`).
- Run related writes in `db.transaction`.
- Generate migrations from the schema with drizzle-kit, with a name that says what changed.
