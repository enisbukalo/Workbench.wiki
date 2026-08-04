# Creating a Theme

<!-- TOC START -->
## Contents

- [1. Make a new file](#1-make-a-new-file)
- [2. Start from a copy](#2-start-from-a-copy)
- [3. File structure](#3-file-structure)
- [4. What's required](#4-whats-required)
- [5. Color format](#5-color-format)
- [6. Gradients](#6-gradients)
- [7. Load it](#7-load-it)

<!-- TOC END -->

This guide walks through authoring a new theme from scratch.

## 1. Make a new file

Create a `.json` file in your themes folder:

| OS | Path |
|----|------|
| Windows | `%USERPROFILE%\.workbench\themes\` |
| Linux / macOS | `$HOME/.workbench/themes/` |

**Naming convention:**

- Use a lowercase, descriptive file name: `ocean.json`, `solarized-dark.json`.
- The file name must end in `.json`. It only needs to be unique on disk — it is
  **not** what shows in the picker.
- **Never name it `default.json`** — that file is regenerated on every startup
  and your edits will be lost.

The display name comes from the `"name"` field inside the file, not the file
name.

## 2. Start from a copy

Easiest path: copy `default.json` to your new file, then change `"name"` and the
colors. The Default palette is a complete, valid baseline.

## 3. File structure

A theme has four top-level keys: `name`, `description`, `colors`, `gradients`.

```json
{
  "name": "Ocean",
  "description": "Deep blues and teals.",
  "colors": {
    "success": "#00E5A0",
    "warning": "#FFD75F",
    "error": "#FF5F87",
    "info": "#5FD7FF",
    "label": "#87E5FF",
    "title": "#005FAF",
    "text": "#A8D8E0",
    "mutedText": "#4F8F9F",
    "separator": "#0087AF",
    "toggleOn": "#00E5FF",
    "toggleOff": "#005F87",
    "focusAccent": "#FFFFFF",
    "gaugeBg": "#001F2A",
    "tableHeaderBg": "#00333F",
    "tableHeaderText": "#5FE5FF",
    "tableAltEven": "#5FE5D7",
    "tableAltOdd": "#5F87FF",
    "capturingBorder": "#00E5FF",
    "activeTabBg": "#005F7F",
    "selectionBg": "#003F55",
    "subtleLabel": "#9FC7CF",
    "deleteAction": "#FF5F87"
  },
  "gradients": {
    "cpuLoad": [
      {"offset": 0.0, "color": "#00005F"},
      {"offset": 0.5, "color": "#0087D7"},
      {"offset": 1.0, "color": "#87E5FF"}
    ],
    "memoryUsage": [
      {"offset": 0.0, "color": "#00005F"},
      {"offset": 0.5, "color": "#0087D7"},
      {"offset": 1.0, "color": "#87E5FF"}
    ]
  }
}
```

## 4. What's required

The JSON must **parse** — that's the only hard requirement. Everything else has
a fallback:

| Field | Required? | If missing/empty |
|-------|-----------|------------------|
| valid JSON syntax | **Yes** | theme is skipped entirely (logged warning) |
| `name` | Recommended | defaults to `"Unnamed"` |
| `description` | No | empty string |
| any `colors.*` token | No | falls back to the **Default** value for that token |
| `colors.text` | No | empty → terminal's default foreground |
| `gradients.cpuLoad` / `memoryUsage` | No | falls back to Default gradient |

Practically: provide all the color tokens so your theme looks intentional rather
than a patchwork of your colors + Default fallbacks.

## 5. Color format

Colors are hex strings:

- `#RRGGBB` — full form, e.g. `#1E90FF`.
- `#RGB` — shorthand, expanded by doubling each digit (`#F0A` → `#FF00AA`).
- The leading `#` is optional but recommended.
- `""` (empty string) → the terminal's default color.
- Any string that isn't 3 or 6 hex digits resolves to the terminal default and
  logs a warning.

Colors are rendered as **24-bit true color** (`Color::RGB`), so any valid
0–255 RGB triplet works. Terminals without true-color support will approximate
to the nearest palette color.

> 💡 **Designing for a black background?** Avoid very dark shades for text and
> `mutedText` — they blend into the background and become unreadable. Keep those
> tokens mid-to-light brightness.

## 6. Gradients

Each gradient is an **array of stops**, each stop an `{offset, color}` pair:

- `offset` is `0.0`–`1.0` (clamped if out of range); stops are auto-sorted by
  offset.
- `color` is a hex string (same rules as above).
- A gradient needs **at least 2 stops**; fewer and it's replaced by the Default
  gradient.
- `cpuLoad` colors the CPU load bar (low → high), `memoryUsage` colors the
  memory bars (low → high).

## 7. Load it

Save the file, then **restart Workbench** (themes are read once at startup).
Open **App Settings**, pick your theme from the list — it applies live and is
remembered.

If it doesn't appear, check the log
(`%USERPROFILE%\.workbench\logs\` / `$HOME/.workbench/logs/`) for a parse
warning.

See the [Color Token Reference](Color-Token-Reference) for what each token paints.
