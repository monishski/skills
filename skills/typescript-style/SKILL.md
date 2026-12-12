---
name: typescript-style
description: TypeScript conventions — helper and utility functions (naming, arguments, placement), constants, types without casts, control flow and comments. Use when writing or reviewing any TypeScript or TSX.
---

# TypeScript style

## Helpers and utils

### Name by what it does

| Prefix | Does | Example |
| --- | --- | --- |
| `get*` | Derives a value | `getPluralised`, `getScopeLabel`, `getTransactionsWhere` |
| `format*` | Turns a number or date into display text, with Intl | `formatAmount`, `formatDateRange`, `formatPercentage` |
| `parse*` | Turns a string into a value | `parseAsCalendarDate` |
| `is*` / `has*` | Returns a boolean | `isNonSpending`, `hasFilters` |

```ts
getCapitalised("hello"); // ✅
capitalize("hello");     // ❌ no prefix, and US spelling next to getPluralised
```

### One argument as is, two or more in an object

```ts
formatPercentage(0.17);                                    // ✅ one argument
getPluralised({ count, one: "category", many: "categories" }); // ✅ named at the call site

getPluralised(count, "category", "categories");            // ❌ which string is which?
```

### Arrow functions, with an example output

Helpers are arrow functions; only React components use `function`. Put a one-line example of the output above a formatter, so a reader doesn't have to run it in their head:

```ts
// "1 category", "2 categories"
export const getPluralised = ({ count, one, many }: { count: number; one: string; many: string }) =>
  `${count} ${count === 1 ? one : many}`;
```

### Format with Intl, in one locale

Use `Intl` (`toLocaleString`, `Intl.NumberFormat`, `Intl.DateTimeFormat`) instead of building strings by hand, with the locale from one constant:

```ts
// constants.ts
export const LOCALE = "en-GB";

// ✅
ratio.toLocaleString(LOCALE, { style: "percent", maximumFractionDigits: 0 });

// ❌ The same value hardcoded in every formatter
ratio.toLocaleString("en-GB", { style: "percent" });
```

### Put it where its callers are

| Used by | Lives in |
| --- | --- |
| One component | That file, above the props type |
| One feature folder | `utils.ts` in that folder |
| The whole app | `src/utils/<data type>.ts` (`amount.ts`, `date.ts`, `string.ts`) |
| Server code only | Next to what uses it, e.g. `lib/api/query/sql.ts` |

Move a helper up only when a second caller appears. A label ternary in JSX becomes a small `get*` above the props type:

```tsx
const getTitle = (measure: Measure) => (measure === "count" ? "Transactions" : "Spend");

export type SummaryHistogramProps = { measure: Measure };
```

## Constants

- Used in one file: define it in that file. Used once: inline it.
- Used in several files: put it in the nearest `constants.ts` (`transactions/constants.ts`), or `lib/constants.ts` when features share it. A hardcoded copy of the value counts as a use.
- Don't export a constant from a component or hook so another file can import it. Move it to `constants.ts`.
- Don't make styling values constants (`ICON_STROKE`, `MENU_SIDE_OFFSET`, a className string). Inline them; repetition is fine.

## Types

### No `as` casts

`as const` is fine. For anything else there's a typed route: a generic, a typed hook, `satisfies`, or reading from your own typed data.

```ts
const by = SORT_FIELDS.find((field) => field === value); // ✅ narrowed by the data
if (!by) return null;

const by = value as SortField;                            // ❌ unchecked
```

### No explicit return types

Let inference do it. The type follows the code when the code changes.

```ts
export const getSummary = ({ buckets }: { buckets: Bucket[] }) => buckets.reduce(…); // ✅
export const getSummary = ({ buckets }: { buckets: Bucket[] }): Summary => …;        // ❌
```

### Derive types, don't redeclare them

```ts
id: Transaction["id"];                 // ✅ follows the entity
payload: Pick<Category, "name">;       // ✅

id: string;                            // ❌ drifts if the entity changes
payload: { name: string };             // ❌
```

Don't widen an existing type for one caller. Derive a narrower one where it's used.

### One source for a list and its type

```ts
export const SORT_FIELDS = ["created", "category", "absAmount"] as const;
export type SortField = (typeof SORT_FIELDS)[number]; // ✅

type SortField = "created" | "category" | "absAmount";  // ❌ a second copy to keep in sync
```

### `type` over `interface`, and explicit flags

- Use `type`, not `interface`.
- Give a behaviour its own boolean instead of overloading a missing field:

```ts
meta: { label: "Merchant", showInPicker: false } // ✅
meta: { label: undefined }                       // ❌ "no label" now also means "hidden"
```

## Control flow

### Early returns over ternaries

```ts
// ✅
if (ratio > 0 && ratio < 0.005) return "<1%";
return ratio.toLocaleString(LOCALE, { style: "percent", maximumFractionDigits: 0 });

// ❌
return ratio > 0 && ratio < 0.005
  ? "<1%"
  : ratio.toLocaleString(LOCALE, { style: "percent", maximumFractionDigits: 0 });
```

A single-statement `if` has no braces.

### Short named consts over one long line

Break a long expression into short consts, each named for one idea. It's more lines, but each one reads on its own:

```ts
// ✅
const hasFailed = isFetchError && !isFetchNextPageError;
const isSearching = hasSearch && (search !== debouncedSearch || isPlaceholderData);
const isLoading = isPending || (isPlaceholderData && !isSearching) || (hasFailed && isFetching);

// ❌ The same logic in one line
const isLoading =
  isPending ||
  (isPlaceholderData && !(hasSearch && (search !== debouncedSearch || isPlaceholderData))) ||
  (isFetchError && !isFetchNextPageError && isFetching);
```

A long condition in an `if` gets a name too:

```ts
const hasFilters = search !== "" || categoryIds.length > 0 || amountRange !== null;
if (!hasFilters) return null;
```

### Booleans say exactly one thing

- Name a boolean for exactly what it means: `hasSearch`, `isSearching`. A name like `hasSpend` is too vague.
- Don't keep two booleans for the same fact. Keep one, and negate it where needed:

```ts
// ❌ Two names for one fact, which can drift apart
const hasItems = items.length > 0;
const isEmpty = items.length === 0;

// ✅
const isEmpty = items.length === 0;
```

- Question near-duplicates like `hasActive` (some item is active) next to `isActive` (this item is). If both are needed, name them so they can't be confused: `hasActiveItem` and `isActive`.

### One pass, not two

```ts
// ✅
const { matched, unmatched } = items.reduce(…, { matched: [], unmatched: [] });

// ❌
const matched = items.filter(isMatch);
const unmatched = items.filter((item) => !isMatch(item));
```

### Don't be defensive

Trust the types. No `typeof` check on a typed value, and no `?? undefined` or `|| undefined` unless the target type needs it.

```ts
const total = summary.total;                                           // ✅
const total = typeof summary.total === "number" ? summary.total : 0;   // ❌
```

### No alias consts

Destructure and use the value. Don't rename it on the next line:

```ts
const isDisabled = disabled; // ❌
```

## Comments

- Comment only a rule that isn't obvious from the code. One sentence, next to the code it explains.
- Use `// TODO:` for a planned refactor.
- Don't narrate the code.

```ts
// Postgres puts nulls first when descending, so no category stays last   ✅ explains why
orderBy.push(sql`${column} desc nulls last`);

// Push the order by onto the array                                        ❌ restates the line
orderBy.push(sql`${column} desc nulls last`);
```
