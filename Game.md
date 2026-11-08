# Game

KennyCraft is a voxel game written in plain, freestanding C under `game/`. The same source files build two ways: a laptop program (`build/kc_host`) and RV32I chip images for the KennyCraft core. On the chip, game logic runs on lane 0. The ray-tracing kernel runs on all eight lanes.

This page covers the software. The core and its custom instructions are on [Core](Core) and [ISA](ISA). The VTRACE hardware is on [Ray-Unit](Ray-Unit). The world window, framebuffers and palette are on [Memory-and-Display](Memory-and-Display). DDR3 chunk storage is on [DDR3-Chunk-Store](DDR3-Chunk-Store). The laptop side of the CR6 link is on [Host-and-Agents](Host-and-Agents).

## Layout

| Path | Contents |
|---|---|
| `game/Makefile` | Asset generation, laptop build, chip ELFs, checks |
| `game/src/kc_main.[ch]` | Init, frame loop, `kc_draw_world`, resolution and step-cap setters, chip `main()` |
| `game/src/game.[ch]` | Keys, player physics, picking, place/break, portals and travel, camera, overlay (crosshair, selection box, hotbar, FPS) |
| `game/src/render.[ch]` | The render kernel: the only code that runs on all lanes |
| `game/src/trace.[ch]` | `ray_setup`, `kc_trace`, and `vtrace_ref` (the C reference of the VTRACE contract) |
| `game/src/entity.[ch]` | Box-model entities (villagers, chicken, zombie): movement, screen binning, per-pixel compositing |
| `game/src/terrain.[ch]` | Deterministic overworld, Nether and `KC_DEMO` village generation |
| `game/src/chunks.[ch]` | World memory API (`world_update`, `world_get/set`, chunk load/store tickets, tags) |
| `game/src/cr6.[ch]` | CR6 UART command link, chip side |
| `game/src/hud.[ch]` | 3x5 font, rectangles, divide-free decimal numbers |
| `game/src/fixed.[ch]` | Q16.16 math, `qrcp`, `idiv`, `qsin`, `sel()`, hashes |
| `game/src/kc_lanes.h` | Lane-control intrinsics (software for 1 lane, `.insn` for 8) and `qrcp_hw` |
| `game/src/kc_hal.h` | The only platform switch: memory map, MMIO offsets, `kc_camera` and `kc_rparams` |
| `game/src/blocks.h` | Block types, world constants, Nether boundary, demo village layout |
| `game/src/arena.[ch]` | Per-frame bump allocator |
| `game/src/kc_budget.h` | Compile-time 192 KiB rendering-memory budget |
| `game/src/kc_libc.c` | `memcpy`/`memset` for the freestanding chip build |
| `game/chip/bench/kc.ld`, `crt0.S` | Chip linker script and startup |
| `game/host/` | Laptop HAL that emulates the memory map, PNG writer, `kc_host` front end |
| `game/tools/` | `gen_assets.py`, `chip_check.sh`, `lane_lint.sh`, `stack_check.sh` |

## Builds

### Laptop

`make` (from `game/`) generates assets into `gen/` and builds `build/kc_host` with the host compiler at `-O2` and `-DKC_HOST`. `host/hal_host.c` emulates the chip's memory map: the world window with `WIN_ORIGIN` and `SLOT_VALID`, the DDR3 chunk engine, double framebuffer, UART and `CYCLES`. Chunk code therefore runs on the laptop exactly as on the chip. With `KC_LANES=1` the lane intrinsics are software (`kc_lanes.h`), and the kernel loops over the eight lanes in C (`render.c`).

`kc_host` commands (`host/main_host.c`), each wrapped by a Makefile target of the same name where one exists:

| Command | What it does |
|---|---|
| `shots <dir>` | Golden camera shots g0..g5 as PNG plus raw `.fb` (320-stride back buffer) |
| `play <dir>` | Scripted play-through with checks: physics, editing, chunk round trip, walking, reset, tag visibility |
| `vectors <dir>` | `world.hex` + `rays.txt` VTRACE test vectors from the C reference |
| `contract` | `vtrace_ref` against the VTRACE rules (ties, saturation, cap 0) |
| `models <dir>` | Entity checks and review shots |
| `cr6 <dir>` | CR6 link checks; saves `cr6_hud` |
| `bench` | Laptop render time and DDA steps per frame |
| `sweep` | Arena high-water mark over many locations, frames and edits, plus a window digest |
| `gencost` | Terrain generation cost per chunk, plus a chunk digest |
| `link <dir>` | stdin = UART RX, stdout = UART TX; writes `<dir>/live.png` periodically |

Host environment (`host/hal_host.c`): `KC_DDR_FILL=random|zero|bedrock|ones` sets power-on DDR3 contents (default random). `KC_NO_STORAGE` keeps `DDR_STATUS` from ever calibrating.

### Chip

Chip ELFs use clang `--target=riscv32-unknown-elf -march=rv32i_zmmul -mabi=ilp32`, freestanding, with `-fno-jump-tables -mno-relax -msmall-data-limit=0 -ffunction-sections -fdata-sections -DKC_CHIP`. They link with `-Wl,--gc-sections,--entry=_start` against `chip/bench/kc.ld` and `crt0.S`. `-msmall-data-limit=0` is required because `kc.ld` has no `.sdata`/`.sbss` sections.

Optimization is set per file (`chip_opt` in `game/Makefile`). The lane-0 game files `arena.c terrain.c chunks.c game.c kc_main.c cr6.c hud.c` build at `-Os` because IMEM is 32 KB. The kernel files (`render.c trace.c entity.c fixed.c kc_libc.c`) build at `-O2`.

| ELF | Defines | Built by | Core it targets |
|---|---|---|---|
| `kc_chip.elf` | `KC_LANES=1` | `make chip` | Stage 0, `top_s0` (`LANES=1`) |
| `kc_chip8.elf` | `KC_LANES=8` | `make chip8` | Stage 1, `top` (`LANES=8 HAS_DIV_STACK=1`) |
| `kc_chip8_vtrace.elf` | `KC_LANES=8 KC_VTRACE=1 KC_QRCP=1` | `tb/top/tb.mk` (`make top-hex`), using `game/Makefile`'s `CHIP_ELF` macro | Stage 2: `top_s2`, `top_s2p`, `top_s2p100` |

`game/Makefile` has no target of its own for `kc_chip8_vtrace`. `tb/top/tb.mk` passes it a second makefile on stdin that instantiates `CHIP_ELF` for variant `chip8_vtrace`, then runs the same three checks as `make chip8`. `make top-hex` turns each ELF into `kc_imem.hex`/`kc_dmem.hex` and copies `gen/textures.hex` and `gen/palette.hex` into `obj_dir/top_hex/<elf>/`. `fpga/sources.tcl` reads them from there. The board build `top_s2p100` (Stage 2, pipelined core, `CORE_MHZ=100`) runs `kc_chip8_vtrace`.

### Chip checks

| Script | Runs on | Fails when |
|---|---|---|
| `tools/chip_check.sh` | every chip ELF | The disassembly contains `div/divu/rem/remu`, float instructions, libgcc helper calls, `ecall` or CSR access. It also prints section sizes when `llvm-size` is available. |
| `tools/lane_lint.sh` | `chip8`, `chip8_vtrace` | One of the named symbols `qrcp`, `ray_setup`, `kc_shade_pixel`, `kc_shade_pixel_ent`, `ent_box_hit` has any branch, or `vtrace_ref` has a branch count other than two (its uniform BALLOT loop test and the rotated copy). Symbols that are absent are skipped, so this is not an audit of every kernel function. |
| `tools/stack_check.sh` | every chip ELF | Walks the static call graph from `main` (lane 0) and `kc_render_frame` (lanes 1-7) and sums each function's largest `addi sp,sp,-N`. Fails over the 1 KB lane stack (`STACK_LIMIT` or second argument, default 1024), on recursion, on unresolved calls (indirect, or not to a function start) and on unsized stack adjustments. |

Nothing on the chip detects a stack overflow: lane *n* runs into lane *n+1*'s stack and lane 7 runs into the statics.

## Build options

Makefile variables. `build/defs` records the last set, so a change rebuilds:

| Variable | Effect |
|---|---|
| `KC_DEMO=1` | Demo village world (see [Demo village](#demo-village)) |
| `KC_QRCP=1` | On 8-lane chip builds, `qrcp()` becomes the QRCP instruction (D22, bit-exact with `fixed.c`). Other builds keep the C version (`fixed.h`). |
| `KC_FIXED_DT=1` | Fixed frame step `KC_DT_FIXED` = 5243 (Q16 0.08 s) instead of `CYCLES` time. The DDR3 calibration wait has no timeout, and chunk loads are waited for in the frame that issued them, so a key replay retires the same instructions on any core speed. Use with `KC_TAG_PERSIST=1`. |
| `KC_TAG_PERSIST=1` | Chunk tags use nonce 0 (no boot counter), so stored chunks survive a reset |
| `KC_GEN_BITMAP=1` | Use an 8 KB "generated" bitmap in DMEM instead of tags inside DDR3 chunks |
| `ARENA_SIZE=n` | Per-frame arena size for laptop and chip (default 8 KB, `src/arena.h`). The `game/Makefile` comment gives a measured peak of 288 B (`kc_host sweep`). Not tracked by `build/defs`: `make clean` after changing it. |

Source defines with no Makefile variable (pass them through `CC`/`CHIP_CC`; `make clean` after changing):

| Define | Default | Effect |
|---|---|---|
| `KC_LANES` | 1 | 1: software lane ops; 8: `.insn` custom-0 lane ops (set per chip variant) |
| `KC_VTRACE` | 0 | `kc_trace` and the kernel use the custom-1 VTRACE unit instead of `vtrace_ref` |
| `KC_MAX_STEPS` | 64 | DDA step cap set at boot (`kc_set_max_steps` clamps to 1..255) |
| `KC_WIDTH` | 160 | Boot resolution: 160 (160x120, `FB_MODE` 1) or 320 (320x240, `FB_MODE` 0) |
| `KC_NO_DDR` | 0 | Compile in the no-DDR3 path: every chunk is generated |
| `KC_BUDGET_COUNT_FB` | 0 | Count two 160x120 framebuffers in the `kc_budget.h` total |
| `KC_RCP_TABLE` | 0 | `qrcp` seed from a 256-entry table instead of the computed seed |

## Chip startup and memory layout

`chip/bench/crt0.S` runs at reset on all lanes:

1. `MASKALL`, then `sp = 0x1000_8000 - LANEID * 1024`, so each lane gets its own 1 KB stack in `0x1000_6000-0x1000_7FFF`.
2. `MASKSET 1`: only lane 0 continues.
3. Copy `.data` from its load copy (`__data_load`) to its run address. This happens on every reset, so a warm reset starts from the initial values even though BRAM still holds the last run's data.
4. Clear `.bss`, then `call main`.

`chip/bench/kc.ld`:

| Region | Range | Holds |
|---|---|---|
| IMEM | `0x0000_0000`, 32 KB | `.text.start` (crt0) first, then `.text*` |
| Reserved shared state | `0x1000_0000-0x1000_00FF` | Camera block (48 B at `0x1000_0000`) and `kc_rparams` (80 B at `0x1000_0030`) |
| DMEM | `0x1000_0100`, length `0x5F00` | `.rodata`, `.data` (run address), `.bss`, then the `.data` load copy |
| Lane stacks | `0x1000_6000-0x1000_7FFF` | 8 x 1 KB |

The linker asserts `__data_load + SIZEOF(.data) <= 0x1000_6000` ("DMEM overflow: .data load copy"). On the pipelined core, `0x1000_6000-0x1000_7FFF` is the separate dmem window, so `.rodata` and `.data` must end below it (see [Memory-and-Display](Memory-and-Display)).

There is no `malloc`. All state is fixed-size statics. Per-frame scratch comes from the arena (`src/arena.c`), which is reset at the top of every frame. Its only allocation in the game is the 288 B terrain-generation scratch (`chunks.c`, `TERRAIN_SCRATCH_BYTES`). On the chip, a full arena writes `0xA` to `LEDS` and spins.

## Frame loop

`kc_main.c`, `main()` on the chip: `kc_init()` once, then `kc_frame()` forever.

`kc_init` sets the resolution (`KC_WIDTH`) and step cap (`KC_MAX_STEPS`), prints `kc: boot` over the UART, resets the arena and calls `game_init`. `game_init` places the player at (2048, 2048), stepping +x off any tree trunk, writes the overworld sky/fog palette entries, and calls `world_update`; the first call generates or loads the whole 4x4-chunk window.

Each frame follows the memory API's step order, with the `FB_SWAP` wait moved down to just before the kernel (D21):

| Step | Code | Lanes |
|---|---|---|
| 2 | `arena_reset()` | lane 0 |
| 3 | `read_keys()`: drain `UART_RX`; CR6 frames run here | lane 0 |
| — | `dt` from `CYCLES` since the last frame, `(cycles * DT_K) >> 32` with `DT_K = 2^48 / 50 MHz`, clamped to 0.35 s (or `KC_DT_FIXED`) | lane 0 |
| 4 | `move_player(dt)`, `entity_tick(dt)` | lane 0 |
| 5 | `world_update(px, pz)`: chunk eviction, loads, generation, window commit | lane 0 |
| 6 | `pick_and_edit()`: aim ray, apply J/K | lane 0 |
| 7 | `write_camera()`: camera block + `kc_rparams` | lane 0 |
| 8 | `kc_draw_world()`: `entity_prepare()`; wait for `FB_SWAP` to read 0 (D21); `mask_all(); kc_render_frame(); mask_set(1);` | prep on lane 0, kernel on all 8 |
| — | `game_draw_overlay()`: selection box, crosshair, hotbar, CR6 HUD, FPS | lane 0 |
| 9 | write 1 to `FB_SWAP` | lane 0 |

Steps 2-7 and the entity preparation never touch the framebuffer, so they overlap the wait for the previous swap. Only the kernel and the overlay write the back buffer.

`CYCLES` counts 20 ns ticks whatever the core clock (`rtl/soc/mmio.sv` divides by 2 at 100 MHz), so `CORE_HZ = 50000000` in `kc_hal.h` is right on `top_s2p100` too.

## Input

The game reads one byte per key event from `UART_RX`: bit 7 set = key down, bits 6:0 = key code (`game.h`). A byte that starts or continues a CR6 frame (sync `0xA5`) goes to `cr6_byte` instead (see [CR6 link](#cr6-link-chip-side)).

| Code | Key | Action |
|---|---|---|
| `0x77 0x61 0x73 0x64` | W A S D | Walk (held) |
| `0x20` | Space | Jump (held) |
| `0x10-0x13` | Left/Right/Up/Down | Look at 330 angle units/s (held) |
| `0x14-0x17` | mouse left/right/up/down | One look step of 3 angle units per key-down byte |
| `0x6A` / `0x6B` | J / K | Break / place, applied in `pick_and_edit` |
| `'1'-'9'` | 1-9 | Hotbar slot: grass, dirt, stone, cobble, log, obsidian, planks, sand, brick |
| `0x65` | E | CR6 INTERACT (talk to the nearest entity) |
| `0x79` / `0x6E` | Y / N | CR6 CONFIRM accept / decline |
| `0x70` | P | Travel to the Nether and back |
| `0x66` | F | FPS overlay on/off (only in builds with the overlay) |

Held keys are kept as a 9-bit mask in `kc_me.held`. A bad CR6 frame clears the mask, so a lost key-up cannot leave a key stuck.

## Fixed point

All game and kernel math is Q16.16 in `int32_t` (`fixed.h`, D4). There are no floats and no divide instructions, and `chip_check.sh` enforces both.

| Function | Implementation |
|---|---|
| `qmul(a, b)` | 64-bit product `>> 16` (MUL + MULH on the chip) |
| `qrcp(x)` | 1/x: 5-step branch-free normalize, a computed seed (linear guess + two Newton steps + a +1 fix-up, bit-identical to the old 256-entry table), then one Newton step. Returns `Q16_BIG = 2^30` for x < 4. With `KC_QRCP=1` on 8 lanes this is the QRCP instruction instead. |
| `idiv(num, den)` / `qdiv` | Division through the same reciprocal (~16 significant bits); `den` must be positive |
| `qsin`, `qcos` | 1024 angle units per turn; odd degree-9 polynomial in Q29 for the quarter wave, exact against `round(65536 * sin)` for all 257 quarter-wave points |
| `sel(c, a, b)` | Branch-free select through a mask. An empty `asm` hides the mask so clang cannot turn it into a per-lane branch (which would trip `ERR.DIVERGE` on 8 lanes). |
| `hash32`, `hash2` | Integer hashes for terrain (same on laptop and chip) |

The `qrcp` and sine constants come from `tools/gen_assets.py`. It checks them against the old tables and writes them to `gen/kc_tables.h`.

## Player, physics and editing

`game.c`, lane 0 only.

| Constant | Value |
|---|---|
| Walk speed | 4.3 blocks/s (diagonals scaled by 1/sqrt 2) |
| Gravity / jump velocity / terminal fall | 32 / 8.95 / 40 blocks/s (jump ~1.25 blocks) |
| Player box / eye height | 0.6 x 1.8 x 0.6 / 1.62 |
| Pitch limit | ±235 units (~83°) |
| Reach | 5 blocks |
| Physics substep | 1/60 s (1092 in Q16) |
| Field of view | 70° horizontal (`FOV_K`, `FOCAL` per resolution) |

Movement integrates in 1/60 s substeps so fast falls cannot tunnel through blocks. Collision is resolved one axis at a time (x, then z, then y), snapping flush against the block that blocks the move. Air and portal blocks are not solid. The player is clamped to x, z in [17, 4079].

Picking traces one ray from the eye with `kc_trace` and a 12-step cap, the same trace the renderer uses. A hit within 5 blocks sets the aimed cell and the neighbouring "place" cell the ray came from. Break refuses bedrock. Place needs y in 1..28 (`BUILD_MAX_Y`), an air cell, and no overlap with the player. Breaking a portal or obsidian block puts out the portal it belonged to.

### The Nether and portals

The Nether is the east strip of the same world, from x = 3072 (`NETHER_X0` in `blocks.h`). Chunk storage, tags and the window need nothing extra.

- A frame of obsidian around a 2 wide x 3 tall air hole (corners optional), standing along x or z, lights when its last obsidian block is placed (`portal_light`). The hole fills with portal blocks.
- Walking into a portal (feet or head) travels. It fires again only after you step out. P travels without a portal.
- From the overworld you arrive at x = 3072 + 512 at the same z. Coming back returns you to where you left. The player holds still until the new window has loaded, then lands in the first column (scanning up to 16 blocks east) that has a solid non-lava block under two air blocks. Arriving in the Nether builds a lit return portal around the player.
- Only the palette changes between worlds. `set_world_colors` rewrites the sky entries (colour 15) and every fogged entry (fog level > 0) from `KC_PAL_OVERWORLD`/`KC_PAL_NETHER` in `gen/kc_tables.h`. It also runs once at boot, because palette RAM keeps the last world's colours across a reset.

## Renderer

`render.c`, `trace.c`. Every pixel is one ray through the voxel window, with no rasterization. On Stage 2 (`KC_VTRACE=1`) the walk runs on the VTRACE unit. All other builds run `vtrace_ref`, a branch-free C DDA whose only loop condition is a BALLOT (D20: BALLOT before LMASK).

### Lane mapping

Each pass of the eight lanes shades one 4x2 pixel block (D15). Lane *L* takes pixel (bx + (L & 3), by + (L >> 2)). Blocks are processed left to right along a row of blocks, and rows run top to bottom. All lanes share a block, so every per-block test (hotbar skip, entity span) is uniform across lanes. On the laptop, the same function loops over `lane = 0..7`.

### Per row and per block

- Ray direction for a pixel is `forward + (x+0.5-W/2)·right_step - (y+0.5-H/2)·up_step`. Moving 4 pixels right adds exactly `4·right_step`.
- The camera never rolls (`right.y = 0`), so the y component, its tDelta, tMax and step sign are computed once per row.
- `axis_setup` builds tMax/tDelta per axis in registers: tDelta = `qrcp(|d|)`, OR'd with `0x3FFF_FFFF` when `d = 0` to give `0x7FFF_FFFF`, and tMax by one MULHU. The result is bit-exact with `ray_setup_frac` in `trace.h`.
- **Software pipeline (asynchronous VTRACE).** The row's first ray is set and started before the loop. Each iteration builds the next block's ray while the current walk runs, reads the result (`VGET 3`, `VGET 1`), sets and starts the next ray, and only then shades and stores the current block. The last block is shaded after the loop. Without the ray unit, the same `ray_set`/`ray_start`/`ray_result` calls run the software walk, so the laptop also exercises the loop order.
- **Hotbar skip.** `write_camera` passes the hotbar rectangle in `kc_rparams.hud_*`. Block rows fully inside it run the loop over two ranges, `[0, skip_x0)` and `[skip_x1, W)`. Covered blocks are never traced because the overlay overwrites them every frame.
- The plain loop touches memory twice per pixel: one LBU from `face_pix` and one SB to the framebuffer. Frame constants and the ray stay in registers, because on 8 lanes every load and store is lane-serial.

### Shading

Pixel byte (`render.h`): bits 7:4 colour index, 3:2 face shade, 1:0 fog level.

| Part | Rule |
|---|---|
| Colour | One flat colour per (block type, face), from `kc_face_color` (most common colour of that face's art, `gen_assets.py`). The game never reads texture memory. |
| Face shade | Top 0 (ray stepping down onto a y face), x sides 1, z sides 2, bottom 3. Precomputed as `face_pix[256]` indexed by VTRACE result bits 7:0, so a pixel needs one ANDI + LBU. |
| Fog | `(f0 < t) + (f1 < t) + (f2 < t)`, thresholds `fog_d = d·{0.45, 0.65, 0.85}` blocks with `d = min(max_steps, 26)` (`kc_set_max_steps`) |
| Fog dither | Lanes with odd checkerboard parity (`(lx ^ ly) & 1`) reach each fog level half a band sooner (`dth`), which turns hard fog rings into checkerboard strips at no per-pixel cost |
| Sky | Miss → colour 15 with row index `(py · sky_k) >> 16` (0..15); colour 15's 16 palette entries are a top-to-bottom gradient |

The look comes from the palette (`gen_assets.py`): `SHADE` darkens red and green more than blue for cool shadows, and `FOG_MIX = {0, 0.15, 0.45, 1.0}` mixes toward the horizon colour, so fog level 3 is the horizon itself.

### Entity rows

`kc_render_frame` splits the frame into block rows. Rows outside `[ent_row0, ent_row1)` run `frame_plain`. Rows that some entity box covers run `frame_ents`. The two are separate `noinline` functions so the plain loop keeps its own register allocation. A comment in `render.c` reports +28% frame time when they were merged.

Inside entity rows, a block calls `ent_composite` only if:

- it overlaps the row's entity span `ent_span`,
- its column bit is set in `ent_bits`,
- a BALLOT shows some lane's world hit beyond the row's nearest box depth (`ent_bits[r][3]`).

## Entities

`entity.[ch]`. Entities are flat-coloured box models drawn by the ray tracer. The table holds `ENT_MAX = 8` entities of up to `ENT_PARTS_MAX = 9` boxes each.

| Kind | Id | Parts | Speed (blocks/s per axis) | Colours |
|---|---|---|---|---|
| Trader (villager) | 0 | 5 (robe, nose, eyes, head, folded arms) | 1.5 | brick robe, light-dirt skin, black eyes |
| Contractor (villager) | 1 | same 5 | 1.5 | light-wood robe |
| Chicken | 2 | 7 | 1.0 | white body/head, brick comb and wattle, planks beak, light-wood legs |
| Zombie | 3 | 7 | 1.2 | light-grass skin, dark-stone shirt, near-black pants and eyes |

Part coordinates are in sixteenths of a block, with +z as the front. Part counts come from `sizeof` the arrays.

- **API (lane 0).** `entity_add(kind, x, y, z, facing)` (facing 0/1/2/3 = +z/+x/-z/-x; -1 on a bad kind or facing, or a full table), `entity_move` (walk target), `entity_teleport`, `entity_get`, `entity_clear`, `entity_count`. The chip game spawns nothing by itself: entities come from CR6 `SPAWN` (or `kc_host` tests).
- **Movement (`entity_tick`).** Straight line, each axis clamped to the step, no pathfinding. Facing follows the larger axis. In a loaded column the entity follows the floor under it: it steps up one block if two cells above are clear, falls onto support, and stops (target cleared) at anything taller. Air, leaves, logs and portal blocks are not solid for entities, so roofs and awnings stay overhead. A teleport lands on top of the column's highest solid block.
- **Preparation (`entity_prepare`, lane 0, after `write_camera`).** Builds eye-relative boxes, rotated by facing, for entities inside the 64x64 window. Projects each box to a screen rect with exact cross products and `qrcp` (no divide), culls boxes wholly behind the eye, and records a conservative near depth `zlim`. Then fills per-block-row spans, column bitmasks (3 words = 80 block columns at 320 wide), the minimum `zlim` per row, and per-row box bins.
- **Compositing (`ent_composite`, per lane).** Scans the row's bin for live boxes (overlapping columns, and some lane beyond `zlim`), then slab-tests each box against the pixel's ray using the ray's tDeltas and step signs. The nearest box nearer than the world hit wins and gets its face shade (x 1, y top/bottom, z 2) and fog. A fast path (`KC_ENT_FAST`, the Stage 2 chip and laptop builds) stores bounds `<< 8` and uses one MULH per slab when every bound is within ±128 blocks and every tDelta is below 2^23. Stage 0/1 chip builds take the exact slow path only, to save IMEM.

## Terrain

`terrain.c`, all fixed point. Any chunk can be regenerated on its own from absolute coordinates, so DDR3 only has to hold chunks the player edited (D14).

- **Height.** `10 + n1·12 + n2·4` from two octaves of value noise (32-block and 8-block cells, seed `0x4B43`). Both noise values are below 1.0, so heights run 10..24 (the code comments say 10..25).
- **Columns.** Bedrock at y = 0, stone up to h - 4, then sand if h ≤ 12, else dirt with a grass top.
- **Trees.** A hash keeps 1 in 128 positions; trunks only where 12 < h ≤ 21. Trunk height 4, with leaves rounded at the corners and a plus-shaped top. Trunks within 2 blocks of a chunk can drop leaves into it.
- **Per-chunk speed-up.** A 16-block chunk sits inside one octave-1 cell and spans two octave-2 cells, so `terrain_gen_chunk` evaluates 4 octave-1 corner hashes and 12 octave-2 corner hashes (9 distinct corners) per chunk, and lerps along x once (288 B arena scratch). The result is bit-identical to `terrain_height`.
- **Nether** (cx·16 ≥ 3072). Bedrock floor, roof (y 31) and a full-height wall at x = 3072. Netherrack floor (up to y 3..10) and ceiling (down to y 24..30), lava up to y 5 in the low spots, and glowstone in the two cells under the ceiling on 1 in 32 columns.

Chunks enter the window one generation per frame after startup (startup generates all 16). Storage, tags, the boot counter and the no-DDR3 fallback are on [DDR3-Chunk-Store](DDR3-Chunk-Store).

### Demo village

`KC_DEMO=1` (`terrain.c`, `blocks.h`) makes the world flat grass at y = 14 (`DEMO_H`). Trees are kept out of the area x -22..22, z -10..38 around spawn (2048, 2048). A table of 72 boxes (8 bytes each, 576 B of `.rodata`) builds:

- a dirt path and sand plaza with a covered well,
- banker (west), trader (east) and contractor (north) stalls,
- a fenced chicken pen with a gate,
- three 5x5 houses,
- a 14x14 cobble-bordered build plot at (-7, 20) from spawn,
- a ruined obsidian portal at z = 28 missing the block at (12, 3).

The player spawns looking along +z toward the village. Pressing E next to any entity sets the CR6 contract zone to the plot (plus one block around it) rather than around the player. `host/orchestrator.py` mirrors these numbers.

**DMEM fit.** On main `d9e29e9`, `game/Makefile` gives `KC_DEMO=1` builds the same default 8 KB arena, and the Stage 2 chip build with `KC_DEMO=1` (`kc_chip8_vtrace`, 160 or 320 wide) fails to link with `ld.lld: error: DMEM overflow: .data load copy`, the assertion in `chip/bench/kc.ld`. The measured overshoot is 536 B. The laptop `KC_DEMO=1` build is unaffected. PR #89 (branch `fix/demo-dmem`, commit `51cb9d1`, open) makes `KC_DEMO=1` builds default to `ARENA_SIZE=4096` (arena peak use is 288 B), and the image then links. The QSPI flash release `agent-demo-flash-main-d9e29e9` ships that demo image for the board.

## HUD and overlays

All overlay drawing runs on lane 0 after the kernel, into the back buffer.

- **Selection box.** Wire box around the aimed block, projected with `qrcp` and drawn with Bresenham lines. Only faces turned toward the eye and open to air are drawn, so no depth test is needed. It stops above the hotbar.
- **Crosshair.** White plus with a 1-pixel black outline.
- **Hotbar.** 9 slots of `W/16` pixels (10 at 160 wide), centred at the bottom. Each slot is filled with the block's top colour; the selected slot gets a white border and shade 0, the others shade 1. Every pixel of the rectangle is written, which is what lets the kernel skip it.
- **CR6 HUD** (only while linked; see below).
- **FPS overlay** (F). Top right, `50 MHz / last frame's CYCLES`, rounded, computed by repeated subtraction. It exists only when `KC_PERF_HUD` is 1: the laptop and the Stage 2 chip build (`KC_VTRACE`), not Stage 0/1 chip builds (no IMEM to spare) and not `KC_FIXED_DT` builds (which keep `CYCLES` out of game state).

`hud.c` provides a 3x5 font (digits and K C N Y / ? F P; S reuses 5) on a black plate, rectangles, and `hud_num` (decimal without a divide).

## CR6 link (chip side)

`cr6.c`, lane 0. This is the game's half of the UART command protocol; the laptop half and the agents are on [Host-and-Agents](Host-and-Agents).

- **Framing.** `A5 | len | seq | op | payload | crc8`. `len` counts seq + op + payload and must be 2..9 inbound (replies up to 40 payload bytes). CRC-8 uses poly 0x07, init 0, over len..payload. Nothing changes until the laptop sends `HELLO "KC"`, so key replays and golden frames are unaffected.
- **Handshake.** `HELLO_ACK` carries version 1, RX depth 16, 1, `ENT_MAX`, 0 and the 16-bit DDR3 boot count.
- **STATUS.** After every UART drain while linked, the chip sends one `STATUS`: last result, frame number, credit (16 - 4 reserved for keys) and drained-byte count. A bad frame drops the rest of the drain and releases all held keys. A retransmitted edit/spawn/move (same seq) is acked without being redone.

| Op | Code | Chip behaviour |
|---|---|---|
| `HELLO` / `BYE` | 0x01 / 0x02 | Link / unlink |
| `PLACE` / `BREAK` / `FILL` | 0x10 / 0x11 / 0x12 | Edits, checked by `edit_box` |
| `SPAWN` | 0x20 | `entity_add`. Id must equal the current count; x/z in 1/16 block, y in 1/8; within 32 blocks of the player. |
| `MOVE` | 0x21 | Walk to x/z; bit 7 of the id byte teleports instead |
| `Q_PLAYER` / `Q_BLOCKS` / `Q_ENTITY` | 0x30 / 0x31 / 0x33 | Replies `R_PLAYER` 0x83, `R_BLOCKS` 0x84 (≤ 4x4x4 cells, a nibble each), `R_ENTITY` 0x86 |
| `SET_BALANCE` / `SET_QUOTE` / `SET_CONTRACT` | 0x40 / 0x41 / 0x42 | HUD state: KCN balance, quote with "? Y/N", up to three contract progress bars |
| `EVENT` (chip → laptop) | 0x8F | `INTERACT` (3) on E near an entity within 3 blocks; `CONFIRM` (4) on Y/N while a quote is shown |

`edit_box` makes the chip the authority, so a bad laptop cannot corrupt the world. An edit must:

- stay inside the 16³ zone set when the player pressed E (around the player, or the demo plot),
- stay within y 1..28,
- use block type ≤ 9 (or air),
- land only in loaded chunks,
- not overwrite bedrock, and for a non-air block not overlap the player; `PLACE` only into air, and a non-air `FILL` only fills air cells,
- be the only edit command this frame, with at most 256 cells,
- fit in the cell bucket (up to 512, refilled by 16 per frame).

Result codes: `OK, CRC, BAD_OP, ZONE, BAD_BLOCK, PROTECTED, RATE, BUSY, NOT_LINKED, BAD_ENTITY`.

## Memory budget

**DMEM as linked.** The table below is measured in `game/README.md` on `kc_chip.elf` (Stage 0, default options, LLVM 18) at main `12faff7`, not on the Stage 2 build:

| Item | Bytes |
|---|---|
| Reserved shared state (camera 48 + `kc_rparams` 80, padded) | 256 |
| Per-frame arena | 8,192 |
| Entity boxes, records, row bins, spans, bitmasks, state | 14,288 |
| Chunk slot tables, dirty mask, tag key | 118 |
| Everything else (`.rodata` + `.data` + `.bss`) | 1,659 |
| Section padding and `.data` load copy | 23 |
| Lane stacks, 8 x 1 KB | 8,192 |
| **Total** | **32,728 of 32,768 (40 spare)** |

The largest entity array is `ent_bin` (120 rows x 72 boxes = 8,640 B). `KC_GEN_BITMAP=1` adds 8,192 B and does not fit next to the default 8 KB arena.

**`kc_budget.h`.** This header statically asserts a "192 KiB rendering + real-time" formula: world window 64 KiB (4 bits per block), textures + palette ~12.4 KiB, chunk tables, and an entity estimate. A second assertion adds two 160x120 framebuffers. The formula is a design-budget check, not DMEM accounting. Its entity term counts 5,004 B against the 14,288 B actually linked, because it omits `ent_bin` and `ent_bin_n`. Use the ELF for real usage.

**IMEM.** 32 KB. `game/README.md` reports `.text` of 32,180 B in `kc_chip.elf` and 30,944 B in `kc_chip8_vtrace.elf` at `12faff7`. The `-Os` game files, `NO_UNROLL` loops in `terrain.c`, the out-of-line `solid()` in `entity.c`, and leaving the FPS overlay and entity fast path out of Stage 0/1 builds all exist to stay under that limit.

## Assets

`tools/gen_assets.py` (deterministic; run by `make`) writes `gen/`:

| File | Contents |
|---|---|
| `palette.hex` | 256 lines of RGB444 (`11:8 R, 7:4 G, 3:0 B`); entry = pixel byte. 15 base colours x 4 shades x 4 fog levels, plus colour 15 as a 16-step sky gradient. Loaded into palette RAM at `0x6000_0000`. |
| `textures.hex` | 12,288 lines, one texel byte each, index `((type*3+face)<<8)\|(v<<4)\|u`, values 0-14. Still generated for the RTL's `$readmemh`; the game does not read it. |
| `kc_tables.h` | `KC_FACE_COLORS` (48), `KC_FACE_PIX` (256), `qrcp` seed and sine constants, overworld/Nether palette swap lists |
| `kc_assets.h` | Textures + palette as C arrays (laptop build) |
| `atlas.png`, `textures_atlas.png` | Preview, and an editable atlas |

Block art is drawn procedurally at 8x8 and doubled to 16x16. If `assets/textures.png` exists (`make atlas-edit` copies the generated atlas there), it overrides the procedural art; RGB pixels snap to the nearest of the 15 base colours. Colour 15 is reserved for sky.

Block types (`blocks.h`, all 16 4-bit codes): 0 air, 1 grass, 2 dirt, 3 stone, 4 cobble, 5 log, 6 leaves, 7 planks, 8 sand, 9 brick, 10 bedrock, 11 netherrack, 12 lava, 13 glowstone, 14 obsidian, 15 portal.

## Shared state

The game writes two blocks the kernel reads (`kc_hal.h`):

| Address | Struct | Fields |
|---|---|---|
| `0x1000_0000` | `kc_camera` (48 B) | `origin[3]` (absolute world coords, eye), `forward[3]`, `right_step[3]`, `up_step[3]` (Q16) |
| `0x1000_0030` | `kc_rparams` (80 B) | `width`, `height`, `max_steps`, `sky_k`, `fog_d[3]`, `right[3]`, `up[3]`, `focal`, `corner_x`, `corner_z`, `hud_x0/x1/y0/y1` |

Kernels subtract the committed window corner (`corner_x/z`, equal to `WIN_ORIGIN`) to get window-relative ray origins.

Measured frame rates and the cost of each kernel stage are on [Performance](Performance).
