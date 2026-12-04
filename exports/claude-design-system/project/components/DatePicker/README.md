# DatePicker

A text field with a calendar for choosing a date, such as a due date.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the package:

```js
const { DatePicker } = await wb("date-picker");
const { LabeledField } = await wb("labeled-field");
```

## When to use it

- A single date. Wrap it in `LabeledField` for the label.

## Get these right

- Dates are Temporal objects: load `Temporal` from `temporal-polyfill@0.3.2` (as in the guide) and pass `Temporal.PlainDate.from("2026-12-16")`; `updateDate` returns one, or null when the field is cleared.
- There is no `error` prop, so show a date error with `LabeledField`'s `errorMessage`, and pass `resetInvalidValueOnBlur=${false}` so invalid text stays in the field.
- `minDate` and `maxDate` limit the choice; `dateFormat` and `placeholder` set the text.

## Props

Read the props from the package's types at the pinned version, never from
memory: <https://cdn.jsdelivr.net/npm/@khanacademy/wonder-blocks-date-picker@1.2.7/dist/components/date-picker.d.ts>.
Section 3 of the Claude artifact guide lists where other components' props live.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Date picker: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/date-picker.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-inputs-date-picker--docs)
