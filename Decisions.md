# Decisions

Comments in the source cite design decisions as **D*n*** and interface change requests as **CR*n***. This page says what each number means in the code as it is now, where to find it, and whether it still holds.

Status values:

| Status | Meaning |
| --- | --- |
| In effect | The code implements it today. |
| Amended | In effect, but a later decision changed part of it (named in the row). |
| Superseded | A later decision replaced it; the code follows the later one. |
| Reversed | The code does the opposite. |
| Historical, not in code | A project-process decision with no code trace and no effect on the design. |

Watch out for pin names. In `fpga/arty.xdc`, `fpga/ref/*.xdc`, `rtl/top.sv` and `tb/harness/bench_chip.sv`, strings like `D10`, `D12`, `D13` and `D15` are FPGA package pins (for example `// D10, FPGA -> USB-UART bridge` on `uart_rxd_out`), not decision numbers.

## Design decisions

| # | Decision as implemented | Where in code | Status |
| --- | --- | --- | --- |
| D1 | Every unit was first built multi-cycle and pipelined only after it worked. Both cores still exist: the multi-cycle `core` and the 5-stage `core_pipe`, selected by `PIPELINED`. The board build `top_s2p100` uses `PIPELINED=1`. | `rtl/core/core.sv`, `rtl/core_pipe/core_pipe.sv`, `rtl/soc/kc_soc.sv`, `fpga/sources.tcl` | In effect (both cores kept; the board build uses the pipelined core) |
| D2 | The GPU programming model is custom RISC-V instructions (custom-0/1/2) called from C through inline-assembly wrappers. There is no graphics API layer. | `game/src/kc_lanes.h`, `rtl/kc_isa_pkg.sv` | In effect |
| D3 | Hardware divergence stack (DIF / DELSE / DENDIF, depth 8) and a divergent-branch detector: a branch or JALR whose outcome or target differs between active lanes halts with `ERR.DIVERGE`. The stack is gated by `HAS_DIV_STACK` (1 in every 8-lane build). | `rtl/core/divstack.sv`, `rtl/core/core.sv`, `rtl/kc_isa_pkg.sv` (`DIVSTACK_DEPTH`, `ERR_DIVERGE`) | In effect |
| D4 | Q16.16 fixed point in plain `int32`. No floats on the chip or in game code. | `game/src/fixed.h`, `game/src/fixed.c` | In effect |
| D5 | The toolchain targets RV32I + Zmmul: multiply only. DIV/DIVU/REM/REMU are illegal instructions. | `mk/bench.mk`, `README.md`, `sw/tests/t_illegal_div.S` | In effect |
| D6 | The game renders at 160×120 by default (`KC_WIDTH` 160 in `kc_main.c`, which also sets `FB_MODE`). 320×240 is supported by the same code paths. | `game/src/kc_main.c`, `game/src/kc_hal.h`, `game/src/game.c` | In effect (160×120 default) |
| D7 | One SystemVerilog design parameterized by `LANES`. Stage 0 (`top_s0`) is `LANES=1`. Every later build is `LANES=8`. | `rtl/top.sv`, `rtl/soc/kc_soc.sv`, `fpga/sources.tcl` | In effect |
| D8 | No bootloader. Instruction and data memories are initialized with `$readmemh`, and program changes reach a built bitstream through `updatemem`. UART carries key bytes, debug text and, after a HELLO handshake, CR6 command frames. | `rtl/soc/kc_soc.sv`, `fpga/build.tcl`, `game/src/cr6.c` | Amended by CR6 |
| D9 | Toolchain, Verilator chip harness and `make check` form one flow. Game code runs as plain C on the laptop or in Verilator (`make vl`), and reaches the board only through `make board` (which depends on `check`). The separate C++ instruction simulator from the original D9 does not exist. | `Makefile`, `mk/bench.mk`, `game/Makefile` | Amended by D18 / CR3 (the simulator part is reversed) |
| D10 | A project-process decision about how VTRACE and the pipelined core were developed. Nothing in the code cites it. | none (`D10` in code is a pin name) | Historical, not in code |
| D11 | The Stage 0 core is inspired by an existing multicycle RV32I core (RISC-V-Core-progression), credited in the README. | `README.md` | In effect (credit) |
| D12 | A project-process decision with no code trace. | none (`D12` in code is a pin name) | Historical, not in code |
| D13 | Divergence uses skip-on-empty jumps: DIF and DELSE jump to their B-type label when the divergence stack says no lane takes the path. DENDIF never jumps. | `rtl/core/core.sv`, `rtl/core/divstack.sv`, `tb/core/sw/t_divskip.S` | In effect (the number itself is not cited in code) |
| D14 | DDR3 is the chunk store. 256 × 256 chunks of 16 × 32 × 16 blocks (4 KB each) at `(cz * 256 + cx) * 4096`. Only the chunk engine touches DDR3. The renderer reads a 64 × 32 × 64 BRAM window (4 × 4 chunk slots) addressed window-relative through `WIN_ORIGIN`. Terrain generation is the fallback when DDR3 never calibrates. | `rtl/ddr/chunk_engine.sv`, `rtl/ddr/world_remap.sv`, `rtl/ddr/ddr_model.sv`, `rtl/ddr/mig/mig_ddr3.tcl`, `game/src/kc_hal.h`, `game/src/terrain.h`, `tb/ddr/t_ring.sv` | In effect (amended by D19) |
| D15 | Image-order ray tracing: each pass of the 8 lanes shades a 4×2 pixel block, and blocks go in rows, left to right. No hardware cache. The renderer reads only the BRAM window. | `game/src/render.h`, `game/src/render.c` | In effect (the 8×8 tile walk of the original is not in code) |
| D16 | Every encoding the ISA does not define is illegal: unknown opcodes (including 16-bit compressed words), reserved funct3/funct7, VSET field ≥ 8, VGET field 2 or ≥ 4, and a taken branch, JAL, JALR or jumping DIF/DELSE whose target is not 4-aligned. The misaligned-target case halts at the jump itself (`ERR_PC` = its PC, the link register is not written, the target is never fetched). Reset clears ERR and ERR_PC. | `rtl/kc_isa_pkg.sv` (`is_illegal`), `rtl/core/core.sv`, `rtl/core_pipe/core_pipe.sv`, `sw/tests/t_illegal_*.S`, `tb/core/sw/t_illegal.S`, `tb/core/sw/t_trap_lanes.S` | In effect (CR1) |
| D17 | The world window has **two** BRAM copies. Copy *n* serves VTRACE lanes 4*n*..4*n*+3 with `WORLD_LATENCY = 2`. Stores write both copies, and CPU loads read copy 0. The 68 KB GPU memory that D17 also introduced is gone (D27). | `rtl/mem/world_mem.sv`, `rtl/ddr/world_remap.sv`, `rtl/top.sv`, `rtl/vtrace/vtrace.sv`, `rtl/core/lsu.sv`, `tb/vtrace/tb.mk` | In effect for two copies; GPU-memory part superseded by D27 (CR2) |
| D18 | Verilator is the only simulator. There is no C++ instruction simulator and no `make sim`. Verification uses self-checking assembly tests, golden frames against the plain C reference renderer, and retire-trace comparison (`tracediff.py`) between the multi-cycle and pipelined cores. | `Makefile`, `mk/bench.mk`, `sw/tests/`, `tb/core/tracediff.py`, `scripts/tracediff.py`, `scripts/golden.py` | In effect (CR3; reverses the simulator part of D9) |
| D19 | The chunk manager decides "stored before?" from a 128-bit tag in 32 of the chunk's y = 0 bedrock cells, keyed by seed, chunk id, `TAG_FORMAT` and a per-boot nonce. Tag cells go back to bedrock before the slot is marked valid. `KC_TAG_PERSIST=1` fixes the nonce at 0 so chunks survive a reset. `KC_GEN_BITMAP=1` restores the old 8 KB bitmap. | `game/src/chunks.c` | In effect (CR4, amends D14; number not cited in code) |
| D20 | Mask loops test BALLOT before LMASK, so a loop never ends with mask 0. Per-step results are stored to memory while the lane is live. The lane lint allows the extra uniform exit branch. | `game/src/trace.c`, `game/tools/lane_lint.sh` | In effect |
| D21 | The frame loop waits for the previous FB_SWAP only just before the kernel launches. Keys, physics, chunks, edits and camera run first. | `game/src/kc_main.c`, `game/README.md`, `rtl/display/display.sv` | In effect (CR5) |
| D22 | `QRCP rd, rs1` (custom-0 funct3 010): a per-lane Q16.16 reciprocal, bit-exact with `qrcp()` in `game/src/fixed.c`, built only with `HAS_QRCP=1` (illegal otherwise). The core waits until it completes, and it writes rd only in active lanes. Game builds use it with `KC_QRCP=1`. | `rtl/core/qrcp.sv`, `rtl/core/lane.sv`, `rtl/core_pipe/lane_pipe.sv`, `rtl/core/inst_decoder.sv`, `rtl/kc_isa_pkg.sv`, `game/src/kc_lanes.h`, `game/src/fixed.h`, `game/Makefile`, `tb/qrcp/`, `sw/tests/t_qrcp.S`, `tb/core/sw/t_qrcp.S` | In effect (CR7; `HAS_QRCP=1` in all Stage 2 builds) |
| D23 | No textures in rendering: one flat color index per (block type, face) from `kc_face_color`, generated by `game/tools/gen_assets.py`. Pixel byte bits 7:4 hold that color index. The 0x3000_0000 texture region and its 16 K × 4-bit BRAM stub are still in the SoC, but nothing samples them. | `game/src/render.h`, `game/tools/gen_assets.py`, `rtl/soc/kc_soc.sv`, `rtl/kc_isa_pkg.sv` (`TEX_BASE`) | In effect (number not cited in code) |
| D24 | Triple buffering via `FB_COUNT` (2 or 3; `rtl/top.sv` default 2, every Stage 2 build uses 3). Mailbox scheme: writing FB_SWAP makes the draw buffer *ready* (replacing an older ready frame) and hands the CPU the free buffer about 10 core cycles later. At vblank, ready becomes front. FB_SWAP reads 1 only during that hand-over, so the D21 wait loop is unchanged. | `rtl/display/display.sv`, `rtl/display/framebuffer.sv`, `rtl/top.sv`, `fpga/sources.tcl`, `sw/tests/t_fbswap3.S`, `tb/display/display3_tb.sv` | In effect (CR8) |
| D25 | The tile rasterizer is removed from the game. VTRACE ray tracing is the only renderer. | `game/src/` (no `raster.c` / `mesh.c`), `game/src/render.h` ("the only GPU kernel") | In effect (number not cited in code) |
| D26 | Entities are flat-colored box models composited into the ray-traced frame, and they walk to a target. Game code only. The kernel tests entity overlap per 4×2 block using per-row spans and bitmasks, and skips the composite when no box can be visible. `ENT_MAX` is 8 entities of up to 9 boxes each. | `game/src/entity.h`, `game/src/entity.c`, `game/src/render.c` | In effect (number not cited in code) |
| D27 | The 0x7000_0000 GPU memory is removed. Regions 0x7–0xF are unmapped: loads read 0, stores are dropped, no error. | `rtl/soc/decoder.sv` | In effect (CR9; number not cited in code) |
| D28 | VTRACE takes `WORLD_LATENCY` (= 2) cycles per step, speculating the next step and reverting it in a lane that finishes. `VTRACE x0, rs1` is asynchronous, and later dependent instructions interlock. VGET field 3 returns the 16-bit VTRACE result, zero-extended. | `rtl/vtrace/vtrace.sv`, `rtl/kc_isa_pkg.sv` (`F3_VTRACE`, `VGET_RESULT`), `tb/core/sw/t_vtrace_async.S` | In effect (CR10; number not cited in code) |
| D29 | The framebuffer's core port is a 32-bit word port with byte enables. The LSU coalesces lanes whose dmem or framebuffer accesses fall in the same physical word into one bus access. MMIO, world, textures, imem, palette and unmapped addresses stay one access per lane. Results match ascending lane order. | `rtl/core/lsu.sv`, `rtl/display/display.sv` | In effect (CR11; number not cited in code) |

## Change requests

The change requests altered interfaces that were frozen at the time (ISA, memory map, MMIO, port lists).

| # | Change as implemented | Where in code | Status |
| --- | --- | --- | --- |
| CR1 | Undefined encodings are illegal. A misaligned branch or jump target halts at the branch or jump. ERR and ERR_PC clear on reset. See D16. | `rtl/kc_isa_pkg.sv`, `rtl/core/core.sv` | In effect |
| CR2 | Two world copies and `WORLD_LATENCY = 2` on the VTRACE world port (D17). Its other half, GPU memory at 0x7000_0000, is gone. | `rtl/mem/world_mem.sv`, `rtl/vtrace/vtrace.sv` | Partly superseded by CR9 |
| CR3 | Drop the C++ instruction simulator and `make sim`. The Verilator harness is the only simulator (D18). | `Makefile`, `mk/bench.mk` | In effect |
| CR4 | Replace the chunk "generated" bitmap with per-chunk DDR3 tags (D19). | `game/src/chunks.c` | In effect (`KC_GEN_BITMAP=1` restores the bitmap) |
| CR5 | Move the FB_SWAP wait to just before the kernel launch (D21). | `game/src/kc_main.c` | In effect |
| CR6 | UART command frames after HELLO: `A5, len, seq, op, payload, crc8` (CRC-8 poly 0x07, init 0, over len..payload). Command payloads are 0–7 bytes; replies go up to 40. After each drain of the UART the chip sends one STATUS (result of the last command, frame number, credit, drained-byte count); it also sends replies (HELLO_ACK, R_PLAYER, R_BLOCKS, R_ENTITY) and events. Credit is `RX_DEPTH` 16 minus `RX_RESERVE` 4. Ops: HELLO, BYE, PLACE, BREAK, FILL (≤ 256 cells), SPAWN, MOVE, Q_PLAYER, Q_BLOCKS, Q_ENTITY, SET_BALANCE, SET_QUOTE, SET_CONTRACT. The chip validates CRC, op, zone, block ids, protected cells and rate (result codes in `game/src/cr6.c`). Before HELLO, nothing changes (key replays and golden frames are unaffected). | `game/src/cr6.c`, `game/src/cr6.h`, `host/cr6.py`, `kc_agents/cr6.py`, `host/test_contract.py`, `scripts/kc.py`, `scripts/kc_live.py` | In effect (amends D8). See [Host-and-Agents](Host-and-Agents) |
| CR7 | custom-0 funct3 010 becomes QRCP (D22). funct3 100 stays reserved. `is_illegal` takes a `has_qrcp` flag. | `rtl/kc_isa_pkg.sv`, `rtl/core/inst_decoder.sv`, `tb/isa/test_encoding.cpp` | In effect |
| CR8 | Triple buffering via `FB_COUNT` (D24). Memory map, MMIO offsets and pixel byte are unchanged. | `rtl/display/display.sv` | In effect (no CR8 row existed in the old CR table; the number appears only in D24) |
| CR9 | 0x7000_0000 becomes unmapped. The GPU memory is removed (D27). | `rtl/soc/decoder.sv` | In effect |
| CR10 | Asynchronous `VTRACE x0` with interlocks. VGET field 3 is legal, field 2 is reserved (illegal), fields ≥ 4 are illegal (D28). | `rtl/kc_isa_pkg.sv`, `rtl/core/core.sv`, `rtl/core_pipe/core_pipe.sv` | In effect |
| CR11 | Framebuffer core port: `fb_be[3:0]`, `fb_addr` word index 0..19199, 32-bit `fb_wdata`/`fb_rdata`. The LSU coalesces same-word dmem/framebuffer lanes (D29). | `rtl/display/display.sv`, `rtl/core/lsu.sv` | In effect |

## Stale comments in the source

Some header comments still describe removed hardware. The code itself follows the later decision.

| Comment | What the code does |
| --- | --- |
| `rtl/soc/kc_soc.sv` header lists `gpu 68 KB BRAM ... (D17)` | No GPU memory is instantiated. Region 0x7 is unmapped (`rtl/soc/decoder.sv`, D27). |
| `rtl/soc/decoder.sv` mentions "the gpu bounds check" for address bits 27:17 | No region has a bounds check. Every region aliases through its 256 MB. |
| `rtl/soc/kc_soc.sv` header says "Stage 0 SoC on the 50 MHz core clock" and `rtl/ddr/chunk_engine.sv` says "Runs on the 50 MHz core clock" | Both run on the core clock, which is 100 MHz in `top_s2p100` (`CORE_MHZ` in `rtl/top.sv`). |

## Old wiki references

Comments in the source still point to sections of the old wiki pages `Tai`, `Tai_2`, `Shared`, `Kenny` and `Bennett`. Those pages have been deleted from the wiki. This table maps each reference to the page that now covers that topic.

| Reference in code | Cited from (examples) | Now covered by |
| --- | --- | --- |
| Tai_2 section 1 (ISA v1.0, encoding table, illegal rules) | `rtl/kc_isa_pkg.sv`, `rtl/core/inst_decoder.sv`, `rtl/isa_decode_check.sv`, `sw/tests/encoding.S`, `sw/tests/t_illegal_*.S`, `tb/isa/test_encoding.cpp`, `scripts/check_encoding.py` | [ISA](ISA) |
| Tai_2 section 2 (masking semantics, mask loops, divergence stack, Errors, Loads/Stores/MMIO rows) | `rtl/core/core.sv`, `rtl/core/divstack.sv`, `rtl/core/lsu.sv`, `tb/core/sw/t_*.S`, `tb/core/tracediff.py` | [ISA](ISA) (semantics), [Core](Core) (implementation) |
| Tai_2 section 7 / P8 (pipelined core) | `rtl/core_pipe/core_pipe.sv` | [Core](Core) |
| Tai_2 P6 item 5 (VTRACE result) | `tb/vtrace/golden.c`, `tb/vtrace/vtrace_tb.sv` | [Ray-Unit](Ray-Unit) |
| Tai page, GPU Core (SIMD state, What changes from the CPU, Divergence walkthrough, Lane-serial LSU, Pipelining) | `rtl/core/core.sv`, `rtl/core/lane.sv`, `rtl/core/lsu.sv`, `rtl/core/divstack.sv`, `rtl/core_pipe/core_pipe.sv`, `tb/core/t_divstack_tb.sv` | [Core](Core) |
| Tai page, CPU Core (top level, Clocking) | `rtl/top.sv`, `rtl/display/clk_gen.sv`, `rtl/core_pipe/core_pipe.sv` | [Architecture](Architecture) |
| Tai page, Clocking (DDR3 MMCM) | `rtl/ddr/ddr_clk.sv` | [DDR3-Chunk-Store](DDR3-Chunk-Store) |
| Tai page, VTRACE Ray Unit / "One step" | `rtl/vtrace/vtrace.sv`, `game/src/trace.h`, `game/host/main_host.c`, `tb/vtrace/golden.c` | [Ray-Unit](Ray-Unit) |
| Tai page, Memory & Display; VGA timing table | `rtl/display/display.sv`, `rtl/display/framebuffer.sv`, `rtl/display/vga_timing.sv`, `rtl/mem/world_mem.sv` | [Memory-and-Display](Memory-and-Display) |
| Tai page, DDR3 Chunk Store | `rtl/ddr/ddr_bridge.sv` | [DDR3-Chunk-Store](DDR3-Chunk-Store) |
| Tai page, Stage 0 additions (UART) | `rtl/soc/uart.sv` | [Architecture](Architecture) (hardware), [Host-and-Agents](Host-and-Agents) (protocol) |
| Shared page, Memory map / Interfaces MMIO / Pixel byte / Data memory layout | `rtl/kc_isa_pkg.sv`, `rtl/soc/decoder.sv`, `rtl/soc/mmio.sv`, `rtl/display/palette.sv`, `tb/core/sw/test.ld` | [Memory-and-Display](Memory-and-Display) |
| Shared page, Interfaces: MMIO 0x2C..0x3C and Chunks | `rtl/ddr/chunk_engine.sv` | [DDR3-Chunk-Store](DDR3-Chunk-Store) |
| Shared page, Interfaces, Ray unit / VTRACE result | `rtl/vtrace/vtrace.sv`, `tb/vtrace/golden.c` | [Ray-Unit](Ray-Unit) |
| Shared page, Verification; Shared.md Verification (golden shots, per-instruction tests) | `tb/core/sw/t_uart.S`, `tb/core/sw/t_zmmul.S`, `mk/bench.mk`, `scripts/golden.py` | [Build-and-Verification](Build-and-Verification) |
| Shared page change requests / decision log | `rtl/kc_isa_pkg.sv` | this page |
| Shared.md, CR6 | `game/src/cr6.c`, `game/src/cr6.h`, `host/cr6.py`, `kc_agents/cr6.py` | [Host-and-Agents](Host-and-Agents) |
| Kenny page, Chunk API | `tb/ddr/t_ring.sv` | [DDR3-Chunk-Store](DDR3-Chunk-Store), [Game](Game) |
| Bennett page / Bennett.md (crt0 prologue, Make targets, golden shots) | `tb/core/sw/t_lanectl.S`, `Makefile`, `mk/bench.mk`, `scripts/golden.py` | [Build-and-Verification](Build-and-Verification) |
| "wiki VTRACE rules" / "frozen wiki strict <" (tie-break and cap-0 notes) | `game/Makefile` (`make contract`), `scripts/gen_vtrace_expected.py`, `sw/ref/vtrace_vectors.c`, `sw/tests/t_vtrace_expected.inc` | [Ray-Unit](Ray-Unit) |

One tool still reads a wiki file. `scripts/check_encoding.py --wiki PATH` parses the custom-instruction table (the rows under the `### Custom instruction formats` heading whose last column holds the example hex) and checks it against the table built into the script. `tb/isa/tb.mk` passes `--wiki $(KC_WIKI)/Tai_2.md` when `KC_WIKI=<wiki checkout>` is set, and `Tai_2.md` no longer exists, so `make KC_WIKI=...` cannot run the cross-check. Run it directly against this wiki instead: `python3 scripts/check_encoding.py --wiki <wiki checkout>/ISA.md`. Without `--wiki` the script compares only against its built-in table, so the default `make check` does not need a wiki checkout.
