# Memory and Display

This page covers the on-chip memories and the display path: the world window copies, the framebuffers, the palette, VGA timing, scan-out, buffer swapping and the clock crossings between the core and pixel clocks.

It describes the board build `top_s2p100` first (`fpga/top_s2p100/sources.tcl`: Stage 2, `PIPELINED=1`, `CORE_MHZ=100`, with `LANES=8 HAS_DIV_STACK=1 HAS_RAY_UNIT=1 HAS_QRCP=1 FB_COUNT=3` from `fpga/sources.tcl`). Other targets come up only where they change a parameter. The DDR3 side of the world store is on [DDR3-Chunk-Store](DDR3-Chunk-Store), the address decoder and LSU on [Core](Core), and VTRACE's use of the world copies on [Ray-Unit](Ray-Unit).

## Clocks

`rtl/display/clk_gen.sv` uses one `MMCME2_BASE`: 100 MHz board clock × 10 = 1000 MHz VCO.

| Clock | Divider | `top_s2p100` | Other targets | Drives |
| --- | --- | --- | --- | --- |
| `clk_core` | `CORE_DIV = 1000 / CORE_MHZ` | 100 MHz (÷10) | 50 MHz (÷20, the default) | core, imem, dmem, world_mem, framebuffer port A, palette write, MMIO, UART, VTRACE, chunk engine |
| `clk_pix` | ÷40 | 25 MHz | 25 MHz | VGA timing, framebuffer port B, palette read, output registers |

`rst_core` and `rst_pix` assert asynchronously while the MMCM is unlocked or `ck_rst` is low. Each releases synchronously, two edges of its own clock after the cause clears. Several display comments still say "50 MHz core side". On `top_s2p100` that side runs at 100 MHz. Nothing in the display RTL depends on the core clock frequency: the longer framebuffer read latency that the 100 MHz build needs is selected by `PIPELINED`, not `CORE_MHZ` (see Framebuffers below).

Under Verilator, `clk_gen` swaps the MMCM for a behavioural divider with the same ratios: `clk_core = clk` when `CORE_DIV = 10`, else `clk / 2`; `clk_pix = clk / 4`.

## On-chip memory map

Regions are selected by address bits 31:28 (`rtl/kc_isa_pkg.sv`, `rtl/soc/decoder.sv`).

| Region | Base | Contents | Implementation | Core access |
| --- | --- | --- | --- | --- |
| 0x0 | `0x0000_0000` | imem, 32 KB | `memory_arr` 8192 × 32, `$readmemh(IMEM_HEX)` | fetch only; data loads read 0, stores dropped |
| 0x1 | `0x1000_0000` | dmem, 32 KB | `memory_arr` 8192 × 32 with byte enables, `$readmemh(DMEM_HEX)`; on the pipelined core, offsets 0x6000–0x7FFF are in `dmem_win` (below) | word port, aliases every 32 KB |
| 0x2 | `0x2000_0000` | world window, 131,072 × 4 bits | `world_remap` + `world_mem` (two copies) | byte port through `byte_bridge`, 17-bit index |
| 0x3 | `0x3000_0000` | texture memory, 16 K × 4 bits | `memory_arr`, `$readmemh(TEX_HEX)` | byte port through `byte_bridge`, 14-bit index |
| 0x4 | `0x4000_0000` | the CPU's draw framebuffer | `framebuffer` port A | word port with byte enables, 15-bit word index `addr[16:2]` |
| 0x5 | `0x5000_0000` | MMIO registers | `rtl/soc/mmio.sv` | register port |
| 0x6 | `0x6000_0000` | palette | `palette` write port | write only, one entry per word |
| 0x7–0xF | | unmapped | | loads read 0, stores dropped, no error |

The texture region is still built and initialized from `textures.hex`, but the game sources under `game/src` never read it: `hal_tex_get` is defined in `game/src/kc_hal.h` and has no caller.

### dmem window (pipelined core)

`rtl/mem/dmem_win.sv` holds dmem offsets 0x6000–0x7FFF, where crt0 puts the per-lane 1 KB stacks, as `DWIN_BANKS = 8` distributed-RAM banks of `DWIN_DEPTH = 256` × 32 bits. The bank is `addr[12:10]` and the word within the bank is `addr[9:2]`, so the same stack slot in each lane falls in a different bank, and `rtl/core_pipe/win_lsu.sv` can serve all of them in one cycle. Reads are asynchronous. With `PIPELINED = 0` nothing drives the module and synthesis removes it. Its initial contents come from the window part of the dmem image. `fpga/patch_bit.sh` cannot patch it and refuses images that change it.

## World window memory

`rtl/mem/world_mem.sv` (D17) holds the 64 × 32 × 64-block window as **two identical copies** of 131,072 × 4 bits. Each copy is one true dual-port BRAM array on `clk_core`. Physical addresses are `{y[4:0], z[5:0], x[5:0]}`, after `rtl/ddr/world_remap.sv` adds the window origin to x and z (mod 64). Reads in a slot whose `SLOT_VALID` bit is 0 return 0 (air). Each entry is a 4-bit block type; core byte loads see it zero-extended (`rtl/top.sv`). Details are on [DDR3-Chunk-Store](DDR3-Chunk-Store).

| Port | Owner |
| --- | --- |
| A | VTRACE while `vt_busy`; otherwise the core when `core_req`; otherwise the chunk engine |
| B | VTRACE only |

- **Writes** (core stores and chunk-engine LOADs) go to both copies at the same address. They are suppressed while `vt_busy`. The chunk engine drives `eng_we`/`eng_re` only while `vt_busy` and `core_req` are both 0, so it never loses port A mid-access.
- **Core and engine reads** come from copy 0, port A, one cycle after the address.
- **VTRACE reads** (`WORLD_LATENCY = 2`). Copy *n* serves lanes 4*n*..4*n*+3. Each VTRACE step address is held for two cycles. `vt_phase` 0 reads lanes 4*n* and 4*n*+1 on ports A and B, and phase 1 reads lanes 4*n*+2 and 4*n*+3 while latching the phase-0 data into `hold_a`/`hold_b`. In the following cycle all four lanes' data is valid: two lanes from the hold registers and two straight from the BRAM outputs, which are valid for that cycle only. `world_remap` registers each lane's slot-valid bit with its address, so the bit matches the data.

Copy 1 feeds only VTRACE lanes 4..7. Without the ray unit (Stage 0 and Stage 1 `top`) synthesis removes it (`rtl/top.sv`). In `kc_soc` with `EXT_WORLD = 0`, used by testbenches, the world region is a single 128 K × 4 `memory_arr` stub with no remap.

## Framebuffers

`rtl/display/framebuffer.sv` provides `FB_COUNT` (2 or 3) buffers of 320 × 240 bytes (76,800 B, 19,200 words) in true dual-clock BRAM. `top_s2p100` and every Stage 2 target use `FB_COUNT = 3` (D24). Stage 0 and Stage 1 use 2.

**Layout.** Each buffer has 19 banks of 1024 × 32 bits with four byte write enables, one BRAM36 per bank. The bank is word-address bits 14:10, and bank 18 holds the last 768 words. That gives **19 BRAM36 per buffer: 38 for two, 57 for three**. The comment notes that if Vivado is left to infer one 19,200-deep array, it uses more BRAM36 per buffer. Only the addressed bank of the addressed buffer is enabled.

| Port | Clock | Width | Selects | Read latency |
| --- | --- | --- | --- | --- |
| A (core) | `clk_core` | 32-bit word, `we_a[3:0]` byte enables, 15-bit word address | the CPU's draw buffer (`sel_a`) | `RD_LAT`: 1, or 3 |
| B (scan-out) | `clk_pix` | 8-bit byte, 17-bit byte index | the front buffer (`sel_b`) | 1 |

- Pixel `4 × addr_a + k` is byte `k` of word `addr_a` (little-endian).
- Writes with `addr_a ≥ 19,200` are dropped. Reads there return unspecified data. A select of `FB_COUNT` or more picks no buffer: writes are dropped and reads return 0.
- **`RD_LAT = 3`** applies on pipelined builds (`rtl/top.sv`: `FB_RD_LAT = PIPELINED ? 3 : 1`, so `top_s2p` and `top_s2p100`). It splits port A's read path, BRAM clock-to-out plus a bank and buffer mux spread over 57 BRAMs, into the BRAM output register (`DOA_REG`) and a register after the mux. A read issued in cycle *t* is on `rdata_a` in cycle *t* + 3, and each read's buffer and bank indices travel with it. Writes are not affected.
- `rtl/soc/decoder.sv` makes framebuffer **stores** ready at once. A **load** becomes ready in its `FB_RD_LAT`-th cycle of `req`, re-reading the same word each cycle, and its data is on the bus the cycle after ready. `decoder` accepts `FB_RD_LAT` 1..4. `framebuffer` accepts only 1 or 3 (`display` passes its `FB_RD_LAT` through).

The framebuffer is always addressed with a stride of 320 bytes (`FB_STRIDE 320` in `game/src/kc_hal.h`), including in 160 × 120 mode. On the core side, lanes whose framebuffer accesses fall in the same word share one bus access (LSU coalescing, D29; see [Core](Core)).

## Palette

`rtl/display/palette.sv` has 256 entries of 12-bit RGB444: bits 11:8 red, 7:4 green, 3:0 blue. It is one dual-clock block RAM.

- **Write:** `clk_core`, region `0x6000_0000`, one entry per 32-bit store. The entry is `pal_addr = addr[9:2]` and the data is the low 12 bits. The palette cannot be read back. Decoder regions other than 0x1–0x5 read 0.
- **Read:** `clk_pix`, one cycle of latency, addressed by the pixel byte.
- **Initial contents:** `$readmemh(PAL_HEX)` (`palette.hex`, one 3-digit hex entry per line), or all zeros when `PAL_HEX` is empty. The palette has no reset, so its contents survive `ck_rst`. The game rewrites its world-dependent entries at boot for this reason (`game/src/game.c`).
- **Not patchable in a built bitstream.** The palette sits in a RAMB18, and updatemem 2026.1 misplaces RAMB18 bit lanes, so `kc.mmi` does not list it (`fpga/build.tcl`, `fpga/kc_mmi.tcl`). `fpga/patch_bit.sh` refuses to run if `palette.hex` differs from the one built in. A palette change needs a rebuild.

## Pixel byte

The format is defined in `game/src/render.h` and `game/tools/gen_assets.py`:

| Bits | Field |
| --- | --- |
| 7:4 | color index (the block face's flat color; 15 = sky) |
| 3:2 | face shade |
| 1:0 | fog level |

`PIX(color, shade, fog) = (color << 4) | (shade << 2) | fog`. Color index 15 is reserved for sky: its 16 bytes are a top-to-bottom gradient, not shades. Index 0 is near-black (24, 22, 28) and 14 is white (245, 245, 245) (`BASE` in `gen_assets.py`).

`gen_assets.py` (`make_palette`) builds the 256 entries as follows:

- Sky (`byte >> 4 == 15`): interpolate from `SKY_TOP` (72, 122, 204) to `SKY_HORIZON` (172, 206, 240) by `(byte & 15) / 15`.
- Other bytes: scale the base color per channel by `SHADE[shade]` = (1.00, 1.00, 1.00), (0.81, 0.82, 0.86), (0.66, 0.68, 0.75), (0.49, 0.52, 0.61). Then mix toward the fog color (= `SKY_HORIZON`) by `FOG_MIX[fog]` = 0, 0.15, 0.45, 1.0.
- Round each channel to 4 bits: `round(v / 255 × 15)`, clamped to 0..15.

Shading and fog therefore cost the render kernel nothing beyond composing the byte. For the Nether, the game rewrites only the sky entries and the fogged entries (`byte >> 4 == 15 || (byte & 3) != 0`) with a second generated set: sky (48, 10, 8) → (128, 36, 22), with the fog color equal to that horizon (`set_world_colors` in `game/src/game.c`, `PAL_SWAP` in `gen_assets.py`).

## VGA timing

`rtl/display/vga_timing.sv` generates 640 × 480 timing:

| | Visible | Front porch | Sync | Back porch | Total |
| --- | --- | --- | --- | --- | --- |
| Horizontal (pixels) | 640 | 16 | 96 | 48 | 800 |
| Vertical (lines) | 480 | 10 | 2 | 33 | 525 |

Both syncs are active low. `hx`/`vy` count from 0 at the first visible pixel. `vblank` is `vy ≥ 480`, and `vblank_start` is the single pixel clock at `hx = 0, vy = 480`.

At the 25.0 MHz pixel clock (not the nominal 25.175 MHz):

| Quantity | Value |
| --- | --- |
| Line | 800 clocks = 32 µs (31.25 kHz) |
| Frame | 800 × 525 = 420,000 clocks = 16.8 ms |
| Refresh | 25,000,000 / 420,000 ≈ **59.52 Hz** |
| Vertical blank | 45 lines = 36,000 clocks = 1.44 ms |

`tb/display/display_tb.sv` checks these on the pins: 800-clock lines, a 96-clock hsync, a 2-line vsync, 420,000-clock frames, and black outside the visible area.

## Scan-out pipeline and scaling

`rtl/display/display.sv` reads the front buffer with a 4-stage pipeline on `clk_pix`:

| Stage | Work |
| --- | --- |
| s0 | timing counters `hx`, `vy`; read address computed |
| s1 | registered framebuffer byte address and front-buffer index |
| s2 | framebuffer byte (port B BRAM) |
| s3 | palette RGB444 (BRAM) |
| s4 | output registers; RGB forced to 0 outside the visible area |

`hsync`, `vsync` and the visible flag pass through a matching 3-stage delay into s4. In reset the syncs idle high and the visible flag low, so no pulse reaches the pins while the delay line fills.

**FB_MODE** (MMIO `0x28`, bit 0) picks the scale:

| FB_MODE | Read address | Shown | Scale |
| --- | --- | --- | --- |
| 0 | `(vy >> 1) × 320 + (hx >> 1)` | the full 320 × 240 buffer | 2 × 2 |
| 1 | `(vy >> 2) × 320 + (hx >> 2)` | the top-left 160 × 120 of the buffer (stride 320) | 4 × 4 |

`row × 320` is computed as `(row << 8) + (row << 6)`. The MMIO register is synchronized into the pixel domain (`sync2`), but the mode in use (`mode_pix`) is loaded only at `vblank_start`, so a frame never changes scale partway through. The game sets it through `kc_set_resolution(width)` in `game/src/kc_main.c`: width 160 selects mode 1, any other width (320) mode 0. `KC_WIDTH` defaults to 160 there.

## Buffer swapping (FB_SWAP)

Software sees one framebuffer at `0x4000_0000`: the draw buffer. A store of 1 (bit 0) to MMIO `FB_SWAP` (`0x00`) produces a one-cycle `swap_req` (`rtl/soc/mmio.sv`). `swap_req` is ignored while a swap is pending. Reading `FB_SWAP` returns `swap_pending`. Software contract (D21): **do not touch the framebuffer while FB_SWAP reads 1**. The game polls it just before launching the render kernel, not at the top of the frame, so lane-0 work that does not touch the framebuffer overlaps the wait (`kc_draw_world` in `game/src/kc_main.c`).

### FB_COUNT = 3: mailbox triple buffering (D24, `top_s2p100`)

Each buffer has exactly one role: **front** (scanned out), **ready** (an optional finished frame waiting for vblank), **draw** (the CPU's buffer), or **free**. The pixel side owns front and ready, and the core side owns draw (`draw_q`). After reset, front = 0, draw = 1 and nothing is ready.

1. An accepted `swap_req` toggles `req_t` (core domain). `swap_pending = req_t ^ ack_q` now reads 1.
2. The pixel side sees the synchronized `req_t` differ from `ack_t` (a *message*). In that clock:
   - the old draw buffer *d* becomes **ready**. An older ready frame is dropped and its buffer becomes free;
   - the new draw buffer is the one that is neither *d* nor the current front, `next_draw = ~(d ^ front)` on 2-bit indices;
   - `ack_t` is toggled.
3. The core sees the synchronized `ack_t` change, loads `draw_q <= next_draw` and updates `ack_q`, so `swap_pending` drops in the same cycle. The `display.sv` header says this takes **about 10 core cycles** after `swap_req`, independent of vblank.
4. At `vblank_start`, a ready buffer becomes **front**, and the old front becomes free. A message arriving in that same pixel clock becomes ready and is promoted at once.

Front and ready therefore only ever hold buffers the core has already given up, and the core is only ever handed a buffer that is neither front nor ready. A frame the CPU finishes faster than the refresh replaces the waiting one, so the CPU never waits for vblank. `tb/display/display3_tb.sv` checks these invariants every clock in both domains: distinct roles, no core write to the front, ready or in-flight scan-out buffer, and front changing only at `vblank_start`. It also checks tear-free output under randomized swap timing, including swaps one clock before, at and after the flip.

### FB_COUNT = 2: double buffering (Stage 0, Stage 1 `top`)

`front_sel` (pixel domain) picks the front buffer. The draw buffer is the other one, `~sync(front_sel)`. `swap_req` toggles `req_t`, and at `vblank_start` the pixel side copies the synchronized `req_t` into `front_sel`. `front_sel` doubles as the acknowledge: `swap_pending = req_t ^ sync(front_sel)` stays 1 from the cycle after the request until the flip has crossed back, which can take up to a full frame.

## Other display registers

| MMIO offset | Name | Read value | Source |
| --- | --- | --- | --- |
| `0x00` | FB_SWAP | `swap_pending` (bit 0); write 1 to swap | `display.sv` |
| `0x04` | FRAME_COUNT | 32-bit count, +1 per vblank | pixel-side `frame_t` toggles at each `vblank_start`; the core side counts the edges of its synchronized copy |
| `0x08` | VSYNC | 1 while `vy ≥ 480` (synchronized) | `vga_timing.sv` `vblank` |
| `0x28` | FB_MODE | bit 0, read/write; register in `mmio.sv` | applied at the next `vblank_start` |

## Clock-domain crossings

Pixel data crosses through the dual-clock framebuffer and palette BRAMs. Control crosses through `rtl/display/sync2.sv`, a two-flop `ASYNC_REG` synchronizer for single-bit levels:

| Direction | Signal | Meaning |
| --- | --- | --- |
| core → pix | `req_t` | FB_SWAP request toggle |
| core → pix | `fb_mode` | FB_MODE level |
| pix → core | `ack_t` (FB_COUNT = 3) / `front_sel` (FB_COUNT = 2) | swap acknowledge |
| pix → core | `vblank` | VSYNC |
| pix → core | `frame_t` | FRAME_COUNT toggle |

With `FB_COUNT = 3`, two 2-bit indices cross without a synchronizer of their own. Each is qualified by the toggle handshake instead:

- **`draw_q` (core → pix)** is read only in the pixel clock that takes a message. It last changed when the previous acknowledge landed, before `req_t` could toggle again, so it has been stable for at least `req_t`'s two-flop delay.
- **`next_draw` (pix → core)** is written in the same pixel clock that toggles `ack_t` and then held until the next message, which the core cannot send before loading `next_draw`.

`clk_core` and `clk_pix` come from the same MMCM. The constraint files (`fpga/arty.xdc`, `fpga/top.xdc`, `rtl/ddr/ddr_bridge.xdc`) declare no clock-group or false-path exception between them. The only asynchronous clock groups are in `ddr_bridge.xdc`, for the MIG side.

## Pmod VGA output

A Digilent Pmod VGA sits on headers **JA + JB** (`fpga/arty.xdc`, all LVCMOS33). This pairing was confirmed on the board with the `display_test` bitstream.

| Header | Signals | Package pins |
| --- | --- | --- |
| JA (Pmod J1) | `vga_r[3:0]` | G13, B11, A11, D12 |
| JA (Pmod J1) | `vga_b[3:0]` | D13, B18, A18, K16 |
| JB (Pmod J2) | `vga_g[3:0]` | E15, E16, D15, C15 |
| JB (Pmod J2) | `vga_hs`, `vga_vs` | J17, J18 |

The outputs are registered on `clk_pix` and declared `set_false_path -to` in `fpga/top.xdc`. The 4 bits per channel are the palette's RGB444 directly.

`fpga/display_test/display_test.sv` (`KC_TARGET=display_test`) is a standalone bitstream containing only `rtl/display/*`. It writes the palette, fills the back buffer one byte at a time, reads every byte back, then swaps once to show eight colour bars and a 16-step grey ramp. LD4 lights once the swap has completed and the read-back matched.

## Block RAM budget

The XC7A100T (`xc7a100tcsg324-1`, `fpga/build.tcl`) has 135 BRAM36. These are the block memories in the `top_s2p100` design:

| Memory | Size | BRAM36 | Basis |
| --- | --- | --- | --- |
| imem | 8192 × 32 | 8 | 256 Kbit / 32 Kbit |
| dmem | 8192 × 32 | 8 | 256 Kbit / 32 Kbit |
| world_mem, 2 copies | 131,072 × 4 each | 32 (16 per copy) | 512 Kbit / 32 Kbit per copy |
| texture memory | 16,384 × 4 | 2 | 64 Kbit / 32 Kbit |
| framebuffers, 3 | 19 banks × 1024 × 32 each | 57 | stated in `framebuffer.sv` |
| palette | 256 × 12 | 0.5 | one RAMB18 (`fpga/build.tcl`) |
| `ddr_bridge` write and read data FIFOs | 2 × 512 × 128, `FIFO_MEMORY_TYPE "block"` | 4 (2 each) | `rtl/ddr/ddr_bridge.sv` |
| **Subtotal** | | **111.5** | |

All rows except the framebuffers and the palette are depth × width arithmetic, not per-cell report data. The command FIFO in `ddr_bridge` is distributed RAM. The register files, BTB and `dmem_win` are LUT RAM (`ram_style = "distributed"`). The repo `README.md` reports the measured total for build `build_20261108_115553_1f9ddd` of `top_s2p100` as **111.5 BRAM36**, alongside 27,340 LUT, 14,971 FF and 48 DSP, which matches the subtotal above. With `FB_COUNT = 2` the framebuffers take 38 BRAM36 instead of 57. Without the ray unit, the second world copy (16) is removed.

## Memory images

The board build reads four images from `obj_dir/top_hex/<build>/` (`make top-hex`, `tb/top/tb.mk`): `kc_imem.hex`, `kc_dmem.hex`, `textures.hex` and `palette.hex`. They become the `IMEM_HEX`, `DMEM_HEX`, `TEX_HEX` and `PAL_HEX` parameters of `rtl/top.sv` through `read_mem`. `fpga/patch_bit.sh` can replace imem, dmem (outside the `dmem_win` range) and textures in a built bitstream with updatemem via `kc.mmi`. The palette and the dmem window need a rebuild. See [Build-and-Verification](Build-and-Verification).

## Source files

| File | Role |
| --- | --- |
| `rtl/display/clk_gen.sv` | MMCM, core and pixel clocks, per-domain resets |
| `rtl/display/display.sv` | buffer roles, FB_SWAP, FRAME_COUNT, VSYNC, FB_MODE, scan-out pipeline |
| `rtl/display/framebuffer.sv` | banked dual-clock framebuffers |
| `rtl/display/palette.sv` | RGB444 palette |
| `rtl/display/vga_timing.sv` | 640 × 480 counters and syncs |
| `rtl/display/sync2.sv` | two-flop synchronizer |
| `rtl/mem/world_mem.sv` | two-copy world window |
| `rtl/mem/memory_arr.sv` | generic single-port BRAM (imem, dmem, textures, world stub) |
| `rtl/mem/dmem_win.sv` | distributed-RAM stack window (pipelined core) |
| `rtl/soc/decoder.sv` | region decode, framebuffer load wait |
| `rtl/soc/mmio.sv` | FB_SWAP / FRAME_COUNT / VSYNC / FB_MODE registers |
| `game/tools/gen_assets.py` | `palette.hex`, Nether palette set |
| `tb/display/display_tb.sv`, `tb/display/display3_tb.sv` | display testbenches (`make check`) |
