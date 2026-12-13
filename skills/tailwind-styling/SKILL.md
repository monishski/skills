---
name: tailwind-styling
description: Markup and Tailwind classes in an app built on a component library — primitives over raw elements, design tokens over raw values, loading/empty/error visuals, consistency between controls and pixel-parity checks. Use when writing JSX or classNames, or building a UI state.
metadata:
  internal: true
---

# Tailwind styling

For apps whose primitives (layout, text, buttons, inputs, overlays) and design tokens come from a component library. The examples use a library with `Row` / `Stack` / `Flex`, `Typography`, `Surface` and `EmptyState`; map them to yours.

## Markup

### Primitives over raw elements

Lay out with the layout primitives and render text with the text primitive. They carry the gaps, alignment and type scale, so a raw element drifts from the rest of the app.

```tsx
// ✅
<Stack gap="sm" align="start">
  <Typography as="h2" type="heading-3">Merchants</Typography>
  <Typography type="supporting" color="muted">By amount</Typography>
</Stack>

// ❌
<div className="flex flex-col items-start gap-2">
  <h2 className="text-lg font-semibold">Merchants</h2>
  <span className="text-sm text-gray-500">By amount</span>
</div>
```

- Don't nest a raw `<span>` inside the text primitive to restyle part of it. Use a second text primitive, or a prop.

### A missing primitive is a library change

If no primitive fits, or one can't do what you need, change the library: add the prop or variant there, with a story, and release it. Don't build a local wrapper or override its classes from the app.

```tsx
// ✅ The library grows a prop
<Combobox items={merchants} isItemMuted={(merchant) => merchant.count === 0} />

// ❌ Patching the primitive from outside
<Combobox items={merchants} className="[&_[data-zero]]:opacity-50" />
```

### No wrapper elements

Pass the className to the element itself instead of wrapping it in a `div` to position or size it.

```tsx
// ✅
<ScrollArea className="min-h-0" style={{ height: listHeight }}>…</ScrollArea>

// ❌
<div className="min-h-0" style={{ height: listHeight }}>
  <ScrollArea>…</ScrollArea>
</div>
```

### A component owns its layout

Width, height, min-height and scrolling belong to the component that renders the content. The parent doesn't pass a className to size it.

## Classes

### Justify every class

Each class should answer "why is this here?". Delete the ones that can't:

- Don't repeat what a variant already sets, such as an open-state background on a button that already has one.
- Don't colour an icon separately from its label. Let it inherit `currentColor`.
- Don't add `min-w-0`, `shrink-0` or `relative` unless the layout breaks without them.

### No className or style constants

Inline classes and style values, even when they repeat. A constant hides what an element looks like and invites sharing styles between things that only look alike today.

```tsx
// ✅
icon: <LayoutDashboard strokeWidth={1.5} />

// ❌
const ICON_STROKE = 1.5;
const CARD_CLASS_NAME = "rounded-xl border p-4";
```

### Tokens, not raw values

Use the design tokens for sizes, radii, spacing, type and colour. Never a px value, an arbitrary value or a palette colour where a token exists.

```tsx
// ✅
<div className="h-element-md rounded-container-inner p-container typography-body-md text-default-text" />

// ❌
<div className="h-[36px] rounded-[8px] p-4 text-[14px] text-gray-600" />
```

- Use semantic colour tokens (`text-default-text`, `bg-accent-solid`), not palette steps (`text-gray-11`) or `fill-[var(--x)]`.
- No opacity modifiers on colours (`ring-accent/30`) and no `!` overrides. Use a semantic token; add one to the library if none fits.

### Spacing from gap and padding

Space siblings with the parent's `gap` and space content with padding. Don't add top or bottom margins to children. A negative margin is a sign the layout is fighting itself.

```tsx
// ✅
<Stack gap="md">
  <Header />
  <List />
</Stack>

// ❌
<Header />
<List className="mt-4" />
```

## Loading, empty and error

### Hold the space

Show a placeholder instead of hiding the card or section, at the same height as the content, so nothing jumps when data arrives.

```tsx
{isLoading && <ListSkeleton rows={visibleRows} />}
{isError && <EmptyState variant="error" message="Couldn’t load merchants" action={retryButton} />}
{isEmpty && <EmptyState message="No transactions in this view" />}
{isData && <MerchantsList merchants={merchants} />}
```

### Say which empty it is

| State | Shows | Action |
| --- | --- | --- |
| Nothing exists yet | The placeholder icon and what's missing | None, or the way to add one |
| A search or filter matched nothing | A "no match" icon, with the search term | "Clear search" or "Clear filters" |
| It failed to load | The error variant | "Try again", which refetches |

### Skeletons match the content

- Same row height and row count as the content, so there's no layout shift.
- Build skeleton rows from the same layout primitives as the real rows.
- A chart skeleton draws the chart's shape (a rising area fading top to bottom), with no hover state.

### Controls with no data

- Disable settings and sort menus while there's nothing to act on.
- Reserve space for things that toggle in and out (a clear button, a count badge), so the row doesn't reflow.

## Consistency

Similar controls behave the same everywhere:

- The same element opens a menu everywhere (for example only the chevron or the icon button, never the whole row).
- Sort defaults match across cards that list the same kind of thing.
- A trigger looks active while its popup is open (style the library's `data-popup-open` state).
- Every popup uses the same offset, and its radius follows its trigger's.
- Active filters get the same border and ring everywhere. Shadows are the same across controls.

When a feature adds an extra request, a confusing state or a "Show all" escape hatch, prefer the simpler design and drop it.

## Pixel-parity checks

Before calling UI done, compare it with its siblings in the browser or Storybook:

- Left and right insets match, and the scrollbar gap equals the left padding.
- Icon sizes and offsets match the equivalent control (for example a chevron matches the Select's). Only the chevron rotates.
- Text baselines and avatars line up across rows, skeleton rows included.
- Light and dark themes both read correctly.
- A class you rely on actually exists in the served CSS. A missing class (for example from a stale library build) looks like a layout bug.
