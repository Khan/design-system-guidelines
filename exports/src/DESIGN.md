---
version: alpha
name: Khan Academy — Wonder Blocks (Shape Your Learning)
description: >-
  Visual language for Khan Academy products and materials, sourced from the
  Wonder Blocks design system. Values below are the `thunderblocks` theme
  (light). Its dark counterpart is `syl-dark`. Do NOT use the Wonder Blocks
  `default` ("Classic") theme values for new work.
colors:
  primary: "{{tb:semanticColor.core.background.instructive.default}}"
  primary-strong: "{{tb:semanticColor.core.background.instructive.strong}}"
  primary-subtle: "{{tb:semanticColor.core.background.instructive.subtle}}"
  primary-border: "{{tb:semanticColor.core.border.instructive.subtle}}"
  on-primary: "{{tb:semanticColor.core.foreground.knockout.default}}"
  background: "{{tb:semanticColor.core.background.base.default}}"
  background-subtle: "{{tb:semanticColor.core.background.base.subtle}}"
  background-strong: "{{tb:semanticColor.core.background.base.strong}}"
  neutral-subtle: "{{tb:semanticColor.core.background.neutral.subtle}}"
  text: "{{tb:semanticColor.core.foreground.neutral.strong}}"
  text-secondary: "{{tb:semanticColor.core.foreground.neutral.default}}"
  text-subtle: "{{tb:semanticColor.core.foreground.neutral.subtle}}"
  border: "{{tb:semanticColor.core.border.neutral.subtle}}"
  border-strong: "{{tb:semanticColor.core.border.neutral.strong}}"
  critical: "{{tb:semanticColor.core.background.critical.default}}"
  critical-subtle: "{{tb:semanticColor.core.background.critical.subtle}}"
  success: "{{tb:semanticColor.core.foreground.success.default}}"
  success-subtle: "{{tb:semanticColor.core.background.success.subtle}}"
  warning: "{{tb:semanticColor.core.foreground.warning.default}}"
  warning-subtle: "{{tb:semanticColor.core.background.warning.subtle}}"
  focus: "{{tb:semanticColor.focus.outer}}"
  khanmigo: "{{tb:semanticColor.khanmigo.primary}}"
  mastery: "{{tb:semanticColor.mastery.primary}}"
typography:
  heading-xxlarge: { fontFamily: "{{tb:font.family.sans | first}}", fontSize: "{{tb:font.heading.size.xxlarge}}", fontWeight: "{{tb:font.weight.bold}}", lineHeight: "{{tb:font.heading.lineHeight.xxlarge}}" }
  heading-xlarge: { fontFamily: "{{tb:font.family.sans | first}}", fontSize: "{{tb:font.heading.size.xlarge}}", fontWeight: "{{tb:font.weight.bold}}", lineHeight: "{{tb:font.heading.lineHeight.xlarge}}" }
  heading-large: { fontFamily: "{{tb:font.family.sans | first}}", fontSize: "{{tb:font.heading.size.large}}", fontWeight: "{{tb:font.weight.bold}}", lineHeight: "{{tb:font.heading.lineHeight.large}}" }
  heading-medium: { fontFamily: "{{tb:font.family.sans | first}}", fontSize: "{{tb:font.heading.size.medium}}", fontWeight: "{{tb:font.weight.bold}}", lineHeight: "{{tb:font.heading.lineHeight.medium}}" }
  heading-small: { fontFamily: "{{tb:font.family.sans | first}}", fontSize: "{{tb:font.heading.size.small}}", fontWeight: "{{tb:font.weight.bold}}", lineHeight: "{{tb:font.heading.lineHeight.small}}" }
  body-medium: { fontFamily: "{{tb:font.family.sans | first}}", fontSize: "{{tb:font.body.size.medium}}", fontWeight: "{{tb:font.weight.medium}}", lineHeight: "{{tb:font.body.lineHeight.medium}}" }
  body-small: { fontFamily: "{{tb:font.family.sans | first}}", fontSize: "{{tb:font.body.size.small}}", fontWeight: "{{tb:font.weight.medium}}", lineHeight: "{{tb:font.body.lineHeight.small}}" }
  body-xsmall: { fontFamily: "{{tb:font.family.sans | first}}", fontSize: "{{tb:font.body.size.xsmall}}", fontWeight: "{{tb:font.weight.medium}}", lineHeight: "{{tb:font.body.lineHeight.xsmall}}" }
  mono: { fontFamily: "{{tb:font.family.mono | first}}", fontSize: "{{tb:font.body.size.medium}}", fontWeight: "{{tb:font.weight.regular}}", lineHeight: "{{tb:font.body.lineHeight.medium}}" }
rounded:
  none: "{{tb:border.radius.radius_0}}"
  xs: "{{tb:border.radius.radius_040}}"
  sm: "{{tb:border.radius.radius_080}}"
  md: "{{tb:border.radius.radius_120}}"
  lg: "{{tb:border.radius.radius_240}}"
  # Not a token: WB's radius_full is 50%, which the spec can't express as a dimension.
  full: 9999px
spacing:
  "1": "{{tb:sizing.size_040}}"
  "2": "{{tb:sizing.size_080}}"
  "3": "{{tb:sizing.size_120}}"
  "4": "{{tb:sizing.size_160}}"
  "5": "{{tb:sizing.size_200}}"
  "6": "{{tb:sizing.size_240}}"
  "8": "{{tb:sizing.size_320}}"
  "10": "{{tb:sizing.size_400}}"
  "12": "{{tb:sizing.size_480}}"
  "16": "{{tb:sizing.size_640}}"
  "24": "{{tb:sizing.size_960}}"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-medium}"
    rounded: "{rounded.sm}"
    height: "{{tb:c.button.root.sizing.height.medium}}"
    padding: "0 {{tb:c.button.root.layout.padding.inline.primary.medium}}"
  button-primary-hover:
    backgroundColor: "{colors.primary-strong}"
    textColor: "{colors.on-primary}"
  button-primary-pressed:
    backgroundColor: "{colors.primary-strong}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
  button-secondary:
    backgroundColor: "{colors.primary-subtle}"
    textColor: "{colors.primary}"
    rounded: "{rounded.sm}"
    height: "{{tb:c.button.root.sizing.height.medium}}"
    padding: "0 {{tb:c.button.root.layout.padding.inline.secondary.medium}}"
  button-tertiary:
    backgroundColor: "{colors.background}"
    textColor: "{colors.primary}"
  card:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    rounded: "{rounded.sm}"
    padding: "{{tb:sizing.size_160}}"
  input:
    backgroundColor: "{colors.background}"
    textColor: "{colors.text}"
    rounded: "{rounded.sm}"
    height: "{{tb:c.form-field.sizing.height}}"
    padding: "0 {{tb:c.form-field.layout.paddingInline}}"
  banner-info:
    backgroundColor: "{colors.primary-subtle}"
    textColor: "{colors.primary-strong}"
    rounded: "{rounded.sm}"
    padding: "{{tb:sizing.size_160}}"
---

{{#target design-md}}
# Khan Academy Design (Wonder Blocks)

This file tells an agent how to make anything look like Khan Academy: a slide
deck, a diagram, a standalone HTML prototype, a Claude artifact, a one-pager,
or production UI. This core file holds the rules that apply to every output.
Read it, then read the one guide for what you're making (see
[What are you making?](#what-are-you-making)). Together they're complete.

The YAML front matter follows the
[DESIGN.md spec](https://github.com/google-labs-code/design.md). The prose
explains intent. Token values come from the Wonder Blocks
[tokens source](https://github.com/Khan/wonder-blocks/tree/main/packages/wonder-blocks-tokens/src/theme)
(currently `@khanacademy/wonder-blocks-tokens@{{meta:tokensVersion}}`), which
wins if anything here disagrees. The guidance is hosted in
[Khan/design-system-guidelines](https://github.com/Khan/design-system-guidelines).
The canonical copy of this file is
<https://khan.github.io/design-system-guidelines/design-md/DESIGN.md>. Links to
the guides below are relative to wherever you read this file; if you only have
its text, resolve them against that address.
{{/target}}
{{#target claude}}
This design system tells an agent how to make anything look like Khan
Academy: a Claude artifact or prototype, a slide deck, a diagram, a one-pager,
or production UI. This README holds the rules that apply to every output. Read
it, then the one section for what you're making (see
[What are you making?](#what-are-you-making)). Together they're complete.

Token values come from the Wonder Blocks
[tokens source](https://github.com/Khan/wonder-blocks/tree/main/packages/wonder-blocks-tokens/src/theme)
(currently `@khanacademy/wonder-blocks-tokens@{{meta:tokensVersion}}`), which
wins if anything here disagrees.

**Build with the real components.** For a prototype, a page, or a Claude
artifact, use the real Wonder Blocks React components, loaded from jsDelivr
the way the [Claude artifact guide](guides/claude-artifact.md) shows. Every
component card in this system is built that way. Never re-create a component
from tokens and CSS. This system has no component bundle and no
`window.WonderBlocks` global; the guide's page skeleton is how you load them.

**Patterns Wonder Blocks doesn't have yet.** Progress bars, charts, chart
containers, summary cards and data tables have no WB component. Their cards
under Data visualization are patterns: build them from WB parts the way the
card does, with the values it gives, which come from the design guidelines'
own examples. Never invent their colors or sizes. The guidelines say
production charts use Highcharts; an artifact doesn't load it, so draw charts
with HTML and SVG as the cards do. The chart colors have no dark-theme values
yet, so keep them as given in both themes.

**Change it in the repo, not here.** This system is generated from
[Khan/design-system-guidelines](https://github.com/Khan/design-system-guidelines)
(`exports/src/`, the same source as Khan Academy's public DESIGN.md) and
published from there. Anything changed on this page is overwritten by the next
publish. To change a rule, a token note or a component card, edit the repo and
open a pull request.
{{/target}}

## What are you making?

| If you're making… | Also read |
| --- | --- |
{{#target claude}}
| Prototype, page, or Claude artifact | The [Claude artifact guide](guides/claude-artifact.md). Build with the real Wonder Blocks components it loads; never rebuild them from tokens. For progress bars, charts and tables, follow the pattern cards under Data visualization |
| One specific component | Its card under Components: when to use it, its import line, the rules that are easy to get wrong, and where its props live |
{{/target}}
| Product UI in a Wonder Blocks codebase | [guides/product-ui.md](guides/product-ui.md) |
{{#target design-md}}
| Claude artifact, or any UI prototype that can load the real components | [guides/claude-artifact.md](guides/claude-artifact.md) |
{{/target}}
| Plain HTML page or prototype without React | [guides/web-prototype.md](guides/web-prototype.md) |
| Slide deck | [guides/slides.md](guides/slides.md): the template's title, section and end slides, then content layouts |
| Diagram or flowchart | [guides/diagrams.md](guides/diagrams.md) |
| Chart, stat card, data table, or data report | The pages linked from [Charts and data visualization](#charts-and-data-visualization) below |
| Something else | This file plus the closest guide. State your assumptions. |

Guides may extend this file but never override it. Each value has one home: when a guide points to another guide for something (slides point to the diagrams guide for diagram colors), that guide wins.

### Charts and data visualization

Chart guidance isn't in this file. It lives in the design guidelines, and those pages win over anything here, including the graphics palette. Read them before you make a chart, a stat card, a data table, or a data report, in any medium. Each "Source" link is the page's Markdown (with some JSX; color swatches carry their hex values), and each "Page" link is the rendered page for people. If you can't fetch them, say so instead of guessing chart colors.

| Read | For | Source | Page |
| --- | --- | --- | --- |
| Data visualization (foundation) | Principles, choosing a chart, forms to avoid, anatomy, color roles, number formatting, chart titles, accessibility | [data-visualization.mdx](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-foundations/data-visualization.mdx) | [Data visualization](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-foundations-data-visualization--docs) |
| Data reports (pattern) | Which component answers which question; number, chart, or table; showing growth; page order; empty and error states | [data-reports.mdx](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-patterns/data-reports.mdx) | [Data reports](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-patterns-data-reports--docs) |
| Chart container | Headings, sizes, and controls around a chart | [chart-container.mdx](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/chart-container.mdx) | [Chart container](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-data-visualization-chart-container--docs) |
| Summary cards | Headline numbers, like a stat card | [summary-cards.mdx](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/summary-cards.mdx) | [Summary cards](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-data-visualization-summary-cards--docs) |
| Progress charts | A current value against a goal | [progress-charts.mdx](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/progress-charts.mdx) | [Progress charts](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-data-visualization-progress-charts--docs) |
| Distribution charts | How a group is spread across ranges or levels | [distribution-charts.mdx](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/distribution-charts.mdx) | [Distribution charts](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-data-visualization-distribution-charts--docs) |
| Trend charts | A value across three or more periods | [trend-charts.mdx](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/trend-charts.mdx) | [Trend charts](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-data-visualization-trend-charts--docs) |
| Data tables | Exact values for each person or item | [data-tables.mdx](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/data-tables.mdx) | [Data tables](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-data-visualization-data-tables--docs) |

Links inside those pages look like `./?path=/docs/<id>`. They point to other pages on the same site, and the Storybook MCP (`docs-show`) takes the same ids.

## Which theme

Wonder Blocks ships three token themes. **Use `thunderblocks` (light) and
`syl-dark` (dark).** They are the current Khan Academy look, internally
called **Shape Your Learning (SYL)**.

| Theme | Use it? | What it is |
| --- | --- | --- |
| `thunderblocks` | **Yes, the default for light** | SYL brand. {{tb:font.family.sans | first}}, indigo `{{tb:semanticColor.core.background.instructive.default}}`, cool neutrals. |
| `syl-dark` | **Yes, the default for dark** | Dark counterpart of `thunderblocks`. It inherits fonts and sizes and inverts surfaces. |
| `default` | **No** | Legacy "Classic" look: Lato, blue `#1865F2`. It's only called "default" because it binds to `:root`. Don't copy its values. |

There is also a `"dark"` entry in `SupportedThemes`, but it has no tokens. Ignore it.

If you read hex values out of `@khanacademy/wonder-blocks-tokens` source, the
docs site, or `tokens/color.ts`, you'll often get `default` values. Check
which theme a value came from before you use it.

## How tokens are delivered

- **CSS variables.** Every token is a CSS custom property in one stylesheet that holds all three themes: `https://cdn.jsdelivr.net/npm/@khanacademy/wonder-blocks-tokens@{{meta:tokensMajor}}/dist/css/index.css`. The `data-wb-theme` attribute (`thunderblocks` or `syl-dark`) on any element picks the theme for that subtree.
- **Naming.** A variable is `--wb-` plus the token path joined with dashes. The color tables below show paths after `--wb-semanticColor-`, so `core-background-base-default` means `{{name:semanticColor.core.background.base.default}}`.
- **React.** With Wonder Blocks installed, the `semanticColor`, `font`, `sizing`, `border`, and `boxShadow` JS exports resolve to the same variables.
{{#target claude}}
- **This system's token pages.** Colors, Typography, Spacing, Radius, Shadows and Border width list the tokens in both themes, named without the `--wb-` and `--wb-semanticColor-` prefixes (`core-background-base-default`). Each note names the real CSS variable: use that variable in code, never the hex.
{{/target}}
- **No CSS available** (PowerPoint, Keynote, Figma, an SVG file): use the hex and px values in this file.

## Overview

Khan Academy is a free, world-class education for anyone, anywhere. The
visual language has to feel **warm, capable, and encouraging**: a patient
tutor, not a game show and not an enterprise dashboard.

- **Calm surfaces, one strong signal.** White and near-white surfaces with cool gray structure. Indigo `{{tb:semanticColor.core.background.instructive.default}}` is the single action and brand color, and it carries more weight the less it appears.
- **Shapes are the brand.** Illustration is flat and geometric: hexagons, circles, rounded rectangles. No gradients, bevels, or dimensional shading. Complexity comes from composition, not surface effects.
- **Friendly, rounded, sturdy.** {{tb:border.radius.radius_080}} corners on controls and cards, and "chonky" buttons with a solid offset shadow on learner-facing surfaces.
- **Audience sets the volume.** Learner-facing work is playful and saturated, and Khanmigo is central. Teacher, admin, and parent work is more restrained: illustration is an occasional moment of warmth inside a dense layout.
- **Accessible by default.** WCAG AA contrast, and color is never the only way meaning gets across.

## Colors

Pick colors by **role**, not by appearance. If a red looks nice but the
element isn't an error or a destructive action, it's the wrong token.

### Surfaces and text

| Role | Token (`--wb-semanticColor-…`) | thunderblocks | syl-dark |
| --- | --- | --- | --- |
| Page / card background | `core-background-base-default` | `{{tb:semanticColor.core.background.base.default}}` | `{{dark:semanticColor.core.background.base.default}}` |
| Subtle page background | `core-background-base-subtle` | `{{tb:semanticColor.core.background.base.subtle}}` | `{{dark:semanticColor.core.background.base.subtle}}` |
| Inverse / strong surface | `core-background-base-strong` | `{{tb:semanticColor.core.background.base.strong}}` | `{{dark:semanticColor.core.background.base.strong}}` |
| Neutral fill (chips, wells) | `core-background-neutral-subtle` | `{{tb:semanticColor.core.background.neutral.subtle}}` | `{{dark:semanticColor.core.background.neutral.subtle}}` |
| Primary text | `core-foreground-neutral-strong` | `{{tb:semanticColor.core.foreground.neutral.strong}}` | `{{dark:semanticColor.core.foreground.neutral.strong}}` |
| Secondary text | `core-foreground-neutral-default` | `{{tb:semanticColor.core.foreground.neutral.default}}` | `{{dark:semanticColor.core.foreground.neutral.default}}` |
| Subtle text / captions | `core-foreground-neutral-subtle` | `{{tb:semanticColor.core.foreground.neutral.subtle}}` | `{{dark:semanticColor.core.foreground.neutral.subtle}}` |
| Text on filled color | `core-foreground-knockout-default` | `{{tb:semanticColor.core.foreground.knockout.default}}` | `{{dark:semanticColor.core.foreground.knockout.default}}` |
| Divider / quiet border | `core-border-neutral-subtle` | `{{tb:semanticColor.core.border.neutral.subtle}}` | `{{dark:semanticColor.core.border.neutral.subtle}}` |
| Control border | `core-border-neutral-default` | `{{tb:semanticColor.core.border.neutral.default}}` | `{{dark:semanticColor.core.border.neutral.default}}` |
| Strong border | `core-border-neutral-strong` | `{{tb:semanticColor.core.border.neutral.strong}}` | `{{dark:semanticColor.core.border.neutral.strong}}` |
| Modal scrim | `core-background-overlay-default` | `{{tb:semanticColor.core.background.overlay.default}}` | `{{dark:semanticColor.core.background.overlay.default}}` |

### Intent colors

Each intent comes in subtle, default, and strong steps for background,
foreground, and border (`core-<background|foreground|border>-<intent>-<step>`).
"Instructive" is the brand/primary intent. **For text on a subtle background,
use the strong foreground.** The default foregrounds of warning and neutral
fall below 4.5:1 on their subtle backgrounds.

**thunderblocks**

| Intent | Background subtle / default / strong | Foreground default / strong | Border subtle / default |
| --- | --- | --- | --- |
| Instructive (brand) | `{{tb:semanticColor.core.background.instructive.subtle}}` / `{{tb:semanticColor.core.background.instructive.default}}` / `{{tb:semanticColor.core.background.instructive.strong}}` | `{{tb:semanticColor.core.foreground.instructive.default}}` / `{{tb:semanticColor.core.foreground.instructive.strong}}` | `{{tb:semanticColor.core.border.instructive.subtle}}` / `{{tb:semanticColor.core.border.instructive.default}}` |
| Success | `{{tb:semanticColor.core.background.success.subtle}}` / `{{tb:semanticColor.core.background.success.default}}` / `{{tb:semanticColor.core.background.success.strong}}` | `{{tb:semanticColor.core.foreground.success.default}}` / `{{tb:semanticColor.core.foreground.success.strong}}` | `{{tb:semanticColor.core.border.success.subtle}}` / `{{tb:semanticColor.core.border.success.default}}` |
| Warning | `{{tb:semanticColor.core.background.warning.subtle}}` / `{{tb:semanticColor.core.background.warning.default}}` / `{{tb:semanticColor.core.background.warning.strong}}` | `{{tb:semanticColor.core.foreground.warning.default}}` / `{{tb:semanticColor.core.foreground.warning.strong}}` | `{{tb:semanticColor.core.border.warning.subtle}}` / `{{tb:semanticColor.core.border.warning.default}}` |
| Critical | `{{tb:semanticColor.core.background.critical.subtle}}` / `{{tb:semanticColor.core.background.critical.default}}` / `{{tb:semanticColor.core.background.critical.strong}}` | `{{tb:semanticColor.core.foreground.critical.default}}` / `{{tb:semanticColor.core.foreground.critical.strong}}` | `{{tb:semanticColor.core.border.critical.subtle}}` / `{{tb:semanticColor.core.border.critical.default}}` |
| Neutral | `{{tb:semanticColor.core.background.neutral.subtle}}` / `{{tb:semanticColor.core.background.neutral.default}}` / `{{tb:semanticColor.core.background.neutral.strong}}` | `{{tb:semanticColor.core.foreground.neutral.default}}` / `{{tb:semanticColor.core.foreground.neutral.strong}}` | `{{tb:semanticColor.core.border.neutral.subtle}}` / `{{tb:semanticColor.core.border.neutral.default}}` |

**syl-dark**

| Intent | Background subtle / default / strong | Foreground default / strong | Border subtle / default |
| --- | --- | --- | --- |
| Instructive (brand) | `{{dark:semanticColor.core.background.instructive.subtle}}` / `{{dark:semanticColor.core.background.instructive.default}}` / `{{dark:semanticColor.core.background.instructive.strong}}` | `{{dark:semanticColor.core.foreground.instructive.default}}` / `{{dark:semanticColor.core.foreground.instructive.strong}}` | `{{dark:semanticColor.core.border.instructive.subtle}}` / `{{dark:semanticColor.core.border.instructive.default}}` |
| Success | `{{dark:semanticColor.core.background.success.subtle}}` / `{{dark:semanticColor.core.background.success.default}}` / `{{dark:semanticColor.core.background.success.strong}}` | `{{dark:semanticColor.core.foreground.success.default}}` / `{{dark:semanticColor.core.foreground.success.strong}}` | `{{dark:semanticColor.core.border.success.subtle}}` / `{{dark:semanticColor.core.border.success.default}}` |
| Warning | `{{dark:semanticColor.core.background.warning.subtle}}` / `{{dark:semanticColor.core.background.warning.default}}` / `{{dark:semanticColor.core.background.warning.strong}}` | `{{dark:semanticColor.core.foreground.warning.default}}` / `{{dark:semanticColor.core.foreground.warning.strong}}` | `{{dark:semanticColor.core.border.warning.subtle}}` / `{{dark:semanticColor.core.border.warning.default}}` |
| Critical | `{{dark:semanticColor.core.background.critical.subtle}}` / `{{dark:semanticColor.core.background.critical.default}}` / `{{dark:semanticColor.core.background.critical.strong}}` | `{{dark:semanticColor.core.foreground.critical.default}}` / `{{dark:semanticColor.core.foreground.critical.strong}}` | `{{dark:semanticColor.core.border.critical.subtle}}` / `{{dark:semanticColor.core.border.critical.default}}` |
| Neutral | `{{dark:semanticColor.core.background.neutral.subtle}}` / `{{dark:semanticColor.core.background.neutral.default}}` / `{{dark:semanticColor.core.background.neutral.strong}}` | `{{dark:semanticColor.core.foreground.neutral.default}}` / `{{dark:semanticColor.core.foreground.neutral.strong}}` | `{{dark:semanticColor.core.border.neutral.subtle}}` / `{{dark:semanticColor.core.border.neutral.default}}` |

### Fixed brand colors (same in every theme)

| Role | Token | Value |
| --- | --- | --- |
| Khanmigo (AI tutor) primary | `khanmigo-primary` | `{{tb:semanticColor.khanmigo.primary}}` |
| Khanmigo secondary | `khanmigo-secondary` | `{{tb:semanticColor.khanmigo.secondary}}` |
| Mastery | `mastery-primary` | `{{tb:semanticColor.mastery.primary}}` |
| Focus ring (outer) | `focus-outer` | `{{tb:semanticColor.focus.outer}}` |

### Graphics palette (illustration, diagrams, decks)

Illustration and expressive graphics use these categorical hues, never
arbitrary hex values (`graphics-characters-flesh-<hue>-background-<step>`).
Charts don't: their colors come from the data visualization color roles (see
[Charts and data visualization](#charts-and-data-visualization)).

| Hue | Subtle | Default | Strong | Typical use |
| --- | --- | --- | --- | --- |
| Blue (indigo) | `{{tb:semanticColor.graphics.characters.flesh.blue.background.subtle}}` | `{{tb:semanticColor.graphics.characters.flesh.blue.background.default}}` | `{{tb:semanticColor.graphics.characters.flesh.blue.background.strong}}` | Brand |
| Cyan | `{{tb:semanticColor.graphics.characters.flesh.cyan.background.subtle}}` | `{{tb:semanticColor.graphics.characters.flesh.cyan.background.default}}` | `{{tb:semanticColor.graphics.characters.flesh.cyan.background.strong}}` | Admin role |
| Green | `{{tb:semanticColor.graphics.characters.flesh.green.background.subtle}}` | `{{tb:semanticColor.graphics.characters.flesh.green.background.default}}` | `{{tb:semanticColor.graphics.characters.flesh.green.background.strong}}` | Growth, completion, parent role |
| Magenta | `{{tb:semanticColor.graphics.characters.flesh.magenta.background.subtle}}` | `{{tb:semanticColor.graphics.characters.flesh.magenta.background.default}}` | `{{tb:semanticColor.graphics.characters.flesh.magenta.background.strong}}` | Gems, motivation, celebration |
| Orange | `{{tb:semanticColor.graphics.characters.flesh.orange.background.subtle}}` | `{{tb:semanticColor.graphics.characters.flesh.orange.background.default}}` | `{{tb:semanticColor.graphics.characters.flesh.orange.background.strong}}` | Streaks, energy, learner role |
| Yellow | `#FCC539` | `#FCB706` | `#D69900` | Attempted / in progress, teacher role |

Yellow has no character token, so its row uses the same primitive steps
(yellow 40/30/20) and isn't generated. Each hue also has light tints for
fills, the primitive 60–90 steps, which aren't published as CSS variables:
blue `#DFEAFF`, cyan `#CCE9FE`, green `#D5F3D5`, magenta `#FAD4EC`, orange
`#FEDFD8`, yellow `#FEEAB8`.

**Learning states** (CSS variables `--wb-semanticColor-learning-<background|foreground>-progress-<state>-…`; the tables shorten them to `learning-…`).
These colors are for learner-facing progress, such as progress nodes and
bars. They aren't for text, or for charts in data reports. A learner's own
progress bar (a unit or lesson) uses these fills, not the data-report
ProgressBar, with its ends rounded by half its height:

| State | Fill | Icon / mark |
| --- | --- | --- |
| Not started | `{{tb:semanticColor.learning.background.progress.notStarted.default}}` | `{{tb:semanticColor.learning.foreground.progress.notStarted.strong}}` |
| Attempted | `{{tb:semanticColor.learning.background.progress.attempted.default}}` | `{{tb:semanticColor.learning.foreground.progress.attempted.strong}}` |
| Complete | `{{tb:semanticColor.learning.background.progress.complete.default}}` | `{{tb:semanticColor.learning.foreground.progress.complete.strong}}` |

These are the colors of the progress icons in the
[asset catalog](assets/index.md#progress): circle = fill, glyph = icon / mark,
with a darker edge (`learning-shadow-progress-<state>-default`). Use the icon
files instead of drawing state marks.

### Color rules

- Body text is `{{tb:semanticColor.core.foreground.neutral.strong}}` on `{{tb:semanticColor.core.background.base.default}}`. Use pure black only for third-party brand marks.
- Use **one** filled indigo element per view, slide, or card: the primary action, or the one thing you want noticed.
- Text needs 4.5:1 contrast. Large text (24px and up, or 19px and up when bold), control borders, and meaningful graphics need 3:1. Strong foreground tokens pass 4.5:1 on every subtle and base background.
- Never let color carry meaning alone. Pair it with an icon, a label, weight, or a pattern.
- Don't put green next to critical red to mean good versus bad without labels.

## Typography

**{{tb:font.family.sans | first}}** for everything: headings, body, and UI.
**{{tb:font.family.mono | first}}** for code. **Noto Sans** and **Noto Serif**
are fallbacks for non-Latin scripts. All are on Google Fonts.
{{tb:font.family.sans | first}} is a variable font (200–800), and the system
uses {{tb:font.weight.medium}}, {{tb:font.weight.semi}}, and {{tb:font.weight.bold}}.

| Token | Size / line height | Default weight | CSS variable |
| --- | --- | --- | --- |
| Heading xxlarge (h1) | {{tb:font.heading.size.xxlarge}} / {{tb:font.heading.lineHeight.xxlarge}} | {{tb:font.weight.bold}} | `{{name:font.heading.size.xxlarge}}` |
| Heading xlarge (h2) | {{tb:font.heading.size.xlarge}} / {{tb:font.heading.lineHeight.xlarge}} | {{tb:font.weight.bold}} | `{{name:font.heading.size.xlarge}}` |
| Heading large (h3) | {{tb:font.heading.size.large}} / {{tb:font.heading.lineHeight.large}} | {{tb:font.weight.bold}} | `{{name:font.heading.size.large}}` |
| Heading medium (h4) | {{tb:font.heading.size.medium}} / {{tb:font.heading.lineHeight.medium}} | {{tb:font.weight.bold}} | `{{name:font.heading.size.medium}}` |
| Heading small (h4) | {{tb:font.heading.size.small}} / {{tb:font.heading.lineHeight.small}} | {{tb:font.weight.bold}} | `{{name:font.heading.size.small}}` |
| Body medium | {{tb:font.body.size.medium}} / {{tb:font.body.lineHeight.medium}} | {{tb:font.weight.medium}} | `{{name:font.body.size.medium}}` |
| Body small | {{tb:font.body.size.small}} / {{tb:font.body.lineHeight.small}} | {{tb:font.weight.medium}} | `{{name:font.body.size.small}}` |
| Body xsmall | {{tb:font.body.size.xsmall}} / {{tb:font.body.lineHeight.xsmall}} | {{tb:font.weight.medium}} | `{{name:font.body.size.xsmall}}` |

Line heights use the matching `…-lineHeight-…` variable. Weights:
`{{name:font.weight.medium}}` {{tb:font.weight.medium}},
`{{name:font.weight.semi}}` {{tb:font.weight.semi}}, and
`{{name:font.weight.bold}}` {{tb:font.weight.bold}}. Headings may use semi or
medium for a softer hierarchy.

Text style: sentence case for headings, buttons, and labels (not Title Case,
not ALL CAPS). Use tabular figures (`font-variant-numeric: tabular-nums`) for
stats and tables. Line length on screens should stay around 60–75 characters.

## Layout

- **Spacing grid is 4px.** It's tokenized as `--wb-sizing-size_NNN`, where NNN/10 is the px value. Common steps are 4, 8, 12, 16, 24, 32, 48, 64, and 96px. Use 8px between related items, 16px inside components, 24–32px between groups, and 48–96px between page sections.
- **Group by proximity first.** Space separates sections before borders or background color does.
- **Logical properties** (`margin-inline-start`, etc.) keep layouts RTL-safe. KA ships in RTL languages.
- Medium-specific grids (screen breakpoints, slide canvas) are in the output guides.

## Elevation & Depth

Depth is mostly **flat**. Hierarchy comes from surface color (a
`base-subtle` page under `base-default` cards) and borders. Shadows are
reserved for things that lift or float.

| Token | Value (thunderblocks) | Value (syl-dark) | Use |
| --- | --- | --- | --- |
| `{{name:boxShadow.low}}` | `{{tb:boxShadow.low}}` | `{{dark:boxShadow.low}}` | A resting card that should lift (on top of its border) |
| `{{name:boxShadow.mid}}` | `{{tb:boxShadow.mid}}` | `{{dark:boxShadow.mid}}` | Popovers, dropdowns, tooltips |
| `{{name:boxShadow.high}}` | `{{tb:boxShadow.high}}` | `{{dark:boxShadow.high}}` | Modals, dialogs |

Light-theme shadows are indigo-tinted, not gray.

**Cards.** A card is a `base-default` surface with a
{{tb:border.width.thin}} `{{tb:semanticColor.core.border.neutral.subtle}}`
border that's always present. A card that should lift adds `boxShadow.low`
*on top of* the border; it never replaces it. Cards don't nest.

**Chonky shadow.** Learner-facing buttons and tiles use a solid, unblurred
offset shadow in the darker step of their fill, for example `0 6px 0 0
{{tb:semanticColor.core.shadow.chonky.instructive.default}}` under a
`{{tb:semanticColor.core.background.instructive.default}}` button. The shadow
grows to 8px on hover and drops to 0 on press, so the element seems to sink
into it. The offsets (6 / 8 / 0px) aren't tokens; they come from
`ActivityButton`. This is the signature tactile detail of SYL.

## Shapes

| Token | Value | Use |
| --- | --- | --- |
| `{{name:border.radius.radius_040}}` | {{tb:border.radius.radius_040}} | Small chips, inline tags |
| `{{name:border.radius.radius_080}}` | {{tb:border.radius.radius_080}} | Buttons, inputs, banners, badges, cards |
| `{{name:border.radius.radius_120}}` | {{tb:border.radius.radius_120}} | Large cards (summary cards, chart containers, report tables), tiles, modals, pressed buttons |
| `{{name:border.radius.radius_240}}` | {{tb:border.radius.radius_240}} | Large panels, hero cards, slide frames |
| `{{name:border.radius.radius_full}}` | {{tb:border.radius.radius_full}} | Avoid: a percentage turns anything wider than it is tall into an oval. Round pills, bars and circles with half their height in px |

Border widths are `{{name:border.width.thin}}` {{tb:border.width.thin}}
(default), `{{name:border.width.medium}}` {{tb:border.width.medium}}
(emphasis, selected, errors), and `{{name:border.width.thick}}`
{{tb:border.width.thick}} (rare accents).

## Components

The front matter describes the core component looks: primary, secondary, and
tertiary buttons, a card, a text input, and an info banner. Two rules hold in
every medium:

- **One primary per view.** Pair a single filled primary with secondary or tertiary actions. A secondary button also has a {{tb:border.width.thin}} `{{tb:semanticColor.action.secondary.progressive.default.border}}` border.
- **Focus is always visible.** Every interactive element shows a focus ring on `:focus-visible`: a {{tb:border.width.medium}} `{{tb:semanticColor.focus.outer}}` outline with a {{tb:border.width.medium}} `{{tb:semanticColor.focus.inner}}` gap between it and the element.

Detailed CSS recipes are in the
[web prototype guide](guides/web-prototype.md).
In React, use the actual Wonder Blocks components
([product UI guide](guides/product-ui.md), or the
[Claude artifact guide](guides/claude-artifact.md) for artifacts).

## Iconography

- **Phosphor Icons** (`@phosphor-icons/core`) in `regular` weight by default, `bold` at small sizes or for emphasis, and `fill` for selected states.
- Sizes are 16px (small, the default), 24px (medium), 48px (large), and 96px (xlarge).
- Icons inherit `currentColor`. Color them with a foreground token.
- Mirror directional icons (arrows, carets) in RTL.
- Icons beside text are decorative (`aria-hidden`). Icon-only buttons need an accessible label.

### Khan Academy icons

Phosphor is for UI glyphs such as arrows, close, and settings. When you show a
Khan Academy concept, use the official file from the
[asset catalog](assets/index.md) instead. Never use a Phosphor lookalike, and
never draw one.

- **Activities and progress** (video, article, quiz, unit test; attempted, familiar, proficient, mastery) are circled icons: the glyph sits in a circle with a solid bottom edge, and the circle's color is the learning state. A content type the learner hasn't started is a gray circled icon from `icons/activities/`. Once they've started it, show a mastery-level circled icon from `icons/progress/` instead. Use the circled icon whole; don't take the glyph out or redraw the circle.
- **Motivation** icons (gem, streak) are standalone multicolor glyphs, without a circle.
{{#target claude}}
- In this design system the files are uploads: get each one by its upload id, one id per call, as the [asset catalog](assets/index.md) explains (`read_asset` with the id; a file read by path fails). Inline its SVG markup. Circled icons are 50px wide (55px tall with the edge), and gem and streak are 56px. Scale evenly.
{{/target}}
{{#target design-md}}
- Fetch the file and inline its SVG markup, or copy it into your project. Circled icons are 50px wide (55px tall with the edge), and gem and streak are 56px. Scale evenly.
{{/target}}
- **Dark theme:** the files use `thunderblocks` colors, and every circled-icon color is a learning-state token. On `syl-dark` surfaces, swap each hex for its dark value using the catalog's tables, all in one pass. Where CSS works, you can set each fill to its token's CSS variable instead, with `style="fill: var(--wb-…)"` on each shape (a CSS variable doesn't work in the `fill="…"` attribute). Motivation icons don't change.
- Next to a text label, the icon is decorative (`aria-hidden="true"`). On its own, give it `role="img"` and the concept's name as its accessible name.

## Illustration & characters

- Built entirely from **flat geometric shapes**: no gradients, drop shadows, textures, or 3D.
- Colors come from the graphics palette above.
- Saturation scales with audience: high for learners, moderate for teachers and admins.
- **Khanmigo**, the AI tutor, has a hexagon body.
- Meaningful illustration needs 3:1 contrast. Decorative accents such as confetti and floating shapes don't.
- **Confetti shapes** are decorative accents for celebration moments, mostly in learner-facing work. Use the official [shape files](assets/index.md#confetti-shapes) instead of making up shapes. They're always `aria-hidden` and never carry meaning.

### Brand marks

Use these files. Never draw, trace, or approximate a brand mark, even as a
"simplified" version.

| Mark | File | Notes |
| --- | --- | --- |
| Khan Academy logo mark (light, `thunderblocks`) | [assets/brand/khan-academy-logo-mark.svg](assets/brand/khan-academy-logo-mark.svg) | Single-color hexagon, `#191918`, 40×40 |
| Khan Academy logo mark (dark, `syl-dark`) | [assets/brand/khan-academy-logo-mark-on-dark.svg](assets/brand/khan-academy-logo-mark-on-dark.svg) | Same mark filled with the dark default foreground, `{{dark:semanticColor.core.foreground.neutral.strong}}` (`core-foreground-neutral-strong`) |
| Khanmigo | [assets/brand/khanmigo.svg](assets/brand/khanmigo.svg) | Indigo hexagon with face, 65×71. The same file works in both themes |

{{#target claude}}
- In this design system the files are uploads: get each one by its upload id, one id per call, as the [asset catalog](assets/index.md) explains (`read_asset` with the id). Inline its SVG markup.
{{/target}}
{{#target design-md}}
- Fetch the file and inline its SVG markup, or copy it into your project. These links are relative, so resolve them against wherever you read this file.
{{/target}}
- Pick the logo mark by theme: the light file on `thunderblocks` surfaces, the on-dark file on `syl-dark` surfaces. If one page switches themes, swap the file, or inline the SVG and set `style="fill: var({{name:semanticColor.core.foreground.neutral.strong}})"` on its shape so it follows the theme (a CSS variable doesn't work in the `fill="…"` attribute).
- Don't recolor, stretch, crop, rotate, outline, or add effects beyond the theme swap above. Scale only, keeping the aspect ratio.
- One exception: on the slide template's title and end slides the mark is white, `#FFFFFF`. The [slides guide](guides/slides.md#title-section-and-end-slides) says how.
- Add `role="img"` and an accessible name ("Khan Academy", "Khanmigo") when the mark carries meaning. Use `aria-hidden="true"` when it sits next to the same name in text.
- For any other mark (the Khan Academy wordmark, partner or third-party logos), use an official asset if you have one. Otherwise leave a labeled placeholder and say so.

## Motion

Motion explains change, and it's subtle by default. Honor
`prefers-reduced-motion`. These values are provisional and not yet in the
tokens package:

- **Durations:** 100ms (press), 150ms (fade/exit), 200ms (expand, popover enter), 300ms (panels, indicators).
- **Easing:** standard `cubic-bezier(.4,0,.2,1)`. Use enter `cubic-bezier(.05,.7,.1,1)` and exit `cubic-bezier(.3,0,.8,.15)`.
- **Floating elements** enter from opacity 0 with a 12px offset.

## Do's and Don'ts

**Do**

- Use `thunderblocks` and `syl-dark` values.
- Choose colors by semantic role, and keep indigo rare.
- Use {{tb:font.family.sans | first}}, sentence case, and generous whitespace on a 4px grid.
- Keep illustration flat and geometric, sourced from the graphics palette.
- Meet AA contrast, and pair color with text or icons.
- Use `:focus-visible` outlines and support keyboard and RTL.

**Don't**

- Don't use `default`/Classic values (Lato, `#1865F2`, `#21242C`) for new work.
- Don't use more than one filled primary per view, or rainbow UI chrome.
- Don't use gradients, glassmorphism, neon, heavy gray drop shadows, or 3D illustration.
- Don't use Title Case or ALL CAPS headings, or more than two font weights in one block of text.
- Don't draw brand marks, Khan Academy icons, or confetti shapes. Use the files in the [asset catalog](assets/index.md), or a labeled placeholder.
- Don't use red, yellow, or green as decoration, only for semantic meaning: red="critical", yellow="warning", green="success"

## Going deeper

None of this is required for decks or diagrams.

**Token source of truth** ([Khan/wonder-blocks](https://github.com/Khan/wonder-blocks))

- [`theme/thunderblocks.ts`](https://github.com/Khan/wonder-blocks/blob/main/packages/wonder-blocks-tokens/src/theme/thunderblocks.ts) and [`theme/syl-dark.ts`](https://github.com/Khan/wonder-blocks/blob/main/packages/wonder-blocks-tokens/src/theme/syl-dark.ts): the theme definitions. `syl-dark` merges on top of `thunderblocks`.
- [`semantic-color-thunderblocks.ts`](https://github.com/Khan/wonder-blocks/blob/main/packages/wonder-blocks-tokens/src/theme/semantic/semantic-color-thunderblocks.ts): role-to-color mapping.
- [`primitive-color-thunderblocks.ts`](https://github.com/Khan/wonder-blocks/blob/main/packages/wonder-blocks-tokens/src/theme/semantic/internal/primitive-color-thunderblocks.ts): the full primitive ramp.
- [`wonder-blocks-theming`](https://github.com/Khan/wonder-blocks/tree/main/packages/wonder-blocks-theming): `ThemeSwitcher`, `data-wb-theme`, `mergeTheme`.

**Design guidelines (principles, usage, patterns):**
<https://khan.github.io/design-system-guidelines/>. The `design-guidelines`
Storybook MCP serves the same pages to agents (`docs-list`, `docs-show`).

**Published Wonder Blocks Storybook:** <https://khan.github.io/wonder-blocks/>
(theme toolbar: "Shape Your Learning").

**Voice and copy:** the `ka-brand-voice` skill, for anything with words a
learner, teacher, or parent will read.
