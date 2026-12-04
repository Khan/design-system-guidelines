# Drawer

`DrawerLauncher` with a `DrawerDialog` slides a side panel over the page for supporting content.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the package:

```js
const { ModalLauncher, OnePaneDialog, FlexibleDialog, DrawerLauncher, DrawerDialog } = await wb("modal");
const { default: Button, ActivityButton } = await wb("button");
const { Heading, BodyText, BodyMonospace } = await wb("typography");
```

## When to use it

- [object Object]
- A task that must finish before returning to the page is a Modal. Content that needs its own page is a page.

## Get these right

- `alignment` is required: `"inlineEnd"` (right in left-to-right), `"inlineStart"` or `"blockEnd"` (bottom sheet).
- `DrawerDialog` needs exactly one of `title`, `aria-label` or `aria-labelledby`, plus `content`.
- Put `onClose` on the `DrawerLauncher`, never on the `DrawerDialog` inside it; use the `${({ closeModal }) => …}` form of `modal` when content needs to close it.
- The theme must be on `<html>` (the boot does this) because the drawer renders in a portal.

## Props

Read the props from the package's types at the pinned version, never from
memory: <https://cdn.jsdelivr.net/npm/@khanacademy/wonder-blocks-modal@8.10.7/dist/components/drawer-launcher.d.ts>.
Section 3 of the Claude artifact guide lists where other components' props live.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Modals: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/modals.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-overlays-modals--docs)
