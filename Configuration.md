# Configuration

<!-- TOC START -->
## Contents

- [Directory layout](#directory-layout)
- [config.json](#configjson)
  - [How it is loaded](#how-it-is-loaded)
  - [How it is saved](#how-it-is-saved)
  - [Top-level sections](#top-level-sections)
  - [`server` — llama-server settings](#server--llama-server-settings)
    - [Network](#network)
    - [SSL / TLS](#ssl--tls)
    - [Static serving](#static-serving)
    - [Behavior](#behavior)
    - [Endpoints](#endpoints)
  - [`ui` — interface settings](#ui--interface-settings)
  - [`terminal` — embedded terminal](#terminal--embedded-terminal)
  - [`discovery` — model file discovery](#discovery--model-file-discovery)
  - [`terminalPresets` — saved terminal tabs](#terminalpresets--saved-terminal-tabs)
  - [Example config.json](#example-configjson)
- [models.ini](#modelsini)
  - [File format](#file-format)
  - [Key naming](#key-naming)
  - [Load keys](#load-keys)
  - [Inference keys](#inference-keys)
  - [The Model Settings panel](#the-model-settings-panel)
- [statusbar.json](#statusbarjson)
- [themes/](#themes)
- [logs/](#logs)
- [Editing tips](#editing-tips)
- [See also](#see-also)

<!-- TOC END -->

Workbench stores all of its state in a per-user config directory, created
automatically on first run. Nothing is stored system-wide or in the install
location — everything lives under your home directory.

| OS | Config directory | Resolved from |
|----|------------------|---------------|
| Linux / macOS | `$HOME/.workbench/` | `HOME` env var |
| Windows | `%USERPROFILE%\.workbench\` | `USERPROFILE` env var |

If the environment variable is missing, Workbench falls back to a relative
`.workbench` directory in the current working directory.

## Directory layout

```
~/.workbench/
├── config.json      # Main app settings (the UserConfig aggregate)
├── models.ini       # llama-server model / preset definitions
├── statusbar.json   # Bottom status-bar hints + per-tab keymap labels
├── logs/            # Application + llama-server log files
└── themes/          # JSON theme files (one per theme)
```

Each file is independent and loaded by a different subsystem. They are described
separately below.

---

## config.json

The primary settings file. It is a single JSON object that deserializes into the
`Config::UserConfig` struct. It is written **pretty-printed with 4-space
indentation**, so it is safe to hand-edit.

### How it is loaded

`ConfigManager` (a singleton) handles all reads and writes:

1. On startup it creates `~/.workbench/` if missing.
2. It tries to parse `config.json`.
3. If the file is **missing**, it writes a fresh file populated with defaults.
4. If the file is **corrupt / invalid JSON**, it logs a warning and falls back
   to in-memory defaults rather than crashing.

Every field uses `value(key, default)` deserialization — any key you omit simply
keeps its default, and unknown keys are ignored. This means partial config files
are valid, and old keys left over from earlier versions do no harm.

> **Validation on load.** After parsing, every section runs a `validate()` pass
> that clamps numeric fields into safe ranges (e.g. `port` to 1–65535,
> `refreshRateMs` to 20–5000). Out-of-range values in the file are silently
> corrected in memory — and rewritten the next time config is saved.

### How it is saved

Changing a setting in the UI mutates the in-memory `UserConfig`; it is persisted
to disk only when `save()` is called. Saving:

- Re-creates the config directory if needed.
- Serializes the whole object and writes it with `dump(4)`.
- Publishes a `config.saved` event on the internal event bus, so live components
  (e.g. the monitor refresh rate) pick up changes **without a restart**.

To reset everything to defaults, the app calls `createDefaultConfig()`, which
overwrites the in-memory config with defaults and saves.

### Top-level sections

`config.json` contains exactly these five keys:

| Key | Struct | Purpose |
|-----|--------|---------|
| `server` | `ServerSettings` | llama-server launch flags (network, SSL, behavior, endpoints) |
| `ui` | `UISettings` | TUI appearance and behavior |
| `terminal` | `TerminalSettings` | Default embedded-terminal config |
| `discovery` | `DiscoverySettings` | Where to scan for `.gguf` model files |
| `terminalPresets` | `TerminalPreset[]` | Saved named terminal tabs |

> **Note:** Model **load** and **inference** (sampling) parameters are *not*
> stored here. They live per-model in [`models.ini`](#modelsini). Likewise the
> status bar (`statusbar.json`) and theme definitions (`themes/`) are separate
> files. Only the *name* of the active theme is stored in config.json
> (`ui.theme`).

---

### `server` — llama-server settings

Each field maps to one or more `llama-server` CLI flags.

#### Network

| Field | Default | CLI flag | Meaning |
|-------|---------|----------|---------|
| `executablePath` | `""` | — | Full path to the `llama-server` binary. Must be set before launch. |
| `host` | `127.0.0.1` | `--host` | Bind address. Use `0.0.0.0` to listen on all interfaces (e.g. to reach the server from other machines on your LAN). |
| `port` | `8080` | `--port` | Listen port (1–65535). |
| `apiKey` | `""` | `--api-key` | Bearer token clients must send. Empty = no auth. |
| `apiKeyFile` | `""` | `--api-key-file` | Read the API key from a file instead. |
| `timeout` | `600` | `--timeout` | Request timeout in seconds (1–86400). |
| `threadsHttp` | `-1` | `--threads-http` | HTTP worker threads. `-1` = auto. |
| `reusePort` | `false` | `--reuse-port` | Set `SO_REUSEADDR` before binding. |

> **`host` is the *bind* address, not the *connect* address.** `0.0.0.0` means "listen
> on every interface" — it is valid for binding but is not a connectable target. Workbench's
> own health/status checks and API calls automatically dial `127.0.0.1` when `host` is
> `0.0.0.0` (or empty), so the server still shows **online** in the UI while remaining
> reachable from other machines. You do **not** need to change `host` back to `127.0.0.1`
> for the app to see the server.

#### SSL / TLS

| Field | Default | CLI flag | Meaning |
|-------|---------|----------|---------|
| `sslKeyFile` | `""` | `--ssl-key-file` | PEM private key. |
| `sslCertFile` | `""` | `--ssl-cert-file` | PEM certificate. |

> If `sslCertFile` is set but `sslKeyFile` is empty, validation derives
> `sslKeyFile = sslCertFile + ".key"` to avoid a silent SSL misconfiguration.

#### Static serving

| Field | Default | CLI flag | Meaning |
|-------|---------|----------|---------|
| `path` | `""` | `--path` | Root directory for static files. Empty disables. |
| `apiPrefix` | `""` | `--api-prefix` | URL prefix for API endpoints (reverse proxy). |
| `mediaPath` | `""` | `--media-path` | Directory of media files for multimodal requests. |

#### Behavior

| Field | Default | CLI flag | Meaning |
|-------|---------|----------|---------|
| `alias` | `""` | `--alias` | Human-readable server name. |
| `ui` | `true` | `--ui` / `--no-ui` | Built-in web chat UI. |
| `uiConfig` | `""` | `--ui-config` | Inline JSON UI config. |
| `uiConfigFile` | `""` | `--ui-config-file` | UI config from file. |
| `uiMcpProxy` | `false` | `--ui-mcp-proxy` / `--no-ui-mcp-proxy` | Enable MCP proxy in the UI. |
| `modelsMax` | `4` | `--models-max` | Max models the router keeps loaded at once (1–64). |
| `modelsAutoload` | `false` | `--models-autoload` / `--no-models-autoload` | Auto-load a model at startup. Default off to avoid reviving a crashed model (#85). |
| `checkpointMinStep` | `8192` | `--checkpoint-min-step` | Minimum token spacing between state checkpoints. (Renamed from `--checkpoint-every-n-tokens` in llama.cpp b9842.) |
| `cacheIdleSlots` | `true` | `--cache-idle-slots` / `--no-cache-idle-slots` | Keep idle slots' KV state instead of freeing it. |
| `pooling` | `""` | `--pooling` | Embedding pooling: `none`/`mean`/`cls`/`last`/`rank`. Empty omits. |
| `embdNormalize` | `-1` | `--embd-normalize` | Embedding normalization order. `-1` omits (server default). |
| `reasoning` | `"auto"` | `--reasoning` | Reasoning-content mode: `on`/`off`/`auto`. |
| `reasoningBudget` | `-1` | `--reasoning-budget` | Token budget for reasoning. `-1` omits. |
| `tools` | `""` | `--tools` | Enable tool/function calling (`all` or comma list). |
| `embedding` | `false` | `--embedding` | Serve embedding endpoints instead of chat. |
| `reranking` | `false` | `--rerank` | Serve reranking endpoints. |
| `contBatching` | `true` | `--cont-batching` | Interleave requests for throughput. |
| `cachePrompt` | `true` | `--cache-prompt` | Cache processed prompts. |
| `cacheReuse` | `0` | `--cache-reuse` | Number of cached prompts to reuse (0–4096). |
| `contextShift` | `false` | `--context-shift` | Shift context for very long chats. |
| `warmup` | `true` | `--warmup` | Dummy inference on startup to avoid cold start. |
| `jinja` | `true` | `--jinja` | Enable Jinja chat templates. |
| `prefillAssistant` | `true` | `--prefill-assistant` | Prefill the assistant turn for streaming. |
| `slotPromptSimilarity` | `0.1` | `-sps` | Slot-reuse similarity threshold (0.0–1.0). |
| `sleepIdleSeconds` | `-1` | `--sleep-idle-seconds` | Idle seconds before low-power mode. `-1` = disabled. |

#### Endpoints

| Field | Default | CLI flag | Meaning |
|-------|---------|----------|---------|
| `metrics` | `true` (forced) | `--metrics` | Prometheus `/metrics`. Always on — not read from the file. |
| `verboseApiLogs` | `false` | — | Echo `/models`, `/metrics`, `/slots` responses in the log panel. |
| `props` | `false` | `--props` | Expose `/props`. |
| `slots` | `true` | `--slots` | Expose slot-management endpoints. |
| `slotSavePath` | `""` | `--slot-save-path` | Directory to persist slot state. |

---

### `ui` — interface settings

| Field | Default | Range | Meaning |
|-------|---------|-------|---------|
| `theme` | `default` | theme name | Active theme. Names come from `themes/*.json` (built-ins: `Default`, `Aquatic`, `Matrix`). |
| `defaultTab` | `0` | 0–10 | Tab shown on startup. |
| `showSystemPanel` | `true` | — | Show the CPU/GPU/RAM monitor panel. |
| `refreshRateMs` | `250` | 20–5000 | Monitor refresh interval, ms. Lower = smoother, more CPU. |
| `logRetentionDays` | `7` | 0–365 | Delete logs older than this on startup. `0` disables cleanup. |
| `temperatureUnit` | `celsius` | `celsius` / `fahrenheit` | Unit for the CPU/GPU temperatures shown under the System Resources load gauges. Invalid values reset to `celsius`. |

---

### `terminal` — embedded terminal

The default configuration for the built-in terminal emulator.

| Field | Default | Range | Meaning |
|-------|---------|-------|---------|
| `name` | `""` → `Unnamed` | — | Identifier for this terminal config. |
| `defaultShell` | `""` | — | Shell to launch. Empty = system default (cmd/PowerShell on Windows, `$SHELL`/bash on Unix). |
| `initialCommand` | `""` | — | Command run after the shell starts. |
| `workingDirectory` | `""` | — | Start directory. Empty/invalid = app CWD. |
| `defaultCols` | `80` | 16–4096 | Initial column count. |
| `defaultRows` | `24` | 8–4096 | Initial row count. |

---

### `discovery` — model file discovery

Controls the recursive scan for `.gguf` files that populates the model dropdown.
This is **separate** from `models.ini` — discovery finds files on disk; `models.ini`
defines named presets.

| Field | Default | Meaning |
|-------|---------|---------|
| `modelSearchPath` | `""` | Directory scanned recursively for `.gguf` files. Supports `~` expansion. Also passed as `--models-dir` for llama-server router mode. |
| `fileFilter` | `["mmproj*"]` | Glob patterns (case-insensitive) excluding matching filenames. `*` is the only wildcard. Empty list = no filtering. |

> Scanning is recursive and results are cached for 5 minutes. A non-existent
> `modelSearchPath` is logged as a **warning** (so a typo is visible) rather than
> silently yielding an empty list.

---

### `terminalPresets` — saved terminal tabs

An array of named terminal configurations. Each appears as its own top-level tab
in the app. Managed via the **Terminal Presets** section in App Settings (see
[Panels](Panels#app-settings)); names must be unique.

| Field | Default | Range | Meaning |
|-------|---------|-------|---------|
| `name` | `""` → `Unnamed` | — | Tab display name (unique). |
| `initialCommand` | `""` | — | Command run when the tab opens (e.g. `gitui`, `opencode`). |
| `cols` | `80` | 16–4096 | Terminal width. |
| `rows` | `24` | 8–4096 | Terminal height. |

Example:

```json
"terminalPresets": [
  { "name": "GitUI",    "initialCommand": "gitui",    "cols": 120, "rows": 40 },
  { "name": "Opencode", "initialCommand": "opencode",  "cols": 80,  "rows": 24 }
]
```

The popup has two fields — **Name** and **Command**. Enter both and hit **Save** to
register the preset. `cols`/`rows` default to 80/24 (editable here or by hand-editing
`config.json`). The path is validated first — empty name shows "Name required", empty
command shows "Command required", duplicate name shows "Name in use" inline, and the
popup stays open. On success the popup closes and a status hint reminds you to restart
Workbench for the new tab to spawn. **Cancel** (or **Esc**) closes without writing.

> **Removing presets.** Click **[Remove]** on any row. The preset is deleted immediately;
> a running tab from that preset keeps working until you close it or restart the app.

---

### Example config.json

```json
{
  "server": {
    "executablePath": "/usr/local/bin/llama-server",
    "host": "127.0.0.1",
    "port": 8080,
    "contBatching": true,
    "jinja": true,
    "slots": true,
    "ui": true
  },
  "ui": {
    "theme": "Aquatic",
    "defaultTab": 0,
    "showSystemPanel": true,
    "refreshRateMs": 250,
    "logRetentionDays": 7,
    "temperatureUnit": "celsius"
  },
  "terminal": {
    "defaultShell": "",
    "defaultCols": 80,
    "defaultRows": 24
  },
  "discovery": {
    "modelSearchPath": "~/models",
    "fileFilter": ["mmproj*"]
  },
  "terminalPresets": []
}
```

---

## models.ini

Everything about loading a model lives in `models.ini` and is edited through the
**Model Settings** tab. Unlike `config.json`, model **load** and **inference**
(sampling) parameters are stored *per model* here, so the settings travel with
the model and you can keep several tunings of the same GGUF side by side as
**presets**.

### File format

Standard INI. One `[*]` section for global defaults, then one section per model.

```ini
version = 1

[*]
; global defaults applied to every model
c = 4096

[orchestrator]
model = D:/Models/bartowski/nvidia_Orchestrator-8B-GGUF/nvidia_Orchestrator-8B-Q6_K_L.gguf
; Load settings
ctx-size = 8192
n-gpu-layers = all
flash-attn = on
; Inference settings
temp = 0.7
top-p = 0.95
```

Rules:

- **`[*]`** holds global defaults. Every other section is a model (or a preset of
  one).
- A section is identified by its **section name**, which is what Workbench sends
  to `POST /models/load` to load the model.
- The **`model`** key is the absolute path to the `.gguf` file.
- **Presets:** two or more sections that point at the **same `model` path** are
  treated as different presets of one model. The Model Settings panel groups them
  under that model.
- **Comments** start with `;` or `#`. Blank lines are ignored. The panel inserts
  `; Load settings` / `; Inference settings` markers, preserved on edit.
- **Atomic writes:** the panel rewrites the file via a temp file + rename, so a
  crash mid-save can't corrupt it. A default file is created on first run.

### Key naming

Keys use **kebab-case** matching the `llama-server` CLI flag (e.g.
`n-gpu-layers`, `ctx-size`, `top-p`). When **reading**, Workbench also accepts:

- **Underscore** variants (`ctx_size`, `top_p`).
- **Short aliases** for a few keys (`ngl`, `ctx`, `batch`, `ubatch`).
- An optional **`inf.` prefix** on inference keys (`inf.temp`).

When the panel **writes**, it always emits the canonical kebab-case form below.
Hand-edited variants are read fine but normalized on the next save. Any key that
isn't a recognized inference key is treated as a **load** key; unknown keys are
kept in the file but ignored.

### Load keys

Defaults shown are the in-app defaults applied when the key is absent.

**Model source**

| Key | Default | Meaning |
|-----|---------|---------|
| `model` | — | Absolute path to the `.gguf` file. Required. |

**GPU**

| Key (aliases) | Default | Meaning |
|---------------|---------|---------|
| `n-gpu-layers` (`ngl`) | `all` | Layers to offload to GPU. `all`/`-1` = auto-offload all, `0` = CPU only, `1`–`99` = exactly N. |
| `split-mode` (`split_mode`) | `layer` | Multi-GPU split: `none`, `layer`, or `row`. |
| `tensor-split` (`tensor_split`) | — | Comma ratios per GPU, e.g. `1.50,60.30`. Rounded to 2 decimals. |
| `device-priority` (`device_priority`) | — | Device order, e.g. `0,1` fills GPU 0 first. Empty = auto. |
| `n-cpu-moe` (`ncmoe`) | `-1` | MoE expert layers to keep on CPU. `-1` omits. |
| `cpu-moe` (`cpu_moe`) | `false` | Keep all MoE expert weights on the CPU. |
| `override-tensor` (`ot`) | — | Per-tensor device override, `regex=device`. |
| `numa` | — | NUMA strategy: `distribute`, `isolate`, `numactl`. Empty omits. |
| `fit` | `on` | Auto-fit layers to available memory. |
| `fit-target` (`fit_target`) | — | Auto-fit target: `auto`, `vram`, `ram`. Empty omits. |
| `fit-ctx` (`fit_ctx`) | `0` | Context size to target when auto-fitting. `0` omits. |

**RoPE / YaRN**

| Key (aliases) | Default | Meaning |
|---------------|---------|---------|
| `rope-scaling` (`rope_scaling`) | — | RoPE scaling method: `none`, `linear`, `yarn`. Empty omits. |
| `rope-scale` (`rope_scale`) | `0` | RoPE context scaling factor. `0` omits. |
| `rope-freq-base` (`rope_freq_base`) | `0` | RoPE base frequency. `0` omits. |
| `rope-freq-scale` (`rope_freq_scale`) | `0` | RoPE frequency scaling factor. `0` omits. |
| `yarn-orig-ctx` (`yarn_orig_ctx`) | `0` | Original context size for YaRN extension. `0` omits. |
| `yarn-ext-factor` (`yarn_ext_factor`) | `-1` | YaRN extrapolation mix factor. `-1` omits. |
| `yarn-attn-factor` (`yarn_attn_factor`) | `1` | YaRN attention scaling factor. Omitted at default. |
| `yarn-beta-slow` (`yarn_beta_slow`) | `1` | YaRN low-correction-dim factor. Omitted at default. |
| `yarn-beta-fast` (`yarn_beta_fast`) | `32` | YaRN high-correction-dim factor. Omitted at default. |

**Context & batching**

| Key (aliases) | Default | Range | Meaning |
|---------------|---------|-------|---------|
| `ctx-size` (`ctx`) | `0` | 256–131072 | Context window in tokens. `0` = model default. Rounded up to a power of two. |
| `batch-size` (`batch`) | `2048` | 1–65536 | Logical batch size. |
| `ubatch-size` (`ubatch`) | `512` | 1–4096 | Physical (micro) batch size. |
| `parallel` | `4` | 1–256 | Concurrent server slots. |
| `swa-full` (`swa_full`) | `false` | — | Use full-size SWA cache instead of the sliding window. |
| `keep` | `-1` | — | Tokens kept from the initial prompt on context shift. `-1` omits. |

**KV cache**

| Key (aliases) | Default | Meaning |
|---------------|---------|---------|
| `cache-type-k` (`cache_type_k`) | `f16` | K-cache precision: `f16`, `q8_0`, `q4_0`. |
| `cache-type-v` (`cache_type_v`) | `f16` | V-cache precision (same options). |
| `kv-offload` (`kv_offload`) | `1` | Store KV cache in GPU memory. |
| `kv-unified` (`kv_unified`) | `1` | Single unified KV buffer across slots. |

**Memory**

| Key | Default | Meaning |
|-----|---------|---------|
| `flash-attn` (`flash_attn`) | `on` | Flash attention: `auto`, `on`, `off`. |
| `mlock` | `0` | Lock model in RAM (no swap). |
| `mmap` | `0` | Memory-map the model file. |

**Model loading**

| Key (aliases) | Default | Meaning |
|---------------|---------|---------|
| `check-tensors` (`check_tensors`) | `false` | Validate tensor data on load. |
| `override-kv` (`override_kv`) | — | Override a model metadata key, `KEY=TYPE:VALUE`. |

**Threading**

| Key | Default | Meaning |
|-----|---------|---------|
| `threads` | `-1` | CPU threads for compute. `-1` = auto. |
| `threads-batch` | `-1` | CPU threads for batch compute. `-1` = auto. |

**Adapters & multimodal**

| Key | Default | Meaning |
|-----|---------|---------|
| `lora` | — | LoRA adapter path. Comma-separate to chain multiple. |
| `lora-scaled` (`lora_scaled`) | — | Scaled LoRA adapter, `FNAME=SCALE`. |
| `mmproj` | — | Multimodal projector file (vision models). |
| `control-vector` (`control_vector`) | — | Control vector file. |
| `control-vector-scaled` (`control_vector_scaled`) | — | Scaled control vector, `FNAME=SCALE`. |

**Speculative decoding**

| Key (aliases) | Default | Meaning |
|---------------|---------|---------|
| `model-draft` (`model_draft`) | — | Draft model path for speculative decoding. |
| `spec-draft-n-max` (`spec_draft_n_max`) | `-1` | Max speculative tokens. `-1` = auto. |
| `spec-type` (`spec_type`) | — | Strategy: `none`, `draft-simple`, `draft-eagle3`, `draft-mtp`, `draft-dflash`, `ngram-simple`, `ngram-map-k`, `ngram-map-k4v`, `ngram-mod`, `ngram-cache`. Comma-separable. |
| `cache-type-k-draft` (`cache_type_k_draft`) | `f16` | Draft-model K-cache precision: `f32`, `f16`, `bf16`, `q8_0`, `q4_0`, `q4_1`, `iq4_nl`, `q5_0`, `q5_1`. |
| `cache-type-v-draft` (`cache_type_v_draft`) | `f16` | Draft-model V-cache precision (same options). |
| `device-draft` (`device_draft`) | — | Comma-separated devices to offload the draft model, e.g. `CUDA0,CUDA1`. Names come from `llama-server --list-devices`, not bare indices. Empty = auto. |
| `spec-draft-n-min` (`spec_draft_n_min`) | `-1` | Minimum draft tokens. `-1` omits. |
| `spec-draft-p-min` (`spec_draft_p_min`) | `-1` | Minimum draft probability. `-1` omits. |
| `spec-draft-p-split` (`spec_draft_p_split`) | `-1` | Draft split probability. `-1` omits. |
| `cpu-moe-draft` (`cpu_moe_draft`) | `false` | Keep draft-model MoE expert weights on the CPU. |

**Chat behavior**

| Key (aliases) | Default | Meaning |
|---------------|---------|---------|
| `chat-template` (`chat_template`) | — | Built-in chat template name. Empty = model default. |
| `reasoning-format` (`reasoning_format`) | — | Reasoning output handling: `auto`, `default`, `none`, `hidden`, `deepseek`, `deepseek-legacy`. |
| `chat-template-kwargs` (`chat_template_kwargs`) | — | Extra chat-template variables as JSON. Written only when **Preserve Thinking** is on, as `{"preserve_thinking": true}` — keeps `reasoning_content` on prior assistant turns (Qwen3-family). |

### Inference keys

Sampling / generation parameters. Recognized whether written plain (`temp`) or
with the `inf.` prefix (`inf.temp`).

| Key (aliases) | Default | Range | Meaning |
|---------------|---------|-------|---------|
| `temp` (`temperature`) | `0.8` | 0.0–2.0 | Sampling temperature. Lower = focused, higher = creative. |
| `top-k` (`top_k`) | `40` | 0–4096 | Keep only the K most-probable tokens. |
| `top-p` (`top_p`) | `0.95` | 0.0–1.0 | Nucleus sampling cumulative-probability cutoff. |
| `min-p` (`min_p`) | `0.05` | 0.0–1.0 | Minimum probability relative to the top token. |
| `repeat-penalty` (`repeat_penalty`) | `1.0` | 0.5–3.0 | Penalty for recently used tokens. `1.0` = off. |
| `repeat-last-n` | `64` | -1–65536 | Lookback window for repeat penalty. `-1` = full context. |
| `presence-penalty` (`presence_penalty`) | `0.0` | -2.0–2.0 | Penalize tokens that appeared at all. |
| `frequency-penalty` (`frequency_penalty`) | `0.0` | -2.0–2.0 | Penalize tokens by how often they appeared. |
| `seed` | `-1` | — | RNG seed. `-1` = random each run. |
| `n-predict` (`n_predict`) | `-1` | -1–65536 | Max tokens to generate. `-1` = unlimited. |
| `samplers` | — | — | Semicolon-ordered sampler chain, e.g. `penalties;dry;top_n_sigma;topK;typ_p;topP;minP;xtc;temperature`. |
| `ignore-eos` | `false` | — | Never stop at the end-of-sequence token. |
| `logit-bias` (`l`) | — | — | Bias a token, `TOKEN_ID(+/-)BIAS`. |
| `adaptive-target` | `0` | — | Adaptive target context multiplier. `0` omits. |
| `adaptive-decay` | `0` | — | Adaptive decay rate. `0` omits. |
| `grammar-file` (`grammar_file`) | — | — | BNF grammar file for constrained output. |
| `json-schema-file` (`json_schema_file`) | — | — | JSON schema file constraining output. |
| `sampler-seq` (`sampler_seq`) | — | — | Char-shorthand sampler chain (compact form of `samplers`). |
| `dry-sequence-breaker` (`dry_sequence_breaker`) | — | — | DRY sequence-breaker token. |
| `backend-sampling` (`backend_sampling`) | `false` | — | Enable backend sampling mode. |

> The `InferenceSettings` struct also defines advanced samplers (XTC, dynamic
> temperature, mirostat, typical-p, top-n-sigma) that are **not currently
> surfaced** as `models.ini` keys by the panel's reader/writer, so editing them
> in the file has no effect today; they are reserved for future exposure.
> (Grammar, JSON-schema, DRY-breaker, and the char-shorthand sampler sequence
> *are* now exposed — see the keys above.)

> **Validation.** Numeric values are clamped to the ranges above when a preset is
> loaded. Invalid `cache-type-*`, `cache-type-*-draft`, `flash-attn`, `spec-type`,
> `rope-scaling`, `numa`, `fit-target`, `pooling`, or `reasoning` values fall back
> to defaults. `tensor-split` tokens are parsed as non-negative decimals and
> rounded to two places.

### The Model Settings panel

The **Model Settings** tab (`modelsPanel`) is the UI front-end for `models.ini`.

- **Model selector** — dropdown of the unique models in `models.ini` (one entry
  per unique `model` path; duplicate-path sections collapse). Also fed by
  [model discovery](#discovery--model-file-discovery), with `fileFilter`
  patterns excluded (default hides `mmproj*`).
- **Load Settings controls** — fields and dropdowns for the load keys above:
  GPU layers, context/batch/ubatch, parallel slots, flash-attn (`auto`/`on`/`off`),
  split mode (`none`/`layer`/`row`), per-GPU tensor-split fields, cache type K/V
  dropdowns, toggles (KV offload/unified, mmap, mlock, fit), device priority,
  LoRA, mmproj, draft model, spec-draft-n-max, spec-type, draft cache type K/V,
  draft device, reasoning format, chat template, preserve-thinking toggle.
- **Inference Settings controls** — temperature, top-p, top-k, min-p, repeat
  penalty, presence/frequency penalty, seed, n-predict.
- **Presets** — for the selected model, every section sharing its `model` path is
  a preset. **Save** writes current field values to the selected section,
  **Rename** renames it in place, **Delete** removes it.
- **+ Add Model** — the button on the left of the preset row opens an **Add New
  Model** popup.

  The popup has a single **GGUF Path** field (pre-filled from the file
  browser if a `.gguf` is selected). Enter the absolute path to a `.gguf` and hit
  **Save** to register the model without hand-editing `models.ini`. It creates a
  new section whose name is the model's file name plus a **`_DEFAULT`** suffix
  (e.g. `nvidia_Orchestrator-8B-Q6_K_L` → `nvidia_Orchestrator-8B-Q6_K_L_DEFAULT`),
  seeded with the in-app **default** load and inference values from the tables
  above. The path is validated first — a bad or non-`.gguf` path shows an inline
  error and the popup stays open. On success the popup closes and the new model
  appears in the **Model selector** dropdown. **Cancel** (or **Esc**) closes
  without writing.
- **Load / Unload** — a single button starts the server (if needed) and loads the
  selected section via `POST /models/load`, or unloads/stops. See
  [Server Management](Server-Management) for the lifecycle and API.

> **Edits are not auto-saved.** Changing a field updates in-memory state only;
> nothing is written to `models.ini` until you explicitly **Save** to a preset.
> The first preset for a model is auto-selected and applied on load and when you
> switch models.

---

## statusbar.json

Backs the bottom status bar. Independent of `config.json` and **not** part of
`UserConfig`. It is loaded **once at startup with no hot reload** — edit the file,
then restart the app.

| Field | Meaning |
|-------|---------|
| `hints` | Rolling messages cycled in the center of the bar. Empty = no center hint. |
| `hintIntervalMs` | How long each hint stays visible. |
| `keymaps` | Map of tab name → keymap hint strings shown on the right when that tab is active. |

A default file is written if none exists.

---

## themes/

A folder of JSON theme files, one per theme. Any `*.json` here is treated as a
theme; the file's declared `name` is what you select in the UI and what gets
stored in `ui.theme`. See [Theming Overview](Theming-Overview) for the full
format and [Color Token Reference](Color-Token-Reference) for every token.

---

## logs/

Application and llama-server logs. Files older than `ui.logRetentionDays` are
deleted on startup (set `logRetentionDays` to `0` to keep everything).

---

## Editing tips

- **Hand-editing is supported** — files are pretty-printed JSON / plain INI. Edit
  while the app is closed to avoid your changes being overwritten by a later
  save.
- **Out-of-range values are clamped** on load, not rejected — a too-high `port`
  becomes `65535`, etc.
- **Omitted keys keep defaults**, so a minimal file is valid.
- **Corrupt `config.json` falls back to defaults** (logged as a warning), so a
  bad edit won't prevent startup.
- `statusbar.json` requires a **restart** to apply; `config.json` changes made
  through the UI apply live via the `config.saved` event.

## See also

- [Theming Overview](Theming-Overview)
- [Server Management](Server-Management)
- [System Monitoring](System-Monitoring)
- [Panels](Panels)
