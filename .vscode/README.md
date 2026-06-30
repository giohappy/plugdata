# Building & debugging plugdata in VS Code (Windows / MSVC)

This folder configures VS Code to **build** and **step-debug** the plugdata
standalone app using the **MSVC** (Visual Studio 2022) toolchain on Windows x64.

## Contents

| File              | Purpose                                                                        |
| ----------------- | ------------------------------------------------------------------------------ |
| `settings.json`   | CMake Tools settings: MSVC generator, x64 platform, build options, IntelliSense. |
| `tasks.json`      | Explicit Configure / Build (Debug, Release, all-formats) tasks.                |
| `launch.json`     | Debug/Run/Attach configurations using the Visual Studio debugger (`cppvsdbg`).  |
| `extensions.json` | Recommends the two required extensions.                                          |

## Prerequisites

1. **Visual Studio 2022** with the *Desktop development with C++* workload
   (provides the MSVC compiler and the Windows SDK). VS 2019 also works — see
   "Using Visual Studio 2019" below.
2. **CMake ≥ 3.21** available on `PATH` (`cmake --version` should print a version).
3. The two recommended VS Code extensions — VS Code will prompt to install them,
   or run **Extensions: Show Recommended Extensions**:
   - `ms-vscode.cpptools` (C/C++) — provides the `cppvsdbg` debugger.
   - `ms-vscode.cmake-tools` — CMake integration + IntelliSense.
4. **Submodules initialised** — the build will not configure without them:
   ```
   git submodule update --init --recursive
   ```

## First-time setup

1. Open the repository folder in VS Code.
2. Run the configure task once: **Terminal ▸ Run Task… ▸ `CMake: configure (x64)`**.
   This generates the Visual Studio build tree in `./build` with `QUICK_BUILD=ON`
   (skips the slow Gem / `sfz~` / ffmpeg / xz targets for fast iteration).
   If CMake Tools prompts you to **select a kit**, choose **`[Unspecified]`** —
   the generator and platform are already pinned in `settings.json`, so no kit is
   needed and this avoids a conflicting `-A` flag.

## Build

Use **Terminal ▸ Run Build Task** (`Ctrl+Shift+B`) — the default is **Build
plugdata (Debug)** — or **Run Task…** to pick one of:

- **Build plugdata (Debug)** — standalone app, symbols, no optimisation. Default build task.
- **Build plugdata (Release)** — standalone app, optimised.
- **Build plugdata VST3 (Debug)** — the VST3 plugin (instrument), Debug.
- **Build plugdata VST3 (Release)** — the VST3 plugin (instrument), optimised.
- **Build plugdata — ALL formats (Release)** — standalone *and* all plugin
  formats (VST3/AU/LV2/CLAP/AAX). Slow; only when you need every format.

Each task builds a single target (`plugdata_standalone` or `plugdata_VST3`),
except the all-formats task. The Visual Studio generator reconfigures
automatically if the `CMakeLists.txt` files change, so you normally don't need to
re-run Configure.

Output artefacts — plugdata's CMake redirects products into a top-level
`Plugins/` folder (not the usual JUCE `build/..._artefacts/<Config>/` layout):
```
Plugins/Standalone/plugdata.exe      (+ pd.dll, plugdata.pdb, resources)
Plugins/VST3/plugdata.vst3
```
> **Note:** the standalone exe path is **flat** — `Debug` and `Release` both
> write to `Plugins/Standalone/plugdata.exe` (CMakeLists.txt pins
> `RUNTIME_OUTPUT_DIRECTORY_DEBUG`/`_RELEASE` to the same folder). They overwrite
> each other, so the exe on disk reflects whichever config you built last. The
> debug configurations rebuild first via their `preLaunchTask`, so the running
> binary always matches the configuration you launch.

The VST3 is built from the `plugdata` instrument target. The effect and
MIDI-effect variants are separate targets — build `plugdata_fx_VST3` or
`plugdata_midi_VST3` if you need those.

## Debug

Open the **Run and Debug** panel (`Ctrl+Shift+D`), pick a configuration, press `F5`:

- **Debug plugdata (Debug build)** — builds Debug, then launches under the
  debugger. Full breakpoints, stepping (`F10`/`F11`), watches, and call stacks.
- **Run plugdata (Release build)** — builds Release, then launches. Debuggable,
  but optimisations make stepping less precise.
- **Attach to plugdata.exe** — attach the debugger to an already-running
  instance (e.g. plugdata loaded as a plugin inside a DAW). Select the process
  from the picker.

Each Debug/Run configuration has a `preLaunchTask`, so `F5` rebuilds the matching
configuration before launching — no separate build step needed.

> **Tip:** to debug the **plugin** (VST3/etc.) hosted in a DAW, build the plugin
> format (use the all-formats task), launch your DAW, load plugdata, then use
> **Attach to plugdata.exe** and pick the DAW's process.

## Customising the build options

Build options live in two places (keep them in sync if you change them):

- `settings.json` → `cmake.configureSettings` (used by CMake Tools' own
  Configure/Build buttons).
- `tasks.json` → the `CMake: configure (x64)` task args.

For example, to do a **full-feature build**, change `QUICK_BUILD` to `OFF`, then
re-run the configure task. Other useful options (see the top-level `CMakeLists.txt`):
`ENABLE_GEM`, `ENABLE_SFIZZ`, `ENABLE_FFMPEG`, `ENABLE_TESTING`, `ENABLE_ASAN`,
`ENABLE_PERFETTO`.

To run the in-app **test suite**, configure with `-DENABLE_TESTING=ON` and launch
the standalone app (tests run on a background thread against the live editor).

## Troubleshooting

### `Could not find MAKE_EXECUTABLE using the following names: gmake, make`

plugdata's LuaJIT step runs `find_program(MAKE_EXECUTABLE NAMES gmake make REQUIRED)`
(`Libraries/CMakeLists.txt`), which aborts configure if no `make` is on `PATH`.
On Windows that value is **never used** — LuaJIT is built with `msvcbuild.bat` — so
the config here seeds `MAKE_EXECUTABLE=make` (in `settings.json` and the configure
task) purely to satisfy the `REQUIRED` check. No real `make` is needed.

If you prefer to install a real `make` instead, remove those two `MAKE_EXECUTABLE`
lines and run `winget install ezwinports.make`, then **restart VS Code** so the
updated `PATH` is picked up before reconfiguring.

> This error is *not* a wrong-kit problem: by the time it appears, CMake has
> already compiled and tested `juceaide` with MSVC, which proves the toolchain is
> working. The Visual Studio generator forces the MSVC toolset regardless of the
> selected kit — choose `[Unspecified]` when prompted.

If a previous configure already cached `MAKE_EXECUTABLE-NOTFOUND`, delete the
`build/` folder (or `build/CMakeCache.txt`) and configure again so the seeded
value takes effect.

### The debugger keeps breaking on `jassert` / `jassertfalse`

JUCE's debug assertions call `__debugbreak()` when a debugger is attached, so the
debugger stops on them — including benign ones (e.g. `pd::Library::findFile`
passing a relative path to `juce::File`, which fires repeatedly while the
WelcomePanel renders patch thumbnails). `__debugbreak()` is a hard CPU
instruction, so no debugger setting can skip it — the assertion has to be
*compiled out*.

This config does that by appending **`/DJUCE_FORCE_DEBUG=0`** to `CMAKE_CXX_FLAGS`
(in `settings.json` and the configure task). That undefines `JUCE_DEBUG`, turning
`jassert` into a no-op, while the build stays a true MSVC Debug build
(unoptimised, full symbols) so step debugging is unaffected.

Trade-off: it also disables other `JUCE_DEBUG`-gated code (the memory-leak
detector and debug-only branches). To get assertions back, delete
`/DJUCE_FORCE_DEBUG=0` from both places and reconfigure.

**`/DJUCE_FORCE_DEBUG=0` does NOT disable debug symbols.** It is only a
preprocessor define controlling the `JUCE_DEBUG` macro — it has nothing to do
with symbol generation or optimisation, which are separate concerns:

| Concern | Controlled by | Affected by `JUCE_FORCE_DEBUG`? |
| --- | --- | --- |
| Debug symbols (PDB) | compiler `/Zi` + linker `/DEBUG` | No |
| Optimisation | `/Od` (off) vs `/O2` (on) | No |
| Runtime checks | `/RTC1` | No |
| JUCE assertions / leak detector / `#if JUCE_DEBUG` code | the `JUCE_DEBUG` macro | Yes — this is all it touches |

`/Zi`, `/Od` and `/RTC1` come from CMake's **Debug** configuration
(`CMAKE_CXX_FLAGS_DEBUG = /Zi /Ob0 /Od /RTC1`) and the Debug linker flags. You are
still building the Debug config, so JUCE (`juce.lib`) is compiled unoptimised and
with a full PDB exactly as before. You keep:

- Full PDB symbols for JUCE and everything else.
- Breakpoints **inside** JUCE source, stepping into JUCE functions, variable
  inspection.
- Unoptimised code (accurate stepping, no inlined-away locals).

In short, it changes *what the code does at runtime*, not *how debuggable the
binary is* — you can still set a breakpoint in `juce_File.cpp` and step through it
line by line.

> Changing a global compile flag forces a **full rebuild**. Delete `build/` (or
> reconfigure) so the new flag is applied to every translation unit.
>
> Lightweight alternative (no rebuild): use **Run Without Debugging**
> (`Ctrl+F5`) — assertions don't break a process that has no debugger attached —
> and use **Attach to process** only when you actually need to set breakpoints.

## Using Visual Studio 2019

Replace `"Visual Studio 17 2022"` with `"Visual Studio 16 2019"` in **both**
`settings.json` (`cmake.generator`) and `tasks.json` (the `-G` arg of the
configure task).

## Note: `.vscode/` is gitignored

The repository's `.gitignore` ignores `.vscode/`, so these files are local to your
checkout and won't be committed. If you want to share them with the team, either
remove the `.vscode/` line from `.gitignore` or force-add the files
(`git add -f .vscode/`).
