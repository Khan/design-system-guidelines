# TextArea

A multi-line text input for longer answers such as comments and feedback.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the package:

```js
const { TextField, TextArea, Checkbox, CheckboxGroup, RadioGroup, Choice } = await wb("form");
const { LabeledField } = await wb("labeled-field");
```

## When to use it

- Free text longer than a line or two. Short answers are a `TextField`.

## Get these right

- `onChange` receives the new string, not an event.
- Wrap it in `LabeledField` for the label, description and error; it passes `id` and `error` itself.
- `rows` sets the starting height; `resizeType` and `autoResize` control resizing.

## Props

Read the props from the package's types at the pinned version, never from
memory: <https://cdn.jsdelivr.net/npm/@khanacademy/wonder-blocks-form@7.7.9/dist/components/text-area.d.ts>.
Section 3 of the Claude artifact guide lists where other components' props live.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Text field: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/text-field.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-inputs-text-field--docs)
