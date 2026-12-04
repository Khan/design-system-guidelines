# Toolbar

A header bar with a title and subtitle and room for actions on either side.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the package:

```js
const { default: Toolbar } = await wb("toolbar");
const { default: IconButton, ActivityIconButton } = await wb("icon-button");
```

## When to use it

- [object Object]

## Get these right

- `leftContent` and `rightContent` take elements such as `IconButton`s; `title` and `subtitle` are text.
- `size` is `small` or `medium`; `color` is `light` or `dark`.

## Props

Read the props from the package's types at the pinned version, never from
memory: <https://cdn.jsdelivr.net/npm/@khanacademy/wonder-blocks-toolbar@5.1.67/dist/components/toolbar.d.ts>.
Section 3 of the Claude artifact guide lists where other components' props live.
