# Shimmer

Pulsing grey placeholder shapes that stand in for content while it loads.

**A pattern, not a Wonder Blocks component.** Wonder Blocks has no component for this yet,
so build it from the WB parts below, the way this card's preview does. The design
guidelines linked at the end define it; the preview follows the DSG's own example.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the parts:

```js
const { Heading, BodyText, BodyMonospace } = await wb("typography");
```

## When to use it

- A page, card or filter whose data is still loading. Match the shapes to the content that will replace it (a heading line, text lines, a circle for an avatar, a block for a card).
- Frontend-only pattern: the real component, `Shimmer` in the frontend repo, isn't in Wonder Blocks yet. Engineers should use it, not copy this markup.
- Waiting on an action the user started (saving, submitting) is a CircularSpinner, not a shimmer.

## Get these right

- Each shape is a `div` with `--wb-semanticColor-core-background-neutral-subtle` and radius `--wb-sizing-size_160` (a circle is `50%`). Text-line height is the matching `--wb-font-body-lineHeight-*` or `--wb-font-heading-lineHeight-*`, so the layout doesn't jump when the content arrives.
- The pulse is opacity 0.4 → 1 → 0.4 over 2s, forever. Define the `@keyframes` in a `<style>` (as the preview does) and turn it off under `@media (prefers-reduced-motion: reduce)`.
- Mark the loading region `aria-busy="true"` and give it one visually hidden or `aria-label`led "Loading" message. The shapes themselves are `aria-hidden`.
- No text, icons or spinners inside a shimmer shape.

## Props

Each part's props are in its package's types; section 3 of the Claude artifact guide says where.
