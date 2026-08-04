# Control API

Workbench exposes an optional **inbound HTTP control API** so external clients
can drive the running app — restart the supervised llama-server, list the
available model presets, load/unload a model, read the app configuration, and
read or edit model presets.

This is distinct from the **llama-server** HTTP API. The llama-server API
(documented under [Server Management](Server-Management)) is the inference
server Workbench *supervises*; the control API is Workbench's *own* listener,
configured by the `api` section of `config.json` (see [Configuration](Configuration)).

> The control API is **disabled by default**. Enable it from the Settings panel
> or by setting `api.apiEnabled` to `true` in `config.json`.

## Contents

- [Enabling the API](#enabling-the-api)
- [Configuration](#configuration)
- [Authentication](#authentication)
- [Endpoints](#endpoints)
  - [`POST /server/restart`](#post-serverrestart)
  - [`GET /models`](#get-models)
  - [`POST /models/load`](#post-modelsload)
  - [`POST /models/unload`](#post-modelsunload)
  - [`GET /config/app`](#get-configapp)
  - [`GET /config/models`](#get-configmodels)
  - [`GET /config/models/{name}`](#get-configmodelsname)
  - [`PUT /config/models/{name}`](#put-configmodelsname)
- [Testing with curl](#testing-with-curl)
- [See also](#see-also)

## Enabling the API

The listener is started and stopped **on the fly** — no app restart needed:

- **Settings panel** — toggle *Inbound API* on. The listener binds immediately;
  toggling off shuts it down. Changing host/port/auth restarts the listener so
  the new binding takes effect at once.
- **config.json** — set `api.apiEnabled: true`. The listener auto-starts at
  launch when enabled.

## Configuration

The `api` section of `config.json` controls the listener:

| Key | Default | Description |
| --- | --- | --- |
| `apiEnabled` | `false` | Whether the inbound control-API listener runs. |
| `apiHost` | `"0.0.0.0"` | Bind address. `0.0.0.0` = all interfaces; `127.0.0.1` = localhost only. |
| `apiPort` | `8090` | Listen port. Distinct from the llama-server port (`server.port`, default `8080`) to avoid a bind clash. |
| `apiRequireKey` | `false` | Require an API key on every request. |
| `apiKey` | `""` | Key clients must present when `apiRequireKey` is `true`. Redacted from API config responses. |

> **Security:** with `apiHost` `0.0.0.0` the control surface is reachable from
> the network. Enable `apiRequireKey` for any exposed deployment, or bind to
> `127.0.0.1` for local-only access.

## Authentication

Authentication is **optional**, gated by `apiRequireKey`:

- `apiRequireKey: false` — open. Every request is accepted.
- `apiRequireKey: true` — every request must carry the key as a bearer token:

  ```
  Authorization: Bearer <apiKey>
  ```

  Requests with a missing, malformed, or wrong key are rejected with **401**.

> The key comparison is a plain string match (not constant-time). The control
> API is intended for a trusted, local, or firewalled surface.

## Endpoints

All responses are JSON (`Content-Type: application/json`).

### `POST /server/restart`

Restarts the supervised llama-server: terminates the running process and
relaunches it with the current server settings (no model loaded). This mirrors
the **Restart** behavior in the Models panel, including the auto-reload
suppression that keeps the router from re-loading the last model on its own.

**Request:** no body required.

**Responses:**

| Status | Body | Meaning |
| --- | --- | --- |
| `200` | `{"status":"restarted","running":true}` | Server terminated and relaunched. |
| `500` | `{"status":"failed","running":false}` | Relaunch failed. |
| `401` | `{"error":"unauthorized"}` | Auth required and the key was missing/invalid. |

### `GET /models`

Lists the model **presets** defined in `models.ini` (the same presets the Models
panel offers). Use it to discover what can be loaded before calling
[`POST /models/load`](#post-modelsload). Each entry carries the preset name, the
model file path, and a useful subset of its load/inference parameters.

**Request:** no body required.

**Responses:**

| Status | Body | Meaning |
| --- | --- | --- |
| `200` | `{"models":[ ... ]}` | Array of preset objects (see below). |
| `401` | `{"error":"unauthorized"}` | Auth required and the key was missing/invalid. |

Each object in `models`:

```json
{
  "name": "orchestrator",
  "model": "D:/Models/.../nvidia_Orchestrator-8B-Q6_K_L.gguf",
  "load": {
    "ctxSize": 4096,
    "ngpuLayers": -1,
    "batchSize": 2048,
    "parallel": 4,
    "flashAttn": "on",
    "cacheTypeK": "f16",
    "cacheTypeV": "f16"
  },
  "inference": {
    "temperature": 0.8,
    "topK": 40,
    "topP": 0.95,
    "nPredict": -1
  }
}
```

> `name` is the `models.ini` section name — that exact string is what you pass
> as the `model` field to `POST /models/load`.

### `POST /models/load`

Loads a model by preset name (a hot-swap on the running router, mirroring the
Models panel **Load** button). The preset name is validated against the
`models.ini` section list; unknown names are rejected without touching the
server.

**Request:** JSON body with the preset name:

```json
{ "model": "orchestrator" }
```

**Responses:**

| Status | Body | Meaning |
| --- | --- | --- |
| `200` | `{"status":"loading","model":"<name>","loaded":<bool>}` | Load request accepted by llama-server. |
| `400` | `{"error":"unknown model preset: <name>"}` | Preset name not in `models.ini`. |
| `400` | `{"error":"request body must be JSON with a string \"model\" field"}` | Malformed/missing body. |
| `502` | `{"status":"failed","model":"<name>","loaded":<bool>}` | The hot-swap request to llama-server failed. |
| `401` | `{"error":"unauthorized"}` | Auth required and the key was missing/invalid. |

> The load is asynchronous on llama-server's side; `loaded` reflects the
> currently reported state at response time and may still be `false` while the
> router finishes loading. Poll the Model Info panel or `GET /models` clients to
> confirm.

### `POST /models/unload`

Unloads models (mirrors the Models panel **Unload** button). The handler
suppresses the router's auto-reload before issuing the unload so a model does
not immediately reload itself. Body-driven and symmetric with
[`/models/load`](#post-modelsload) — two modes:

- **Unload all** — send **no body** (or a body without a `model` key). Every
  currently-loaded model is unloaded.
- **Unload one** — send `{"model":"<preset name>"}`. Only that model is
  unloaded. The name is validated against `models.ini`, exactly like load.

**Request:**

```json
{ "model": "orchestrator" }   // optional — omit entirely to unload everything
```

**Responses:**

| Status | Body | Meaning |
| --- | --- | --- |
| `200` | `{"status":"unloaded","scope":"all","loaded":false}` | All loaded models unloaded (no-body mode). Also `200` when nothing was loaded. |
| `200` | `{"status":"unloaded","scope":"model","model":"<name>","loaded":false}` | Named model unloaded (single mode). |
| `400` | `{"error":"unknown model preset: <name>"}` | `model` name not in `models.ini`. |
| `400` | `{"error":"\"model\" field must be a non-empty string"}` | `model` present but empty or not a string. |
| `500` | `{"status":"failed","scope":"...","loaded":false}` | An unload request failed. |
| `401` | `{"error":"unauthorized"}` | Auth required and the key was missing/invalid. |

### `GET /config/app`

Returns a **read-only** snapshot of the application configuration — the
`server`, `api`, `ui`, `terminal`, and `discovery` sections plus
`terminalPresets`, exactly as stored in `config.json`.

> **Read-only by design.** App settings are *not* writable over the API: most
> only take effect when Workbench restarts, so a live write would be misleading.
> Edit them from the Settings panel or `config.json` instead. (Model presets,
> which apply on the next model load, *are* writable — see below.)

Secret fields are **redacted**: any non-empty `server.apiKey`,
`server.apiKeyFile`, `server.sslKeyFile`, or `api.apiKey` is replaced with
`"***REDACTED***"`. Empty secrets stay empty, so you can tell "set but hidden"
apart from "unset".

**Request:** no body required.

**Responses:**

| Status | Body | Meaning |
| --- | --- | --- |
| `200` | `{"server":{...},"api":{...},"ui":{...},"terminal":{...},"discovery":{...},"terminalPresets":[...]}` | Config snapshot with secrets redacted. |
| `401` | `{"error":"unauthorized"}` | Auth required and the key was missing/invalid. |

### `GET /config/models`

Returns the **full** `ModelPreset` for every section in `models.ini`. This is
the detailed sibling of [`GET /models`](#get-models): where `/models` returns a
curated subset for discovery, `/config/models` returns every load and inference
field, suitable for round-tripping into [`PUT /config/models/{name}`](#put-configmodelsname).

Each preset's `load.hfToken` is redacted when non-empty.

**Request:** no body required.

**Responses:**

| Status | Body | Meaning |
| --- | --- | --- |
| `200` | `{"models":[ {full preset}, ... ]}` | Array of full preset objects. |
| `401` | `{"error":"unauthorized"}` | Auth required and the key was missing/invalid. |

Each object is a complete `ModelPreset`: `name`, `model`, and the full `load`
and `inference` objects (see [Configuration](Configuration) for every field).

### `GET /config/models/{name}`

Returns the **full** `ModelPreset` for a single section, named in the path.
`load.hfToken` is redacted when non-empty.

**Request:** no body required. `{name}` is the `models.ini` section name.

**Responses:**

| Status | Body | Meaning |
| --- | --- | --- |
| `200` | `{full preset}` | The named preset. |
| `404` | `{"error":"unknown model preset: <name>"}` | No such section in `models.ini`. |
| `401` | `{"error":"unauthorized"}` | Auth required and the key was missing/invalid. |

### `PUT /config/models/{name}`

Creates or overwrites a model preset (an **upsert**) and persists it to
`models.ini`. The body is a full `ModelPreset` JSON object — the same shape
returned by [`GET /config/models/{name}`](#get-configmodelsname), so the natural
workflow is GET → edit → PUT.

The section name is taken from the **path**, not the body: a `name` field in the
body is ignored, so a write cannot rename or escape the targeted section. The
preset is validated (numeric fields clamped to valid ranges) before saving.

> Changes apply the **next time the model is loaded** — they do not retune an
> already-loaded model.

**Request:** JSON body = a full `ModelPreset`:

```json
{
  "name": "ignored — the path wins",
  "model": "D:/Models/.../model.gguf",
  "load":   { "ctxSize": 8192, "ngpuLayers": -1, "flashAttn": "on" },
  "inference": { "temperature": 0.7, "topK": 40, "topP": 0.95 }
}
```

**Responses:**

| Status | Body | Meaning |
| --- | --- | --- |
| `200` | `{"status":"saved","model":"<name>"}` | Preset written to `models.ini`. |
| `400` | `{"error":"request body must be a JSON object"}` | Body was missing or not a JSON object. |
| `400` | `{"error":"malformed preset: ..."}` | Body could not be parsed into a preset. |
| `500` | `{"status":"failed","model":"<name>"}` | The save to `models.ini` failed. |
| `401` | `{"error":"unauthorized"}` | Auth required and the key was missing/invalid. |

## Testing with curl

Assuming the default port `8090` on localhost.

**Auth disabled (`apiRequireKey: false`):**

```bash
curl -i -X POST http://localhost:8090/server/restart
```

Expected: `HTTP/1.1 200 OK` with body `{"status":"restarted","running":true}`.
Watch the **Server Log** panel — the llama-server process cycles.

**Auth enabled (`apiRequireKey: true`, `apiKey: "secret"`):**

```bash
# Missing key -> 401
curl -i -X POST http://localhost:8090/server/restart

# Correct key -> 200
curl -i -X POST http://localhost:8090/server/restart \
  -H "Authorization: Bearer secret"
```

**List, load, and unload models:**

```bash
# Discover the available presets
curl -s http://localhost:8090/models | jq

# Load a preset by name
curl -i -X POST http://localhost:8090/models/load \
  -H "Content-Type: application/json" \
  -d '{"model":"orchestrator"}'

# Unknown preset -> 400
curl -i -X POST http://localhost:8090/models/load \
  -H "Content-Type: application/json" \
  -d '{"model":"does-not-exist"}'

# Unload ALL loaded models (no body)
curl -i -X POST http://localhost:8090/models/unload

# Unload a single model by preset name
curl -i -X POST http://localhost:8090/models/unload \
  -H "Content-Type: application/json" \
  -d '{"model":"orchestrator"}'
```

**Read config and edit a preset:**

```bash
# Read the app configuration (secrets redacted)
curl -s http://localhost:8090/config/app | jq

# Full detail for every preset
curl -s http://localhost:8090/config/models | jq

# One preset (404 if the name is unknown)
curl -s http://localhost:8090/config/models/orchestrator | jq

# Edit a preset: GET it, change a field, PUT it back
curl -s http://localhost:8090/config/models/orchestrator \
  | jq '.load.ctxSize = 8192' \
  | curl -i -X PUT http://localhost:8090/config/models/orchestrator \
      -H "Content-Type: application/json" -d @-
```

With auth enabled, add `-H "Authorization: Bearer secret"` to each call.

**Confirm the listener is off** — with the API toggled off, the connection is
refused:

```bash
curl -i -X POST http://localhost:8090/server/restart
# curl: (7) Failed to connect to localhost port 8090: Connection refused
```

> On Windows PowerShell, `curl` is an alias for `Invoke-WebRequest`. Use
> `curl.exe` to get the real curl, or `Invoke-RestMethod`:
> ```powershell
> Invoke-RestMethod -Method Post -Uri http://localhost:8090/server/restart `
>   -Headers @{ Authorization = "Bearer secret" }
> ```

## See also

- [Configuration](Configuration) — full `config.json` reference, including the `api` section.
- [Server Management](Server-Management) — the supervised llama-server and its own HTTP API.
