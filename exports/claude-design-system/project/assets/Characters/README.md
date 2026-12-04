# Characters

Still versions of Khan Academy's characters. The real characters are
hand-animated Rive files that only the frontend components render; these
stills are for prototypes. Copy them; never redraw, animate, recolor or
approximate one.

- `khanductor.svg`: the assessment proctor, for the assessments product only.
- `racer-bun.svg`, `racer-square.svg`, `racer-circle.svg`, `racer-clover.svg`: the four racers. Each racer's color is part of its artwork (green bun, blue square, light-blue circle, orange clover); keep them as drawn in both themes.

Khanmigo's still is `brand/khanmigo.svg`.

These are uploads: to get one, read `project/design-system.json`, take `assetGroups.Characters.files["<name>"].blob`, and read that id as an asset, one id per call (`read_asset` with the id; a file read by path fails). In an artifact, inline an SVG's markup, or use the file as a `data:` URI (the only way for a PNG).
