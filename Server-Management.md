# Server Management

<!-- TOC START -->
## Contents

- [Lifecycle](#lifecycle)
- [Talking to the server (HTTP)](#talking-to-the-server-http)
- [⚠️ Router-mode reload quirk](#router-mode-reload-quirk)
- [Worker crash detection & auto-restart](#worker-crash-detection--auto-restart)
- [Server log backup](#server-log-backup)
- [See also](#see-also)

<!-- TOC END -->

`LlamaServerProcess` (in `src/system/`) owns the `llama-server` child process. It is the **only** component that spawns or kills the server, and it is implemented with the pImpl idiom over a platform-specific `Impl`.

## Lifecycle

```
launch(modelPath, server)                # modelPath unused in router mode
        │
        ├─ backupServerLog()             # preserve previous llama-server.log (see below)
        ├─ buildCommandArgs(...)         # --models-preset + server flags only;
        │                                # per-model load/inference settings come from
        │                                # models.ini via POST /models/load, never argv.
        │                                # Always passes --no-models-autoload so the
        │                                # router never preloads a model at boot (#85).
        ├─ Linux:  fork() + execve()     # PR_SET_PDEATHSIG so child dies with parent
        │  Windows: CreateProcess        # child assigned to a kill-on-close Job Object
        ├─ Linux only: capture stdout/stderr on a pipe-reader thread → output callback
        │  (on Windows output goes solely to --log-file; no pipe reader)
        └─ running_ = true
        ▼
terminate()
        ├─ Linux:  stop pipe reader + join, SIGTERM, wait up to ~5s, SIGKILL if still alive
        └─ Windows: TerminateProcess (no graceful phase)
```

On Linux the child is detached with `setsid()` and tied to the parent's lifetime with
`prctl(PR_SET_PDEATHSIG, SIGKILL)`, so the server cannot outlive Workbench.

## Talking to the server (HTTP)

Once running, Workbench drives the server over HTTP through `HttpClient` (a thin
cpp-httplib wrapper). Endpoints used:

| Purpose | Endpoint |
|---|---|
| Health / ready check | `GET /health` |
| Loaded-model info (every loaded model) | `GET /models` |
| Slot / busy state | `GET /slots?model=<name>` |
| Token statistics (Prometheus format) | `GET /metrics?model=<name>` |
| Load a model (by `models.ini` section) | `POST /models/load` |
| Unload a model by name (or all) | `POST /models/unload` |

`/metrics` is fetched **once per completed request, per model** — `ModelInfoMonitor`
enumerates every loaded model from `/models`, polls `/slots` at 1 Hz for each, and only
queries `/metrics` on a model's processing→idle transition, keeping the server load
minimal. Model names are URL-encoded in query strings (they may contain spaces).

**Multiple models load concurrently.** Each `models.ini` preset is loaded by its own
section name. Per-model load/unload state lives in a single **`ModelStateTracker`** (the
one source of truth, see below): the monitor feeds it raw poll truth, while the UI and the
control API drive intent through it and read state from it. The tracker holds one record
per loaded model (keyed by id/section); `ModelsPanel` and `ModelInfoMonitor` keep **no**
cached loaded-set of their own and read the tracker live. Unload targets a specific
preset. Two presets pointing at the same GGUF are distinct sections and load
independently. Model-specific polling is suppressed only when the **last** loaded preset
is dropped (`tracker.shouldSkipModelQueries()`).

Models are loaded by their **`models.ini` section name**, not by file path — see
[Configuration](Configuration).

### Bind address vs. connect address

The server's `host` setting is the **bind** address (`--host`). When it is `0.0.0.0`
(listen on all interfaces, e.g. for LAN access) the in-process clients cannot connect to
`0.0.0.0` directly — it is a bind-only address. `ServerSettings::connectHost()` maps a
`0.0.0.0` or empty `host` to `127.0.0.1` and is used at every client call site above, so
bind and connect are decoupled: the server binds on all interfaces while Workbench's own
HTTP calls and health checks dial loopback. If you add a new call site that builds a
server URL, use `connectHost()` (not the raw `host`) or the server will appear offline
whenever `host` is opened up.

## ⚠️ Router-mode reload quirk

When `llama-server` runs in **router mode**, querying `/models` or `/slots` can trigger
an automatic model **load**. That means an innocent metadata poll could silently reload a
model the user just unloaded.

`ModelStateTracker` guards against this with a `shouldSkipModelQueries()` flag: an
unload-all (`requestUnloadAll()`, set when the last model is dropped or on server restart)
suppresses the reload-on-query behavior, and the next `requestLoad()` clears it. The
monitor checks `tracker.shouldSkipModelQueries()` each poll and skips `/models` + `/slots`
while it is set. If you add new polling that hits `/models` or `/slots`, gate it on this
flag or you will reintroduce the auto-reload bug.

## Worker crash detection & auto-restart

In router mode each loaded model runs in a **worker child process**. A worker can die
(e.g. CUDA OOM) while the router parent stays up — and the router never notices, so
`GET /models` keeps reporting the model as `loaded` (llama.cpp #18912). The only truthful
signal is a request **proxied through** the router to the worker.

`LlamaServerProcess::probeModelWorker(name)` issues a proxied `GET /slots?model=<name>`
and classifies the result as a `WorkerState`:

| State | HTTP outcome | Meaning |
|---|---|---|
| `ALIVE` | 200 | Worker answered. |
| `BUSY` | timeout / ambiguous error | Worker reachable but slow (heavy decode). **Not** a crash. |
| `DEAD` | connection refused/closed | Worker process is gone. |

The monitor runs this probe **per loaded model** every poll and feeds the result into
`ModelStateTracker::ingestPoll()`, which owns the **per-model consecutive-DEAD gate**
(`kProbeFailThreshold = 3`): only three DEAD probes in a row for a given model count as a
crash. `BUSY` is neutral (neither advances nor clears the streak), so a worker stalled
mid-decode is never mistaken for a dead one; an `ALIVE` probe resets that model's count.

### State machine: crash vs. clean unload

The tracker runs a per-model lifecycle (`LOADING → LOADED`, then `UNLOADING → GONE` on an
intentional unload, or `CRASHED` on an unexpected disappearance). The crash-vs-clean
decision is **deterministic from the prior lifecycle**, which is what removes the old
cross-component desync bug: when a model disappears, an `UNLOADING` record becomes `GONE`
(never a crash), while a still-`LOADED` record with no unload request becomes `CRASHED` —
no matter which thread (poll, UI, or control API) observes the disappearance, and no flag
produced by one component is consumed by another.

Both the UI (`ModelsPanel`) and the control API record intent through the **same** tracker
(`requestLoad` / `requestUnload` / `requestUnloadAll`), so unloading one of several models
is never mistaken for a crash on either path. `ModelsPanel::refreshServerState()` drains
genuine crashes via `tracker.takeCrashed()` and calls `restartServer()` only when that set
is non-empty: terminate, relaunch with no model (`requestUnloadAll()` first, so the monitor
stays silenced), and **deliberately do not probe** the new server (see the reload quirk
above). The crashed model is *not* reloaded — the UI flips back to LOAD and waits for the
user. The gate on `isRunning()` rather than `/health` matters: after a worker OOM the
router can wedge and stop answering `/health`, which is exactly when the restart must
happen.

> **Lock discipline (`ingestPoll`):** the tracker gathers all probe/stats HTTP in a
> **lockless** phase, then applies the result under its mutex in a short, I/O-free phase.
> The probe/`gatherStats` callables must never call back into the tracker — doing so would
> re-enter the non-recursive mutex and deadlock the poll thread, freezing the UI.

## Server log backup

llama-server opens its `--log-file` in **truncate mode**, so a restart would wipe the
log of the server that just crashed — the evidence you need. `backupServerLog()` runs at
the start of every `launch()` and copies a non-empty `llama-server.log` to a timestamped
sibling, `YYYYMMDD_HHMMSS_llama-server_workbench.log`. The `_workbench.log` suffix is
deliberate: it matches the retention glob in `cleanupOldLogs()`, so backups age out with
the regular app logs (`logRetentionDays`).

## See also

- [Configuration](Configuration) — `models.ini` and server settings
- [System Monitoring](System-Monitoring)
- [Architecture](Architecture)
