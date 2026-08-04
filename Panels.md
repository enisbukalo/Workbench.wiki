# Panels

<!-- TOC START -->
## Contents

- [Persistent top region](#persistent-top-region)
- [Tabs](#tabs)
- [Model Settings](#model-settings)
- [App Settings](#app-settings)
- [How panels get their data](#how-panels-get-their-data)
- [Testing](#testing)
- [See also](#see-also)

<!-- TOC END -->

The UI is a tabbed FTXUI layout. A persistent top region shows **System Resources** and
**Model Info**; the body switches between tabs. Panels are kept thin: they read snapshots
from the monitors/config through `I*` interfaces (injected via `AppDependencies`) and
render — they never own long-lived state or reach into singletons directly.

## Persistent top region

| Panel | Purpose |
|---|---|
| **System Resources** (`systemResourcesPanel`) | Live RAM and per-GPU VRAM totals/usage plus a CPU/GPU **Load** gauge column, each gauge showing its temperature (color-graded, °C/°F per `ui.temperatureUnit`) beneath it. Pulls snapshots from the monitors each frame. |
| **Model Info** (`modelInfoPanel`) | One stats column per loaded model — name, live throughput (**Generated** and **Processing** tokens/sec), and per-model status (Idle / Processing). With multiple models loaded the panel grows horizontally, one column per model, separated by a rule. Sourced from `ModelInfoMonitor`, which tracks per-model stats in a map. |

## Tabs

| Tab | Backed by | Purpose |
|---|---|---|
| **App Settings** | `settingsPanel` | Server, UI, and terminal settings + terminal presets. Edits auto-save; saving server fields reloads server settings. |
| **Model Settings** | `modelsPanel` | Load Settings (GPU layers, context, batch, cache types, split, draft model, …) and Inference Settings (temperature, top-p/k, penalties, seed), plus per-model **Presets** (save / rename / delete) and per-preset **Load / Unload**. Each preset loads independently, so several presets — including two of the same GGUF under different settings — can be loaded and monitored at once. |
| **Server Log** | `serverLogPanel` | Streamed `llama-server` stdout/stderr. |
| **Terminal** | `terminalPanel` | A real PTY-backed shell rendered through libvterm (ANSI colors, resize, key passthrough). `Ctrl+T` escapes the terminal tab to switch tabs again. |
| **Preset tabs** (e.g. **Opencode**, **GitUI**) | `terminalPanel` + presets | Each saved terminal preset becomes its own tab running that command. Managed from App Settings → Terminal Presets. |

The footer is the **Status Bar** (`statusBarPanel`): server status indicator on the left,
context key hints on the right.

## Model Settings

The Model Settings tab is where you load, tune, and save model configurations.

- **Load Settings** map to `llama-server` load flags; **Inference Settings** map to sampling flags. Beyond the basics these now include RoPE/YaRN scaling, MoE-on-CPU offload, control vectors, and advanced sampler controls (grammar / JSON-schema files, sampler sequence).
- **Presets** are stored per model in `models.ini`. Save the current parameters under a name, rename, or delete.
- **Load / Unload** drives the selected preset over the server HTTP API (see [Server Management](Server-Management)). The button reflects the highlighted preset: **UNLOAD** when that preset is loaded, **LOAD** otherwise. Presets load independently, so loading a second preset never unloads the first.

> Each settings section scrolls independently when the terminal is too short to
> show every row — a scrollbar appears on the right edge and Tab into an
> off-screen control scrolls it into view.

> Full key reference for every Load and Inference field, plus the `models.ini`
> format, is in **[Configuration](Configuration#modelsini)**.

## App Settings

- **Server Settings** — executable path, host/port, API key, timeout, HTTP threads, UI, batching, caching, router model limits, pooling, and reasoning controls.
- **UI Settings** — theme, default tab, system-panel visibility, refresh rate, log retention.
- **Terminal Settings + Presets** — default shell/cols/rows and the named presets that appear as their own tabs. The **+ Add Preset** button opens an **Add Terminal Preset** popup:

  Enter a name and command — `cols`/`rows` default to 80/24. Validation catches empty
  fields and duplicate names inline. After saving, restart Workbench for the new preset
  tab to spawn. Click **[Remove]** on any row to delete it immediately.

Each section (Server / UI / Terminal) scrolls on its own when the terminal is
too short, so every control stays reachable — Tab into an off-screen field to
scroll it into view.

Edits auto-save; saving server fields triggers a server settings reload.

## How panels get their data

```
AppDependencies (built in app.cpp)
   │  holds references to I* interfaces
   ▼
Panel constructor  ──►  reads ConfigManager / monitors / process through interfaces
   │
   ▼
Render()  ──►  pulls a fresh snapshot each frame (monitors update on their own thread)
```

Redraws are driven by `SystemMonitorRunner`, which calls
`ScreenInteractive::PostEvent(Event::Custom)` after each monitor update so the panels
repaint with current data.

## Testing

Most panels have unit tests under `tests/ui/panels/` using GMock implementations of the
`I*` interfaces. Panels that need a live PTY or screen (`terminalPanel`, `serverLogPanel`)
are excluded from the unit-test build.

## See also

- [Architecture](Architecture)
- [System Monitoring](System-Monitoring)
- [Theming Overview](Theming-Overview)
