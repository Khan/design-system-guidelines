# Racer

The four racers (bun, square, circle and clover): characters that stand for teams in live activities.

**A pattern, not a Wonder Blocks component.** Wonder Blocks has no component for this yet,
so build it from the WB parts below, the way this card's preview does. The design
guidelines linked at the end define it; the preview follows the DSG's own example.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the parts:

```js
```

## When to use it

- A character per team or player in a racing or live-activity view, where each team keeps one racer for the whole activity. Pick bun, square, circle or clover; there are exactly four.
- Not a tutor, guide or assistant: Khanmigo is the only AI persona, and Khanductor is only for assessments.
- Frontend-only: the real racers are the `bun`, `square`, `circle` and `clover` shapes of `KhanmigoAnimated` (`libs/component/khanmigo-animated`), drawn from the same Rive file as Khanmigo. Not Wonder Blocks.

## Get these right

- The real racers are hand-animated Rive characters that only the frontend component can render. Don't animate, redraw or approximate them with CSS, SVG motion or another Rive setup.
- In a prototype, show the official stills `assets/characters/racer-*.svg`, inlined as this card does. Each racer's color is baked into its artwork (bun green, square blue, circle light blue, clover orange): don't recolor, and don't pair a shape with a different color.
- Describe a racer by its shape in text ("Bun", "Clover") and give the still an `aria-label`; never rely on the color alone to tell teams apart.
- Engineers use the frontend component.

## Props

Each part's props are in its package's types; section 3 of the Claude artifact guide says where.
