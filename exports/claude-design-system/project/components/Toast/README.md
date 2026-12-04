# Toast

A dark, dismissible message at the bottom of the screen that confirms or reports something without blocking the page.

**A pattern, not a Wonder Blocks component.** Wonder Blocks has no component for this yet,
so build it from the WB parts below, the way this card's preview does. The design
guidelines linked at the end define it; the preview follows the DSG's own example.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the parts:

```js
const { Heading, BodyText, BodyMonospace } = await wb("typography");
const { default: Button, ActivityButton } = await wb("button");
const { default: IconButton, ActivityIconButton } = await wb("icon-button");
const { PhosphorIcon } = await wb("icon");
```

## When to use it

- Low-urgency, transient feedback: "Question saved", "Student removed" with Undo, "No internet connection". An error that blocks progress is a Banner or Modal; anything long or high-stakes is a dialog.
- Frontend-only pattern: the real `Toast` lives in the frontend repo (`libs/component/toast`) and isn't in Wonder Blocks yet. Engineers should use it, not copy this markup.

## Get these right

- Always the system type icon first (success, critical, info, warning), never a custom one. Colors are `--wb-semanticColor-feedback-{kind}-strong-{background|border|text|icon}`; radius `--wb-border-radius-radius_080`, padding `--wb-sizing-size_160`, shadow `--wb-boxShadow-high`.
- One line of text with no end punctuation for a single statement; passive voice, object first ("Students removed"). At most one action, a single verb ("Undo", "View"), and only when it makes sense.
- Success and info toasts have a dismiss X; an error toast does not. Toasts don't auto-dismiss.
- Bottom center, fixed, never over a primary action. `role="status"` (polite) for success and info, `role="alert"` for errors.

## Props

Each part's props are in its package's types; section 3 of the Claude artifact guide says where.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Toasts: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/toasts.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-feedback-toasts--docs)
