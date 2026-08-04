# Workbench Wiki

Workbench is a terminal UI (TUI) for managing a local llama.cpp server — system
resource monitoring, model loading, an embedded terminal, and JSON configuration,
all keyboard-driven.

## Architecture & Reference

- **[Architecture](Architecture)** — subsystems, threading model, and design patterns
- **[Panels](Panels)** — what each UI panel does
- **[System Monitoring](System-Monitoring)** — CPU / GPU / RAM monitors and the polling thread
- **[Server Management](Server-Management)** — the llama-server process lifecycle and HTTP API

## Guides

- **[Building](Building)** — native and Docker builds, build.sh flags, tests, and API docs
- **[Configuration](Configuration)** — `~/.workbench/` layout, `config.json`, and `models.ini`
- **[Contributing](Contributing)** — build/test, code style, and doc conventions

## Theming

Workbench ships a global theming system. Colors for every panel are driven by JSON
theme files loaded at startup from a folder next to your config.

- **[Theming Overview](Theming-Overview)** — how themes are stored, loaded, and selected
- **[Creating a Theme](Creating-a-Theme)** — step-by-step guide to authoring a new theme
- **[Color Token Reference](Color-Token-Reference)** — every color/gradient token and what it paints
