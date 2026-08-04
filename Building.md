# Building

<!-- TOC START -->
## Contents

- [Quick start](#quick-start)
- [build.sh options](#buildsh-options)
- [Tests and coverage](#tests-and-coverage)
- [How the build works](#how-the-build-works)
- [API docs](#api-docs)
- [See also](#see-also)

<!-- TOC END -->

The normal Linux workflow runs directly on the host. Docker remains available as a reproducible
fallback, but Quill's local gates use the native commands so compiler and test failures can be fed
straight back to the implementation agent.

## Quick start

```bash
# Tests first: Linux test binary, suite, and coverage
./build.sh --test

# Then build both release executables
./build.sh --all

# Docker fallback
docker-compose run --rm cpp-app ./build.sh --all
```

Binaries land in:

| Build | Output |
|---|---|
| Linux | `build_linux/Workbench` |
| Windows | `build_win/Workbench.exe` |

## build.sh options

| Flag | Short | Description |
|------|-------|-------------|
| `--clean` | `-c` | Delete build directories before building |
| `--windows` | `-w` | Cross-compile for Windows |
| `--all` | `-a` | Build for both Linux and Windows (in parallel) |
| `--test` | `-t` | Build tests + coverage on Linux |
| `--help` | | Show usage |

Flags combine, e.g. a clean both-platform build:

```bash
./build.sh --clean --all
```

`build.sh` runs `clang-format` over `src/` before compiling, so formatting stays consistent.

## Tests and coverage

```bash
./build.sh --test
```

This configures CMake with `BUILD_TESTS=ON`, builds `build_linux/WorkbenchTests`, runs the GTest/GMock suite, and emits a coverage report. Tests are Linux-only.

`build.sh` enables pipeline failure propagation, so a failing CMake, Make, or test command cannot
be hidden by `tee`. `--all` builds Linux and Windows in parallel and prints the complete log for
each failed platform before returning nonzero.

## How the build works

- **CMake 3.25+, C++20.** Dependencies are fetched with `FetchContent`:
  FTXUI `v6.1.9`, spdlog `v1.12.0`, GoogleTest `v1.14.0` (only when `BUILD_TESTS=ON`).
- **Vendored** libraries: cpp-httplib (`include/server/httplib.h`), nlohmann/json, and libvterm (`third_party/libvterm-0.3.3/`).
- **Platform source split:** `CMakeLists.txt` removes every `*Linux.cpp` / `*Windows.cpp`
  from the source glob, then re-adds only the files for the target platform. So
  `cpuLinux.cpp` and `cpuWindows.cpp` never compile together.
- Compiler flags: `-Wall -Wextra -g -O3`. Windows links statically (`-static`).

## API docs

With Doxygen installed:

```bash
doxygen Doxyfile
```

Output is generated to `docs/api/html/index.html` (gitignored). See [Contributing](Contributing) for the comment conventions that feed it.

## See also

- [Configuration](Configuration) — where the app stores its files
- [Contributing](Contributing) — code style and PR expectations
