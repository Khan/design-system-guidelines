# MultiSelect

A dropdown for choosing several options from a list; `Combobox` adds typing to filter.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the package:

```js
const { SingleSelect, MultiSelect, Combobox, OptionItem, ActionMenu, ActionItem, SeparatorItem } = await wb("dropdown");
```

## When to use it

- `MultiSelect` for picking several classes, students or filters from a list; `isFilterable` adds a search box.
- `Combobox` when people know what they want and will type it; `selectionType` is `"single"` or `"multiple"`.

## Get these right

- MultiSelect takes `selectedValues` (an array) and `onChange(values)`; options are `OptionItem`s with `label` and `value`.
- Combobox takes `value` (a string, or an array when `selectionType="multiple"`) and `onChange`, with `placeholder` for the hint.
- Wrap either in `LabeledField` for a label and error message.

## Props

Read the props from the package's types at the pinned version, never from
memory: <https://cdn.jsdelivr.net/npm/@khanacademy/wonder-blocks-dropdown@11.0.4/dist/components/multi-select.d.ts>.
Section 3 of the Claude artifact guide lists where other components' props live.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Dropdown select: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/dropdown-select.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-inputs-dropdown-select--docs)
