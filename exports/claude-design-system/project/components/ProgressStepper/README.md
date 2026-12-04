# ProgressStepper

Shows where someone is in a multi-step flow, either as segmented bars with a counter or as named steps.

**A pattern, not a Wonder Blocks component.** Wonder Blocks has no component for this yet,
so build it from the WB parts below, the way this card's preview does. The design
guidelines linked at the end define it; the preview follows the DSG's own example.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the parts:

```js
const { Heading, BodyText, BodyMonospace } = await wb("typography");
const { default: Button, ActivityButton } = await wb("button");
const { PhosphorIcon } = await wb("icon");
```

## When to use it

- A 3 to 6 step, ordered flow with a known end (onboarding, assigning content). Steps that can be done in any order are a checklist; two steps or fewer is a single page or modal.
- Simple: bars plus "1 of 4", no labels, bottom left of a full-screen flow, not clickable. Complex: named steps with a progress underline, top center of the page, when steps need names or people may go back.
- Frontend-only pattern: Wonder Blocks and the frontend repo have no ProgressStepper yet. This is built from HTML, tokens and WB parts to match the design guidelines.

## Get these right

- Simple: one bar per step, each about 80px wide and 8px tall with a 4px gap; done bars use `--wb-semanticColor-core-background-instructive-default`, the rest `--wb-semanticColor-core-border-neutral-subtle`; only the outer ends are rounded. The counter reads "1 of 4".
- Complex: a done step shows a check-circle in `--wb-semanticColor-core-foreground-instructive-default`; the current step is bold `foreground-neutral-strong`; later steps are `foreground-neutral-subtle`. Chevrons separate steps. A 4px underline fills to the finished share of the flow.
- Labels are one or two words naming the stage ("Review", not "Review & assign"), never commands.
- Give the complex stepper `<nav aria-label>` with an ordered list and `aria-current="step"` on the current step; the simple one exposes the counter text.

## Props

Each part's props are in its package's types; section 3 of the Claude artifact guide says where.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Progress stepper: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/progress-stepper.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-feedback-progress-stepper--docs)
