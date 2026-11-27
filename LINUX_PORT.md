# Native Linux port — first milestone

This is an experimental, local port of the RAIntegration DevKit and a small
native Qt editor that operates on raw memory snapshots. It is a starting point
for a Linux achievement development workflow. It is not the complete
RAIntegration application or a replacement for the supported emulator DLL.

## What works in this milestone

- All 38 C++ source files in upstream's `src/devkit/RADevKit.vcxproj` build as a
  native C++17 library, exposed through the CMake target `RAIntegration::DevKit`.
- The pinned rcheevos runtime builds from its C sources.
- A native Qt 6 window opens raw RAM dumps, displays a hexadecimal grid, and
  reads 8-, 16-, 24-, and 32-bit values with the applicable byte order.
- Current, Delta, and Prior comparisons are serialized by the actual DevKit
  achievement logic serializer. The complete raw definition can also be edited,
  opened, and saved locally.
- The pinned rcheevos runtime parses a complete definition and evaluates one
  manual snapshot sample at a time. Text edits invalidate the compiled state.
- Loading an unrelated dump resets runtime history. An explicit checkbox
  allows sequential dumps from the same session to retain history.

There is no live emulator connection, authentication, service upload, unlock
submission, code-note synchronization, or full feature parity in this build.
The editor does not implement the RAIntegration/RAInterface host ABI.

![Native Qt prototype displaying its synthetic fixture](docs/linux-port/editor-demo.png)

The image above is captured from the running Linux application using Qt's
offscreen platform plugin. It is not a design mockup.

## Source provenance

Upstream repository: <https://github.com/RetroAchievements/RAIntegration>

Base commit: `09eb62c47ebe25109e4190aee27ffe2f6a2f6512`.

| Dependency | Pinned commit |
| --- | --- |
| GSL | `fbd20b8e8c52cba04dbc869cc9068a7800a5665d` |
| RAInterface | `1ff52caf30fb4f61570dd02bdfe5ee0296f5be2c` |
| RapidJSON | `f54b0e47a08782a6131cc3d60f94d038fa6e0a51` |
| rcheevos | `094616b0eb2c29140ffc9732d32c2b49ac9d7f8b` |

The source archive includes these dependency sources. Their original licenses
remain with the respective directories. RAIntegration's MIT license is in
`LICENSE.md`. Qt is an external build dependency and is not bundled in the
source archive.

## Build and run

Requirements: a C++17 compiler, CMake 3.24 or newer, Ninja or another CMake
generator, and Qt 6.2 or newer with Widgets development files. The native core
can be built without Qt. A Linux distribution's Qt development package normally
provides the required OpenGL development dependencies as well.

The commands below run from the source directory containing this file. If using
a Git checkout instead of the supplied source archive, initialize its pinned
dependencies first:

```sh
git submodule update --init --recursive
```

Build the editor and run its regression checks:

```sh
cmake -S . -B build-linux -G Ninja \
  -DCMAKE_BUILD_TYPE=Debug \
  -DRA_BUILD_QT_EDITOR=ON
cmake --build build-linux --parallel
ctest --test-dir build-linux --output-on-failure
./build-linux/tools/linux-editor/ra-linux-editor --demo
```

Open an existing raw dump directly:

```sh
./build-linux/tools/linux-editor/ra-linux-editor --dump /path/to/ram.bin
```

For a Qt SDK installed outside standard system paths, pass its installation
prefix to CMake with `-DCMAKE_PREFIX_PATH=/path/to/qt`.

Build and check only the native core:

```sh
cmake -S . -B build-core -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build-core --parallel
ctest --test-dir build-core --output-on-failure
```

The Qt smoke test uses the offscreen platform plugin, so the test run does not
require an interactive desktop. Launching the normal editor requires a working
Qt desktop platform plugin and a graphical session.

## Snapshot workflow and SSX On Tour

1. Open a raw RAM dump containing 1 byte to 64 MiB. Byte zero of the file is
   treated as emulated address zero; there is no header or base-address mapping.
   A compressed emulator save state is not a raw RAM dump.
2. Enter a hexadecimal address and choose a data size. Inspect reads through the
   real DevKit memory context. The hexadecimal grid remains readable even when
   the selected typed value would extend past the end of the dump.
3. Build a comparison or enter the complete achievement definition. Constants
   in the builder are decimal unless prefixed with `0x`.
4. Compile, then evaluate one sample. The runtime initially waits for a false
   sample before allowing a trigger. Each click advances one manual sample.
5. To compare ordered captures, enable **Keep history for next snapshot**, load
   the next dump, and evaluate once. Leave the checkbox disabled for unrelated
   captures. **Reset history** also clears Delta/Prior observations.

The example allocates 32 MiB of synthetic memory and places artificial values
on the project's candidate grid around `0x0053B338`. It is explicitly labeled
synthetic. It contains no captured game data and establishes no meaning for
those values in SSX On Tour.

For the PS2 project, the useful next step is obtaining an appropriately aligned
raw EE RAM capture or connecting to PCSX2. A frame can contain changes that are
absent from sparse snapshots, so manual snapshot results cannot validate live
timing, save/load behavior, achievement eligibility, or publishing readiness.

Definitions must contain one complete raw expression. Unconsumed text, embedded
newlines between conditions, embedded NUL bytes, and definitions over 64 KiB are
rejected. Underscores join conditions; a space after `0x` can be meaningful
16-bit operand syntax. Validation warnings remain visible. Evaluation that
requests memory outside the snapshot is rejected and its history discarded.

## Porting choices

### Reuse the DevKit

The CMake source list matches the existing DevKit project. The snapshot adapter
uses its `EmulatorMemoryContext` and `AchievementLogicSerializer`; achievement
model serialization and evaluation are also exercised by the core tests. This
keeps the implementation tied to upstream behavior rather than introducing a
second achievement expression language.

### Keep platform responsibilities separate

The experimental build defines `RA_DEVKIT_STANDALONE`. In this configuration,
the memory context asserts access from its constructing thread. The Qt prototype
constructs and accesses that context synchronously on its UI thread. The
existing Windows integration retains its original branch for checking the
emulator thread. A future PCSX2 bridge must sample/evaluate on the appropriate
emulator thread and marshal display updates to Qt.

For address serialization, the prototype temporarily binds its memory context
through the existing scoped service-override helper, then restores the previous
registration. This is a single-thread adapter for the development harness;
emulator integration needs an explicit service ownership and threading design.

Win32 presentation, desktop services, emulator exports, authentication bootstrap,
and the RAInterface DLL loader are outside the standalone library target.
Compiling the DevKit alone does not make a shared library drop-in compatible
with an emulator.

### Native text and filesystem behavior

Portable implementations replace MSVC-only annotations, intrinsics, and template
specializations where the DevKit needs them. Unicode conversion handles native
UTF-16 `wchar_t` on Windows and UTF-32 `wchar_t` on Linux. It preserves embedded
NUL in length-delimited strings and replaces malformed sequences with U+FFFD.
The build does not use `-fshort-wchar`.

The pinned RapidJSON headers contain an assignment operator that writes const
members and is rejected by GCC. CMake copies the headers into the build
directory and deletes that unusable operator there. The original submodule is
unchanged. An explicit check stops configuration if the relevant dependency
code changes and needs a fresh review.

The port also corrects static registry lifetime and signed arithmetic issues
found while running the focused tests with optimization and sanitizers.

## Validation scope

See `LINUX_VALIDATION.md` for the actual configurations and results of this
milestone. The portable regression suite covers Unicode/string handling,
filesystem text round trips, memory operations, achievement serialization and
runtime behavior. A separate link check forces every DevKit and rcheevos object
into one executable to detect unresolved platform dependencies that a normal
static-library link could hide.

The original Microsoft Visual Studio unit-test suite has not been ported or
executed here. This is not a claim of full DevKit behavioral coverage. Windows,
Linux ARM, interactive Wayland/X11 operation, and live PCSX2 behavior require
their own verification.

## Next implementation milestone

Integrate a read-only native PCSX2 development bridge: game identity and memory
map, emulator-thread frame callbacks, pause/reset/load-state events, and a Qt
update boundary. Verify an SSX candidate address against real game transitions
before expanding the editor. Memory search, bookmarks/code notes, full asset
editing, local cache compatibility, service integration, and Windows regression
coverage follow as separate pieces of the full port.
