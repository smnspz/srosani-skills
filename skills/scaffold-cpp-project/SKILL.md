---
name: scaffold-cpp-project
description: Scaffold a new C++ project from scratch with Conan for packages, CMake with four presets (debug, release, debugSanitize, releaseSanitize), the clang tooling trio for editor support, and pyright pointed at the Conan virtual environment. Use when creating a new C++ project, setting up a C++ build system, or adding Conan, CMake preset, clang-format/clang-tidy/clangd, or pyright configuration.
---

# Scaffold a C++ project

This skill scaffolds a new C++ project from scratch: Conan for packages, CMake for
the build, the clang tooling trio for editor support, pyright for `conanfile.py`,
and four CMake presets.

Follow the process below in order; each step ends on a checkable condition. The
sections after it are the reference each step draws on.

## Process

1. **Create the repository skeleton.** Directories `core/{include,src}`,
   `app/{include,src}`, `tests/`, `cmake/`, `conan/{profiles,recipes}`, and a
   `.gitignore` covering `build/`, `CMakeUserPresets.json`, `conan.lock`, editor
   folders, and `.DS_Store`. Done when the tree matches [Shape](#shape).
2. **Write `conanfile.py`.** Settings, options mirroring the CMake toggles,
   `exports_sources`, `layout()`, `requirements()`, and `generate()` with the
   compiler guard. Done when `conan install . -pr:a conan/profiles/<profile> -s build_type=Debug --build=missing`
   succeeds and writes `build/debug/generators/conan_toolchain.cmake`.
3. **Write the `conan/profiles/<profile>`.** `include(default)`, then the
   `[settings]` compiler block and the `[conf]`
   `tools.build:compiler_executables` pointing at the intended compiler binaries.
   Done when the toolchain file names that compiler, not the system default.
4. **Add the CMake helpers.** `CompilerWarnings.cmake` and `Sanitizers.cmake`,
   each exposing one function. Done when a target can call
   `my_project_set_warnings` and `my_project_enable_sanitizers` resolves.
5. **Write `CMakePresets.json`.** The hidden `base` plus the four presets, their
   build presets, and their test presets, each `toolchainFile` pointing at its
   build directory.
6. **Write the top-level and layer `CMakeLists.txt`.** Core library with alias,
   header `FILE_SET`, and `cxx_std_20`; app executable linking core and the
   Conan packages; tests behind their option. Done when all four presets
   configure and `cmake --build --preset debug` produces the executable.
7. **Write the clang tooling.** `.clang-format`, `.clang-tidy`, `.clangd`, and
   `.editorconfig`. Done when `clang-format --dry-run --Werror` passes on the
   sources and clangd resolves symbols with no missing-compile-commands warning.
8. **Write `pyrightconfig.json`.** Point `venvPath`/`venv` at Conan's environment
   on the target machine. Done when pyright reports no unresolved `conan` import
   in `conanfile.py`.
9. **Add the sanitize presets' folder conf** to the install commands and confirm
   they land in `build/debug-sanitize` and `build/release-sanitize`. Done when
   `cmake --preset debugSanitize` and `cmake --preset releaseSanitize` configure
   from their own generated toolchains.
10. **Add tests.** `tests/CMakeLists.txt` with `catch_discover_tests`. Done when
    `ctest --preset debug` runs at least one case.

## Shape

A project is a small set of layers, each a CMake target, each with one job.

| Path | Purpose |
| --- | --- |
| `core/` | The pure logic library. No GUI, no I/O, no threads, fully unit-tested. |
| `app/` | The executable shell: window, entry point, bindings to the UI. |
| `tests/` | Catch2 tests for `core`. |
| `cmake/` | Build helpers as `.cmake` modules: warnings, sanitizers, asset embedding. |
| `conan/` | `profiles/` for the compiler, `recipes/` for packages not on Conan Center. |
| `frontend/` | Optional: a UI bundle, built by pnpm and embedded into the binary. |

The dependency direction is one-way: `app` links `core`, `tests` links `core`,
and `core` links nothing of the project's own. Keep it that way — it is what
makes the logic testable without a window.

## Package management: Conan

`conanfile.py` is the manifest. It declares what the project is, what it needs,
and how the CMake toolchain is generated.

- **Settings and options.** `settings = "os", "arch", "compiler", "build_type"`.
  Mirror the CMake feature toggles as Conan options with matching defaults, so
  `conan install -o build_tests=False` and the CMake cache agree.
- **`exports_sources`.** List every file the recipe's own `build()` needs.
  A file missing here is missing in `conan create`.
- **`layout()`.** Call `cmake_layout(self)` and set
  `self.folders.build_folder_vars = ["settings.build_type"]` so each build type
  gets its own generator directory (`build/debug`, `build/release`). See
  [Presets](#presets).
- **`requirements()`.** One `self.requires(...)` per dependency, pinned to an
  exact version. Test-only dependencies go through `self.test_requires(...)`.
- **`generate()`.** Build the `CMakeToolchain` and `CMakeDeps`, and push each
  option into the toolchain with
  `toolchain.variables["MY_OPTION"] = bool(self.options.my_option)`.

Dependencies are consumed in CMake through `find_package(<pkg> CONFIG REQUIRED)`
and linked as `<pkg>::<pkg>`; Conan's `CMakeDeps` generates those config files.
Never hardcode a library path.

**A package not on Conan Center gets an in-repo recipe** under
`conan/recipes/<name>/all/conanfile.py`. It is built into the local cache once
with `conan create conan/recipes/<name>/all --version <v> -pr:a conan/profiles/<profile>`.
A header-only package typically suppresses its generated CMake config
(`cpp_info.set_property("cmake_find_mode", "none")`) and exposes its own
`lib/cmake` directory instead, so the package's own CMake config can resolve the
platform libraries `CMakeDeps` cannot express.

**Guard the silent compiler fallback.** In `generate()`, warn when
`self.settings.compiler` is not the intended one. Installing without the profile
otherwise builds with the system compiler and overwrites the toolchain in the
same build directory — a failure that is invisible until something subtle breaks.

## Build system: CMake

CMake 3.25 or newer, generator Ninja, target-based throughout.

The top-level `CMakeLists.txt` does five things in order:

1. `project(... VERSION ... LANGUAGES CXX)`.
2. `list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")` and
   `include()` each helper module.
3. Declare `option()`s for every toggle, with defaults.
4. `find_package(... CONFIG REQUIRED)` for each Conan dependency.
5. `add_subdirectory()` each layer, tests behind their option.

A compact skeleton:

```cmake
cmake_minimum_required(VERSION 3.25)

project(my_project VERSION 0.1.0 DESCRIPTION "..." LANGUAGES CXX)

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
include(CompilerWarnings)
include(Sanitizers)

option(MY_PROJECT_BUILD_TESTS "Build the unit tests" ON)
option(MY_PROJECT_ENABLE_SANITIZERS "Build with AddressSanitizer and UndefinedBehaviorSanitizer" OFF)
option(MY_PROJECT_WARNINGS_AS_ERRORS "Treat compiler warnings as errors" ON)

set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")

find_package(<pkg> CONFIG REQUIRED)

if(MY_PROJECT_ENABLE_SANITIZERS)
    my_project_enable_sanitizers()
endif()

add_subdirectory(core)
add_subdirectory(app)

if(MY_PROJECT_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()
```

Three rules the layers follow:

- **The standard lives on the core target**, not in a global variable:
  `target_compile_features(my_project_core PUBLIC cxx_std_20)`. A global
  `CMAKE_CXX_STANDARD` fights the Conan toolchain, which derives the standard
  from the profile's `compiler.cppstd` and warns when the two disagree.
- **Headers are exported through a `FILE_SET`**, so consumers get the include
  directory without a manual `target_include_directories`:

  ```cmake
  add_library(my_project_core STATIC)
  add_library(my_project::core ALIAS my_project_core)

  target_sources(my_project_core
      PRIVATE src/Thing.cpp
      PUBLIC
          FILE_SET headers
          TYPE HEADERS
          BASE_DIRS include
          FILES include/my_project/Thing.hpp)

  target_compile_features(my_project_core PUBLIC cxx_std_20)
  my_project_set_warnings(my_project_core)
  ```

- **Warnings are shared through one function**, `my_project_set_warnings(target)`,
  in `cmake/CompilerWarnings.cmake`. It applies the common warning set to every
  target and adds `-Werror` when `MY_PROJECT_WARNINGS_AS_ERRORS` is on. Never
  copy the flag list into a layer.

`cmake/Sanitizers.cmake` provides `my_project_enable_sanitizers()`, called once
from the top level so it reaches every target including tests. It adds
`-fsanitize=address,undefined` as compile and link options rather than through a
Conan profile, so dependencies stay uninstrumented. It errors out under MSVC.

The four-preset scheme runs sanitizers under Release too, so do not warn on a
non-Debug build type here — a Debug-only warning would fire for `releaseSanitize`
and train you to ignore it.

## Presets

Four configure presets are the minimum. Each is a build type crossed with the
sanitizer toggle:

| Preset | Build type | Sanitizers | Build directory |
| --- | --- | --- | --- |
| `debug` | Debug | off | `build/debug` |
| `release` | Release | off | `build/release` |
| `debugSanitize` | Debug | on | `build/debug-sanitize` |
| `releaseSanitize` | Release | on | `build/release-sanitize` |

`CMakePresets.json` holds them; a hidden `base` preset carries the generator and
the shared cache variables.

```json
{
  "version": 6,
  "cmakeMinimumRequired": { "major": 3, "minor": 25, "patch": 0 },
  "configurePresets": [
    {
      "name": "base",
      "hidden": true,
      "generator": "Ninja",
      "cacheVariables": { "CMAKE_EXPORT_COMPILE_COMMANDS": "ON" }
    },
    {
      "name": "debug",
      "inherits": "base",
      "binaryDir": "${sourceDir}/build/debug",
      "toolchainFile": "${sourceDir}/build/debug/generators/conan_toolchain.cmake",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "MY_PROJECT_ENABLE_SANITIZERS": "OFF",
        "MY_PROJECT_WARNINGS_AS_ERRORS": "ON"
      }
    },
    {
      "name": "release",
      "inherits": "base",
      "binaryDir": "${sourceDir}/build/release",
      "toolchainFile": "${sourceDir}/build/release/generators/conan_toolchain.cmake",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release",
        "MY_PROJECT_ENABLE_SANITIZERS": "OFF",
        "MY_PROJECT_WARNINGS_AS_ERRORS": "ON"
      }
    },
    {
      "name": "debugSanitize",
      "inherits": "base",
      "binaryDir": "${sourceDir}/build/debug-sanitize",
      "toolchainFile": "${sourceDir}/build/debug-sanitize/generators/conan_toolchain.cmake",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "MY_PROJECT_ENABLE_SANITIZERS": "ON",
        "MY_PROJECT_WARNINGS_AS_ERRORS": "ON"
      }
    },
    {
      "name": "releaseSanitize",
      "inherits": "base",
      "binaryDir": "${sourceDir}/build/release-sanitize",
      "toolchainFile": "${sourceDir}/build/release-sanitize/generators/conan_toolchain.cmake",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release",
        "MY_PROJECT_ENABLE_SANITIZERS": "ON",
        "MY_PROJECT_WARNINGS_AS_ERRORS": "ON"
      }
    }
  ],
  "buildPresets": [
    { "name": "debug", "configurePreset": "debug" },
    { "name": "release", "configurePreset": "release" },
    { "name": "debugSanitize", "configurePreset": "debugSanitize" },
    { "name": "releaseSanitize", "configurePreset": "releaseSanitize" }
  ],
  "testPresets": [
    { "name": "debug", "configurePreset": "debug", "output": { "outputOnFailure": true } },
    { "name": "release", "configurePreset": "release", "output": { "outputOnFailure": true } },
    {
      "name": "debugSanitize",
      "configurePreset": "debugSanitize",
      "output": { "outputOnFailure": true },
      "environment": {
        "ASAN_OPTIONS": "halt_on_error=1",
        "UBSAN_OPTIONS": "halt_on_error=1:print_stacktrace=1"
      }
    },
    {
      "name": "releaseSanitize",
      "configurePreset": "releaseSanitize",
      "output": { "outputOnFailure": true },
      "environment": {
        "ASAN_OPTIONS": "halt_on_error=1",
        "UBSAN_OPTIONS": "halt_on_error=1:print_stacktrace=1"
      }
    }
  ]
}
```

**The `conan install` must run before `cmake --preset`**, once per preset, because
the toolchain file the preset points at is generated per build directory:

```sh
conan install . -pr:a conan/profiles/<profile> -s build_type=Debug   --build=missing
conan install . -pr:a conan/profiles/<profile> -s build_type=Release --build=missing

# The two sanitize presets share their build types with debug/release, so they
# need a distinct generator folder. The conf below makes Conan write to
# build/debug-sanitize and build/release-sanitize.
conan install . -pr:a conan/profiles/<profile> -s build_type=Debug --build=missing \
  -c 'tools.cmake.cmake_layout:build_folder_vars=["settings.build_type","const.sanitize"]'
conan install . -pr:a conan/profiles/<profile> -s build_type=Release --build=missing \
  -c 'tools.cmake.cmake_layout:build_folder_vars=["settings.build_type","const.sanitize"]'

cmake --preset debug && cmake --build --preset debug
```

The folder-name rule: Conan lowercases each `build_folder_vars` value and joins
them with `-`. `["settings.build_type","const.sanitize"]` on a Debug install
yields `debug-sanitize`, which is why the sanitize presets' `binaryDir` is
`build/debug-sanitize`. Reordering the list yields `sanitize-debug` instead —
keep the preset's `binaryDir` and the conf in agreement.

`conan install` also writes a root `CMakeUserPresets.json` that includes the
generated presets. Add it to `.gitignore`; it is machine-local.

`--build=missing` compiles any dependency without a prebuilt binary for the
requested compiler/standard/build-type combination. Expect it for a
`test_requires` like Catch2, which is a compiled library.

## Editor tooling: clangd, clang-format, clang-tidy

The clang tooling trio replaces a language server, a formatter, and a linter.
All three read the `compile_commands.json` that `CMAKE_EXPORT_COMPILE_COMMANDS=ON`
writes into each preset's build directory.

**`.clangd`** points clangd at one preset's database, because clangd's search
does not descend into `build/<preset>/`:

```yaml
CompileFlags:
  CompilationDatabase: build/debug

Diagnostics:
  UnusedIncludes: Strict

InlayHints:
  DeducedTypes: true
  ParameterNames: true

Documentation:
  CommentFormat: Doxygen
```

Point `CompilationDatabase` at `build/release` or `build/debug-sanitize` to
follow a different preset. `CommentFormat: Doxygen` is what makes hover render
`\brief`, `\param`, and `\return` as sections.

**`.clang-format`** is the formatting source of truth. It derives from `LLVM` and
sets the project's choices: 4-space indent, no tabs, `ColumnLimit: 0` so the
author's line breaks are kept, Allman braces, no argument or parameter
bin-packing, left-aligned pointers and references, and system headers grouped
before project headers.

```yaml
---
Language: Cpp
BasedOnStyle: LLVM

Standard: c++20
IndentWidth: 4
TabWidth: 4
UseTab: Never
# 0 disables the limit: keep the author's line breaks, never wrap to fit
ColumnLimit: 0
NamespaceIndentation: None

AccessModifierOffset: -4
EmptyLineBeforeAccessModifier: Always
SeparateDefinitionBlocks: Always

BreakBeforeBraces: Allman
BreakConstructorInitializers: AfterColon
ConstructorInitializerIndentWidth: 4
AllowShortFunctionsOnASingleLine: Inline
AllowShortIfStatementsOnASingleLine: Never
AllowShortLoopsOnASingleLine: false
AlwaysBreakTemplateDeclarations: Yes

BinPackArguments: false
BinPackParameters: false

DerivePointerAlignment: false
PointerAlignment: Left
ReferenceAlignment: Left

FixNamespaceComments: true
SortIncludes: CaseSensitive
IncludeBlocks: Regroup
IncludeCategories:
  - Regex: '^<.*>'
    Priority: 1
  - Regex: '^".*"'
    Priority: 2

SpaceBeforeParens: ControlStatements
SpaceBeforeCpp11BracedList: false
...
```

**`.clang-tidy`** is the linting source of truth. Enable the broad families and
subtract the noisy ones:

```yaml
Checks: >
  bugprone-*, clang-analyzer-*, cppcoreguidelines-*, misc-*, modernize-*,
  performance-*, portability-*, readability-*,
  -cppcoreguidelines-avoid-magic-numbers,
  -cppcoreguidelines-pro-bounds-array-to-pointer-decay,
  -cppcoreguidelines-pro-bounds-pointer-arithmetic,
  -cppcoreguidelines-pro-type-reinterpret-cast,
  -misc-non-private-member-variables-in-classes,
  -modernize-use-trailing-return-type,
  -readability-identifier-length,
  -readability-magic-numbers
WarningsAsErrors: ''
HeaderFilterRegex: '^.*/(core|app)/(include|src)/.*\.(hpp|cpp)$'
FormatStyle: file
```

`FormatStyle: file` makes clang-tidy use the same `.clang-format`. `HeaderFilterRegex`
scopes findings to the project's own headers, keeping third-party noise out.

Run them directly when needed:

```sh
clang-format -i core/src/*.cpp app/src/*.cpp
clang-tidy -p build/debug core/src/*.cpp app/src/*.cpp
```

**`.editorconfig`** covers the files the clang tools do not: 4-space indent by
default, 2-space for JSON/YAML/Markdown/HTML/CSS and for TS/JS, LF endings, a
final newline, and trailing-whitespace trimming.

## Python tooling: pyright

`conanfile.py` and the recipes are Python, so point pyright at Conan's own
virtual environment. That is what resolves `from conan import ConanFile` and
silences the unknown-import noise without stubbing anything.

```json
{
  "venvPath": "<directory-containing-the-environment>",
  "venv": "<environment-name>",
  "reportAttributeAccessIssue": "none",
  "reportOptionalCall": "none",
  "reportOptionalSubscript": "none",
  "reportCallIssue": "none",
  "reportArgumentType": "none"
}
```

`venvPath` is the directory that *contains* the environment; `venv` is the
environment folder under it, the one holding `pyvenv.cfg` and `bin/python`.

To find the environment that owns the `conan` launcher, read the interpreter from
its shebang and ask that interpreter for its prefix — the prefix is the
environment. Split it into `venvPath` (the parent) and `venv` (the basename):

```sh
# The conan launcher's shebang names the interpreter it runs on
head -1 "$(command -v conan)"

# That interpreter's prefix is the environment
"$(head -1 "$(command -v conan)" | sed 's/^#!//')" -c "import sys; print(sys.prefix)"
```

Keep the `report*` relaxations: Conan's stubs are dynamic, and these five checks
are the ones that fire on correct code.

## Tests

Catch2 through Conan, wired with `catch_discover_tests` so each test case becomes
a CTest entry:

```cmake
find_package(Catch2 3 CONFIG REQUIRED)

add_executable(my_project_tests ThingTest.cpp)
target_link_libraries(my_project_tests PRIVATE my_project::core Catch2::Catch2WithMain)
my_project_set_warnings(my_project_tests)

include(Catch)
catch_discover_tests(my_project_tests)
```

Run them per preset:

```sh
ctest --preset debug
ctest --preset release
ctest --preset debugSanitize
```

On macOS, AddressSanitizer's leak detector is unavailable, so the sanitize test
presets set only `halt_on_error`. Adding `detect_leaks=1` aborts before the first
test runs; add it back on Linux.

## Optional: embedding a frontend

If the app ships a UI bundle, build it with pnpm and embed it into the binary so
nothing is read from disk or the network at runtime. For the frontend's pnpm,
Node, and TypeScript conventions, activate the `js-ts-best-practices` skill
before writing any frontend code.

Two helpers do the work:

- `cmake/EmbedFrontend.cmake` runs `pnpm install --frozen-lockfile` (or
  `pnpm install` without a lockfile) then `pnpm run build` as custom commands,
  and calls the generator script. Guard the case where pnpm is absent, and offer
  a fallback asset so the native side can build without a Node toolchain.
- `cmake/GenerateAssetHeader.cmake` turns the bundle into a C++ header.

Two details decide whether the embedding survives `-Werror`:

- **Emit a byte array, not a string literal.** The C++ standard only requires
  compilers to support 65536-character literals; clang's `-Woverlength-strings`
  rejects anything longer. A few-hundred-kilobyte bundle cannot use one.
- **Do not NUL-terminate the array**, so a `std::string_view` over it spans
  exactly the file's contents. Use `unsigned char` elements, because `char` may
  be signed and byte values above 127 would not be representable.

## Gotchas

- **Installing without the profile silently uses the system compiler** and
  overwrites the intended toolchain in the same build directory. The
  `generate()` warning is the only signal; keep it.
- **Sanitize presets collide with plain presets** unless the extra
  `build_folder_vars` conf is passed, because they share a build type. The
  `binaryDir` in the preset and the conf must produce the same folder name.
- **`CMAKE_CXX_STANDARD` as a global fights the Conan toolchain.** Set the
  standard on the target instead.
- **A `BUILD_FRONTEND`-style toggle is a CMake cache variable**, so switching it
  requires deleting the build directory; a plain reconfigure keeps the old value.
- **A Conan `layout()` `build_folder_vars` entry is lowercased** before it names
  a folder.
- **pyright's `venvPath` is the parent**, not the environment itself; a wrong
  pair yields silently empty resolution.
