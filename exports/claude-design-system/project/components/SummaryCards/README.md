# SummaryCards

A row of 2 to 4 stat cards with the page's headline numbers, at the top of a report.

**A pattern, not a Wonder Blocks component.** Wonder Blocks has no component for this yet,
so build it from the WB parts below, the way this card's preview does. The design
guidelines linked at the end define it; the preview follows the DSG's own example.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the parts:

```js
const { Heading, BodyText, BodyMonospace } = await wb("typography");
const { Badge, StatusBadge, NeutralBadge, DueBadge, GemBadge, StreakBadge } = await wb("badge");
const { PhosphorIcon } = await wb("icon");
const { default: Link } = await wb("link");
```

## When to use it

- "What's the headline?": one value per card, side by side, under a section heading like "District overview".
- Not for change over time, a spread, individual items or progress toward a goal; use the chart or table for that.

## Get these right

- Each card: a label (sentence case, 1 to 3 words), a value, and optional context. Units stay with the value: "−7 pts", not a "Growth (pts)" label.
- The value is always a number, never a word: show a level as the share that reached it ("Students at Familiar": "60%", "120 of 200 students").
- An arrow StatusBadge only for a direction the value doesn't show: a comparison ([↓] "below school trend"), or the change when the value is the current amount ([↑ 133 pts] "since beginning of year"). When the value is the change ("+7 pts"), write the comparison as plain text with no badge. The kind follows meaning, not direction: success when it's good, warning when it's bad.
- A count of items at risk isn't a change: a warning StatusBadge with the default icon and the full phrase ("2 classes at risk"), never a down arrow.
- Spacing: generous padding (`--wb-sizing-size_240`) and a tight 4px `gap` between label, value and context. Set the value with `Heading tag="div"`, not `tag="p"`: a `p` keeps the browser's paragraph margin and pushes the lines apart.
- Cards in a row share one height and wrap to 2, then 1. No controls and no last-updated footer.
- A View link only when there's a detail view, at the bottom of the card after the context, its visible text naming the metric: "View classes on target". Never a bare "View" or "View ›", even with an `aria-label`: sighted readers need the words too. The card itself isn't a link.
- No data yet, but coming: "—" as the value and "No data yet" as the context. Hide a card whose metric doesn't apply to the reader.

## Props

Each part's props are in its package's types; section 3 of the Claude artifact guide says where.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Summary cards: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/summary-cards.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-data-visualization-summary-cards--docs)
- Data visualization: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-foundations/data-visualization.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-foundations-data-visualization--docs)
