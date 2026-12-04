# Slide decks

Read this together with the core
[DESIGN.md](../DESIGN.md).
It covers presentation decks in any tool (Google Slides, PowerPoint, Keynote,
HTML). Decks usually can't load CSS, so use the hex and px values below.

## Canvas and grid

- **16:9 canvas, 1920×1080** (scale proportionally for other sizes).
- **96px outer margins** on all sides, which leaves a 1728×888 content area.
- **12-column grid with 24px gutters** (columns are 122px wide). Cards and text blocks snap to columns.
- Put **one idea on each slide**: a large heading plus at most 3–5 short supporting lines.

## Type on slides

The product type scale tops out at {{tb:font.heading.size.xxlarge}}. Slides
extend it with display sizes. These aren't tokens.

| Role | Size / line height | Weight |
| --- | --- | --- |
| Hero (big number) | 96 / 104px | 800 (display only; extends the product weights) |
| Display (statement) | 64 / 72px | {{tb:font.weight.bold}} |
| Slide title | 48 / 56px | {{tb:font.weight.bold}} |
| Card title | 40 / 48px, or 32 / 40px in three-up and stat cards | {{tb:font.weight.bold}} |
| Quote | 40 / 48px | {{tb:font.weight.semi}} |
| Body | 28px on the canvas, 24px inside cards; line height 1.4 | {{tb:font.weight.medium}} |
| Badge (recommendation, delta) | 20 / 28px | {{tb:font.weight.bold}} |
| Caption / source | 20px | {{tb:font.weight.medium}} |

Use `letter-spacing: -0.01em` to `-0.02em` on display sizes, and tabular
figures for numbers. Font: {{tb:font.family.sans | first}}, sentence case.
The title, section and end slides have their own type, in the next section.

## Surfaces and elevation

Slides use the same surface model as product UI: a quiet canvas with content
on cards. **All values below are already sized for the 1920×1080 canvas**;
don't scale them again. Hex values are given because deck tools can't load
CSS.

| Element | thunderblocks | syl-dark | Notes |
| --- | --- | --- | --- |
| Canvas | `{{tb:semanticColor.core.background.base.subtle}}` | `{{dark:semanticColor.core.background.base.subtle}}` | `core-background-base-subtle` |
| Card fill | `{{tb:semanticColor.core.background.base.default}}` | `{{dark:semanticColor.core.background.base.default}}` | `core-background-base-default` |
| Card border | 2px `{{tb:semanticColor.core.border.neutral.subtle}}` | 2px `{{dark:semanticColor.core.border.neutral.subtle}}` | Always present (the product's {{tb:border.width.thin}}, doubled for the canvas) |
| Card lift | `0 4px 4px 0`, color `#252368` at 20% opacity | `0 4px 4px 0`, `rgba(21,21,33,0.6)` | One card per slide at most, on top of the border. The product's `boxShadow.low` doubled; in CSS, `color-mix(in srgb, #252368 20%, transparent)` |
| Card radius | {{tb:border.radius.radius_240}} | same | `radius_240`, the slide-frame radius |
| Card padding | {{tb:sizing.size_480}} | same | Use {{tb:sizing.size_320}} in dense cards |
| Text | `{{tb:semanticColor.core.foreground.neutral.strong}}` / secondary `{{tb:semanticColor.core.foreground.neutral.default}}` / subtle `{{tb:semanticColor.core.foreground.neutral.subtle}}` | `{{dark:semanticColor.core.foreground.neutral.strong}}` / `{{dark:semanticColor.core.foreground.neutral.default}}` / `{{dark:semanticColor.core.foreground.neutral.subtle}}` | |
| Accent fill | `{{tb:semanticColor.core.background.instructive.default}}` with `#FFFFFF` text | `{{dark:semanticColor.core.background.instructive.default}}` with `#FFFFFF` text | Filled shapes, badges, the focal stat card. One filled indigo element per slide |
| Accent text, icons, lines | `{{tb:semanticColor.core.foreground.instructive.default}}` | `{{dark:semanticColor.core.foreground.instructive.default}}` | An indigo word, icon, or quotation mark (not chart series; see layout 5). The fill color fails 3:1 on dark cards, so use this one |

Rules:

- **At most one elevated card per slide.** The lift says "this is the point."
- **Cards never nest.** Group inside a card with spacing, not another card.
- `boxShadow.mid` and `boxShadow.high` are never used on slides: nothing floats.
- **Text never sits directly on accent shapes.** Geometric accents from the graphics palette are optional on any layout; they sit in corners and behind cards, never behind text.
- Gutters between cards are 24px, from the grid.
- For a dark deck or a dark band, switch the whole slide to the `syl-dark` column; the card rules stay the same. Graphics-palette accent shapes use the same hex values in both themes.
- **Spacing:** 48px between the slide title and the card row; content blocks are vertically centered when a slide has no title.
- **Badges** on slides are 20 / 28px weight {{tb:font.weight.bold}}, 4px / 16px padding, and a 16px radius (the product's {{tb:border.radius.radius_080}}, doubled). Arrows in delta badges can be text characters (↑ ↓).

## Title, section and end slides

Every deck opens with a title slide, splits into parts with section slides,
and closes with an end slide. These three copy Khan Academy's slide template
exactly. They don't use the canvas, cards or accent rules above, and they look
the same in light and dark decks.

All three share:

- **Margins:** 96px on every side, the same as the grid.
- **Type:** {{tb:font.family.sans | first}}, left-aligned, sentence case, no letter-spacing. Sizes are in px on the 1920×1080 canvas.
- **Footer:** one line at x 96, centered on y 960: audience · Khan Academy · event, month year (for example "Internal · Khan Academy · Company update, September 2026"). 21px, weight {{tb:font.weight.medium}}, `#D9D9D9`.
- **No cards, shadows, confetti shapes or other decoration.**
- **Length limits:** below, per slide. They're measured at these sizes. If the text doesn't fit, shorten it; never shrink the type or widen the box.

| Text | Size / line height | Weight | Color |
| --- | --- | --- | --- |
| Slide title | 101 / 120px | {{tb:font.weight.semi}} | `#FFFFFF` |
| Subtitle (title slide) | 59 / 70px | {{tb:font.weight.semi}} | `#FFFFFF` |
| Part label (section slide) | 24px, ALL CAPS | {{tb:font.weight.bold}} | `#FFFFFF` |
| Footer | 21px | {{tb:font.weight.medium}} | `#D9D9D9` |
| Page number (section slide) | 21px | {{tb:font.weight.regular}} | `#FFFFFF` |

**The logo** is the Khan Academy logo mark from Brand
([brand/khan-academy-logo-mark.svg](../assets/brand/khan-academy-logo-mark.svg)),
recolored white. This is the one place the mark changes color. Change its
`fill="#191918"` to `fill="#FFFFFF"` in the markup (in HTML you can use
`fill="currentColor"` on the path and `color: #FFFFFF` on the `<svg>`
instead). The hexagon should be 76×83px with its top-left corner at (96, 96).
The file's 40×40 box has padding around the hexagon, so draw the whole SVG at
95×95px with its top-left corner at (86, 90).
{{#target claude}}
Get the SVG from the Brand group's upload, as the
[asset catalog](../assets/index.md) explains.
{{/target}}

### 1. Title slide

```
┌───────────────────────────────┬──────────────┐
│  ⬢                            │              │
│                               │  background  │
│                               │  PNG         │
│  Title (101px, ≤3 lines)      │  817×1080    │
│  Subtitle (59px, 1 line)      │              │
│                               │              │
│  Footer (21px)                │              │
└───────────────────────────────┴──────────────┘
```

- **Background:** `#191918`, full bleed.
- **Art:** [slides/title-slide-background.png](../assets/slides/title-slide-background.png) on the right, 817×1080 at x 1103, y 0, full height and flush with the right edge. Don't crop, stretch, or tint it. It's a 1549×2048 PNG.
{{#target claude}}
  In this system it's an upload: read `assetGroups.Slides.files["title-slide-background.png"].blob` from `project/design-system.json` and read that id as an asset. In an artifact, use it as a `data:image/png;base64,…` URI.
{{/target}}
- **Logo:** white, top left, as above.
- **Title:** x 96, 975px wide. Its last line sits on y 688; extra lines grow upward. At most 3 lines, about 50 characters (a line holds about 17). Avoid a single short word alone on the last line.
- **Subtitle:** x 96, 975px wide, one line ending at y 813 (32px below the title box). At most about 30 characters. It must never wrap: a second line grows upward into the title.
- **Footer:** as above. No page number.

### 2. Section slide

```
┌──────────────────────────────────────────────┐
│  PART ONE (24px, caps)                       │
│                                              │
│  Section title (101px)                       │
│                                              │
│                                              │
│  Footer (21px)                           3   │
└──────────────────────────────────────────────┘
```

- **Background:** `{{tb:semanticColor.core.background.instructive.default}}` (`core-background-instructive-default`), full bleed. No art, no logo.
- **Part label:** "PART ONE", "PART TWO" (the number spelled out), top at y 138, x 96.
- **Title:** x 96, up to 1486px wide, vertically centered on y 448. One line is best (about 27 characters); at most 3 lines, about 80 characters.
- **Footer:** as above, plus the page number right-aligned to x 1824 on the same line.

### 3. End slide

```
┌──────────────────────────────────────────────┐
│  ⬢                                           │
│                                              │
│                                              │
│  Thank you! (101px)                          │
│                                              │
│                                              │
│  Footer (21px)                               │
└──────────────────────────────────────────────┘
```

- **Background:** `#191918`, full bleed. No art.
- **Logo:** white, top left, as above.
- **Title:** "Thank you!" or a short closing line, x 96, 975px wide, last line on y 688, like the title slide. At most 3 lines, about 50 characters. Put contact details or links in the footer, not the title.
- No subtitle and no page number. **Footer:** as above.

## Layouts

For the slides between the title and the end. Each layout names the one
element that carries the indigo accent.

### 1. Statement / key idea

```
┌──────────────────────────────────────────────┐
│        ┌──────────────────────────────┐      │
│        │  One big idea (64px)          │      │
│        │  1–2 supporting lines (28px)  │      │
│        └──────────────────────────────┘      │
└──────────────────────────────────────────────┘
          (card spans columns 3–10, lifted)
```

- One centered card on the canvas, spanning columns 3–10. **This card gets `boxShadow.low`.**
- **Accent:** a single word, underline, or small shape in the accent text color. Don't fill the card.

### 2. Two-column

```
┌──────────────────────────────────────────────┐
│  Slide title (48px)                          │
│  ┌───────────────────┐ ┌───────────────────┐ │
│  │ Card title         │ │ Card title         │ │
│  │ • point            │ │ • point            │ │
│  │ • point            │ │ • point            │ │
│  └───────────────────┘ └───────────────────┘ │
└──────────────────────────────────────────────┘
```

- Two equal cards (6 + 6 columns), each with a card title and up to 3 bullets. For comparisons and before/after.
- Neither card is lifted, unless one is the recommendation. Then lift that one.
- **Accent:** a small filled indigo badge (for example "Recommended") on the lifted card. Without a recommendation, use one word in the slide title in the accent text color instead.

### 3. Three-up cards

```
┌──────────────────────────────────────────────┐
│  Slide title (48px)                          │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐│
│  │ ◎ icon      │ │ ◎ icon      │ │ ◎ icon      ││
│  │ Short title │ │ Short title │ │ Short title ││
│  │ One line    │ │ One line    │ │ One line    ││
│  └────────────┘ └────────────┘ └────────────┘│
└──────────────────────────────────────────────┘
```

- Three cards (4 + 4 + 4), each with a 48px Phosphor icon, a short title, and one line.
- Icons are Phosphor (`regular` weight) at 48px. If the tool can't load them, use a labeled placeholder rather than drawing your own.
- For Khan Academy concepts (content types, learning states, gems, streaks), use the official files from the [asset catalog](../assets/index.md) instead of Phosphor. On dark slides, swap the circled icons' colors for their dark values (the catalog has the table) in the SVG markup before inserting it, since slide tools can't apply CSS.
- Use intent-subtle backgrounds (`core-background-<intent>-subtle`) only when the cards *mean* success, warning, or critical, and pair them with an icon or label.
- **Accent:** icons in the accent text color; card fills stay neutral. No card is lifted.

### 4. Big number / stats

```
┌──────────────────────────────────────────────┐
│  Slide title (48px)                          │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │ 96px num  │ │ 96px num  │ │ 96px num  │      │
│  │ label     │ │ label     │ │ label     │      │
│  │ ▲ +12%    │ │           │ │           │      │
│  └──────────┘ └──────────┘ └──────────┘      │
└──────────────────────────────────────────────┘
```

- 2–4 stat cards in equal columns, each with a hero-size number (tabular figures), a label, and an optional delta badge.
- Format the numbers using the Data visualization foundation's number formatting rules, linked from [Charts and data visualization](../DESIGN.md#charts-and-data-visualization).
- One card may be the **focal stat**: an indigo-filled card (`{{tb:semanticColor.core.background.instructive.default}}`, border the same color) with all text, including labels, in `#FFFFFF`. That's the slide's one accent. It isn't lifted, and neither is any other card.
- Deltas are small badges with an arrow icon, never color alone: success is `{{tb:semanticColor.core.background.success.subtle}}` with `{{tb:semanticColor.core.foreground.success.strong}}` text (dark `{{dark:semanticColor.core.background.success.subtle}}` / `{{dark:semanticColor.core.foreground.success.strong}}`), and critical is `{{tb:semanticColor.core.background.critical.subtle}}` with `{{tb:semanticColor.core.foreground.critical.strong}}` (dark `{{dark:semanticColor.core.background.critical.subtle}}` / `{{dark:semanticColor.core.foreground.critical.strong}}`).

### 5. Chart + takeaway

```
┌──────────────────────────────────────────────┐
│  Slide title (48px)                          │
│  ┌──────────────────────────┐ ┌────────────┐ │
│  │                          │ │ Takeaway    │ │
│  │   chart                  │ │ (32px)      │ │
│  │                          │ │ 2–3 lines   │ │
│  └──────────────────────────┘ └────────────┘ │
└──────────────────────────────────────────────┘
```

- A chart card (8 columns) and a takeaway card (4 columns). Lift the takeaway card.
- Build the chart from the pages linked in [Charts and data visualization](../DESIGN.md#charts-and-data-visualization). Its colors come from their color roles, not the graphics palette or the indigo accent. The chart card itself follows this guide's card rules.
- **Accent:** the lifted takeaway card.

### 6. Quote / testimonial

```
┌──────────────────────────────────────────────┐
│     ┌────────────────────────────────────┐   │
│     │  “Large quote, 40px, 3 lines max.” │   │
│     │                                    │   │
│     │  (●) Name, role (20px, subtle)     │   │
│     └────────────────────────────────────┘   │
└──────────────────────────────────────────────┘
```

- One card (columns 2–11) with a large quote and attribution in `{{tb:semanticColor.core.foreground.neutral.subtle}}`.
- The quotation mark is about 160px tall. Optional 80px avatar circle (40px radius). Use a real photo or a labeled placeholder; don't draw a face.
- No card is lifted.
- **Accent:** a large opening quotation mark in the accent text color.

## Diagrams on slides

Follow the [diagrams guide](diagrams.md) for every diagram color. On the 1920
canvas, double its sizes: 3–4px connectors and doubled label sizes.
