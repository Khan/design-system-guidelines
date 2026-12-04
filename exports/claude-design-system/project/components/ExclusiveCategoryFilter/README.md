# ExclusiveCategoryFilter

A row of pill options that narrows a list to one category at a time; the first option is usually "All".

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the package:

```js
const { ExclusiveCategoryFilter } = await wb("filters");
```

## When to use it

- A list or grid users narrow by one category (All, Math, Science, Reading), 2 to 6 options with "All" included. Past six options, use a SingleSelect.
- Not for more than one filter dimension (use the filter bar), more than one category at once (checkbox group), or changing how data is shown (segmented control).

## Get these right

- Needs `label` (the group's accessible name), `options` (`{ value, label }`), `selectedValue` and `onChange(value)`. Exactly one option is always selected.
- Put it directly above the results it filters, after any search field; selecting applies at once, with no Apply step. Wrap options onto the next line; never scroll them sideways.
- It is not an active filter and needs no "Clear all": "All" is the reset.

## Props

Read the props from the package's types at the pinned version, never from
memory: <https://cdn.jsdelivr.net/npm/@khanacademy/wonder-blocks-filters@0.1.2/dist/components/exclusive-category-filter.d.ts>.
Section 3 of the Claude artifact guide lists where other components' props live.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Exclusive category filter: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/exclusive-category-filter.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-inputs-exclusive-category-filter--docs)
