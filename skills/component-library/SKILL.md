---
name: component-library
description: Building a React component library on headless libraries (Base UI, React Aria) with Tailwind and tailwind-variants — component files, composition, controlled form controls, variants and slots, design tokens, and Storybook stories. Use when creating or changing a library component, a .variants.ts file, a token file or a story.
metadata:
  internal: true
---

# Component library

## Files

```
src/components/primitives/select/
  select.tsx               Select and its exported SelectProps
  select.variants.ts       selectVariants and SelectVariantsProps
  select-item.tsx          a part consumers use on its own
  select-item.variants.ts
  index.ts                 re-exports the components, props, variants and variant props
src/components/primitives/index.ts    export * from each folder
src/index.ts                          the package entry
```

- Name the layers **primitives** (one job: Button, Select, Typography) and **composites** (several primitives plus a library: a DataTable on TanStack Table). Not atoms and molecules.
- Keep a component in one file. Split a part into its own file only when consumers use it on its own (`Select` + `SelectItem`). Private parts stay inline.
- **Every component file gets its own** `<file>.variants.ts`, parts included. Don't share one variants file between files.
- Inside the library, import a component by relative path to its folder, never from the package entry, to avoid cycles.

## Building a component

### Pick the headless library per component

Use whichever headless library does the job best, and wrap it. One library for most components is fine, but don't force a component onto it when another fits better. For example Base UI for buttons, menus and selects, and React Aria for dates, calendars and drag-and-drop lists.

### Compose with `render`

Compose through the library's `render` prop (Base UI's `useRender` and `mergeProps`). Never `asChild`.

```tsx
// ✅ The trigger renders as the library's own IconButton
<MenuTrigger render={<IconButton variant="ghost" aria-label="Settings"><Settings2 /></IconButton>} />

// ❌ A hand-styled element that drifts from IconButton
<MenuTrigger className="rounded-md p-1 hover:bg-gray-100"><Settings2 /></MenuTrigger>
```

- Use the library's own layout and text primitives inside components (`Row`, `Stack`, `Typography`), not raw `div`s.

### Form controls are controlled

Controls take their value and report changes (`value` / `onValueChange`, or a domain pair like `checkedIds` / `onCheckedIdsChange`). That's how they're meant to be used in forms, so don't add an uncontrolled `defaultValue` mode. A story that needs state keeps it in its own wrapper.

```tsx
// stories/select.stories.tsx
function ControlledSelect(props: SelectProps) {
  const [value, setValue] = useState(props.value);
  return <Select {...props} value={value} onValueChange={setValue} />;
}
```

### Generic slots, not domain props

The library knows nothing about the apps that use it. App-specific content goes through a generic slot.

```tsx
// ✅
<Combobox start={<Search />} end={<Badge>{count}</Badge>} />

// ❌
<Combobox selectionWarning="You picked a non-spending category" />
```

### Gaps become props

When an app needs a behaviour a component lacks (dimming an item, an active ring), add a prop or variant to the component. Apps shouldn't create their own primitives, wrap one, or override its classes. A missing component is added to the library too.

### Split variant props from the rest

```tsx
const { variantProps, componentProps } = getVariantProps(
  props,
  buttonVariants.variantKeys
);
```

### Keep the state-function `className`

Base UI and React Aria accept `className` and `style` as functions of state. Keep those types, and resolve the consumer's value inline:

```tsx
className={(state) =>
  buttonVariants({
    ...variantProps,
    className: typeof className === "function" ? className(state) : className,
  })
}
```

- Narrowing to `className?: string`, or passing it through `cn()`, silently drops a function.
- When the className goes on a different part than the one the props come from, `Omit` it and type it from that part (the Popup rather than the Positioner).

## Variants

```ts
export const listItemVariants = tv({
  base: [
    "flex w-full items-center gap-3 text-left",
    "rounded-element-sm border border-transparent px-2 py-1.5",
    "typography-body-md text-default-text-contrast",
    "focus-visible:border-accent-border focus-visible:ring-accent-bg focus-visible:ring-focus outline-none",
  ],
  variants: {
    active: { true: "bg-default-bg-hover" },
    muted: { true: "opacity-50" },
  },
});
```

- One concern per line in `base`: layout, then box, then type, then states.
- Style internal parts with `slots`, not an inline `className` or `cn()` positioning in the component.
- Style states with the library's `data-*` attributes (`data-popup-open:`, `data-selected:`, `data-unchecked:invisible`), not JS ternaries.
- Name variants after the library's props when it has them (`isDisabled`, `isInvalid` on React Aria).
- Size variants own height, radius, type and padding together. `fullWidth` is its own variant. Add an `xs` when `sm` is too big rather than overriding it.
- An icon button inside a field is one size step below the field.
- No helper maps in a variants file. Values per size or variant that aren't classes go in a `const … satisfies Record<…>` in the component.

### Sharing classes

Don't import another component's variants (`buttonVariants` inside Menu). The abstraction that's right for classes several components share is a shared class name, such as a custom utility in the token CSS. Until one exists, repeat the classes.

```ts
// ✅ A shared utility, used by both
"focus-ring";

// ❌ Menu depends on Button's variants
base: [buttonVariants({ variant: "ghost" }), "w-full"];
```

Extending a base in the same folder (`baseButtonVariants` for Button and IconButton) is fine.

## Tokens

The token CSS files are the source of truth. Don't copy values into components, docs or comments.

```
colors.primitives.css      colour scales, named after the colour: coral, gray
colors.semantics.css       role scales: accent, default, error, positive, …
typography.*.css           the typography-* utilities
layout.*.css               sizes, radii and the padding they nest in
```

- Primitive colours are named after the colour (`coral`), never the role (`accent`). Roles live in the semantics file.
- Every role scale uses the same step names, after Radix's 12 steps: `base`, `bg-subtle`, `bg`, `bg-hover`, `bg-active`, `line`, `border`, `border-hover`, `solid`, `solid-hover`, `text`, `text-contrast`, `text-placeholder`, `text-disabled`. No global text tokens outside a scale.
- Radius by role: `element-*` for controls, `menu-*` for popups, `container` for cards. An `-inner` radius is the outer radius minus that surface's padding token.
- Define each token once. Don't add one nothing uses, and don't comment what its name says.

## Stories

- Every component has a story file. Title it `Components/<Group>/<Name>`, with a small fixed set of groups (Action, Content, Feedback, Form, Layout, Overlay, …).
- Build variant argTypes from the variants (a `getVariantArgTypes` helper), with a description for each. Order args as content, behaviour, handlers, then aria.
- Each story shows one behaviour and is named for it: `Default`, `Value`, `Sizes`, `Disabled`, `Virtualized`. No `With…` prefix.
- Show `Sizes` for the default variant only.
- Write markup inline. No `DemoBox` / `DemoSection` helpers, no heading that repeats the story title, no side-by-side comparison stories.
- Use realistic data and real usage (`useInfiniteQuery` for paging), not lorem ipsum or a hand-rolled fetch.
- Run the stories as tests, and snapshot them for visual review.

## Borrowing from other libraries

Reading another library's version of a component is a good start (e.g. shadcn/ui, Astryx, Hero UI, MUI, Chakra UI). Adapt it to these patterns: port the interaction classes and states, not its tokens or file layout.

## Releasing

- A change to the package comes with a changeset, written for the library's users: one bullet per change, saying what it does and how to use it.
- After a release, wait until the new tarball downloads from the registry before installing it in an app.
