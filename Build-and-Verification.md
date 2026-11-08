# Build and Verification

This page covers building the software, running the simulations, building bitstreams, and getting new programs onto the board. Run everything from the repo root. The board bitstream is `top_s2p100`: Stage 2, pipelined core, 100 MHz core clock. Its software images are the `kc_chip8_vtrace` game build.

Sources: `Makefile`, `mk/bench.mk`, `tb/*/tb.mk`, `scripts/`, `fpga/`, `build/`, `game/Makefile`.

## Toolchain

| Tool | Used for | Where it is set |
| --- | --- | --- |
| RISC-V GCC `riscv64-unknown-elf-` (default `/home/tai/AMD/2026.1/gnu/riscv/lin/bin/`, override `RISCV_PREFIX` or `CROSS`) | Bench programs (`make sw`, `sw/tests/*.S`), `tb/core` test programs, `objcopy`, `objdump` and `nm` for every image | `mk/bench.mk`, `tb/core/tb.mk`, `tb/isa/tb.mk` |
| clang (`CHIP_CC`, `GAME_CHIP_CC`) | Game chip builds: `--target=riscv32-unknown-elf -march=rv32i_zmmul -mabi=ilp32 -mno-relax`, `-O2` for kernel files and `-Os` for lane-0 game files | `game/Makefile`, `mk/bench.mk` |
| `zig cc` (`HOST_CC`) | Host C: golden-shot reference renderer, VTRACE and QRCP golden-vector generators, `make arena-host` | `mk/bench.mk`, `tb/vtrace/tb.mk`, `tb/qrcp/tb.mk` |
| Verilator (`VERILATOR`) | All simulation and lint | `Makefile` |
| Vivado 2026.1 (`VIVADO_BIN`, default `/home/tai/AMD/2026.1/Vivado/bin`) | Synthesis, implementation, `updatemem`, JTAG programming | `fpga/patch_bit.sh`, `scripts/board.sh` |
| Python 3 with Pillow | Test runners, image converters, PNG comparison | `scripts/` |
| SDL3 through `pkg-config` (optional) | Live `kcvl` window; without it the harness builds headless only | `mk/bench.mk` |

All software targets `rv32i_zmmul`: multiply in hardware, no divide; `-lgcc` covers the rare division (D5). Bench C flags: `-march=rv32i_zmmul -mabi=ilp32 -O2 -ffreestanding -nostdlib -fno-builtin -msmall-data-limit=0 -Wall -DKC_CHIP -Isw` (`mk/bench.mk`).

Verilator version: `tb/ddr/tb.mk` notes that Verilator 5.020 cannot parse Vivado's XPM sources, so simulation and lint compile behavioral stand-ins from `tb/ddr/xpm_sim.sv`. The README pins Verilator 5.020 and reports that 5.054 fails to compile the current pipelined RTL at the streaming concatenation in `rtl/core_pipe/lane_pipe.sv`. No Makefile uses `zig c++`: Verilator builds its C++ with its default compiler.

The README also asks for GNU Make 4.3 or newer, since the Makefiles use grouped targets (`&:`). It recommends `LC_ALL=C` so that `tb/core/tb.mk` sorts before `tb/core_pipe/tb.mk`. `tb/core_pipe/tb.mk` stops with an error if it is included first.

## Top-level make

`Makefile` includes `$(wildcard tb/*/tb.mk)`. Each fragment adds its testbench and lint targets to `TB_TARGETS`, and `mk/bench.mk` is included through `tb/bench/tb.mk`.

| Target | What it does |
| --- | --- |
| `make` / `make check` | Runs every target in `TB_TARGETS`, `JOBS` at a time (default `nproc`, or the `-j` you give). Output is grouped per target (`--output-sync=target`), and each testbench's C++ builds with one job. Prints `make check: N target(s) passed` |
| `make clean` | Removes `obj_dir/` and `out/` (`clean-bench`) |

Build details from `Makefile`:

- `VL_TB` testbenches (`--binary --timing`) link one shared copy of Verilator's runtime (`verilated.o`, `verilated_timing.o`, `verilated_threads.o`). It is built once in `obj_dir/vlrt` and rebuilt when `obj_dir/vlrt/key` changes. The key records the Verilator version, `VERILATOR_ROOT` and the flags. Testbenches that need `--trace` or DPI must use `VL_TB_BASE` and get their own runtime.
- `VL_EXE` testbenches have a C++ main that drives the clocks, with no `--timing`. Their C++ is built at `-O3`.
- `VL_LINT` is `--lint-only -Wall`.

## What `make check` runs

| Area (fragment) | Targets | Checks |
| --- | --- | --- |
| ISA (`tb/isa/tb.mk`) | `tb-isa-encoding`, `tb-isa-asm`, `lint-isa` | Every encoding-table row and every illegal case goes through `rtl/isa_decode_check.sv`. `scripts/check_encoding.py` assembles `sw/tests/encoding.S` and compares the objdump words with its built-in table. `scripts/check_encoding.py --wiki <file>` also cross-checks that table against the `### Custom instruction formats` table of a wiki page. The `KC_WIKI=<dir>` option of `tb-isa-asm` still appends `/Tai_2.md`, a page that no longer exists, so run the cross-check by hand: `python3 scripts/check_encoding.py --wiki <wiki checkout>/ISA.md` |
| Core (`tb/core/tb.mk`) | `tb-core-<t>`, `tb-core-<t>-l8`, `tracediff-core-<t>`, `tb-core-t_illegal-ray`, `tb-core-t_illegal-qrcp`, `tb-core-t_qrcp[-l8]`, `tb-core-t_vtrace_async`, `lint-core` | Multi-cycle core (`kc_soc`) running assembly from `tb/core/sw/*.S`. Covers directed datapath tests, UART, MMIO, illegal cases, CPI, LANEID, LSU order and coalescing, mask control, uniform-branch checks (ERR.DIVERGE), the divergence stack, stalling slaves, traps on lanes other than 0, QRCP against `game/src/fixed.c` `qrcp()`, and asynchronous `VTRACE x0` with its interlocks. `tracediff-core-<t>` runs the test at `LANES=8` with only lane 0 able to activate (`LANE0_ONLY`) and requires the same retire trace as `LANES=1`. Lint covers `LANES` 1, 3 and 8, with and without the divergence stack, ray unit and QRCP |
| Pipelined core (`tb/core_pipe/tb.mk`) | `tb-core-pipe-<t>`, `tracediff-core-pipe-<t>`, `tb-core-pipe-t_pipe_stress[-ref]`, `tb-core-pipe-t_dwin[-ref]` and their tracediffs, `lint-core-pipe` | Every core test at `PIPELINED=1`, with `tb/core_pipe/core_pipe_halt_check.sv` bound in. Each pipelined retire trace must match the multi-cycle one, compared without cycle numbers by `tb/core_pipe/tracediff_pipe.py`. Poll loops and `CYCLES` reads listed in `CORE_PIPE_TD_<t>` are collapsed or masked. `t_cpi`, `t_qrcp` and `t_mmio` have pipelined variants with the pipelined CPI and latencies. `t_pipe_stress` exercises back-to-back hazards, and `t_dwin` the distributed-RAM dmem window. Lint covers every `LANES` × `HAS_DIV_STACK` × `HAS_RAY_UNIT` × `HAS_QRCP` combination for `LANES` 1, 3 and 8 |
| QRCP (`tb/qrcp/tb.mk`) | `tb-qrcp-model`, `tb-qrcp-unit`, `tb-qrcp-pipe-eq` | A C model of `rtl/core/qrcp.sv` against the normative `qrcp()` in `fixed.c` (every 251st input plus edge classes), checking that `sw/tests/t_qrcp_buckets.inc` is current. `qrcp.sv` runs against golden vectors (2 × 20000 random, seed 0x4B43). `rtl/core_pipe/qrcp_pipe.sv` must match `qrcp.sv` on 1,000,000 random inputs (D22) |
| VTRACE (`tb/vtrace/tb.mk`) | `tb-vtrace-l2`, `tb-vtrace-l1`, `lint-vtrace` | `rtl/vtrace/vtrace.sv` at `WORLD_LATENCY` 2 (two world copies, D17) and 1, against golden vectors from `tb/vtrace/golden.c`. That program links `game/src/trace.c` and `fixed.c` unchanged; `VTRACE_SEED` picks the random world and rays |
| DDR3 (`tb/ddr/tb.mk`) | `tb-ddr-t_chunk_roundtrip`, `-t_slot_valid`, `-t_ring` (each also as `-rdbuf`, `RD_BUF=1` as on pipelined tops), `tb-ddr-t_ddr_test`, `lint-ddr` | `chunk_engine`, `ddr_bridge` and `world_remap` against `ddr_model`, plus the standalone `fpga/ddr_test` top end to end |
| Display (`tb/display/tb.mk`) | `tb-display-display_tb`, `tb-display-display3_tb`, `lint-display` | Double buffering: six captured frames compared byte for byte with expected PPMs. Triple buffering (`FB_COUNT=3`, D24) is self-checked: role invariants, FB_SWAP read value, mailbox, promote and random swaps |
| Top (`tb/top/tb.mk`) | `tb-top-t_top_frame`, `lint-top` | Full `rtl/top.sv` frame capture (below). Lint covers Stage 0, Stage 1, Stage 2 with and without QRCP, and Stage 2 with `PIPELINED=1` (the `top_s2p` configuration) |
| Bench (`tb/bench/tb.mk`) | `check-bench` | The `kcvl` bench (below) |

Run any single target by name, e.g. `make tb-core-t_cpi` (prints the measured CPI per instruction class) or `make tb-core-pipe-t_mask-l8`. Add `PLUSARGS=+trace` to a `tb/core` target for a per-instruction retire trace.

Targets that exist but are not part of `make check`:

| Target | Purpose |
| --- | --- |
| `make tracediff-base-core` | The `CORE_ALL` tests (`datapath_tb`, `program_mem_tb` and the `tb/core/sw` programs) except the divergence-stack ones, built against the Stage 0 `rtl/core` from git ref `CORE_BASE_REF` (default `16bccea`); its `LANES=1` trace is compared with the current core's |
| `make qrcp-exhaustive` | The QRCP model check on all 2^32 inputs |
| `make qrcp-bench-inc` | Regenerates `sw/tests/t_qrcp_buckets.inc` from `fixed.c` |

## Bench (`mk/bench.mk`)

The bench runs whole programs on `kcvl`, the Verilated chip model, using the harness in `tb/harness/`. There is no separate instruction-set simulator.

### Configuration variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `STAGE` | 0 | 0, 1 or 2; sets the defaults below and which tests run |
| `LANES` | 8 at Stage 1/2, else 1 | Lane count |
| `HAS_DIV_STACK` | 1 at Stage 1/2 | Divergence stack |
| `HAS_RAY_UNIT`, `HAS_QRCP` | 1 at Stage 2 | VTRACE unit, QRCP |
| `FB_COUNT` | 3 at Stage 2, else 2 | Framebuffers |
| `CHIP_TOP` | `top` at Stage 2, else `bench_chip` | `rtl/top.sv`, or `tb/harness/bench_chip.sv` (same RTL without board clocking or ray unit, always 2 framebuffers). `STAGE=2 CHIP_TOP=bench_chip` is an error |
| `PIPELINED` | 0 | 1 builds on `rtl/core_pipe`; models go in `out/vl-pipe` |
| `DDR` | 1 | Include the DDR tests |
| `TRACE` | 0 | 1 builds `kcvl` with VCD support |
| `PAL_HEX`, `TEX_HEX` | empty | Palette and texture images baked into `kcvl` |

The board-only cells (`clk_gen`, `ddr_clk`, `BUFG`, `mig_ddr3`) are replaced by `tb/harness/stubs/*.sv`, and the XPM cells by `tb/ddr/xpm_sim.sv`.

### Targets

| Target | What it does |
| --- | --- |
| `make sw [PROG=file.c]` | Builds `out/kc.elf`, `kc.dis`, `kc.map`, `kc_imem.hex` and `kc_dmem.hex` from `sw/crt0.S`, `PROG` (default `sw/demo/pattern.c`) and `sw/arena.c`, linked with `sw/kc.ld` |
| `make vl [RUN_ARGS=...]` | Builds and runs `kcvl` on `out/kc_*.hex` |
| `make vl-fixture`, `make check-fixture` | A CPU-less fixture top (`tb/harness/fixture/`) used to check the harness itself: pixels, frame-boundary UART, replay, run control and VCD windows (`scripts/check_fixture.py`, `scripts/check_harness.py`) |
| `make check-stage` | All self-checking tests for the current `STAGE` through `scripts/run_tests.py` |
| `make test-stage0`, `make test-ddr`, `make test-<t>` | A subset, or one test |
| `make test-images`, `make test-stage1-build` | Build the test images without running them |
| `make golden-check` | Golden shot (below) |
| `make check-bench` | `check-fixture`; `check-stage` at Stages 0, 1 and 2; `golden-check` at Stage 0, Stage 1 (on `top`) and Stage 2 (`-DKC_VTRACE=1 -DKC_QRCP=1`) |
| `make tracediff REF=...` | Retire-trace comparison against a reference build (below) |
| `make arena-host` | Compiles `sw/arena.c` for the host with `HOST_CC` |
| `make board`, `make keys` | Board access (below) |

`make check-bench PIPELINED=1` runs the same bench on the pipelined core.

### Self-checking tests

`sw/tests/t_*.S` are built by `scripts/run_tests.py` with `-DKC_STAGE=<n>`, `sw/crt0.S`, `sw/arena.c` and `sw/kc.ld`. They run on `kcvl --headless --max-cycles 20000000`. A test passes when its UART output contains `PASS` and no `FAIL`; `t_uart` must also echo its `.keys` input exactly. Tests that end in a hardware error must halt with the expected `ERR` at the PC of their exported `err_site` symbol. These are the `t_illegal_*` tests (ILLEGAL), `t_branch_uniform` and `t_jalr_uniform` (DIVERGE), and `t_divstack_overflow` (DIVSTACK). A `sw/tests/<t>.keys` file is replayed as UART input.

| Set | Tests |
| --- | --- |
| Stage 0 (always) | `t_zmmul t_uart t_illegal_div t_illegal_ecall t_illegal_csr t_illegal_misaligned t_illegal_vget2 t_illegal_vset8 t_illegal_unknown t_illegal_misaligned_jalr t_illegal_misaligned_branch t_illegal_misaligned_jal t_fbswap` (`t_fbswap3` replaces `t_fbswap` with 3 framebuffers) |
| DDR (`DDR=1`) | `t_chunk_roundtrip t_slot_valid t_ring` |
| Stage 1 and 2 | `t_laneid t_mask t_ballot t_maskgetset t_lsu_order t_branch_uniform t_divstack t_divskip t_mask_zero t_mmio_lanes t_jalr_uniform t_div_nested_lmask t_divstack_overflow` |
| Stage 2 | `t_vtrace t_qrcp` |

`sw/tests/t_vtrace_expected.inc` is generated by `scripts/gen_vtrace_expected.py`. It compiles `sw/ref/vtrace_vectors.c` against the game's `trace.c` and `fixed.c`.

### `kcvl` options and exit codes

`kcvl [--headless] [--frames N] [--max-cycles N] [--keys FILE] [--record FILE] [--png-dir DIR] [--expect-pass] [--expect-err NAME[@PC]] [--trace FILE] [--vcd FILE --vcd-window START:END]` (`tb/harness/main.cpp`). It writes one PNG per frame the RTL accepts (default `out/frames`). Live keys reach the UART at those swaps, as in a `--keys` replay. `--vcd` needs `TRACE=1`.

| Exit | Meaning |
| --- | --- |
| 0 | Pass / normal end |
| 1 | `--expect-pass` saw FAIL, or `--expect-err` saw the wrong ERR or PC |
| 2 | `--max-cycles` reached |
| 3 | Unexpected ERR halt |
| 4 | Jump-to-self halt (`0x0000006f` retired twice in a row at the same PC) |
| 5 | Harness or option error |

### Golden shots

`make golden-check` runs `make -C game shots`, which uses the plain-C host renderer to write each shot's raw 320×240 back buffer to `game/out/shots/<name>.fb`. It then builds `kcvl` in `out/golden/vl*` with `PAL_HEX=game/gen/palette.hex TEX_HEX=game/gen/textures.hex`. For each shot, `scripts/golden.py` builds `tb/harness/shots/shot.c` with the game sources and the game's own `CHIP_FLAGS` and per-file `-O`, runs it until the first swap, and compares that frame with the `.fb` through the palette. `scripts/pngdiff.py` compares RGB exactly and writes `diff.png` when they differ. Only `g0_spawn` (width 160, yaw 128, pitch −40) is wired. The script exits 5 if no shot is compared, so a missing reference fails the check.

### Trace comparison

`make tracediff REF=<git ref | checkout dir> [FRAMES=5] [KEYS=file] [IMAGES=dir] [POLLS=1] [REF_MAKE="NAME=VALUE ..."]` (`scripts/compare_ref.py`) builds a reference `kcvl` from a git ref (temporary worktree in `out/ref`) or a checkout directory (built in place in `out/vl-tracediff`). The reference uses the same chip configuration plus `REF_MAKE`. Both models run side by side in `out/traces` on the same `kc_imem.hex`/`kc_dmem.hex` from `IMAGES` (default `out/`) and the same keys. Their retire traces are streamed into the comparison, which stops at the first difference and prints five lines of context (`scripts/tracediff.py`).

Cores with different CPI legitimately differ in MMIO poll loops. `POLLS=1` uses `scripts/tracecollapse.py` to collapse loops whose bodies load from MMIO (0x5000_0000 to 0x5000_0FFF) and that ran a different number of times. It lists every collapsed region with its PC range, registers and iteration counts. Any other difference is a real mismatch. To get a game replay that matches on both cores, build the game with `KC_FIXED_DT=1 KC_TAG_PERSIST=1` (`game/Makefile`).

## Full-top simulation: `t_top_frame`

`make tb-top-t_top_frame` simulates `rtl/top.sv` with the 100 MHz board clock, `ddr_model` in place of the MIG, and the Verilator model in `rtl/display/clk_gen.sv`. `tb/top/t_top_frame.cpp` drives the clocks: board clock 100 MHz, MIG `ui_clk` 83.33 MHz, and `tb/ddr/unisim_sim.sv` under `KC_EXT_CLOCKS`. The program runs to its first FB_SWAP. The next frame is captured from the VGA pins into `frame1_vga.ppm` (640×480) and `frame1.ppm` (160×120), and the test checks that FB_MODE 1 shows each pixel as a uniform 4×4 block. It fails on the error LED, a VGA timing error, or a timeout. Every FB_SWAP is printed with its core cycle (MMIO `CYCLES`) and the cycles since the previous swap.

| Variable | Default | Meaning |
| --- | --- | --- |
| `TOP_ELF` | `kc_chip` | Game build: `kc_chip` (LANES 1), `kc_chip8` (LANES 8, divergence stack) or `kc_chip8_vtrace` (Stage 2: ray unit, QRCP, `FB_COUNT=3`). The core configuration follows the build |
| `PIPELINED` | 0 | 1 uses `rtl/core_pipe`, with its own model directory and `TOP_OUT=obj_dir/top_pipe` |
| `TOP_FRAMES` | 1 | Frames to capture |
| `TOP_SWAPS` | 0 | Also run until N swaps (frame-time measurement) |
| `TOP_TIMEOUT` | 20 | Limit in seconds of board time |
| `TOP_HEX` | `obj_dir/top_hex/$(TOP_ELF)` | Image directory, e.g. images patched with `fpga/patch_bit.sh` |
| `TOP_OUT` | `obj_dir/top` | Output directory |
| `TOP_ARGS` | empty | More plusargs: `+trace_lo=`/`+trace_hi=` (first 64 retires in a PC range), `+prof=FILE +prof_swap=N` (per-PC cycle profile of one frame), `+wlog=FILE +wlog_swap=N` (every world load of one frame) |

To measure the board configuration:

```sh
make tb-top-t_top_frame PIPELINED=1 TOP_ELF=kc_chip8_vtrace TOP_SWAPS=4
```

The `t_top_frame` rule does not pass `CORE_MHZ`, so the simulation uses `rtl/top.sv`'s default of 50. At that setting `CYCLES` counts one tick per core cycle (`rtl/soc/kc_soc.sv`: `CYCLE_DIV = CLK_HZ / 50 MHz`). Frame time at the board clock is the cycle delta divided by the target's core clock; the README's frame rates are computed that way (see [Performance](Performance)).

`tb/top/cmp_capture.py <sim.ppm> <capture.png>` compares the 160×120 Verilator frame with a capture-card frame of the board's VGA output. Colours are classified against per-colour reference means, because the capture path changes gain and gamma. It exits 0 only if all 19200 pixels match.

## Memory images

| Image | Contents | Format |
| --- | --- | --- |
| `kc_imem.hex` | `.text` | 8192 lines, one 32-bit little-endian word each (32 KB imem) |
| `kc_dmem.hex` | `.rodata` + `.data` | 8192 words. The binary starts at byte 0x100 (`sw/kc.ld`: DMEM origin 0x1000_0100) |
| `textures.hex` | Texture atlas | One 4-bit entry per line; the `tex` BRAM is 16384 × 4 (`fpga/build.tcl`) |
| `palette.hex` | 256 palette entries | 12-bit RGB444 (`scripts/golden.py` reads it as `r = c>>8`, `g = c>>4`, `b = c`, 4 bits each) |

Converters:

- `scripts/elf2hex.py <bin> <hex> --offset-bytes N [--words 8192] [--nonempty] [--mem]` is used by the bench. It zero-pads to the full memory, refuses images that do not fit, and with `--mem` prefixes `@00000000` for updatemem.
- `tb/core/sw/bin2hex.py <bin> <hex> <words> [byte_offset]` is used by `tb/core` and `make top-hex`. It produces the same layout.
- `fpga/hex2mem.py <hex> <mem> <width>` turns a `$readmemh` image into an updatemem MEM file: `@00000000`, then 8 words per line, each with ceil(width/4) hex digits. It rejects `@` address records and values wider than `width`.

### `make top-hex`

`make top-hex` (`tb/top/tb.mk`) writes `obj_dir/top_hex/<build>/{kc_imem,kc_dmem,textures,palette}.hex` for `kc_chip`, `kc_chip8` and `kc_chip8_vtrace`. `kc_chip` and `kc_chip8` come from `make -C game chip` and `make -C game chip8`. `game/Makefile` has no target for `kc_chip8_vtrace`, so `tb/top/tb.mk` feeds the game's `CHIP_ELF` macro with `-DKC_LANES=8 -DKC_VTRACE=1 -DKC_QRCP=1`. It then runs the game's `chip_check.sh`, `lane_lint.sh` and `stack_check.sh` on the ELF. Textures and palette are copied from `game/gen`. Run `make top-hex` before any Vivado build of an `rtl/top.sv` target: the asset generator is not run from inside Vivado.

## FPGA flow

`vivado -mode batch -source fpga/build.tcl` runs a non-project build for part `xc7a100tcsg324-1` (Arty A7-100T). `build/build.tcl` is the entry point for the fpga-tools MCP and just sources `fpga/build.tcl`.

- `KC_TARGET` picks the sources: `top` reads `fpga/sources.tcl`; any other name reads `fpga/<name>/sources.tcl`.
- `FPGA_BUILD_OUT` sets the output directory (default `build/out/<target>`).
- `fpga/sources.tcl`, which every `rtl/top.sv` target sources, reads the RTL, IP (`rtl/ddr/mig/mig_ddr3.tcl`) and constraints (`fpga/arty.xdc`, `fpga/top.xdc`, `rtl/ddr/ddr_bridge.xdc`), sets `top` and `generics`, and sets `kc_mmi 1`. `ddr_test` and `display_test` have their own constraint files. A target's `sources.tcl` may also set `kc_timing_opt`.

| `KC_TARGET` | Generics | Images (`obj_dir/top_hex/…`) | Notes |
| --- | --- | --- | --- |
| `top_s2p100` (board build) | `LANES=8 HAS_DIV_STACK=1 HAS_RAY_UNIT=1 HAS_QRCP=1 FB_COUNT=3 PIPELINED=1 CORE_MHZ=100` | `kc_chip8_vtrace` | `kc_timing_opt 1` |
| `top_s2p` | as above, without `CORE_MHZ` (default 50) | `kc_chip8_vtrace` | |
| `top_s2` | `LANES=8 HAS_DIV_STACK=1 HAS_RAY_UNIT=1 HAS_QRCP=1 FB_COUNT=3` | `kc_chip8_vtrace` | Multi-cycle core |
| `top` (default) | `LANES=8 HAS_DIV_STACK=1` | `kc_chip8` | Stage 1 |
| `top_s0` | `LANES=1 HAS_DIV_STACK=0` | `kc_chip` | Stage 0 |
| `ddr_test` | none | none | Standalone DDR3 chunk store test (`fpga/ddr_test/`) |
| `display_test` | none | none | Standalone display pattern (`fpga/display_test/`) |

For the `rtl/top.sv` targets, `fpga/sources.tcl` passes the four images to synthesis with `read_mem` and copies them next to the bitstream; `patch_bit.sh` uses that copy to check the palette. The build stops if an image is missing.

`kc_timing_opt 1` runs synthesis with `-directive PerformanceOptimized -retiming`, `opt_design -directive Explore`, `place_design -directive ExtraTimingOpt`, `route_design -directive AggressiveExplore`, and `phys_opt_design -directive AggressiveExplore` both before and after routing. Builds use at most 14 threads (`set_param general.maxThreads 14`).

Outputs in the output directory:

| File | Contents |
| --- | --- |
| `top.bit` | Bitstream |
| `timing.rpt`, `check_timing.rpt` | Timing summary and checks |
| `paths_summary.rpt`, `paths.rpt` | Worst setup endpoints of the core clock (`clk0_raw`): 3000 in summary form, the worst 300 in full |
| `utilization.rpt`, `utilization_hier.rpt` | Utilization, flat and to hierarchy depth 4 |
| `routed.dcp` | Routed checkpoint |
| `top.mmi` | `write_mem_info`: XPM memories only (the `ddr_bridge` FIFOs) |
| `kc.mmi` | `rtl/top.sv` targets only: imem, dmem and texture BRAMs (`fpga/kc_mmi.tcl`) |
| `kc_imem.hex` … `palette.hex` | Snapshot of the images built in |

`build/summarize.py` runs at the end of the build, which then prints `KC_BUILD_DONE target=… out=…`.

### `kc.mmi`

`write_mem_info` does not describe the inferred `$readmemh` BRAMs. `fpga/kc_mmi.tcl` therefore records each block RAM's `ram_addr_*`/`ram_slice_*` properties right after synthesis and pairs them with the placed `LOC` afterwards. Each memory becomes one updatemem "processor":

| Processor | Cells | Width | Depth |
| --- | --- | --- | --- |
| `imem` | `u_soc/u_imem/*` | 32 | 8192 |
| `dmem` | `u_soc/u_dmem/*` | 32 | 8192 |
| `tex` | `u_soc/u_tex/*` | 4 | 16384 |

updatemem 2026.1 accepts only `RAMB32` memory types and reads every placement as a RAMB36 site, so only RAMB36-resident memories can be listed. `scripts/mmi_paths.py` resolves processor paths and word widths from a `kc.mmi`.

### Patching a bitstream: `fpga/patch_bit.sh`

```sh
[FPGA_STATE=<MCP state dir>] fpga/patch_bit.sh <build_dir> <hex_dir> <out_dir> [program]
```

This puts new `kc_imem.hex`, `kc_dmem.hex` and `textures.hex` into an existing `top.bit` without rerunning Vivado (D8: programs are compiled into the BRAMs; there is no bootloader). The script converts each image with `fpga/hex2mem.py` (widths 32, 32, 4) and runs `updatemem -force -meminfo kc.mmi -bit top.bit -data … -proc imem/dmem/tex -out <out_dir>/patched.bit`. With `program`, it programs `patched.bit` through `fpga/program.tcl` while holding `$FPGA_STATE/hardware.lock` (`flock -w 600`). `program` requires `FPGA_STATE`, which has no default and must contain `hardware.lock`.

Some changes cannot be patched; the script refuses them and you must rebuild:

- **Palette.** It sits in a RAMB18, which `kc.mmi` cannot list (updatemem 2026.1 took `RAMB18_X0Y26` as `RAMB36_X0Y26`, which is imem). The script rejects a `palette.hex` that differs from the one built in.
- **dmem window.** On the pipelined core, dmem 0x6000–0x7FFF (words 0x1800–0x1FFF, hex lines 6145–8192) is distributed RAM (`rtl/mem/dmem_win.sv`), initialized at build time. updatemem only patches the dmem BRAM, so the script rejects any `kc_dmem.hex` whose lines 6145–8192 differ from the snapshot in the build directory. It applies this check to every build, not only pipelined ones. The game's images leave that region empty because it holds the per-lane stacks.

`make tb-top-t_top_frame TOP_HEX=<hex_dir>` simulates the same images before you program them.

### Programming: `fpga/program.tcl`

`vivado -mode batch -source fpga/program.tcl -tclargs <file.bit>` connects to the `hw_server` on `localhost:3121` if one is running, and starts one otherwise. It programs the first `xc7a100t*` on the JTAG chain and prints `done=<DONE pin>`. It exists because the MCP's own `program` tool only accepts unmodified build outputs. Run it under the hardware lock.

### `make board` and `make keys`

`make board BIT=top.bit MMI=kc.mmi [TEX_HEX=…] [PAL_HEX=…]` first runs `make check`, then `scripts/board.sh program`:

1. It converts `out/kc_imem.bin` and `out/kc_dmem.bin` (from `make sw`) with `scripts/elf2hex.py --mem`; dmem gets offset 0x100. `TEX_HEX` and `PAL_HEX` go through `fpga/hex2mem.py`.
2. It looks up the processors with `scripts/mmi_paths.py`. `IMEM_PROC`, `DMEM_PROC`, `TEX_PROC` and `PALETTE_PROC` override the paths. A `PAL_HEX` fails because `kc.mmi` has no palette.
3. It runs updatemem into `out/kc_patched.bit` and programs that file with `fpga/program.tcl`.

`make keys [PORT=…]` runs `scripts/kc.py`, which forwards keyboard and mouse to the board UART at 1 Mbaud. `kc.py` re-runs itself through `scripts/board.sh keys`.

Both modes hold the hardware lock: `HARDWARE_LOCK`, default `<workspace>/.fpga-state/hardware.lock`, next to the main checkout. They also coordinate through GitHub issue #1 (`BOARD_REPO`, `BOARD_ISSUE`): they refuse while someone else holds the board, and post `taking-board`/`releasing-board` as `BOARD_AGENT` (default `kc-bench`).

## Quick reference

```sh
make check                                      # everything registered by tb/*/tb.mk
make check-bench PIPELINED=1                    # bench at Stages 0-2 on the pipelined core
make vl RUN_ARGS="--headless --frames 3 --png-dir out/pattern"
make tracediff STAGE=2 PIPELINED=1 REF=<dir|ref> POLLS=1 KEYS=<file> IMAGES=<dir>
make top-hex                                    # images for the rtl/top.sv targets
make tb-top-t_top_frame PIPELINED=1 TOP_ELF=kc_chip8_vtrace TOP_SWAPS=4
KC_TARGET=top_s2p100 vivado -mode batch -source fpga/build.tcl
FPGA_STATE=<dir> fpga/patch_bit.sh build/out/top_s2p100 obj_dir/top_hex/kc_chip8_vtrace out/patch program
```

See also: [Architecture](Architecture), [Core](Core), [Ray-Unit](Ray-Unit), [Memory-and-Display](Memory-and-Display), [DDR3-Chunk-Store](DDR3-Chunk-Store), [Game](Game), [Performance](Performance), [Decisions](Decisions).
