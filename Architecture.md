# Architecture

<!-- TOC START -->
## Contents

- [Subsystems](#subsystems)
- [Threading model](#threading-model)
- [Design patterns](#design-patterns)
- [Key rules](#key-rules)
- [See also](#see-also)

<!-- TOC END -->

Workbench is a C++20 terminal UI built on [FTXUI](https://github.com/ArthurSonzogni/ftxui). It supervises a `llama-server` process, monitors system resources, discovers and loads GGUF models, and embeds a real terminal — all keyboard-driven.

For the full, line-level reference see [`docs/arch.md`](https://github.com/enisbukalo/Workbench/blob/main/docs/arch.md) in the repo. This page is the condensed tour.

## Subsystems

| Subsystem | Lives in | Does |
|---|---|---|
| **Config** | `config/` | `ConfigManager` loads/saves `~/.workbench/config.json` (JSON via nlohmann). The only thing that touches the config file. |
| **Core** | `core/` | `EventBus` (pub/sub), `ThemeManager` (lock-free theme swap), `AppDependencies` (DI), `I*` interfaces. |
| **System monitoring** | `system/` | `CpuMonitor`, `MemoryMonitor`, `GpuMonitor`, `SystemInfo` singletons; `SystemMonitorRunner` drives them on a background thread. |
| **Server process** | `system/` | `LlamaServerProcess` (pImpl) — the only thing that spawns/kills `llama-server`. |
| **HTTP** | `system/` | `HttpClient` over cpp-httplib → llama-server API. |
| **Model discovery** | `utility/`, `system/` | `ModelDiscovery` (.gguf scan), `ModelsIni` (preset file), `ModelInfoMonitor` (loaded-model metadata). |
| **Model state** | `core/`, `system/` | `ModelStateTracker` — single source of truth for per-model load/unload lifecycle and crash detection. Monitor feeds it poll truth; UI + control API drive intent and read snapshots. See [Server Management](Server-Management). |
| **PTY / terminal** | `system/`, `ui/panels/` | `PtyHandler` (forkpty / ConPTY) + libvterm in `terminalPanel`. |
| **UI** | `ui/panels/` | FTXUI panels (see [Panels](Panels)). |

## Threading model

| Thread | Owner | Job |
|---|---|---|
| Main | FTXUI `ScreenInteractive::Loop` | Input + render |
| Monitor poll | `SystemMonitorRunner` | Update CPU/GPU/RAM, post redraw |
| Model poll | `ModelInfoMonitor` | Poll loaded-model metadata + worker crash probe |
| Pipe reader (Linux only) | `LlamaServerProcess::Impl` | Read server stdout/stderr (Windows logs via `--log-file` only) |
| Terminal read | `terminalPanel` (one per terminal tab) | Drain PTY output into libvterm |
| Async load/start poll | `ModelsPanel` | Short-lived threads that poll server health / model-loaded state after LOAD or START, then update the button label |

Shared state is guarded by mutexes (monitors, EventBus, PTY, config) or `std::atomic` (stop flags, refresh rate).

## Design patterns

- **Meyers singletons** for config, monitors, event bus, theme manager, process, discovery.
- **Interface segregation** (`I*.h`) so panels accept GMock mocks; production classes implement the interface directly with zero indirection cost.
- **pImpl** for `LlamaServerProcess` and `HttpClient` to hide platform/library details.
- **Observer** via `EventBus` — string-keyed, decoupled pub/sub.
- **Dependency injection** via the `AppDependencies` struct, built in `app.cpp` and passed to panels.
- **Build-time platform split** — `CMakeLists.txt` drops every `*Linux.cpp`/`*Windows.cpp`, then re-adds only the current platform's files.

## Key rules

- `ConfigManager` is the only thing that touches the config file.
- `LlamaServerProcess` is the only thing that spawns/kills the server.
- `ModelStateTracker` is the single owner of per-model load/unload state — no component caches its own loaded-set; the UI and control API drive intent through it and read its snapshot.
- `HttpClient` is the only thing that touches cpp-httplib.
- Monitors hand out **snapshots** under lock — panels never reach into monitor internals.
- Panels depend on `I*` interfaces, not on singletons directly.

## See also

- [Building](Building)
- [Configuration](Configuration)
- [System Monitoring](System-Monitoring)
- [Server Management](Server-Management)
- [Panels](Panels)
