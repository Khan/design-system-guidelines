# SegmentedControl

Two to five connected segments that switch how the same data is shown; exactly one is always selected.

**A pattern, not a Wonder Blocks component.** Wonder Blocks has no component for this yet,
so build it from the WB parts below, the way this card's preview does. The design
guidelines linked at the end define it; the preview follows the DSG's own example.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the parts:

```js
const { Heading, BodyText, BodyMonospace } = await wb("typography");
const { PhosphorIcon } = await wb("icon");
```

## When to use it

- Switching the format (Chart, Table), grouping (Schools, Grades, Teachers) or time scale (Day, Week, Month) of the same data. Place it directly above the content it changes.
- Not for different content (Tabs), narrowing a list (ExclusiveCategoryFilter), a date range (date filter), more than five options (SingleSelect), a submitted form (RadioGroup) or on/off (Switch).
- Frontend-only pattern: Wonder Blocks has no SegmentedControl yet, and the frontend repo's old `segmented-control` is a different, tab-style control. This is built from HTML and tokens to match the design guidelines.

## Get these right

- Connected buttons in a `role="radiogroup"` with an `aria-label`; each is `role="radio"` with `aria-checked`. Never wrap onto a second line or scroll.
- Unselected: `--wb-semanticColor-core-border-neutral-subtle` border and `foreground-neutral-subtle` text. Selected: `background-instructive-subtle`, a 2px `border-instructive-default` outline and `foreground-instructive-default` text. Outer corners `--wb-border-radius-radius_080`, height `--wb-sizing-size_400`.
- Text segments by default; icon-only (every icon widely known, such as chart, table, list) needs `aria-label` on each, and never mix icon and text segments.
- Selecting applies at once and is not a filter: it doesn't count as an active filter or reset with Clear all. Default to the most common view, usually the first.

## Props

Each part's props are in its package's types; section 3 of the Claude artifact guide says where.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Segmented control: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/segmented-control.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-inputs-segmented-control--docs)
