# NavigationTabs

Tab-styled links that move between pages of one area, such as a class's Progress and Roster.

## Load it

In a Claude artifact or prototype, start from the page skeleton in the
[Claude artifact guide](../../claude-artifact.md), then load the package:

```js
const { Tabs, NavigationTabs, NavigationTabItem } = await wb("tabs");
const { default: Link } = await wb("link");
```

## When to use it

- Page-level navigation where each tab is its own page. Switching panels in place is `Tabs`.

## Get these right

- Each `NavigationTabItem` wraps a `Link` with a hash `href` in an artifact, and `current` marks the open page.
- `aria-label` names the navigation.
- Set `animated` so the underline slides between tabs, unless the reader prefers reduced motion: `animated=${!matchMedia("(prefers-reduced-motion: reduce)").matches}`.

## Props

Read the props from the package's types at the pinned version, never from
memory: <https://cdn.jsdelivr.net/npm/@khanacademy/wonder-blocks-tabs@1.0.14/dist/components/navigation-tabs.d.ts>.
Section 3 of the Claude artifact guide lists where other components' props live.

## Guidelines

The design guidelines for this component are linked, not copied here, and win over
anything above. Read the source (Markdown) or the rendered page:

- Tabs: [source](https://raw.githubusercontent.com/Khan/design-system-guidelines/main/__docs__/design-components/tabs.mdx), [page](https://khan.github.io/design-system-guidelines/?path=/docs/design-guidelines-components-navigation-tabs--docs)
