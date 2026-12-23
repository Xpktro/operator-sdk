# Operator SDK guide for coding agents

This file orients a coding agent working in the Operator SDK. It is a map. The facts live in [docs/](docs/), and each section below points to the page that owns them, so read that page before acting on a summary here.

## The device

Operator is a MIDI processor built on a dual-core ARM Cortex-M33, with four physical MIDI inputs, eight physical MIDI outputs, USB MIDI, a 128x64 monochrome OLED, and two clickable rotary encoders, left and right, that turn and press. Core 0 runs the display, the controls, USB and storage. Core 1 runs the real-time MIDI loop, and a mode's `process()` runs there.

A mode is a `.opm` file, a small position-independent ARM binary. It is copied onto the device in USB drive mode, into `/global/` or `/output/`. Ejecting the drive reboots the device, and the mode is then loaded from the Modes picker. A global mode sees every input before routing. An output mode runs after routing on one output, with its own copy on each output it is assigned to. The full picture, signal chain included, is in [How Operator Works](docs/how-operator-works.md).

## Read before writing code

Read these in full before the first edit:

1. [How Operator Works](docs/how-operator-works.md), the two cores, the signal chain and the two mode types.
2. [Mode Lifecycle](docs/mode-lifecycle.md), each hook, when it runs and on which core.
3. [The Mode Mindset](docs/the-mode-mindset.md), the constraints and the reasons behind them.
4. The `main.cpp` and `README.md` of the chosen starting point (see the work loop below).

These pages hold the rules the build enforces and the timing model every hook lives in.

## Rules every mode follows

- **`process()` stays quick and bounded, and never waits or blocks.** It runs on every pass of the real-time loop for every loaded mode, and a mode that keeps overrunning its time budget is disabled. See [Core 1 cycle](docs/how-operator-works.md#core-1-cycle).
- **Memory is fixed-size and declared at compile time.** Heap allocation has no place in a mode, including `malloc` and allocating containers such as `std::vector` and `std::string`, because the real-time loop runs with no dynamic allocation. See [The Mode Mindset](docs/the-mode-mindset.md).
- **Fractional math is `float` or integer fixed point, never `double`.** The FPU is single-precision only. See [Freestanding constraints](docs/the-mode-mindset.md#freestanding-constraints).
- **The C standard library stays out** (`<cmath>`, `<cstdlib>`, `<cstring>`, `<cstdio>`). The mode runs without a C library beneath it. The SDK provides `memcpy`, `memset`, `memmove`, `expf`, `logf` and `powf`, plus the helpers in [include/operator_sdk/](include/operator_sdk/). See [Freestanding constraints](docs/the-mode-mindset.md#freestanding-constraints).
- **Integer division stays 32-bit.** The hardware divides 32-bit integers only, and a 64-bit multiply is fine. See [Freestanding constraints](docs/the-mode-mindset.md#freestanding-constraints).
- **Exceptions and RTTI stay off.** The toolchain file compiles with `-fno-exceptions -fno-rtti`. See [Build Reference](docs/reference-build.md).
- **The device is reached only through `op::api`, checked for null before use.** The handle is null before the mode loads, and a mode never calls the hardware directly. See [The Mode Mindset](docs/the-mode-mindset.md) and [Processing MIDI](docs/processing-midi.md).
- **State is per instance.** Ordinary variables belong to one loaded copy, and `const` or `constexpr` tables are shared, so two loaded copies never see each other's changes. See [Per-instance state](docs/the-mode-mindset.md#per-instance-memory).
- **Hooks are registered with the SDK macros.** `OP_MODE_PARAMS` (or `OP_MODE_NO_PARAMS`), `OP_MODE_REGISTER` and `OP_MODE_REGISTER_UI` export them under the names the device looks for. See [Mode Lifecycle](docs/mode-lifecycle.md).
- **`op::log` belongs in `init`, `destroy` and rare events, never in `process()`.** A log line per pass floods the Log Monitor and eats into real-time headroom. See [Debugging](docs/debugging.md).
- **A failing freestanding check is fixed in the mode's code.** The failure names the offending symbol and its category, and [Debugging](docs/debugging.md) maps each category to a fix. Never edit, skip or silence the check.

Keep the code plain and close to embedded C: structs, fixed-size arrays, integer math and `constexpr` tables, in the shape the templates use.

## The build environment

Builds and tests run inside the SDK's devcontainer, a Docker image defined under [.devcontainer/](.devcontainer/). It carries the pinned ARM toolchain, CMake, Python with the packager's requirements, and a host C++ compiler for the tests, and it produces the same `.opm` on every machine. The host needs Docker and nothing else, so leave the toolchain, CMake and Python off the host. [The reproducible devcontainer](docs/reference-build.md#devcontainer) covers it in full.

- **Already inside the devcontainer** (`/opt/arm-gcc` exists, as in a VS Code window reopened in the container): run the work loop's commands as written.
- **On a host with Docker:** build the image once from the SDK root, then run each work-loop command through it, from the SDK root, with the mode's folder as the working directory. The checkout is mounted, so the output lands in it:

  ```bash
  docker build -t operator-sdk -f .devcontainer/Dockerfile .
  docker run --rm -v "$PWD:/workspaces/operator-sdk" -w /workspaces/operator-sdk/my-mode operator-sdk \
      bash -c 'cmake -B build -DCMAKE_TOOLCHAIN_FILE=../cmake/operator-mode-toolchain.cmake && cmake --build build'
  ```

  On Windows, run these from a WSL shell, where the paths work as written.
- **On a host without Docker:** ask the person to install [Docker](https://docs.docker.com/get-started/get-docker/), and continue once it runs. A manual install of the tools on the host is the person's call, following [Getting Started](docs/getting-started.md), and only when they ask for it.

## The work loop

1. **Get into the build environment** described above. Every command below runs inside the devcontainer, directly or through `docker run`.
2. **Copy the closest starting point** into a folder of its own in the SDK root. [template-declarative/](template-declarative/) suits a mode whose settings the device draws as a parameter page, and it is the default. [template-custom-ui/](template-custom-ui/) suits a mode that draws its own screen. The samples listed under "Samples" in [README.md](README.md) suit a mode close to one of them.

   ```bash
   cp -R template-declarative my-mode && cd my-mode
   ```

   A sample sits one folder deeper than a template. In a copy placed in the SDK root, `../../cmake/` becomes `../cmake/`, both in the `include()` line of the sample's `CMakeLists.txt` and in the toolchain path its README shows. A copy kept outside the SDK checkout points both at the checkout, as [Build Reference](docs/reference-build.md) shows.
3. **Name it and pick its type.** Replace `my_mode` (or `my_ui_mode`) in both `project()` and `op_add_mode()` in `CMakeLists.txt`, and set `TYPE global` or `TYPE output`. Name limits and `FLAGS` are in [Build Reference](docs/reference-build.md).
4. **Build for the device** from the mode's folder:

   ```bash
   cmake -B build -DCMAKE_TOOLCHAIN_FILE=../cmake/operator-mode-toolchain.cmake
   cmake --build build
   ```

   The result is `build/<name>.opm`. The freestanding and per-instance checks run as part of this build.
5. **Test on the computer.** The mode's `tests/` folder (a template ships none, so create it) is a host CMake project of its own, built with the computer's C++20 compiler and no toolchain file. [Testing](docs/testing.md) has the complete `tests/CMakeLists.txt` under "Wiring the build", the commands that build and run it, and the harness calls a test makes. A sample's `tests/CMakeLists.txt` is written to sit inside a parent build, so the tests of a copied sample start from the Testing page's file.
6. **Done** means all of these hold:
   - The device build finishes and `build/<name>.opm` exists.
   - ctest passes.
   - Each test binary, run directly, prints a doctest summary with a nonzero assertion count. A `--test-case=` filter that matches nothing, which a comma in a `TEST_CASE` title causes, runs zero assertions and reports a pass anyway.
   - Every change has been built for the device and not only on the host, because a host compiler accepts `double` and C library calls without complaint. See [Freestanding constraints](docs/the-mode-mindset.md#freestanding-constraints).

## Finding the right page

| Task | Page |
|------|------|
| Understand the device, the signal chain, and global versus output modes | [How Operator Works](docs/how-operator-works.md) |
| Know when each hook runs and on which core | [Mode Lifecycle](docs/mode-lifecycle.md) |
| Pick the type, name the mode, add `FLAGS` | [Build Reference](docs/reference-build.md) |
| Read, change, drop or send MIDI | [Processing MIDI](docs/processing-midi.md) |
| Receive or send SysEx | [Working with SysEx](docs/processing-midi.md#receiving-sysex) |
| Give the user settings that persist across power cycles | [Parameters](docs/parameters.md) |
| Put a command button on the settings page | [Action buttons](docs/parameters.md#action-params) |
| Draw the mode's own screen and respond to the encoders | [Custom UI](docs/custom-ui.md) |
| Follow the clock, react to transport, or generate clock | [Timing and Clock](docs/timing-and-clock.md) |
| Read or save files, or let the user pick one | [Storage and Files](docs/storage-and-files.md), with writes in [Storage write discipline](docs/storage-and-files.md#storage-write-discipline) |
| Build a curve or other math without the C library | [Freestanding constraints](docs/the-mode-mindset.md#freestanding-constraints) |
| Decode a build failure, log a value, watch MIDI on the device | [Debugging](docs/debugging.md) |
| Test on the computer | [Testing](docs/testing.md) |
| Find a call's exact signature and return values | [include/operator_sdk.h](include/operator_sdk.h) and the headers in [include/operator_sdk/](include/operator_sdk/), whose `///` comments carry the per-symbol docs, plus [ABI Reference](docs/reference-abi.md) |
| Check whether a helper already exists for text layout, MIDI, math, timing, held notes or storage | [include/operator_sdk/](include/operator_sdk/) |
| Inspect the `.opm` byte layout, rarely needed | [.opm Format](docs/reference-opm-format.md) |

The rendered API reference, built from the same headers and guides, is linked from [README.md](README.md).

## The SDK stays as shipped

Mode code, and any helper the mode needs, lives in the mode's own folder. The SDK folders are read-only references:

- `include/`, the API headers.
- `cmake/`, the build helper and the toolchain file.
- `tools/`, the packager and the build checks.
- `linker/`, the linker script every mode links with.
- `src/`, small shims linked into every mode.
- `sim/`, the host test harness.
- `tests/`, the SDK's own test suite.
- `docs/`, `samples/` and the `template-*` folders. Copy a sample or a template and leave the original as it is.

A mode has to build against the SDK exactly as published, so anyone with a fresh checkout can build it.

## Checks that need a person with a unit

The host harness is a mock device. It runs the mode's code in a unit test and checks the MIDI it emits, the parameters it changes and the pixels it draws. It runs on the computer, so its timing says nothing about the device's time budget. A person with a unit checks:

- How the timing feels against real gear or an external clock.
- Whether the mode stays inside its time budget on the device under real traffic.
- How the screen reads on the 128x64 OLED.
- How the controls feel under each input map.
- Loading and unloading through the Modes picker.
- Behavior with real MIDI devices on the physical and USB ports.

Hand that person the `.opm` path, the folder it goes in (`/global/` or `/output/`, matching `TYPE`), and a short list of what to listen for and look at. Copying the file onto the device is in [Getting Started](docs/getting-started.md), and the on-device MIDI monitor and Log Monitor are in [Debugging](docs/debugging.md).
