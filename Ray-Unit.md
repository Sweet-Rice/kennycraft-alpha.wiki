# Ray Unit (VTRACE)

VTRACE is a hardware Amanatides & Woo voxel traversal unit. One `VTRACE` instruction walks the ray of every active lane through the 64 × 32 × 64 world window until each ray hits a solid block, leaves the window, or reaches a step cap. The render kernel casts one ray per pixel through it.

| Item | Source |
| --- | --- |
| Ray unit | `rtl/vtrace/vtrace.sv` |
| World window memory (two copies) | `rtl/mem/world_mem.sv` |
| Window origin and slot-valid remap | `rtl/ddr/world_remap.sv` |
| Instantiation and wiring | `rtl/top.sv` |
| Core side (custom-1) | `rtl/core_pipe/core_pipe.sv`, `rtl/core/core.sv`, `rtl/kc_isa_pkg.sv` |
| Software contract, reference walk | `game/src/trace.h`, `game/src/trace.c` |
| Render kernel | `game/src/render.c` |

The 100 MHz board build `top_s2p100` (Stage 2, pipelined core) sets `HAS_RAY_UNIT=1` (Stage 2 generics in `fpga/sources.tcl`), and `rtl/top.sv` then instantiates `vtrace #(.LANES(LANES), .WORLD_LATENCY(2))` on the core clock with `LANES = 8`. `top_s2` and `top_s2p` include it too. Stage 0 (`top_s0`) and Stage 1 (`top`) builds have `HAS_RAY_UNIT=0`: custom-1 decodes as illegal, `vt_busy` is tied low, and the game runs the software walk (`vtrace_ref`) instead.

## Per-lane state and VSET fields

`VSET` loads one field into every lane in `lane_mask`. The core always passes its active mask M, so inactive lanes keep their ray state and results. Field numbers come from `kc_isa_pkg.sv` (`VSET_*`):

| Field | Contents | Register in `vtrace.sv` |
| --- | --- | --- |
| 0 | Start cell, `x` bits 5:0, `y` 10:6, `z` 16:11 (window-relative) | `cx`, `cy`, `cz`, 7-bit signed |
| 1–3 | tMax x, y, z (Q16.16, signed) | `tmx`, `tmy`, `tmz` |
| 4–6 | tDelta x, y, z (Q16.16) | `tdx`, `tdy`, `tdz` |
| 7 | Step signs: bit 0 x, 1 y, 2 z; 1 = stepping negative | `neg` |

`cfg_data` bits above each field's width are ignored. The cell is 7 bits signed so a step out of the window can be seen. The walk updates the cell and tMax registers in place, so a later `VTRACE` without new `VSET`s continues from where the last walk ended.

A zero direction component is encoded by the kernel as tDelta = `0x7FFF_FFFF` (`TDELTA_INF` in `game/src/trace.h`), so that axis never wins the minimum.

## One step

Both `vtrace.sv` and `vtrace_ref` (`game/src/trace.c`) implement the same rule:

```c
if (tMaxX < tMaxY && tMaxX < tMaxZ) axis = x;   // strict minimum only
else if (tMaxY < tMaxZ)             axis = y;
else                                axis = z;    // ties go to z, then y
t        = tMax[axis];                           // recorded as t_hit
cell[axis] += neg[axis] ? -1 : +1;
tMax[axis] = sat(tMax[axis] + tDelta[axis]);     // saturates at 0x7FFF_FFFF
steps++;
```

- tMax compares are signed.
- The addition is 33-bit; only positive overflow saturates (`sum[32:31] == 2'b01` → `0x7FFF_FFFF`).
- After each step the new cell is checked:
  - outside the window (x or z outside 0..63, y outside 0..31) → the lane finishes with hit = 0, type = 0;
  - a non-air block (world nibble ≠ 0) → the lane finishes with hit = 1 and that block type.
- The start cell is never tested.
- The walk ends when every lane has finished or the step count reaches `max_steps`.

The out-of-window test is a bit test on the signed cell: `cx[6] | cy[6] | cy[5] | cz[6]` (x = 64 and x = −1 both set bit 6; y = 32 sets bit 5).

## Result format

Valid from the `done` pulse until the next `start`. Read by `VTRACE rd` and `VGET`.

`result[15:0]` (`{r_steps, r_type, r_sign, r_axis, r_hit}`; macros `HIT_*` in `game/src/trace.h`):

| Bits | Field |
| --- | --- |
| 0 | hit |
| 2:1 | face axis: 0 x, 1 y, 2 z (axis of the last step) |
| 3 | face sign: step sign of that axis |
| 7:4 | block type (0 on a miss) |
| 15:8 | steps taken |

| VGET field | Value |
| --- | --- |
| 0 | `hit_cell`, packed like VSET field 0 (`{z[5:0], y[4:0], x[5:0]}`), zero-extended |
| 1 | `t_hit`, Q16.16: the tMax of the last step's axis before that step, i.e. the ray distance where it entered the cell |
| 3 | `{16'b0, result}`, the value `VTRACE rd` would have written |

VGET field 2 (reserved for the fog stretch) and fields 4 and up are illegal (`kc_isa_pkg.sv`).

On a miss (left the window or hit the cap) the result keeps the last step's axis, sign, t and cell, with type 0 and hit 0. `hit_cell` packs only the low bits of the cell, so x = 64 reads as 0 and −1 as 63. The testbenches only compare hit and steps on misses (see [Verification](#verification)).

`hit_cell` is the live cell register, and VSET field 0 writes that register: a `VGET 0` after a `VSET 0` returns the new start cell.

Corner cases (`vtrace.sv` header):

- `start` with `max_steps = 0` or an empty `lane_mask` raises `done` the next cycle and changes nothing.
- Lanes outside `lane_mask` keep their state and results.

## Interface

```systemverilog
module vtrace #(parameter int LANES = 8, parameter int WORLD_LATENCY = 2) (
  input  logic clk, rst,
  input  logic cfg_we, input logic [2:0] cfg_field,           // VSET
  input  logic [LANES-1:0] lane_mask, input logic [31:0] cfg_data [LANES],
  input  logic start, input logic [7:0] max_steps,            // VTRACE
  output logic busy, done,                                    // done: one-cycle pulse
  output logic [15:0] result [LANES], output logic [16:0] hit_cell [LANES],
  output logic [31:0] t_hit [LANES],
  output logic [16:0] world_addr [LANES],                     // {y[4:0], z[5:0], x[5:0]}
  input  logic [3:0]  world_data [LANES]);
```

`world_addr` follows the cell register and is window-relative; `world_data` must be valid `WORLD_LATENCY` cycles after the address. `cfg_we` must stay low while `busy` is high; both cores enforce this (see [Core interface](#core-interface)).

## Schedule (WORLD_LATENCY = 2)

A step period is `WORLD_LATENCY` cycles (`cnt = 0 .. WORLD_LATENCY − 1`). With two world copies (D17) each copy's two ports serve 4 lanes in 2 cycles, so 2 cycles per step is the bandwidth floor.

- Step 1 is taken on the `start` edge.
- Step p + 1 is taken on the edge that ends step p's period, **before** step p's world data has been seen (speculative step).
- Step p's world data is valid in cycle `cnt = 0` of step p + 1, and step p is checked there.
- No step beyond `max_steps` is taken, not even speculatively.

Walk of N steps, per busy cycle (from the `rtl/vtrace/vtrace.sv` and `rtl/mem/world_mem.sv` headers):

| Busy cycle | `cnt` | Cell registers hold | `world_mem` | Check |
| --- | --- | --- | --- | --- |
| 0 | 0 | step 1 | phase 0: lanes 4n, 4n+1 read A1 | — |
| 1 | 1 | step 1; edge takes step 2 | phase 1: lanes 4n+2, 4n+3 read A1; phase-0 data → hold | — |
| 2 | 0 | step 2 | phase 0 at A2 | step 1 |
| 3 | 1 | step 2; edge takes step 3 | phase 1 at A2 | — |
| … | | | | |
| 2N | 0 | step N + 1 (or N at the cap) | | step N; `finish` |

`busy` is high for N · WORLD_LATENCY + 1 cycles, the last being step N's check. `done` pulses in the first cycle after that with `busy` low, N · WORLD_LATENCY + 2 cycles after `start` (checked by `tb/vtrace/vtrace_tb.sv`). N is the most steps any active lane takes.

### Speculation and delta revert

A lane that finishes at the check of step p has already taken step p + 1. On the check edge it takes that step back and never steps again, so its results are exactly step p's. When the check is of the cap step itself (`spec = 0`), nothing was taken speculatively and nothing is reverted.

The revert is a delta, not a copy of the previous state:

- The speculative step's axis and sign (`r_axis`, `r_sign`) say which cell coordinate to move back by one.
- Its recorded t (`r_t`) is that axis's old tMax, which is written back.
- Step p's axis and t (`p_axis`, `p_t`) and whether step p's cell was outside the window (`p_oob`) are kept, because the cell registers already hold step p + 1 when step p is checked. The out-of-window test uses `p_oob` while speculative and the live cell otherwise.

That is 35 flops per lane instead of about 150 for a full copy of cell, three tMax and the result fields (`vtrace.sv` header).

At `WORLD_LATENCY = 1` (four copies; not used by any build, but supported and tested) the check edge is also the edge that takes step p + 2, and a finishing lane reverts instead of stepping.

### Timing structure

At `WORLD_LATENCY > 1` two changes keep the step and check paths short, with the same schedule and results:

- **Registered axis select.** A lane's tMax changes only on a step edge, a revert edge or a VSET. `sel_x` / `sel_y` are registers loaded every cycle from the compares of the tMax the next cycle will hold: the VSET data in place of the field it writes, or on a revert the reverted step's axis. The select is stale only in the cycle after a step edge, and the next edge is never a step edge. The step path is then select → mux → 33-bit add → saturate → tMax, without the three 32-bit compares.
- **Check reaches only enables.** The check path (world data → `fin` → revert) drives only the lane registers' write enables. Their data selects use `rv_sel = run && cnt == 0`, the only cycle a lane can revert and never a step edge. This is why `cfg_we` must be low while busy.

`world_data` is the last input of `fin`: the register-only terms (`do_check`, `live`, `oob`) are combined first. At `WORLD_LATENCY > 1` the step edge (`step_ok`) depends only on registers.

`tb/vtrace/ooc.tcl` runs out-of-context synthesis and implementation of `vtrace` (`LANES=8`, `WORLD_LATENCY=2`) on the Arty A7-100T part against a 20 ns clock.

## World memory attachment

```mermaid
flowchart LR
  VT[vtrace<br/>8 world_addr] -->|window-relative| R[world_remap<br/>+WIN_ORIGIN, slot-valid]
  CORE[core world port] --> R
  R -->|physical| WM[world_mem<br/>copy 0: lanes 0-3<br/>copy 1: lanes 4-7]
  ENG[chunk_engine<br/>physical] --> WM
```

### world_remap (D14)

`rtl/ddr/world_remap.sv` sits between the requesters (core, VTRACE) and `world_mem`.

- Physical x = (x + `WIN_ORIGIN.x`) mod 64, same for z; y unchanged. So VTRACE works entirely in window-relative coordinates, and the window can move without the ray unit knowing.
- The slot of a physical address is `{z[5:4], x[5:4]}` (16 slots of 16 × 16 columns). A read in a slot whose `SLOT_VALID` bit is 0 returns 0 (air), so rays pass through chunks that are not loaded.
- Every VTRACE lane registers its slot-valid bit every cycle from its current address and applies it to the data the next cycle.

The chunk engine bypasses `world_remap` and uses physical addresses. See [DDR3-Chunk-Store](DDR3-Chunk-Store).

### world_mem (D17)

`rtl/mem/world_mem.sv` holds two copies of 131,072 × 4 bits, physical address `{y[4:0], z[5:0], x[5:0]}`; each copy is one true dual-port BRAM array on the core clock. Copy n serves VTRACE lanes 4n..4n+3. Without the ray unit, synthesis removes copy 1 (`rtl/top.sv`).

| Port | User |
| --- | --- |
| A | VTRACE while `vt_busy`; else the core; else the chunk engine. Writes (core stores, engine LOADs) go to both copies at the same address; core and engine reads come from copy 0. Writes are blocked while `vt_busy`. |
| B | VTRACE only. |

Two-phase sharing per copy: `vt_phase <= vt_busy && !vt_phase`, so it alternates 0, 1 from the first busy cycle and is 0 when idle.

- **Phase 0:** ports A and B read lanes 4n and 4n+1 at the step's address A.
- **Phase 1:** they read lanes 4n+2 and 4n+3 at A, and the phase-1 edge copies the phase-0 data into `hold_a` / `hold_b`.
- **Next phase 0 (the check cycle):** every lane's data is A's data. Lanes 4n, 4n+1 come from the hold registers and lanes 4n+2, 4n+3 straight from the BRAM outputs, which are valid for that cycle only.

The slot-valid bit used in the check cycle was registered in phase 1, still at address A, so it matches both the hold data and the output data, even though `vt_paddr` already shows the next step. A walk is an odd number of busy cycles ending in phase 0, so every walk starts in phase 0.

### Arbitration with the core and the chunk engine

- VTRACE owns port A while busy. The core does not compete: both cores hold world accesses and MMIO stores while a walk is pending (`vt_block`).
- The chunk engine drives `eng_we` / `eng_re` only when `vtrace_busy` and `core_world_req` are both 0 (`grant` in `rtl/ddr/chunk_engine.sv`), so it never loses port A in the middle of an access.

## Core interface

custom-1 opcode `0x2B`, R-type (`rtl/kc_isa_pkg.sv`, decoded in `rtl/core/inst_decoder.sv` only when `HAS_RAY_UNIT = 1`, otherwise illegal). See [ISA](ISA) for the full encoding.

| Instruction | funct3 | funct7 | Effect |
| --- | --- | --- | --- |
| `VSET field, rs1` | 000 | field 0..7 | Each active lane's rs1 → that field |
| `VTRACE rd, rs1` | 001 | 0 | Walk up to the scalar lane's `rs1[7:0]` steps; rd ≠ x0 waits and writes `{16'b0, result}` in active lanes |
| `VTRACE x0, rs1` | 001 | 0 | Asynchronous: starts the walk and retires at once |
| `VGET rd, field` | 010 | 0, 1, 3 | Active lanes get `hit_cell`, `t_hit` or `{16'b0, result}` |

- **Step cap:** taken from the scalar lane's `rs1[7:0]`. A cap of 0 (including rs1 = 256) or M = 0 writes nothing; `t_vtrace` checks both.
- **Pipelined core** (`core_pipe.sv`): the VSET and VTRACE strobes and their operands are registered, so they reach the ray unit the cycle after EX. `VTRACE rd` holds MEM until `done` plus one cycle. `VTRACE x0` leaves MEM in one cycle (README cycle table: "VTRACE x0 | 1; the walk runs on").
- **Multi-cycle core** (`core.sv`): VSET and VTRACE drive the strobes in EX. `VTRACE rd` goes to state `VT` and waits for `done`. `VTRACE x0` goes straight to WB.

### Interlocks (asynchronous mode)

`vt_pend` is set by the VTRACE strobe and cleared by `vt_done`. While it is high:

| Waits | Where | Why |
| --- | --- | --- |
| Any custom-1 instruction | EX (`e_vt_hold` / `ex_vt_wait`) | VSET cannot change the rays mid-walk, a second VTRACE cannot start, VGET reads the finished results |
| World loads and stores | MEM, `bus_req` low (`vt_block`) | The ray unit owns world port A |
| MMIO stores | MEM (`vt_block`) | A store to `WIN_ORIGIN` / `SLOT_VALID` would change the walk's reads |

On the pipelined core a `VGET` right after a `VSET` also waits one cycle, because VGET field 0 reads the cell that VSET field 0 writes. Everything else (ALU, branches, dmem and framebuffer accesses) runs during the walk. The result is the same as if the walk had finished before the next instruction (`tb/core/t_vtrace_async_tb.sv`).

## Software contract and reference (game/src/trace.[ch])

`game/src/trace.h` defines `kc_ray` (the eight VSET fields), `kc_hit` (`res`, `cell`, `t`) and `kc_trace()`, whose contract is exactly the VTRACE contract.

- With `KC_VTRACE=1`, `kc_trace` is inline: eight `VSET`s, `VTRACE rd`, `VGET 0`, `VGET 1`. The asynchronous helpers are `kc_vtrace_start` (`VTRACE x0`) and `kc_vget_res` (`VGET 3`).
- Without it, `kc_trace` calls `vtrace_ref`, the software walk.

`vtrace_ref` is always built and is the C reference for one ray. It is branch-free per lane, and its only loop condition is a `BALLOT`, so the same code runs on 1 lane and on 8:

- The walk state is the window index `WIN_INDEX` (`{y, z, x}`) with each negative-stepping axis stored mirrored (x′ = 63 − x, and so on). Every step then adds +1 to one field, and leaving the window is exactly "that field wrapped to 0". An x or z wrap carries into the next field; the post-loop code takes the carry back out.
- The step count lives in bits 20..27 of the walk index, so `idx < lim` is the cap test.
- The loop tests `BALLOT` before `LMASK` (D20), so it never ends with M = 0. Per-step results are stored to a `volatile` struct inside the loop, because a frozen lane's registers cannot be trusted after `LMASK`.
- On the chip `walk_read` is a byte load from the world window at `0x2000_0000`. The masked walk index is already the address.

`game/README.md` reports 53 RV32I instructions per step for this loop on `kc_chip8.elf` (49 on `kc_chip.elf`), counted with `llvm-objdump -d`. The hardware takes 2 cycles per step for 8 lanes.

## Render kernel (game/src/render.c)

One ray per pixel. Each pass of the 8 lanes shades a 4 × 2 block (D15): lane `l` is pixel `(bx + (l & 3), by + (l >> 2))`. So copy 0 of the world serves the block's top row and copy 1 its bottom row. Blocks run in rows; all lanes share a block, so every per-block test is uniform.

### Ray setup in registers

- The origin is made window-relative by subtracting `kc_rparams.corner_x/corner_z`. The start cell and fractional parts are computed once per frame.
- The direction is `forward + (x + 0.5 − W/2)·right_step − (y + 0.5 − H/2)·up_step`. Moving one block right adds exactly `4·right_step`.
- The camera never rolls (`right.y = 0`), so the y component, and with it tMax y, tDelta y and the y step sign, is computed once per block row (`axis_setup(fy, d[1])`).
- Per axis (`axis_setup`, bit-exact with `ray_setup_frac` in `trace.h`):
  - tDelta = `qrcp(|d|) | (|d| == 0 ? 0x3FFF_FFFF : 0)`. `qrcp(0)` returns `Q16_BIG = 0x4000_0000`, so the OR gives exactly `0x7FFF_FFFF`. With `KC_QRCP=1` on the 8-lane chip build, `qrcp` is the per-lane `QRCP` instruction (D22), bit-exact with `fixed.c` (`game/src/fixed.h`).
  - tMax = distance to the first boundary × tDelta, done as one `MULHU` of that distance (fraction or 1 − fraction) shifted left 15 and `tDelta << 1`.

The ray stays in registers all the way to `VSET`, because loads and stores are lane-serial.

### Software pipelining across blocks

`ray_set` (8 × `VSET`), `ray_start` (`VTRACE x0` with the cap) and `ray_result` (`VGET 3`, then `VGET 1` for t) wrap the unit. Per block row:

1. Build and start the row's first block before the loop.
2. Loop:
   1. Build the next block's ray in registers (`block_ray`) while the current walk runs.
   2. `ray_result` waits for the current walk.
   3. `ray_set` + `ray_start` launch the next block.
   4. Shade the current block and store one byte per pixel (`hal_fb_put`).
3. Shade the row's last block after the loop.

Shading is `face_pix[res & 255]` (a generated table indexed by hit, face axis, face sign and type) ORed with a fog level from three compares of `t` against `fog_d`, or the sky color on a miss. Odd checkerboard lanes reach each fog level half a band sooner (dithering).

Other details:

- 4 × 2 blocks fully under the hotbar are not traced: covered rows run the block loop over two column ranges.
- Rows that some entity covers run a second instance of the loop (`frame_ents`), which recomputes the tDeltas for `ent_composite`. The plain loop keeps its own register allocation.
- The cap is `kc_rparams.max_steps`, set by `kc_set_max_steps` (clamped to 1..255; default `KC_MAX_STEPS = 64`, `game/src/kc_main.c`).
- Without `KC_VTRACE`, `ray_start` runs `kc_trace` → `vtrace_ref` in the same loop order, so the host build checks this ordering too.

The Stage 2 chip program `kc_chip8_vtrace` is built with `-DKC_LANES=8 -DKC_VTRACE=1 -DKC_QRCP=1` (`game/README.md`; `tb/top/tb.mk`).

## Verification

| Check | What it does |
| --- | --- |
| `tb-vtrace-l2`, `tb-vtrace-l1` (`tb/vtrace/tb.mk`, `tb/vtrace/vtrace_tb.sv`) | `vtrace` alone at `WORLD_LATENCY` 2 (with a model of `world_mem`'s two-phase reads) and 1. Golden vectors from `tb/vtrace/golden.c`, which links `game/src/trace.c` and `fixed.c` unchanged: a seeded random world with 10,000 random rays, plus a hand-built world with edge cases (leaving each face on step 1, corner diagonals, shallow and long walks, cap reached). Each ray is also run through `model()`, an independent C model of the rule. Checks: `done` exactly once at N · WL + 2 cycles; results bit-exact on hits; hit and steps on misses; inactive lanes unchanged; `max_steps = 0` and empty-mask probes. |
| `lint-vtrace` | Verilator `-Wall` over `vtrace.sv` at both latencies and at `LANES = 1` |
| `make contract` (`game/host/main_host.c`) | `vtrace_ref` against the rules: x = y < z steps y, x = z < y steps z, three-way tie steps z, tMax saturation, cap 0 leaves the result unchanged |
| `t_vtrace` (`sw/tests/t_vtrace.S`, Stage 2 bench) | 16 vectors with expected values generated by `scripts/gen_vtrace_expected.py` from `sw/ref/vtrace_vectors.c` calling `vtrace_ref` (no ties or overflow in these vectors). Also checks per-lane masking: inactive lanes keep rd, VGET results and ray state; and no writes for a cap of 0, a cap of 256 or M = 0. |
| `tb-core-t_vtrace_async` (`tb/core/t_vtrace_async_tb.sv`, `tb/core/sw/t_vtrace_async.S`) | `VTRACE x0` against `VTRACE rd` on the Stage 2 core (`PIPELINED` selects the multi-cycle or pipelined core): work overlapping the walk, VSET / world access / MMIO store right after `VTRACE x0` waiting, cap 0 and M = 0, back-to-back walks, and an illegal instruction during a walk |
| `tb/ddr/t_slot_valid.sv` | `world_remap` with the DDR harness's behavioral two-copy `world_mem` model (`tb/ddr/ddr_harness.svh`): VTRACE phases and slot-valid masking for all 8 lanes |
| `golden-check STAGE=2` (`mk/bench.mk`) | Full frame from the VTRACE kernel (`KC_VTRACE=1 KC_QRCP=1`) against the plain C (software DDA) reference |

Frame rates with the ray unit are on [Performance](Performance).
