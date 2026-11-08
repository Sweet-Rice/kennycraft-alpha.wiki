# Performance

Frame rates per hardware configuration, FPGA resources and timing, and how to reproduce each number. The board build is `top_s2p100`: the pipelined Stage 2 core at 100 MHz with 8 lanes, the divergence stack, the VTRACE ray unit, QRCP and three framebuffers (`fpga/top_s2p100/sources.tcl`, `fpga/sources.tcl`). See [Architecture](Architecture) for the other targets.

## Summary

| Result | Value | Source |
| --- | --- | --- |
| `top_s2p100`, 160×120, Verilator | 246,677 cycles per frame = 405 fps | `t_top_frame`, d9e29e9 |
| `top_s2p100`, 320×240, Verilator | 941,501 cycles per frame = 106 fps | `t_top_frame`, d9e29e9 |
| `top_s2p100`, 320×240, board | 98 fps on the in-game overlay | FPS overlay, d9e29e9 build |
| `top_s2p100`, 160×120, board | 59.4 new frames/s while turning | `README.md` (capture card) |
| `top_s2p100` resources | 27,340 LUT, 14,971 FF, 111.5 BRAM36, 48 DSP | `README.md`, build at main 7315b19 |
| `top_s2p100` timing | core clock WNS +0.100 ns at 10 ns, hold +0.030 ns, every clock met | `README.md`, same build |

The display shows at most one new frame per refresh (about 59.5 Hz), so any render rate above that shows up on the monitor as about 60 new frames per second. The render rate still matters: it is the input latency, and it is what the overlay reports.

## How frame time is measured

All Verilator numbers come from `tb/top/t_top_frame.sv`, run through `make tb-top-t_top_frame` (`tb/top/tb.mk`). It simulates the whole board top `rtl/top.sv`, with `rtl/ddr/ddr_model.sv` standing in for the MIG, runs the chip image `TOP_ELF`, and prints the core cycle (MMIO `CYCLES`) of every FB_SWAP plus the cycles since the previous one:

```
t_top_frame: FB_SWAP <n> at core cycle <c>, <cycles> cycles after FB_SWAP <n-1>
```

The frame time is the cycle count between two FB_SWAPs at the spawn pose with no entities. That interval is one full pass of the frame loop `kc_frame` (`game/src/kc_main.c`): keys, physics, entities, `world_update`, picking, camera, the render kernel, the overlay and the swap.

`t_top_frame` builds `rtl/top.sv` with its default `CORE_MHZ = 50`, so `CYCLES` counts core cycles. Rates at 100 MHz are the same cycle count divided into 100 MHz; the simulation does not run the core at 100 MHz. `CYCLES` itself always counts 20 ns ticks: at 100 MHz `kc_soc` builds `mmio` with `CYCLE_DIV = 2` (`rtl/soc/kc_soc.sv`, `rtl/soc/mmio.sv`), so software that converts `CYCLES` at 50 MHz runs unchanged at either clock.

The `TOP_ELF` builds set the core configuration of the simulated top (`tb/top/tb.mk`):

| `TOP_ELF` | Game build | `LANES` | `HAS_DIV_STACK` | `HAS_RAY_UNIT` | `HAS_QRCP` | `FB_COUNT` | Matches |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `kc_chip` (default) | 1 lane, software DDA | 1 | 0 | 0 | 0 | 2 | `top_s0` |
| `kc_chip8` | 8 lanes, software DDA | 8 | 1 | 0 | 0 | 2 | `top` (Stage 1) |
| `kc_chip8_vtrace` | 8 lanes, `-DKC_VTRACE=1 -DKC_QRCP=1` | 8 | 1 | 1 | 1 | 3 | `top_s2`, or `top_s2p`/`top_s2p100` with `PIPELINED=1` |

`PIPELINED=1` builds the top on the pipelined core (`rtl/core_pipe/`) into its own model directory and output directory (`obj_dir/top_pipe`).

## Frame rate per configuration

Measured on origin/main d9e29e9 with Verilator 5.020, 160×120 unless noted. fps = core clock / cycles per frame.

| Configuration | `TOP_ELF` | Core | Cycles per frame | fps |
| --- | --- | --- | --- | --- |
| Stage 0 (`top_s0`): 1 lane, software DDA | `kc_chip` | multi-cycle, 50 MHz | 68,040,001 | 0.73 |
| Stage 1 (`top`): 8 lanes, software DDA | `kc_chip8` | multi-cycle, 50 MHz | 11,759,998 | 4.25 |
| Stage 2 (`top_s2`): VTRACE + QRCP | `kc_chip8_vtrace` | multi-cycle, 50 MHz | 596,381 | 83.8 |
| Stage 2 pipelined (`top_s2p`) | `kc_chip8_vtrace`, `PIPELINED=1` | pipelined, 50 MHz | 246,677 | 202.7 |
| Stage 2 pipelined (`top_s2p100`) | `kc_chip8_vtrace`, `PIPELINED=1` | pipelined, 100 MHz | 246,677 | 405 |
| `top_s2p100`, `qrcp()` in software | `kc_chip8_vtrace` without `-DKC_QRCP=1`, `PIPELINED=1` | pipelined, 100 MHz | 718,492 | 139 |
| `top_s2p100`, 320×240 | `kc_chip8_vtrace` with `KC_WIDTH=320`, `PIPELINED=1` | pipelined, 100 MHz | 941,501 | 106 |

The software-`qrcp()` frame is byte-identical to the QRCP-instruction frame: the QRCP instruction is bit-exact with `qrcp()` in `game/src/fixed.c` (`game/src/fixed.h`, D22). On this frame the instruction saves 471,815 cycles, 66% of the software-`qrcp()` frame.

### Earlier measurements in the READMEs

`README.md` and `game/README.md` report the Stage 2 frames measured with `make tb-top-t_top_frame TOP_ELF=kc_chip8_vtrace TOP_SWAPS=6` (add `PIPELINED=1`): 160×120 at main 12faff7, 320×240 at main 7315b19.

| Frame | Multi-cycle, 50 MHz | Pipelined, 50 MHz | Pipelined, 100 MHz |
| --- | --- | --- | --- |
| 160×120 | 596,381 cycles, 83.8 fps | 246,677 cycles, 202.7 fps | 405.4 fps |
| 320×240 | 2,296,081 cycles, 21.8 fps | 941,479 cycles, 53.1 fps | 106.2 fps |

The 160×120 counts are unchanged at d9e29e9; the pipelined 320×240 frame is 22 cycles longer (941,501). `README.md` notes that the two cores' 160×120 frames are byte-identical.

## Double buffering quantizes frame time

With `FB_COUNT = 2` (Stage 0 and Stage 1 builds) a store to FB_SWAP stays pending until the next vblank flips the front buffer (`rtl/display/display.sv`), and `kc_draw_world` spins on `while (FB_SWAP) {}` before the kernel (`game/src/kc_main.c`, D21). Every frame therefore takes a whole number of display refreshes.

One refresh is 800 × 525 = 420,000 pixel clocks at 25 MHz (`rtl/display/vga_timing.sv`, `rtl/display/clk_gen.sv`): 16.8 ms, 59.52 Hz, or 840,000 core cycles at 50 MHz. The Stage 0 and Stage 1 frames above are exactly that:

| Build | Cycles per frame | Refreshes |
| --- | --- | --- |
| `kc_chip` (Stage 0) | 68,040,001 | 81 |
| `kc_chip8` (Stage 1) | 11,759,998 | 14 |

Their real render time is somewhere below that and is not visible in this measurement.

With `FB_COUNT = 3` (every Stage 2 build, D24) a swap makes the draw buffer the ready frame (replacing an older ready frame vblank has not shown yet) and hands the CPU a free buffer within about 10 core cycles. FB_SWAP reads 1 only during that hand-over, so the same wait loop no longer waits for vblank and the frame time is the render time (`rtl/display/display.sv`, `README.md`). The ready frame becomes the front buffer at the next vblank, so the monitor still shows at most one new frame per refresh.

## On the board

- **FPS overlay.** Press **F** in game (`scripts/kc.py` and `scripts/kc_live.py` send it). `draw_perf` in `game/src/game.c` prints 50,000,000 / `kc_frame_cycles`, rounded, where `kc_frame_cycles` is the `CYCLES` time of the last pass through `kc_frame` (`game/src/kc_main.c`). It is a render rate, not a display rate, and it reads the current view, not the spawn pose. It is compiled in for Stage 2 chip builds and the laptop build only (`KC_PERF_HUD` in `game/src/game.c`): the Stage 0/1 chip builds have no instruction memory to spare, and `KC_FIXED_DT` builds keep `CYCLES` out of game state.
- **Measured.** On d9e29e9, `top_s2p100` with the 320×240 game, the overlay read 98 fps. `README.md` reports, for `top_s2p100` with the 160×120 game: boots, error LED off, 59.4 new frames/s on the capture card while turning, live play over the UART, and a 60 s soak with no blank or frozen frames.
- **Display limit.** The VGA output is 640×480 at about 59.5 Hz from the 25 MHz pixel clock, and the front buffer changes only at vblank, so visible new frames cap near 60/s whatever the render rate.

## Where frame time goes

The numbers in this section come from code comments and the cycle tables in `README.md`; none is a per-frame profile.

### Frame structure

The render kernel (`game/src/render.c`) runs on all 8 lanes: each lane owns one pixel of a 4×2 block, and the kernel walks blocks in rows. At 160×120 that is 2,400 blocks per frame. Blocks entirely under the hotbar are not traced, since the overlay overwrites them every frame: at 160×120 the hotbar (`hotbar_rect` in `game/src/game.c`) covers 5 block rows of 22 blocks, so 2,290 blocks are traced (derived from the code). At 246,677 cycles per frame that is about 108 pipelined-core cycles per traced block, including all the game logic outside the kernel.

The game logic before the kernel (keys, physics, entities, `world_update`, picking, camera) runs on lane 0. `world_update` generates at most one chunk per frame after startup, and a never-seen chunk costs one extra asynchronous DDR3 LOAD before it is generated (`game/src/chunks.c`, `game/src/chunks.h`). See [Game](Game) and [DDR3-Chunk-Store](DDR3-Chunk-Store).

### Per block, Stage 2

- **VTRACE.** The walk takes `WORLD_LATENCY = 2` cycles per step. That is the world bandwidth floor: with two world copies (D17), each copy's two ports read 4 lanes in 2 cycles. A walk of N steps keeps the unit busy for 2N + 1 cycles (`rtl/vtrace/vtrace.sv`). The step cap is `KC_MAX_STEPS`, 64 by default (`game/src/kc_main.c`). `game/README.md` counts 297,672 steps for the 160×120 spawn shot at that cap.
- **Overlap.** `VTRACE x0` starts the walk and retires at once. While it runs, the kernel builds the next block's ray in registers. It then reads this walk's result (`VGET` waits for the walk), sets and starts the next ray, and only then shades and stores the current block. The row's first block starts before the loop and its last block is shaded after it (`game/src/render.c`, `game/src/trace.h`). On the pipelined core, a custom-1 instruction issued while a `VTRACE x0` walk is in flight waits in EX, and world accesses and MMIO stores wait in MEM (`README.md`).
- **Ray setup.** Each block needs tDelta for x and z, through `qrcp()`, because the y component is shared by the whole row (the camera never rolls). The QRCP instruction takes 8 cycles after the previous retirement on the pipelined core, 12 after a flush (`README.md`). In software, `qrcp()` is a computed seed plus a Newton step (`game/src/fixed.c`). Swapping one for the other is the 246,677 vs 718,492 cycle difference above.
- **Shading.** The plain pixel loop touches memory twice: one `LBU` from the 256-entry face table and the framebuffer store. Every per-frame constant and the ray stay in registers with no spills. Fog is three `SLT`s and costs nothing per pixel (`game/src/render.c`).
- **Entities.** The entity loop is a separate function: inlined into the plain loop, its extra live values made clang spill 9 values per block even with no entities on screen (+28% frame time, `game/src/render.c`). Only block rows that an entity box covers run it (`kc_render_frame`).

### Software DDA (Stage 0 and Stage 1)

Without the ray unit, `kc_trace` runs `vtrace_ref` in C (`game/src/trace.c`). `game/README.md` counts 53 RV32I instructions per DDA step on `kc_chip8.elf` and 49 on `kc_chip.elf` (`llvm-objdump -d`). On 8 lanes every load and store is lane-serial: an 8-lane `LW` takes about 12 cycles on the multi-cycle core, and so does a spill reload (`game/src/render.c`).

### Core

The multi-cycle core's per-class CPI is checked by `make tb-core-t_cpi` (`tb/core/t_cpi_tb.sv`, `tb/core/sw/t_cpi.S`), which prints it. `README.md` lists the pipelined core's back-to-back costs: 1 cycle for ALU, LUI, AUIPC and correctly predicted taken branches; 2 for the MUL family; 5 for mispredicted or unpredicted control flow and mask writers (flush 4); N + 3 for a load of N bus accesses. On the pipelined core, the lane stacks at dmem 0x6000 to 0x7FFF sit in 8 banks of distributed RAM (`rtl/mem/dmem_win.sv`), so an 8-lane spill or reload takes one cycle when every lane is in its own stack's bank. On pipelined tops, framebuffer reads take 3 cycles. Details are on [Core](Core).

## Resources and timing

`README.md` reports the `top_s2p100` build `build_20261108_115553_1f9ddd` (main 7315b19's game), published as the pre-release `top_s2p100-pr71-rc1`:

| Item | Value |
| --- | --- |
| Slice LUTs | 27,340 |
| Slice registers (FF) | 14,971 |
| Block RAM tiles (BRAM36) | 111.5 |
| DSPs | 48 |
| Core clock setup WNS | +0.100 ns at a 10 ns period |
| Hold | +0.030 ns |
| Every clock | met |

`top_s2p100` builds with timing-driven directives (`kc_timing_opt 1`, `fpga/build.tcl`): synthesis with `-directive PerformanceOptimized -retiming`, `opt_design -directive Explore`, `place_design -directive ExtraTimingOpt`, then `phys_opt_design`, `route_design` and a post-route `phys_opt_design`, each with `-directive AggressiveExplore`. Other targets use the default directives and no post-route `phys_opt_design`.

Clocks on the board (`rtl/top.sv`, `rtl/display/clk_gen.sv`): one MMCM with a 1000 MHz VCO from the 100 MHz oscillator gives the core clock (`CORE_DIV = 1000 / CORE_MHZ`: 20 for 50 MHz, 10 for 100 MHz) and the 25 MHz pixel clock (/40). A second MMCM (`rtl/ddr/ddr_clk.sv`) gives the MIG's 166.67 MHz and 200 MHz clocks.

## Reproducing

From the repo root of a checkout. GNU Make 4.3+ is required, and `README.md` recommends `LC_ALL=C`. `README.md` also notes that with Verilator 5.054 the pipelined RTL fails to compile at a streaming concatenation in `rtl/core_pipe/lane_pipe.sv`. The d9e29e9 numbers above were taken with Verilator 5.020.

Every Verilator number above is the `cycles after FB_SWAP` line of a `make tb-top-t_top_frame` run:

```sh
# Stage 0 and Stage 1 (FB_COUNT = 2, quantized to refreshes)
make tb-top-t_top_frame TOP_ELF=kc_chip         TOP_SWAPS=3
make tb-top-t_top_frame TOP_ELF=kc_chip8        TOP_SWAPS=3

# Stage 2, multi-cycle core (top_s2)
make tb-top-t_top_frame TOP_ELF=kc_chip8_vtrace TOP_SWAPS=4

# Stage 2, pipelined core (top_s2p / top_s2p100: same cycles)
make tb-top-t_top_frame TOP_ELF=kc_chip8_vtrace TOP_SWAPS=6 PIPELINED=1
```

Read the later `cycles after FB_SWAP` lines; the first frame includes boot and the initial chunk loads. If a run stops on its timeout before reaching `TOP_SWAPS`, raise `TOP_TIMEOUT` (board seconds, default 20). This matters most for the Stage 0 build at 1.36 s per frame.

- **Software `qrcp()`.** No make variable selects it: `tb/top/tb.mk` builds `kc_chip8_vtrace` through game's `CHIP_ELF` macro with `-DKC_LANES=8 -DKC_VTRACE=1 -DKC_QRCP=1`. For the number above, the same ELF was built through `CHIP_ELF` with `-DKC_LANES=8 -DKC_VTRACE=1` only, converted to `kc_imem.hex` and `kc_dmem.hex` the way `tb/top/tb.mk` does (`objcopy` of `.text` and of `.rodata` + `.data`, then `tb/core/sw/bin2hex.py`), put in a directory with `textures.hex` and `palette.hex`, and run with `TOP_HEX=<that directory> PIPELINED=1` (`TOP_ELF=kc_chip8_vtrace` keeps the Stage 2 hardware, so `HAS_QRCP = 1`; the game simply does not use the instruction). Its `frame1.ppm` compares equal (`cmp`) to the QRCP-instruction frame.
- **320×240.** The boot resolution is `KC_WIDTH` in `game/src/kc_main.c` (default 160; 160 or 320). `game/build/defs` tracks only `KC_DEFS` in `game/Makefile`, not `CHIP_CC`, so first delete the cached `game/build/chip8_vtrace/` objects and `game/build/kc_chip8_vtrace.elf`, then build the images with `make CHIP_CC='clang -DKC_WIDTH=320' obj_dir/top_hex/kc_chip8_vtrace/{kc_imem,kc_dmem,textures,palette}.hex` and run `make tb-top-t_top_frame TOP_ELF=kc_chip8_vtrace TOP_HEX=<that directory> PIPELINED=1`. `t_top_frame`'s frame capture expects the 160×120 mode, where every framebuffer pixel is a uniform 4×4 block on the VGA pins, so at 320×240 it aborts after the cycle lines print: only the FB_SWAP cycle counts are valid.
- **Profile.** `TOP_ARGS='+prof=<file> +prof_swap=<N>'` writes a per-PC profile of the core cycles from FB_SWAP N to N+1: cycles, retires, summed active lanes, memory-state cycles and the bus region of the last data access (`tb/top/t_top_frame.sv`). `+wlog=<file> +wlog_swap=<N>` logs every world load the LSU issues in that frame.
- **Resources and timing.** `KC_TARGET=top_s2p100 vivado -mode batch -source fpga/build.tcl` after `make top-hex`. Outputs go to `build/out/top_s2p100/` (or `FPGA_BUILD_OUT`): `timing.rpt`, `check_timing.rpt`, `utilization.rpt`, `utilization_hier.rpt`, `paths.rpt` and `paths_summary.rpt` (the core clock's worst setup paths). `build/summarize.py` extracts WNS per clock and LUT/FF/BRAM36/DSP from those reports into `summary.json`.
- **Board FPS.** Program the board (`make board`, or `fpga/patch_bit.sh` with `program`), play with `make keys` or `scripts/kc_live.py`, and press **F**. See [Build-and-Verification](Build-and-Verification).
