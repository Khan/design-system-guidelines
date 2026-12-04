# Slides

Art from Khan Academy's slide template. Use it as-is; never crop, recolor
or redraw it.

- `title-slide-background.png`: the shape panel on the right of the title
  slide, 1549×2048 PNG. Draw it 817×1080 at x 1103 on a 1920×1080 slide,
  full height. Only the title slide uses it.

Where it goes and what else is on the slide: "Title, section and end
slides" in the slides guide. A PNG can't be inlined like an SVG: in an
artifact, use it as a `data:image/png;base64,…` URI.

These are uploads: to get one, read `project/design-system.json`, take `assetGroups.Slides.files["<name>"].blob`, and read that id as an asset, one id per call (`read_asset` with the id; a file read by path fails). In an artifact, inline an SVG's markup, or use the file as a `data:` URI (the only way for a PNG).
