---
name: pretty-feishu-chart
version: 1.2.0
description: >
  A library of curated colour palette styles and editable chart layout patterns for building
  beautiful, editable Feishu / Lark (飞书) whiteboards from SVG. Use this whenever the user wants to
  create or draw a Feishu whiteboard, infographic, diagram, poster, visual explainer, dashboard-style
  data story, or chart template set and wants it polished, on brand, or in a particular aesthetic.
  The agent figures out the content and data, chooses a fitting style, generates editable SVG using
  native whiteboard shapes, validates layout and data accuracy, writes it to Feishu via lark-cli when
  available, returns the doc link and rendered preview, and offers to switch styles. Requires
  lark-cli (npm @larksuite/cli) installed and authenticated for writing to Feishu.
---

# Pretty Feishu Chart

A design system skill: editable chart layout patterns, a 9-theme chart palette catalogue, and the
verified **hard rules** of the Feishu SVG whiteboard medium, so you can build gorgeous, on brand,
_editable_ whiteboards.

This skill supports two modes:

- **Visual board mode**: infographics, diagrams, posters, explainers, and structured whiteboards.
- **Chart template mode**: editable business charts and dashboard-style chart sets generated from
  tabular data, with data validation and clean previews.

[`CATALOG.md`](CATALOG.md) gives you this skill's chart themes; [`RULES.md`](RULES.md) gives you
the medium's hard limits. The board you produce is a real, editable Feishu whiteboard inside a doc,
not a screenshot.

## When to use

- The user wants a Feishu / Lark whiteboard, infographic, diagram, poster, or visual explainer that
  should look good, branded, or in a specific aesthetic.
- The user wants chart templates, dashboard visuals, editable data charts, or a chart style system
  for Feishu whiteboard.
- The user names a chart theme, asks for a style, or points at one of the bundled preview images.
- The user gives content ("explain X as a whiteboard", "turn this into a board") and wants it
  visual and editable inside Feishu.
- The user provides Excel / CSV / tables and asks for accurate, beautiful, editable chart output.

## Step 0: prerequisites (check before doing anything)

Run [`scripts/preflight.sh`](scripts/preflight.sh), or check manually:

- **Node 20 or newer.**
- **`lark-cli`** (npm package **`@larksuite/cli`**), installed **and authenticated**. If missing:
  `npm install -g @larksuite/cli`, then `lark-cli config init` (scan the QR), then `lark-cli auth login`.
- **`@larksuite/whiteboard-cli`**, used via `npx`, auto downloads, no install needed.
- A **Feishu / Lark account**. The board is written to the user's own tenant.

If `lark-cli` is missing or not authenticated, tell the user exactly how to install and
authenticate, then stop. You cannot write a board without it.

## How to run the conversation

1. **Understand the board.** Find out what the user wants on it: the content, the purpose, the
   audience, and whether this is a freeform visual board or chart template mode. If it is unclear,
   ask one short question before building.
2. **Ask about the vibe.** Ask the user what visual style they want, for example playful or
   professional, any colour or mood preference, or a brand to match. Offer to pick for them if they
   have no preference. If they already named a style, skip ahead.
3. **Pick a style.** Use [`CATALOG.md`](CATALOG.md) to match the content type and requested vibe to
   one of the 9 bundled chart themes. Tell the user which theme you chose and why, in one line.
4. **Build it.** Read [`RULES.md`](RULES.md), then:
   - Compose the SVG in a logical space about 1600 to 1700 wide, using the chosen theme's palette
     signature and consistent `bg/surface/panel/ink/muted/border/primary/secondary/dark` tokens, with **native
     shapes only** (rect, rounded rect, circle, ellipse, connectors, text). Lay the content out
     however reads best. Every label is a `<text>`; never set `font-family`.
   - **Only the content goes on the board, never the instruction behind it.** Do not print the
     user's prompt, scope notes, source citations, the chosen style name, or any "summary of… /
     来源… / 风格…" meta line onto the canvas — that looks like a homework header. Such context
     belongs in your chat reply. (See the "Never echo the user's instructions" rule in `RULES.md`.)
   - **Render it, then look at the image and correct yourself**: fix text overflow, tight margins or
     padding, numerals touching edges, accidental overlaps, and clipping. Iterate render, view, fix
     until it is clean. (Commands and the full checklist are in `RULES.md`.) **When fixing, edit the
     `.svg` file in place with small targeted edits** (move a box, widen a panel, rewrap a label) —
     do not regenerate the whole SVG each pass; and batch the fixes you see in one view into a single
     edit pass before re-rendering, rather than one fix per render.
   - Write it into a Feishu doc as an editable whiteboard, then view the live board image too and fix
     any remaining layout issues.
5. **Deliver.** Give the user **both**: the **Feishu doc link** and the **rendered image** itself, so
   they can see it without opening the doc. Then tell them they can **switch to a different style**
   any time, and you will re render the same content in the new palette.

## Chart Template Mode

Use this mode when the user asks for chart templates, a dashboard pack, or chart visuals from
spreadsheet data.

### Data workflow

1. **Inspect the workbook/table first.** List sheets, headers, row counts, obvious metric units, and
   candidate chart mappings before drawing.
2. **Choose chart types from the data shape.** Prefer a chart that explains the data naturally:
   - Ranking / comparison: bar chart, horizontal bar chart, lollipop, dot plot.
   - Part-to-whole: 100% stacked strip, waffle/matrix, dot-ring donut substitute.
   - Time series: line, stepped area, column + line, small multiples.
   - Matrix data: heatmap, waffle, matrix table, quadrant grid.
   - Funnel/process: step bars, bridge/waterfall, staged cards.
   - Distribution: bubble chart, histogram-like strips, scatter/bubble plot.
3. **Validate numbers.** Record the source sheet and fields for every chart. Check totals, sorted
   order, percent sums, rounded counts, and any KPI cross-check. If there is a small source mismatch,
   disclose it in the report rather than silently forcing values.
4. **Do not fabricate data.** If a required metric is missing, either derive it explicitly from
   available fields or ask the user.

### Editable SVG chart rules

Charts must remain fully editable in Feishu. Build them from:

- Allowed: `<rect>`, `<circle>`, `<ellipse>`, `<line>`, `<polyline>`, `<text>`, `<tspan>`.
- Avoid: `<path>`, `<polygon>`, `<image>`, `foreignObject`, gradients, filters, masks, clip paths,
  alpha/opacity, embedded fonts, outlined text.
- Pie/donut charts should become editable substitutes: dot-ring, waffle, 100% stacked strip, or
  bead ring. Do not draw arc paths.
- Area charts should use stepped rectangles plus a polyline. Do not draw filled curved areas.
- Radar charts should become spokes/scorecard layouts unless every polygon can be replaced by
  native line/rect/circle elements.
- Keep text labels outside crowded marks when possible. Never let labels overlap marks or each other.
- Use a logical canvas around `1600 x 1000` for single chart templates unless the user requests a
  different board size.

### Required chart pack behavior

When generating multiple templates:

- Give each chart a distinct chart type or narrative role. Avoid duplicate-looking bar charts.
- Keep every style internally harmonious: one base surface, one ink color, one primary accent, one
  secondary accent, one quiet support color. Avoid rainbow palettes unless explicitly requested.
- Use stable spacing: fixed chart frames, consistent title block, consistent card/shadow system,
  and enough padding for CJK labels and percentages.
- Produce both `.svg` and `.png` previews. Prefer browser/SVG rendering for high-resolution PNG
  previews if available.
- Create a contact-sheet preview for each style with compact spacing, plus a top-level overview when
  producing many styles.
- Include a data validation report mapping each chart to sheet/fields/calculation/check result.

### Self-check before writing to Feishu

Run these checks before calling the Feishu CLI:

```bash
# SVG must stay editable; this should print nothing for strict chart templates.
grep -RniE '<path|<polygon|<image|foreignObject|linearGradient|radialGradient|filter=|opacity|clipPath|mask' <output-dir>/*.svg

# Render and visually inspect every chart.
npx -y @larksuite/whiteboard-cli@^0.2.11 -i <dir>/diagram.svg -o <dir>/diagram.png -f svg
npx -y @larksuite/whiteboard-cli@^0.2.11 -i <dir>/diagram.svg -f svg --check
```

Then open the PNG previews and fix:

- overlapping labels, cramped legends, or clipped values,
- axes/ticks showing wrong labels,
- bars or bubbles merging into the background,
- low contrast between marks and panels,
- excessive blank space or overly loose contact-sheet spacing.

### Feishu CLI write path

When a target whiteboard token exists, write the final SVG as editable whiteboard nodes:

```bash
npx -y @larksuite/whiteboard-cli@^0.2.11 \
  -i <dir>/diagram.svg --to openapi --format json \
| lark-cli whiteboard +update \
  --whiteboard-token <whiteboard-token> \
  --source - \
  --input_format raw \
  --idempotent-token <unique-token> \
  --overwrite \
  --as user
```

After writing, query the board image and inspect it:

```bash
lark-cli whiteboard +query \
  --whiteboard-token <whiteboard-token> \
  --output_as image \
  --output <dir>/live-board.png \
  --as user
```

If the user did not provide a target board, create a doc with a blank whiteboard block as described
in [`RULES.md`](RULES.md), then write to that block token.

## Files

- **[`RULES.md`](RULES.md)**: the hard rules and the exact build, write, and verify commands. Always read this.
- **[`CATALOG.md`](CATALOG.md)**: the 9 bundled chart themes and palette signatures. Use it to choose.
- **[`assets/chart-themes/`](assets/chart-themes/)**: preview images for the 9 bundled chart themes.
- **[`scripts/preflight.sh`](scripts/preflight.sh)**: dependency and auth check.
