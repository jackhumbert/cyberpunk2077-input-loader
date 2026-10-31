# Input Loader

Cyberpunk 2077 RED4ext plugin: merges every `r6/input/*.xml` (and plugin-registered xml files) into the game's input config and writes the result to `r6/cache/`, plus `engine/config/platform/pc/input_loader.ini` so the game loads it. C++ only, no redscript, no hooks. Shipped under `red4ext/plugins/input_loader/`.

Sibling repos with the same build/release shape: `../flight_control` (Let There Be Flight; its CLAUDE.md has the full detail), `../mod_settings`, `../in_world_navigation`. LTBF and Mod Settings depend on this plugin's `InputLoader.hpp` API (`include/`).

## Layout

- `src/` - `Main.cpp` (entry, merge logic), `IO/`, `Utils.*`. `include/InputLoader.hpp` is the public header other plugins use.
- `fallback/` - vanilla copies of the game's `r6/config` xmls, installed to `r6/cache` (the plugin overwrites them at load; they cover the case where it fails to load, since the ini points the game at `r6/cache`), and `placeholder_inputUserMappings.xml`, installed to `red4ext/plugins/input_loader/inputUserMappings.xml`. Neither is read by the plugin. They exist because the released Vortex Cyberpunk extension (v0.12.1) only installs Input Loader when the zip has exactly that file set; v0.2.4 shipped without them and Vortex refused it. The extension's `main` (2026-09-01) detects Input Loader by the DLL alone, so these can go once a release of it ships. The plugin-folder file is a commented placeholder, not a vanilla copy, because users used to copy that one over `r6/config`.
- `src/Main.cpp` holds `vanillaContexts`/`vanillaMappings`, a size + SHA-256 table of the game's `r6/config` xmls per patch, and warns at startup when a base file is not on it (another mod overwrote it, or a new patch).
- `deps/` - submodules: `red4ext.sdk` (jackhumbert fork, `new-types`), `cyberpunk_cmake`, `pugixml`, `spdlog`, `detours`. `CMAKE_POLICY_VERSION_MINIMUM` is set because pugixml/detours declare pre-3.5 minimums.
- `game_dir/`, `game_dir_debug/` build outputs zipped for release.

## Build

MSVC 2022 + Ninja + CMake 3.24+ (VS dev shell):

```
cmake -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo -G Ninja
cmake --build build
cmake --install build
```

## Startup order

Everything is merged synchronously in `Main(Load)`, and `Add()` merges on arrival for plugins that load later. RED4ext loads all plugins before the game's state machine starts, but its game-state callbacks are too late: plugin `BaseInitialization` OnEnter runs after the game's own `CBaseInitializationState::OnEnter` (which reads the options ini), and OnExit fires roughly 50 s after plugin load, after the game has read `r6/cache`. Merging only in OnExit was why fresh installs needed a second launch. The OnExit callback is kept only as a refresh.

## Versioning gotcha

Until 2026-09-13 `CMakeLists.txt` hardcoded `project(input_loader VERSION 0.1.1)`, so every release's `Query()` reported 0.1.1 and dependents (LTBF) had to keep their floor at 0.1.1. It now derives the version from the git tag (`configure_version_from_git`), so the next tag is the first release that reports its real version; dependents can raise their floors only after that release ships.

## Updating for a game patch

1. No address hashes to check (`check_hashes.py` from the shared game tools, see `CLAUDE.local.md`, confirms zero).
2. Add the new `r6/config/inputContexts.xml` / `inputUserMappings.xml` size and SHA-256 (`Get-FileHash` on a verified install) to the vanilla table in `src/Main.cpp`; otherwise every user gets the "not a known vanilla file" warning. Copy the same two files into `fallback/`.
3. Bump `deps/red4ext.sdk` and `deps/cyberpunk_cmake` to the commits that know the patch (do the SDK work in `flight_control` first).
4. Build, install, launch and run the smoke test, only through `../cp2077_tools` (the one way to test, see `E:\src\CLAUDE.md`):

   ```
   python ../cp2077_tools/game.py run "<title>" --purpose "input_loader smoke" --install --launch --scripts ../cp2077_tools/mods/input_loader --files r6/input/claude_input_loader_test.xml=../cp2077_tools/mods/input_loader/claude_input_loader_test.xml -- python ../cp2077_tools/mods/input_loader/smoke.py --out <dir>
   ```

   It checks that the log recognises the vanilla base files, that a test `r6/input` file is merged into
   `r6/cache`, and that its action fires on F13 in game (a tap and a hold). It prints pass or fail per
   step, and the test files come out after the run. Leave out `--install` to test what is installed.
5. Tag.

State on 2026-09-13: v0.2.3 (built for 2.30) works on game 2.31; pins bumped to the 2.31 SDK.

State on 2026-10-25: game 2.5 vanilla xml hashes added. 2.5 adds entries (mod browser, touch/gyro/JCMS, `*_Switch_Legacy`, autodrive combat contexts) but no new tags or attributes, so the merge is unchanged; `deps/red4ext.sdk` bumped to the 2.5 `new-types` (732300b6) so CMake accepts a 2.5 game dir for `cmake --install`; `deps/cyberpunk_cmake` bumped to 9d97027 (2.5 floors, RED4ext 1.31). Released as v0.2.4, then v0.2.5 to restore the Vortex file layout (`fallback/`).

## Releases

Push a `vX.Y.Z` tag. `.github/workflows/release.yaml` builds, generates the changelog with git-cliff (`cliff.toml`, conventional commits), publishes the GitHub release, then uploads to Nexus mod 4575 (file id 2601067) via `Nexus-Mods/upload-action`. Needs the repo secret `NEXUSMODS_API_KEY`; the v3 mod id is resolved from the site id first. Full-depth checkout is required for the changelog.

## Conventions

- No em-dashes anywhere.
- Don't commit `build/`, `game_dir*/`, or `compile_commands.json`.
