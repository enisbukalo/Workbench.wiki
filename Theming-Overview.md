# Theming Overview

<!-- TOC START -->
## Contents

- [Where themes live](#where-themes-live)
- [`default.json` is managed by the app](#defaultjson-is-managed-by-the-app)
- [How themes load](#how-themes-load)
- [Selecting a theme](#selecting-a-theme)
- [Theme identity: file name vs. `name` field](#theme-identity-file-name-vs-name-field)
- [Colors don't truly fail](#colors-dont-truly-fail)

<!-- TOC END -->

Workbench colors every panel from a JSON **theme**. Themes are plain files you
can add, edit, and switch between at runtime — no rebuild required.

## Where themes live

Theme files live in a `themes/` folder next to your Workbench config:

| OS | Path |
|----|------|
| Windows | `%USERPROFILE%\.workbench\themes\` |
| Linux / macOS | `$HOME/.workbench/themes/` |

Any file with a `.json` extension in that folder is treated as a theme.

## `default.json` is managed by the app

On **every startup** Workbench re-writes `default.json` from its built-in
palette. This guarantees a canonical "Default" theme always exists and is
always current.

> ⚠️ **Do not edit `default.json`** — your changes are overwritten on the next
> launch. To customize, copy it to a new filename (see
> [Creating a Theme](Creating-a-Theme)).

## How themes load

1. The app seeds `default.json`.
2. It scans the `themes/` folder for `*.json` files (alphabetical order).
3. Each file is parsed and validated. A file that fails to parse (invalid JSON)
   is **skipped with a warning** in the log; the rest still load.
4. The theme named in your config (`config.json` → `ui.theme`) is activated. If
   it is missing, the app falls back to the first available theme.

## Selecting a theme

Open the **App Settings** tab. The theme picker lists every loaded theme.
**Default** is always the leftmost option; all other themes follow in
alphabetical order.

Switching is **live** — every panel recolors immediately, and your choice is
saved to `config.json`. The built-in themes are **Default**, **Aquatic**, and
**Matrix**.

## Theme identity: file name vs. `name` field

- The **`name` field inside the JSON** is what appears in the picker and is
  stored in `config.json`. It is *not* the file name.
- The **file name** only needs to be unique and end in `.json`.
- If two themes declare the same `name`, the later-loaded one overrides the
  earlier (logged as "overridden").

## Colors don't truly fail

Validation never rejects a theme for bad colors. Any **missing or empty** color
falls back to the Default value for that token, and any **unparseable hex**
string resolves to the terminal's default color (with a log warning). The only
way a theme is dropped entirely is malformed JSON that won't parse.

See [Creating a Theme](Creating-a-Theme) and the
[Color Token Reference](Color-Token-Reference).
