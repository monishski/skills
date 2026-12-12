---
name: react-components
description: React component conventions — file layout and the order inside a component, early returns, state ownership, props, and when to extract or split. Use when writing, splitting or reviewing a React component.
---

# React components

## Anatomy

```tsx
"use client";

import { useState } from "react";

import { useGetCategoryAggregates } from "@/api/queries";

// Small helpers sit above the props type
const getScopeLabel = ({ count }: { count: number }) => `${count} categories`;

export type CategoryFilterProps = {
  categoryIds: string[];
  onCategoryIdsChange: (categoryIds: string[]) => void;
};

export function CategoryFilter({ categoryIds, onCategoryIdsChange }: CategoryFilterProps) {
  // 1. Refs           useRef
  // 2. Routing        usePathname, useRouter, useParams
  // 3. Other hooks    useQueryClient, useMediaQuery
  // 4. Store          useDispatch, useSelector
  // 5. Local state    useState
  // 6. Server state   react-query hooks
  // 7. Effects        useEffect
  // 8. Handlers       handle*
  // 9. Derived consts isLoading, filtered lists
  // 10. Early returns
  return (/* JSX */);
}
```

## Declaration

- Components use a function declaration: `export function CategoryFilter() {}`. Helpers and hooks are arrow functions: `const getScopeLabel = () => …`.
- Props use `type`, not `interface`. Name it `<Component>Props` and always export it.

## Order inside the body

The numbered order is for readability, not a strict rule. Skip any group the component doesn't need.

- Move something up when a later line needs it. E.g. `useDebouncedValue({ value: search })` goes right after the `useState` it reads, and the consts a hook takes (table `state` for `useDataTable`) go just above it.
- Early returns (skeleton, guard, `null`) go after every hook, right before the JSX.

## Early returns over ternaries

When a component renders a different state, such as a skeleton or a fallback, return it early instead of switching inside the JSX with a ternary. Repeat the shared wrapper in each return. Each return then reads top to bottom as one complete state, and the main return keeps the data path only.

```tsx
export function SummaryFigures({ summary, isFetching }: SummaryFiguresProps) {
  if (isFetching || !summary) {
    return (
      <Surface variant="inset">
        <TextSkeleton type="display-3" className="w-40" />
      </Surface>
    );
  }

  const { total } = summary;

  return (
    <Surface variant="inset">
      <Typography type="display-3">{formatAmount({ pence: total })}</Typography>
    </Surface>
  );
}
```

```tsx
// ❌ One wrapper, both states mixed inside it
return (
  <Surface variant="inset">
    {isFetching || !summary ? <TextSkeleton /> : <Typography>{…}</Typography>}
  </Surface>
);
```

- The early return also narrows the types: after `if (!summary) return …`, `summary` is defined, with no `?.` below.
- The same applies inside render callbacks such as table cells and `map`: `if (!merchantGroup) return <NoMerchant />;`.

## Handlers

- Name a handler `handle<Event>`: `handleSubmit`, `handleLoadMore`. Callback props are named `on<Event>`: `onCategoryIdsChange`.
- A one-line handler can stay inline in the JSX: `onDismiss={() => onCategoryRemove(id)}`.

## Derived values

- Derive in render. Don't copy props or query data into state with an effect.
- Build filtered or mapped values in named consts before the return, not inline in a prop:

```tsx
const selectedCategories = categories.filter(({ id }) => categoryIds.includes(id));
const hasFilters = search !== "" || categoryIds.length > 0;

return <Combobox items={categories} value={selectedCategories} active={hasFilters} />;
```

- Don't write `useMemo`, `useCallback` or `memo` by hand. The React Compiler memoises for you; if the project doesn't have it, turn it on.

## State ownership

### Controlled only

A component receives its value and reports changes. It never keeps its own copy of a prop.

```tsx
// ✅ The parent owns the value
<CategoryFilter categoryIds={categoryIds} onCategoryIdsChange={setCategoryIds} />

// ❌ A copy that drifts from the parent
function CategoryFilter({ defaultCategoryIds }: CategoryFilterProps) {
  const [categoryIds, setCategoryIds] = useState(defaultCategoryIds);
```

- Name the pair after the domain (`categoryIds` / `onCategoryIdsChange`), or `value` / `onChange` for a generic control.
- No `defaultValue` props. If a caller needs a starting value, it owns the state.

### Local state is for UI the parent never reads

Keep it local when it's open/closed, the search text, the visible month or a sort menu. Lift it when the parent acts on it.

```tsx
export function CategoryFilter({ categoryIds, onCategoryIdsChange }: CategoryFilterProps) {
  const [search, setSearch] = useState(""); // only filters the list here: local
  // categoryIds filters the whole page: the parent owns it
```

### The parent derives, the child reports

The component that knows the context works out counts, warnings and what's hidden, and passes the result down. The child renders it and reports events. It doesn't reach for context it wasn't given.

```tsx
// Parent
const hiddenCount = categories.filter(isNonSpending).length;

<CategoriesLegend
  categories={visibleCategories}
  hiddenCount={hiddenCount}
  onCategoryIdsChange={setCategoryIds}
/>
```

A concept the parent introduces, such as a setting or a filter, is handled by the parent, not threaded down for the child to apply.

### Reset with key, not an effect

```tsx
// ✅ A different category mounts a fresh form
<CategoryForm key={category.id} category={category} />

// ❌ Syncing state to a prop
const [name, setName] = useState("");
useEffect(() => {
  setName(category.name);
}, [category]);
```

## Props

### Order and naming

Content props first (what it shows), then behaviour (what it does), with each value next to its `on*Change`:

```tsx
export type MerchantsCardProps = {
  title: string;
  merchants: Merchant[];
  merchantGroupIds: string[];
  onMerchantGroupIdsChange: (merchantGroupIds: string[]) => void;
  isDisabled?: boolean;
};
```

- Name props after the domain, not the data shape. A reader of the parent should know what's passed without opening the child:

```tsx
// ✅
<MerchantFilter merchantGroupIds={merchantGroupIds} dateRange={dateRange} minDate={minDate} />

// ❌ Ids of what? A range of what?
<MerchantFilter ids={merchantGroupIds} range={dateRange} min={minDate} />
```

- Name a prop right the first time. Don't rename it on destructure (`{ scrollbar: showScrollbar }`). Call it `showScrollbar`.
- Defaults go in the signature, not in a check later:

```tsx
// ✅
function MerchantsList({ visibleRows = 8 }: MerchantsListProps) {}

// ❌
const rows = visibleRows ?? 8;
```

### A state prop, not a swapped variant

Keep the variant fixed and pass the state, so the look of each state lives in the primitive:

```tsx
<Button variant="ghost" active={isOpen} />                 // ✅
<Button variant={isOpen ? "secondary" : "ghost"} />        // ❌
```

### Extend the library's props

Build on the props type of the element or component you render instead of listing props by hand:

```tsx
// ✅ Every svg prop, for free
export function MonzoLogoSVG(props: React.ComponentProps<"svg">) {
  return <svg viewBox="0 0 24 24" {...props} />;
}

// ✅ The input's props plus one of its own
export type SearchInputProps = React.ComponentProps<typeof Input> & { onClear: () => void };

// ❌ Re-listing value, placeholder, disabled, onChange… or a long Omit<>
```

### Library features before wrapper elements

If the library has a prop for it, use the prop instead of adding an element:

```tsx
// ✅ The trigger renders as the button
<TooltipTrigger render={<IconButton aria-label="Settings" />} />

// ❌ A wrapper just to attach the trigger
<TooltipTrigger>
  <span>
    <IconButton aria-label="Settings" />
  </span>
</TooltipTrigger>
```

## Extraction

### Don't extract anything used once

Components, hooks, utils, constants and contexts with a single caller stay inline. Repetition is fine. Extract when a second real use appears.

```tsx
// ❌ A hook with one caller: one more file to read for nothing
const useMerchantAggregates = (query: Query) => useGetMerchantGroupAggregates({ query, … });

// ✅ Call the query hook in the component that needs it
const { data } = useGetMerchantGroupAggregates({ query, … });
```

### Feature UI stays inline

A feature component, such as a card, renders its own sections. The page doesn't pass JSX into it, and the card isn't split into thin sub-components that only forward props.

```tsx
// ✅
<TransactionsSummaryCard query={query} scope={scope} />

// ❌ The page assembling the card's insides
<SummaryCard header={<SummaryHeader … />} footer={<SummaryFooter … />} />
```

`ReactNode` slots (`start`, `end`, `badge`) belong on reusable primitives, where the caller genuinely decides the content.

### No context for two siblings

Pass a prop. A context is for state that many layers read, not for sharing a value between two neighbours.

```tsx
// ✅ The parent holds it and passes it to both
const [selectedId, setSelectedId] = useState<string | null>(null);

<MerchantsList selectedId={selectedId} onSelectedIdChange={setSelectedId} />
<MerchantDetails merchantId={selectedId} />
```

### One component, not near-copies

Prefer one component with a prop over two copies that mostly overlap (`MerchantFilterClient` / `MerchantFilterServer`, `CompactCard` / `Card`). When they ping-pong, every fix has to land twice.

### YAGNI

- Delete unused props, and variants that only ever have one value.
- Don't generalise past real use. If every calendar shows one month, don't add a `months` prop.

## Exports and files

- Components are named exports: `export function X`. Pages and layouts are default exports, because the framework requires it (Next.js `page.tsx`, `layout.tsx`).
- One component per file, kebab-case file name matching the component (`category-filter.tsx` → `CategoryFilter`). When a file gets long, split it into files in the same folder, not into more components in one file.
- A component with parts gets a folder with an `index.ts` that re-exports its public pieces:
  ```
  transactions-summary-card/
    index.ts                         export * from "./transactions-summary-card";
    transactions-summary-card.tsx
    summary-histogram.tsx
    utils.ts
  ```
