# Source Files

← [Home](Home)

---

## File Map

```
src/
├── main.c      Entry point — SDL subsystem lifecycle
├── game.h      Shared constants + GameState struct (included everywhere)
├── game.c      Window, renderer, background rendering, game loop
├── player.h    Player struct + function declarations
└── player.c    Player input, physics, animation, rendering
```

Every `.c` file in `src/` is automatically picked up by the Makefile wildcard — no changes to the build system are needed when adding new source files.

---

## `main.c`

**Role:** Owns the program entry point and every SDL subsystem's lifetime.

### Responsibilities
- Call `SDL_Init`, `IMG_Init`, `TTF_Init`, `Mix_OpenAudio` in order
- Allocate `GameState gs = {0}` on the stack
- Call `game_init` → `game_loop` → `game_cleanup`
- Tear down SDL subsystems in reverse order before returning

### Subsystem Init Order

| Order | Call | Purpose |
|-------|------|---------|
| 1 | `SDL_Init(SDL_INIT_VIDEO \| SDL_INIT_AUDIO)` | Core: window + audio device |
| 2 | `IMG_Init(IMG_INIT_PNG)` | PNG decoder |
| 3 | `TTF_Init()` | FreeType / font support |
| 4 | `Mix_OpenAudio(44100, MIX_DEFAULT_FORMAT, 2, 2048)` | Audio mixer |

On failure at any step, all previously-succeeded subsystems are torn down before returning `EXIT_FAILURE`.

### SDL_Init Flags Used

| Flag | Activates |
|------|-----------|
| `SDL_INIT_VIDEO` | Event queue, window system, renderer support |
| `SDL_INIT_AUDIO` | Platform audio device |

### Mix_OpenAudio Parameters

| Parameter | Value | Meaning |
|-----------|-------|---------|
| frequency | `44100` | CD-quality sample rate (Hz) |
| format | `MIX_DEFAULT_FORMAT` | 16-bit signed samples |
| channels | `2` | Stereo |
| chunksize | `2048` | Buffer size (samples) — controls latency |

---

## `game.h`

**Role:** The single shared header. Defines constants and `GameState`. Included by all other `.c` files.

### Constants

See [Constants Reference](Constants-Reference) for full details.

```c
#define WINDOW_TITLE  "Super Mango"
#define WINDOW_W      800
#define WINDOW_H      600
#define TARGET_FPS    60
#define GAME_W        400
#define GAME_H        300
#define TILE_SIZE     48
#define FLOOR_Y       (GAME_H - TILE_SIZE)   // = 252
#define GRAVITY       800.0f
```

### GameState Fields

| Field | Type | Description |
|-------|------|-------------|
| `window` | `SDL_Window *` | OS window handle |
| `renderer` | `SDL_Renderer *` | GPU drawing context |
| `background` | `SDL_Texture *` | Forest background, uploaded to GPU |
| `floor_tile` | `SDL_Texture *` | Grass tile, tiled across `FLOOR_Y` |
| `snd_jump` | `Mix_Chunk *` | Jump WAV effect |
| `music` | `Mix_Music *` | Streaming background music |
| `player` | `Player` | Player data — **by value**, not pointer |
| `running` | `int` | `1` = loop running, `0` = exit |

### Function Declarations

```c
void game_init(GameState *gs);
void game_loop(GameState *gs);
void game_cleanup(GameState *gs);
```

---

## `game.c`

**Role:** Implements the three game lifecycle functions.

### `game_init(GameState *gs)`

Creates all runtime resources in this order:

1. `SDL_CreateWindow(WINDOW_TITLE, centered, 800×600, SHOWN)` → `gs->window`
2. `SDL_CreateRenderer(window, -1, ACCELERATED | PRESENTVSYNC)` → `gs->renderer`
3. `SDL_RenderSetLogicalSize(renderer, 400, 300)` — enables 2× scaling
4. `IMG_LoadTexture(renderer, "assets/Forest_Background_0.png")` → `gs->background`
5. `IMG_LoadTexture(renderer, "assets/Grass_Tileset.png")` → `gs->floor_tile`
6. `Mix_LoadWAV("sounds/jump.wav")` → `gs->snd_jump`
7. `Mix_LoadMUS("sounds/water-ambience.mp3")` → `gs->music`
8. `Mix_PlayMusic(gs->music, -1)` + `Mix_VolumeMusic(13)` — start music at ~10%
9. `player_init(&gs->player, gs->renderer)`
10. `gs->running = 1`

**Renderer flags:**

| Flag | Effect |
|------|--------|
| `SDL_RENDERER_ACCELERATED` | GPU rendering (not software fallback) |
| `SDL_RENDERER_PRESENTVSYNC` | `SDL_RenderPresent` blocks until vsync — prevents tearing |

### `game_loop(GameState *gs)`

The main loop. Runs until `gs->running == 0`.

```
frame_ms = 1000 / TARGET_FPS   (≈ 16 ms)
prev     = SDL_GetTicks64()

while (gs->running):
  dt = (now - prev) / 1000.0        // delta time in seconds
  prev = now

  // 1. Events
  SDL_PollEvent → SDL_QUIT or SDLK_ESCAPE → gs->running = 0

  // 2. Update
  player_handle_input(&gs->player, gs->snd_jump)
  player_update(&gs->player, dt)

  // 3. Render
  SDL_RenderClear
  SDL_RenderCopy(background, fullscreen)
  for tx in 0..GAME_W step TILE_SIZE:
      SDL_RenderCopy(floor_tile, {tx, FLOOR_Y, 48, 48})
  player_render(&gs->player, gs->renderer)
  SDL_RenderPresent

  // 4. Frame cap fallback
  if elapsed < frame_ms: SDL_Delay(frame_ms - elapsed)
```

**Render layer order (painter's algorithm):**

```
[1] Background  →  [2] Floor tiles  →  [3] Player
```

### `game_cleanup(GameState *gs)`

Frees all resources in **reverse init order**:

```
player_cleanup
Mix_HaltMusic → Mix_FreeMusic(music) → music = NULL
Mix_FreeChunk(snd_jump)              → snd_jump = NULL
SDL_DestroyTexture(floor_tile)       → floor_tile = NULL
SDL_DestroyTexture(background)       → background = NULL
SDL_DestroyRenderer(renderer)        → renderer = NULL
SDL_DestroyWindow(window)            → window = NULL
```

Setting each pointer to `NULL` after freeing ensures that:
- Double-free bugs are silent no-ops (`SDL_Destroy*` on `NULL` is safe)
- Dangling pointers can be detected with a simple `NULL` check

---

## `player.h`

**Role:** Public interface for the player module. Defines the `Player` struct and the `AnimState` enum, and declares the five lifecycle functions.

### `AnimState` Enum

```c
typedef enum {
    ANIM_IDLE = 0,   // Row 0 on the sprite sheet — 4 frames
    ANIM_WALK,       // Row 1                     — 4 frames
    ANIM_JUMP,       // Row 2                     — 2 frames
    ANIM_FALL        // Row 3                     — 1 frame
} AnimState;
```

Values map directly to the sprite sheet **row index** via the `ANIM_ROW[]` table in `player.c`.

### `Player` Struct Fields

| Field | Type | Description |
|-------|------|-------------|
| `x` | `float` | Horizontal position (top-left, logical px) |
| `y` | `float` | Vertical position (top-left, logical px) |
| `vx` | `float` | Horizontal velocity (px/s) |
| `vy` | `float` | Vertical velocity (px/s; negative = up) |
| `speed` | `float` | Max horizontal speed (160 px/s) |
| `w` | `int` | Display width (48 px) |
| `h` | `int` | Display height (48 px) |
| `on_ground` | `int` | `1` if standing on floor, `0` if airborne |
| `anim_state` | `AnimState` | Active animation (IDLE/WALK/JUMP/FALL) |
| `anim_frame_index` | `int` | Current frame within the animation |
| `anim_timer_ms` | `Uint32` | Accumulated ms in the current frame |
| `facing_left` | `int` | `1` = flip sprite horizontally |
| `frame` | `SDL_Rect` | Source rect cut from the sprite sheet |
| `texture` | `SDL_Texture *` | GPU handle to `Player.png` |

### Function Declarations

```c
void player_init(Player *player, SDL_Renderer *renderer);
void player_handle_input(Player *player, Mix_Chunk *snd_jump);
void player_update(Player *player, float dt);
void player_render(Player *player, SDL_Renderer *renderer);
void player_cleanup(Player *player);
```

---

## `player.c`

See [Player Module](Player-Module) for a full deep dive into input, physics, and animation.

### Local Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `FRAME_W` | `48` | Width of one sprite frame (pixels) |
| `FRAME_H` | `48` | Height of one sprite frame (pixels) |
| `FLOOR_SINK` | `16` | Pixels the player overlaps the floor visually |

### Animation Tables (static arrays)

```c
static const int ANIM_FRAME_COUNT[4] = { 4,   4,   2,   1   };
static const int ANIM_FRAME_MS[4]    = { 150, 100, 150, 200 };
static const int ANIM_ROW[4]         = { 0,   1,   2,   3   };
```

Indexed by `AnimState` value (0–3).
