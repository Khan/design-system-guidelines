# Khanmigo

Khanmigo, Khan Academy's AI coach and mascot: the learner's guide and the teacher's assistant.

**A pattern, not a Wonder Blocks component.** Wonder Blocks has no component for this yet,
so build it from the WB parts below, the way this card's preview does. The design
guidelines linked at the end define it; the preview follows the DSG's own example.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the parts:

```js
```

## When to use it

- Tutoring and hints during practice or assignments, motivation (gems, accessories) for learners, and the assistant entry point for teachers. Not for navigation, critical system alerts or summative assessments (Khanductor or no mascot there).
- Placement: embedded in the learner's practice or chat frame, or a side panel for chat; for teachers and admins, a persistent "Ask Khanmigo Assistant" button at the top right of the header and the concierge frame on the dashboard.
- Size: large for learners (except chat on mobile or at 175%+ zoom); teachers and admins get a separate small version inside buttons or search fields, never the large one scaled down.
- Frontend-only: the real Khanmigo is `AnimatedKhanmigo` in the frontend repo (`libs/component/khanmigo-animated`), not Wonder Blocks.

## Get these right

- The real character is a hand-animated Rive file that only the frontend component can render. Don't animate, redraw or approximate it with CSS, SVG motion or another Rive setup.
- In a prototype, show a static placeholder where Khanmigo goes. This card uses the official still `assets/brand/khanmigo.svg`, inlined; keep its footprint and don't recolor it or add accessories.
- Engineers use the frontend component. Learners can pick a color, hats and glasses and unlock special versions; teachers and admins never get customization.
- [object Object]

## Props

Each part's props are in its package's types; section 3 of the Claude artifact guide says where.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Khanmigo: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/khanmigo.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-characters-khanmigo--docs)
