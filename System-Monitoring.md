# System Monitoring

<!-- TOC START -->
## Contents

- [Monitors](#monitors)
- [SystemMonitorRunner](#systemmonitorrunner)
- [GPU monitoring requirements](#gpu-monitoring-requirements)
- [Temperatures](#temperatures)
- [See also](#see-also)

<!-- TOC END -->

Workbench shows live CPU, GPU, and RAM usage plus static hardware identity. The monitoring subsystem lives in `src/system/`.

## Monitors

All monitors are thread-safe Meyers singletons exposing snapshot getters. Each has a
platform-split implementation selected at build time.

| Monitor | Source | Platform detail |
|---|---|---|
| `CpuMonitor` | `cpuMonitor` + `cpuLinux` / `cpuWindows` | Linux parses `/proc/stat` for load and reads sysfs for temperature; Windows uses Win32 APIs (no temperature). |
| `MemoryMonitor` | `ramMonitor` + `ramLinux` / `ramWindows` | Linux parses `/proc/meminfo`; Windows uses `GlobalMemoryStatusEx()`. Values in MiB. |
| `GpuMonitor` | `gpuMonitor` | Parses `nvidia-smi` CSV (load, VRAM, temperature). NVIDIA only — a no-op elsewhere, returning empty vectors. |
| `SystemInfo` | `systemInfo` + `systemInfoLinux` / `systemInfoWindows` | One-time static identity: CPU/GPU make+model, RAM/VRAM capacity, OS. |

Getters return **copies** of the latest snapshot under a mutex, so a panel never sees a
half-updated value and never blocks the polling thread for long.

## SystemMonitorRunner

`SystemMonitorRunner` is the background thread that drives the monitors:

1. `start(screen, refreshRateMs)` stores the FTXUI screen pointer and launches the thread (once, via `std::call_once`).
2. Each tick it calls `update()` on `MemoryMonitor`, `CpuMonitor`, and `GpuMonitor`.
3. It then calls `screen->PostEvent(Event::Custom)` to make the UI repaint with fresh data. (`PostEvent` is thread-safe.)
4. The interval is an `std::atomic<int>` and can change **live**: the runner subscribes to the `config.ui.refreshRateMs` EventBus event, so changing the refresh rate in Settings takes effect immediately — no restart.
5. `stop()` unsubscribes, signals the stop flag, wakes the wait, and joins the thread. It runs from the destructor too.

## GPU monitoring requirements

GPU stats require **NVIDIA drivers** with `nvidia-smi` on `PATH`. The monitor runs
`nvidia-smi --query-gpu=index,memory.total,memory.used,memory.free,utilization.gpu,temperature.gpu`
and parses the CSV. If `nvidia-smi` is missing or fails, the monitor leaves its state
untouched and panels simply show no GPU data — there is no crash and no error spam.

## Temperatures

Both `CpuMonitor` and `GpuMonitor` carry a temperature on their `ProcessorStats`
snapshot (`temperatureC`, in °C). The value defaults to the sentinel **`-1.0`**
("unavailable"), and the UI renders any negative reading as `N/A`. The System
Resources panel shows the temperature beneath each load gauge, color-graded from
GreenLight (≤30 °C) to Red (≥80 °C). The display unit (°C / °F) is the
`ui.temperatureUnit` [config setting](Configuration#ui--interface-settings); the
panel re-reads it each frame, so toggling it in App Settings applies immediately.

| Source | How it's read | Availability |
|---|---|---|
| **GPU** | `temperature.gpu` field of the `nvidia-smi` CSV. A GPU reporting `[N/A]` (some virtual/datacenter parts) keeps the sentinel. | Wherever `nvidia-smi` works. |
| **CPU** | Best-effort Linux sysfs probe: `/sys/class/hwmon/*` for a CPU sensor (`coretemp`/`k10temp`/`zenpower`, preferring the `Package id 0`/`Tctl` input), falling back to the `x86_pkg_temp` thermal zone. No root required. | **Linux only.** |

### Rolling average

The `temperatureC` carried on each snapshot is **not** the raw per-poll reading —
it is a rolling **60-second** average, so the panel shows a stable number instead
of a sensor that jitters every refresh. Smoothing is done by `TemperatureAverager`
(`temperatureAverager` source), which keeps a time-windowed buffer of samples and
returns their mean; because the window is measured in wall-clock time rather than a
sample count, it always covers the last 60 s regardless of the current refresh
rate. The CPU monitor owns one averager; the GPU monitor keeps one per GPU index
(keyed so each device smooths independently, and averagers for GPUs that disappear
are dropped). The `-1.0` sentinel is passed through untouched — an unavailable
reading is never stored and never poisons the average, so the UI still shows `N/A`.

> **Windows CPU temperature is intentionally `N/A`.** There is no clean, no-admin,
> accurate API: WMI `MSAcpi_ThermalZoneTemperature` requires admin and is usually a
> fixed BIOS placeholder, and accurate readings need a kernel driver (the same wall
> that put power-draw monitoring out of scope). GPU temperature still works on
> Windows via `nvidia-smi`.

## See also

- [Configuration](Configuration) — refresh-rate setting
- [Architecture](Architecture) — threading model
- [Panels](Panels) — the System Resources panel
