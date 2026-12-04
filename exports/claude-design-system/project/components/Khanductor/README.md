# Khanductor

Khanductor, the neutral hourglass-shaped proctor for the assessment product.

**A pattern, not a Wonder Blocks component.** Wonder Blocks has no component for this yet,
so build it from the WB parts below, the way this card's preview does. The design
guidelines linked at the end define it; the preview follows the DSG's own example.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the parts:

```js
```

## When to use it

- Only in the assessments product (BOY, MOY and EOY benchmarks), and only once "Explain your thinking" begins: in the chat frame, asking follow-ups without hints. Never on the question screen while the student works.
- Never for teachers or admins (that's Khanmigo), standard quizzes or unit tests, daily practice or learning paths, or Gap Finder.
- Size: large and consistent in the chat frame. No accessories; its neutrality depends on staying plain.
- Frontend-only: the real Khanductor is `AnimatedKhanductor` in the frontend repo (`apps/assessments`), not Wonder Blocks.

## Get these right

- The real character is a hand-animated Rive file that only the frontend component can render. Don't animate, redraw or approximate it with CSS, SVG motion or another Rive setup.
- In a prototype, show a labelled placeholder of the same footprint where Khanductor goes, as this card does. There is no still image of it in the design system's assets.
- Engineers use the frontend component.

## Props

Each part's props are in its package's types; section 3 of the Claude artifact guide says where.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Khanductor: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/khanductor.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-characters-khanductor--docs)
