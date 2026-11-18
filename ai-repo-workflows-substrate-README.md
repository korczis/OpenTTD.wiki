
# Working in OpenTTD's own code

`src/`, `regression/` and the build system are the system under test (ADR 0001). Upstream's
technical constraints bind every change here, and its contribution process does not.

## Rules that apply

- `project.game-state-mutates-only-through-commands`: every player, script or network mutation
  goes through a registered command; handlers stay deterministic.
- `project.savegame-fields-are-version-gated`: no saved field is removed, reordered or
  renumbered.
- `project.research-code-is-gated-and-labelled`: research hooks compile only under
  `OPTION_RESEARCH_INSTRUMENTATION` (see `cmake/Options.cmake`).
- `project.never-report-unrun-validation-as-pass`: validate with `tools/gate.sh` at the tier the
  change needs.

## Subsystem maps

Each subsystem has a map below this directory whose `tracks` attach it to the files it owns:
`majordomus context resolve <path>` adds the right one to this document, so a worker reads the map
of what it is about to change and no other (skill `load-focused-context-for-a-change`). Every
`path:Symbol` a map cites is checked by `tools/knowledge/refs check`, and
`tools/knowledge/refs impact <range>` names the maps a diff makes stale. A **[fork]** bullet marks
fork code; everything else is upstream OpenTTD as read at the commit the map states.

<!-- surfaces:begin docs-index dir=.ai/repo/workflows/substrate depth=2 -->
| Document | What it is |
|---|---|
| [Build and packaging: CMake options, add_files source lists, generated sources, version stamping, compilers, packaging and the fork's build profiles](ai-repo-workflows-substrate-build-and-packaging-README) | Read before changing a CMakeLists.txt or cmake/ module, adding or moving a source file, adding a CMake option or dependency, touching version stamping or packaging, or choosing which build configuration validates a change. |
| [Commands: the path every player, script and network change to game state takes, its traits, phases and costs](ai-repo-workflows-substrate-commands-README) | Read before adding or changing a command, a Cmd handler, a DEF_CMD_TRAIT line or any code that calls Command<>::Post or ::Do. |
| [Consists, groups and timetables: front-vehicle state, vehicle groups and their statistics, timetables, the build-vehicle window, disasters, effect vehicles and the original engine tables](ai-repo-workflows-substrate-consists-groups-and-timetables-README) | Read before changing BaseConsist fields, a group or timetable command, group statistics, the build-vehicle window, a disaster or an effect vehicle, or the original engine/sprite/road-drive tables. |
| [Core loop: process lifecycle, the real-time pump, the game tick, timers and pause](ai-repo-workflows-substrate-core-loop-README) | Read before touching startup/shutdown, GameLoop/StateGameLoop, a video driver's MainLoop, a timer, the date, world generation or pause handling. |
| [Core utilities: pools, strong IDs, enum bitsets, bit and integer math, random, strings, containers, debug output, safeguards and threads](ai-repo-workflows-substrate-core-utilities-README) | Read before changing src/core/ or src/misc/, adding a pool or strong ID type, drawing random numbers, adding Debug() output, starting a thread, or including a C function safeguards.h bans. |
| [Economy and companies: money, prices, inflation, loans, bankruptcy, mergers and cargodist](ai-repo-workflows-substrate-economy-and-companies-README) | Read before changing company finances, prices, periodic economy timers or the threaded link graph. |
| [Game windows: main window, toolbars, status bar, intro, query and error windows, pickers, smallmap, graphs, company windows, framerate and help](ai-repo-workflows-substrate-game-windows-README) | Read before adding or changing a feature window, a toolbar button or menu entry, a global hotkey, an error or query dialog, a graph, a picker, or a framerate measurement point. |
| [Goals, story, news and history: GS goals, story pages and league tables, the news queue, signs, cheats, the gamelog and highscores](ai-repo-workflows-substrate-goals-story-news-and-history-README) | Read before changing a goal, story page, league table, news item or sign (command, pool or window), a cheat, anything that writes or reads the gamelog, or the highscore table. |
| [Graphics and sprites: blitters, sprite cache and loaders, zoom, palette animation, dirty-rect redraw, fonts, text layout and base sets](ai-repo-workflows-substrate-graphics-and-sprites-README) | Read before changing a blitter, the sprite cache or a sprite loader, zoom or palette code, the dirty-block redraw, fonts or text layout, screenshots, or base set discovery. |
| [GUI and console: windows, widgets, viewport, input, hotkeys and the in-game console](ai-repo-workflows-substrate-gui-and-console-README) | Read before adding or changing a window, a widget tree, viewport behaviour, a hotkey or a console command, or when a feature must also work on a dedicated server. |
| [Map and tiles: the tile array, per-type tile procs, terrain, water, trees, bridges and tunnels](ai-repo-workflows-substrate-map-and-tiles-README) | Read before changing how a tile is stored, dispatched, looped, terraformed, cleared or flooded. |
| [Network: lockstep multiplayer transport, command distribution, desync checks, admin port and coordinator](ai-repo-workflows-substrate-network-README) | Read before changing anything under src/network/, or when a feature must work in a multiplayer game, over rcon or the admin port. |
| [NewGRF: GRF scanning, staged loading, per-action and per-feature handlers, callbacks and sprite-group resolution](ai-repo-workflows-substrate-newgrf-README) | When a change touches GRF loading or configuration, an action or Action 0 property handler, a callback/resolver, NewGRF storage, or GRF matching in savegames and multiplayer. |
| [Original data tables and game init: default industry, house and cargo specs, tile draw layouts, town-name parts, NewGRF inspect tables, and InitializeGame](ai-repo-workflows-substrate-original-data-and-game-init-README) | Read before editing a src/table/ data table of original TTD content (specs, draw layouts, town names, NewGRF debug variables) or the order of resets in InitializeGame. |
| [Platform and files: OS glue, search paths and Subdirectory, tar and file scanning, ini files, the driver registry, crash logs, threads, survey and plugins](ai-repo-workflows-substrate-platform-and-files-README) | Read before changing src/os/, file lookup or search paths, the save/load file browser, ini parsing, driver selection, crash handling, thread start-up, the survey or social-integration plugins, or how a headless run finds its files. |
| [PrismaticMCP (fork only): the embedded loopback MCP server, its view, UI and input tools, and the approval boundary](ai-repo-workflows-substrate-prismatic-mcp-README) | Read before changing src/prismatic_mcp/, its hooks in upstream files, or anything that lets an agent read or drive a running game. |
| [Rail, road and infrastructure: rail/road types, track bits, signals and path reservations, waypoints, airports, objects, tile areas](ai-repo-workflows-substrate-rail-road-and-infrastructure-README) | Read before changing track or road building, rail/road types, signals or PBS reservations, waypoints, airport layouts, objects (HQ, lighthouses), tile-area iterators, or the construction toolbars. |
| [Saveload: savegame chunks, field tables, versions, compat and after-load conversion](ai-repo-workflows-substrate-saveload-README) | Read before adding, changing or removing anything that is written to a savegame, or touching chunk handlers, SaveLoadVersion or AfterLoadGame. |
| [Scripting: the Squirrel VM, the generated AI/GS API, AI and Game Script lifecycles, and the regression suite](ai-repo-workflows-substrate-scripting-README) | When a change touches a Script API class, the script VM or scheduler, AI/GS loading and versioning, or the regression scripts. |
| [Settings: declaration tables, settingsgen, config files, savegame and network sync](ai-repo-workflows-substrate-settings-README) | Read before adding or changing a setting, its flags or callbacks, the config-file layout, or any code that writes a setting at runtime. |
| [Sound and music: sound and music drivers, the mixer thread, sound effects, sound loaders, base sound and music sets](ai-repo-workflows-substrate-sound-and-music-README) | Read before changing a sound or music driver, the mixer, a sound loader or resampler, how a game event plays a sound effect, the music player, or base sound/music set handling. |
| [Strings and languages: english.txt, strgen, StringID and parameters, plurals, genders and cases, translations, text input and currencies](ai-repo-workflows-substrate-strings-and-languages-README) | Read before adding or changing a player-facing string, a string parameter or control code, strgen, a language file, the language loader, a text box, autocompletion or a currency. |
| [Third-party code: vendored fmt, nlohmann json, monocypher, Catch2, md5, ICU scriptrun, OpenGL headers and the social integration API, their licences and build](ai-repo-workflows-substrate-third-party-README) | Read before editing, upgrading or newly including anything under src/3rdparty/ (except Squirrel), or before adding a vendored library. |
| [Towns, industries, stations and cargo: who produces, who holds and who moves cargo](ai-repo-workflows-substrate-towns-industries-stations-README) | Read before changing towns, industries, stations, road stops, cargo packets, cargo monitors or subsidies. |
| [Unit tests: the Catch2 openttd_test binary, its ctest registration, mocks, coverage and gate tiers](ai-repo-workflows-substrate-unit-tests-README) | Read before adding or changing a test under src/tests/, a mock, the Catch2 CMake glue, or before claiming a change is covered by a unit test. |
| [Vehicles and pathfinding: the vehicle pool, per-type controllers, orders, depots, autoreplace, engines and YAPF](ai-repo-workflows-substrate-vehicles-and-pathfinding-README) | When a change reads or moves vehicles, edits orders/engines/autoreplace, or touches a pathfinder or its caches. |
| [World generation: GenerateWorld phases, TGP and the original generator, heightmaps, seeds, the scenario editor](ai-repo-workflows-substrate-world-generation-README) | Read before changing map generation, a terrain generator, heightmap loading, the generation seed or its command-line flags, the scenario editor's new-map paths, or a research run that depends on a reproducible map. |
<!-- surfaces:end docs-index -->

## Decisions and knowledge

- ADR 0004 (research access to internals), ADR 0008 (embedded MCP server).
- Knowledge `gated-code-is-invisible-to-a-default-build`, `macos-missing-baseset-hangs-headless-runs`,
  `heightmap-flag-is-lowercase-g`.
- Architecture reference: the "Architecture" section of `CLAUDE.md`, `CODINGSTYLE.md`,
  `docs/savegame_format.md`, `docs/desync.md`.


<details><summary>Record metadata (12 fields)</summary>

```yaml
schema: context/v1
id: fork.substrate
kind: context
title: Working in OpenTTD's own code
description: What binds a change to src/, the build system and the regression suite
  of the system under test.
status: active
scope: directory
providers:
- '*'
audience:
- human
- agent
composition: extend
order: 200
tracks:
- src/**
- regression/**
- CMakeLists.txt
- cmake/**
```

</details>
