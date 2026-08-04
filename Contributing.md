# Contributing

<!-- TOC START -->
## Contents

- [Build and test](#build-and-test)
- [Code style](#code-style)
- [Documentation conventions](#documentation-conventions)
- [Platform-specific files](#platform-specific-files)
- [Tests](#tests)
- [See also](#see-also)

<!-- TOC END -->

## Build and test

Run the same native gates Quill uses (see [Building](Building)):

```bash
# Tests + coverage first
./build.sh --test

# Linux and Windows executables second
./build.sh --all
```

Both local gates must pass before the commit/PR phase. Pull-request CI repeats the test gate but no
longer rebuilds executables; main/release automation retains the executable build path.

## Code style

- **C++20**, FTXUI-based. Match the surrounding code.
- `clang-format` runs automatically over `src/` inside `build.sh`; keep your changes
  formatted (don't hand-fight the formatter).
- Headers use `#pragma once` (no include guards).
- Prefer the existing idioms: Meyers singletons, RAII, smart pointers, `std::atomic` for
  flags, mutex-guarded snapshot getters on monitors.

## Documentation conventions

Public APIs are documented with **Doxygen** comments in the headers. Match the house style:

```cpp
/**
 * @file myThing.h
 * @brief One-line summary of the file.
 */

/**
 * @brief What the function does.
 *
 * Longer explanation if the "why" isn't obvious.
 *
 * @param name  What it is.
 * @return What comes back.
 * @note Threading / lifetime caveats.
 * @see RelatedThing
 */
```

- Header comments are the source of truth for the public API.
- In `.cpp` files, add comments that explain **why**, not what — especially around
  platform-specific code and non-obvious FTXUI logic.
- Generate browsable HTML docs with `doxygen Doxyfile` (output in `docs/api/`, gitignored).

## Platform-specific files

Cross-platform code is split by filename suffix and selected in `CMakeLists.txt`:

```
cpuMonitor.cpp        # shared dispatch
cpuLinux.cpp          # Linux implementation
cpuWindows.cpp        # Windows implementation
```

`CMakeLists.txt` removes every `*Linux.cpp` / `*Windows.cpp` from the source glob, then
re-adds only the current platform's files. When you add a new platform-split component,
update that list in both branches.

## Tests

- Tests live in `tests/`, mirroring the source layout, using GTest + GMock.
- Mocks of the `I*` interfaces live in `tests/mocks/`. New panel/component dependencies
  should go through an `I*` interface so they can be mocked.
- Add or update tests with behavior changes. Don't mark work done with failing tests.

## See also

- [Architecture](Architecture)
- [Building](Building)
