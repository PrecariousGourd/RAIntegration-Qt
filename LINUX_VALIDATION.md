# Linux milestone validation

Verified on 2026-11-27 in a Linux x86_64 environment with GCC/G++ 14.2.0,
C++17, CMake 4.4.5, Ninja 1.13.2, and Qt 6.8.3.

This records the tested scope of the first native Linux milestone. It is not a
full RAIntegration compatibility certification.

## Results

| Configuration | Result |
| --- | --- |
| Native core, Debug | 5/5 CTest entries passed; 14/14 direct regression functions passed |
| Native core, Release (`-O3 -DNDEBUG`) | 5/5 CTest entries passed; 14/14 direct regression functions passed |
| Native core, Release with AddressSanitizer and UndefinedBehaviorSanitizer | 5/5 CTest entries passed; 14/14 direct regression functions passed |
| Native Qt editor, Debug | 7/7 CTest entries passed, including the core tests, snapshot backend, and Qt smoke test |
| Final UI layout adjustment | Both editor CTest entries rerun and passed; new screenshot inspected |

Every configuration of the core builds all **38 upstream DevKit translation
units**, matching `src/devkit/RADevKit.vcxproj`, and the pinned rcheevos library.
The whole-archive check links every object from both libraries into a native
executable and runs it. The original submodules remain unchanged.

The tests are functional regressions for the boundaries affected by this port.
They are not an exhaustive audit of the DevKit or all achievement expressions.

## What the tests cover

The portable executable has 14 regression functions, grouped into these three
CTest entries:

- `radevkit.unicode`: UTF-8 conversion, native wide-string boundaries, embedded
  NUL, malformed sequences, mixed string and number formatting, line endings,
  fixed hash results, Unicode filenames, and byte-exact UTF-8 text round trips.
- `radevkit.memory`: typed little endian and big endian reads, typed writes,
  adjacent data preservation, reads across memory blocks, and independent
  captured snapshots.
- `radevkit.achievement`: actual achievement model cache serialization and
  parsing, Unicode and escaped content, legacy/truncated input, and actual
  rcheevos evaluation through the DevKit memory context.

Two separate core entries verify additional porting risks:

- `radevkit.link_all`: forces every DevKit and rcheevos object into one linked
  executable, exposing unresolved symbols that ordinary static linking can hide.
- `radevkit.model_registry_lifetime`: exercises static property registration
  across translation units and destruction at process shutdown.

The Qt-enabled build adds:

- `linux_editor.snapshot`: five regression functions covering the builder's
  scoped service binding and restoration, real evaluation of its generated
  condition, full expression consumption, Delta/Prior history resets, unrelated
  snapshot replacement, and recovery after an invalid memory read.
- `linux_editor_smoke`: creates real Qt widgets, loads synthetic memory, checks
  endian reads and displayed hex bytes, compiles and evaluates a definition,
  exercises false-to-true activation, checks edit invalidation and bounds, and
  replaces the example with a one-byte file while an invalid address is entered.

The screenshot in `docs/linux-port/editor-demo.png` was rendered from the running
Qt application using the offscreen platform plugin. All 16 hex columns, controls,
source labeling, and the synthetic-fixture indication were visually checked.
This does not establish mouse/keyboard behavior under every desktop compositor.

## Defects found and fixed

1. **Shutdown use after free:** a namespace-static property registry could be
   destroyed before registered static properties in other translation units.
   Release testing exposed the crash; AddressSanitizer identified the invalid
   access. Initializing the registry on first property construction fixes its
   destruction order. The dedicated regression now passes.
2. **Signed overflow:** DJB2 hashing and asset state packing used signed
   arithmetic for intentional wraparound. These operations now use defined
   unsigned arithmetic and preserve the existing signed result representation.
   Fixed-value hash fixtures and achievement tests pass with fatal UBSan checks.
3. **Snapshot history retention:** resetting trigger state did not clear memory
   reference history. Reset now reconstructs the runtime around the retained
   definition; Delta/Prior reset and invalid-read recovery regressions pass.
4. **Partial expression parsing:** the runtime accepted a valid prefix followed
   by extra input. A preparse with the pinned parser now requires complete
   consumption. Garbage and embedded-newline cases are rejected while valid
   16-bit space syntax remains supported.
5. **Stale display after short-file loading:** typed reads could fail before the
   hex table refreshed. File loading now handles an invalid previous address,
   and the byte grid renders independently of typed-value bounds.

## Reproduce sanitizer checks

From the source directory, with a compiler supporting these sanitizers:

```sh
cmake -S . -B build-sanitized -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_FLAGS="-fsanitize=address,undefined -g -fno-omit-frame-pointer" \
  -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined -g -fno-omit-frame-pointer"
cmake --build build-sanitized --parallel
ASAN_OPTIONS=detect_leaks=0 \
UBSAN_OPTIONS=halt_on_error=1:print_stacktrace=1 \
ctest --test-dir build-sanitized --output-on-failure
```

LeakSanitizer could not operate in this execution environment and exited with
its ptrace diagnostic. The reported passing sanitizer run disables leak
detection only. AddressSanitizer and fatal UndefinedBehaviorSanitizer checks
remain enabled. **Leak freedom has not been verified.** A local environment
without that restriction can enable leak detection separately.

## Build environment notes

The Qt check used the official Qt 6.8.3 Linux SDK's QtBase and matching ICU 73
archive, with their checksums verified against the official archive metadata.
OpenGL headers were supplied from libglvnd and linked to the installed runtime
libraries. These were environment setup dependencies, not changes to the port's
normal build contract, and they are not included in the source package.

The application was executed and rendered offscreen. The core was also built
without Qt. The supported setup instructions for this milestone are in
`LINUX_PORT.md`; a normal distribution Qt development package avoids the custom
SDK paths used by this execution environment.

## Explicitly unverified

- Windows/MSVC builds and the original Visual Studio test suite.
- The native Windows UTF-16 conversion branch; this environment ran the Linux
  UTF-32 branch. The portable tests contain the appropriate platform branches.
- Linux ARM, macOS, and other compiler or Qt versions.
- Interactive X11/Wayland desktop behavior and deployment packaging.
- The complete original RAIntegration UI, service integration, and host ABI.
- A live PCSX2 connection, real SSX On Tour captures, or game-specific unlock
  conditions and frame timing.

The next milestone is a native PCSX2 development bridge and validation against
real game transitions. See `LINUX_PORT.md` for that boundary.
