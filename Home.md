# super-mango-editor

> 2D side-scrolling platformer written in C using SDL2 -- browser-playable via WebAssembly

Super Mango is a 2D platformer built in C11 with SDL2, designed as an educational project with well-commented source code for learning C + SDL2 game development. The game features a multi-screen forest stage with parallax backgrounds, enemies, hazards, collectibles, and delta-time physics, building natively on macOS/Linux/Windows and as WebAssembly for browser play.

---

## Quick Links

| Page | Description |
|------|-------------|
| [Architecture](architecture) | Game loop, init/loop/cleanup pattern, GameState container, render order |
| [Source Files](source_files) | Module-by-module reference for every `.c` / `.h` file |
| [Player Module](player_module) | Input, physics, animation -- deep dive into `player.c` |
| [Build System](build_system) | Makefile, compiler flags, build targets, prerequisites |
| [Assets](assets) | All sprite sheets, tilesets, and fonts in `assets/` |
| [Sounds](sounds) | All audio files in `assets/sounds/` |
| [Constants Reference](constants_reference) | Every `#define` in `game.h` and entity headers explained |
| [Developer Guide](developer_guide) | How to add new entities, sound effects, and features |

---

## Key Features

- 2D side-scrolling platformer with a multi-screen forest stage (1600px world)
- 32 render layers drawn back-to-front with parallax scrolling background
- Delta-time physics for frame-rate-independent movement at 60 FPS
- Six enemy types, seven hazard types, five collectible types (coin, star_yellow, star_green, star_red, last_star), bouncepads, climbable vines/ladders/ropes, floor gaps
- Start menu, HUD (hearts/lives/score), lives system, debug overlay
- Standalone level editor for visual level design, saving/loading TOML level files
- Keyboard and gamepad (hot-plug) controls
- Builds natively on macOS, Linux, Windows; WebAssembly via Emscripten

**[Play in browser →](https://jonathanperis.github.io/super-mango-editor/)**

---

## Project at a Glance

| Item | Detail |
|------|--------|
| Language | C11 |
| Compiler | `clang` (default), `gcc` compatible |
| Window size | 800 x 600 px (OS window) |
| Logical canvas | 400 x 300 px (2x pixel scale) |
| Target FPS | 60 |
| Audio | 44100 Hz, stereo, 16-bit |
| Libraries | SDL2, SDL2_image, SDL2_ttf, SDL2_mixer, tomlc17 (TOML parser) |

---

## Quick Start

```sh
# macOS -- install dependencies
brew install sdl2 sdl2_image sdl2_ttf sdl2_mixer

# Build and run the game
make run

# Build and run the level editor
make editor
make run-editor

# Run a specific level file
make run-level LEVEL=path/to/level.toml
```

See [Build System](build_system) for Linux and Windows instructions.
