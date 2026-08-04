# Color Token Reference

<!-- TOC START -->
## Contents

- [`colors`](#colors)
  - [Tips](#tips)
- [`gradients`](#gradients)

<!-- TOC END -->

Every token a theme can set, what it paints, and its **Default** value. All
values are hex strings; see [Creating a Theme](Creating-a-Theme) for the format
rules.

## `colors`

| Token | Default | What it paints |
|-------|---------|----------------|
| `success` | `#008000` | Success / "running" / healthy status text |
| `warning` | `#808000` | Warning status text |
| `error` | `#800000` | Error status text |
| `info` | `#008080` | Informational status text |
| `label` | `#FF00FF` | Setting row labels (left column of settings panels) |
| `title` | `#808000` | Panel titles / section headings |
| `text` | _(empty)_ | General body text. Empty = terminal default foreground |
| `mutedText` | `#808080` | Dim text and the dash fillers (`----`) between labels and values |
| `separator` | `#D78700` | The `*` separator line under the system resources panel |
| `toggleOn` | `#00FF00` | Selected / enabled toggle, checkbox, and menu item |
| `toggleOff` | `#008080` | Unselected / disabled toggle, checkbox, and menu item |
| `focusAccent` | `#FFFFFF` | Focused-element accent (e.g. focused input/button) |
| `gaugeBg` | `#00005F` | Background track of the resource gauges |
| `tableHeaderBg` | `#000000` | Memory table header row background |
| `tableHeaderText` | `#FFFFFF` | Memory table header row text |
| `tableAltEven` | `#008080` | Memory table — even data rows (alternating color) |
| `tableAltOdd` | `#FF00FF` | Memory table — odd data rows (alternating color) |
| `capturingBorder` | `#87FF5F` | Border color when a terminal tab is capturing input |
| `activeTabBg` | `#FF00FF` | Active tab background highlight |
| `selectionBg` | `#FFFF00` | Selection highlight background |
| `subtleLabel` | `#C0C0C0` | Secondary / de-emphasized labels |
| `deleteAction` | `#800000` | Destructive action buttons (delete, remove) |

### Tips

- `tableAltEven` and `tableAltOdd` should be **visibly different hues** — that's
  what makes the alternating rows in the Memory panel readable. Two near-identical
  shades look like one flat color.
- `mutedText` must stay readable against your background; it colors both dim text
  **and** the dash fillers on both settings panels.

## `gradients`

Two gradients, each an array of `{offset, color}` stops (offset `0.0`–`1.0`,
at least 2 stops).

| Gradient | Default stops | What it paints |
|----------|---------------|----------------|
| `cpuLoad` | `#FF0000` → `#FFFF00` → `#00FF00` | CPU load bar, filling low → high |
| `memoryUsage` | `#00FF00` → `#FFFF00` → `#FF0000` | Memory usage bars, low → high |

The default `cpuLoad` runs red→yellow→green and `memoryUsage` runs
green→yellow→red. You can use any direction or palette — e.g. a monochrome
dark→light ramp for a single-hue look.
