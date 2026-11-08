# ISA

The KennyCraft core runs **RV32I + Zmmul** plus 13 custom instructions in three custom opcode spaces, on up to 8 SIMD lanes that share one PC and one active mask. This page describes the instruction set as the RTL implements it; the encodings live in `rtl/kc_isa_pkg.sv` (every module and testbench imports them from there) and are decoded by `rtl/core/inst_decoder.sv`.

The board build (`top_s2p100`, see [Architecture](Architecture)) has `LANES=8 HAS_DIV_STACK=1 HAS_RAY_UNIT=1 HAS_QRCP=1`, so every instruction on this page is legal there. Both cores, the multi-cycle `rtl/core/core.sv` and the 5-stage `rtl/core_pipe/core_pipe.sv` (`PIPELINED=1`, the board build), implement the same ISA with the same decoder; `tracediff-core-pipe-<t>` (`tb/core_pipe/tb.mk`) compares their retire traces for every core test.

Related pages: [Core](Core) (pipeline, LSU, timing), [Ray-Unit](Ray-Unit) (what VTRACE computes), [Memory-and-Display](Memory-and-Display) (memory map, MMIO), [Build-and-Verification](Build-and-Verification).

## Base ISA

| Group | Behaviour |
| --- | --- |
| RV32I: LUI, AUIPC, JAL, JALR, BEQ/BNE/BLT/BGE/BLTU/BGEU, LB/LH/LW/LBU/LHU, SB/SH/SW, OP-IMM and OP ALU ops | Standard RISC-V, per lane |
| Zmmul: MUL, MULH, MULHSU, MULHU (opcode `0x33`, funct7 `0000001`, funct3 `000`–`011`) | Standard, per lane |
| FENCE, FENCE.I (MISC-MEM funct3 `000`/`001`) | No-op |
| DIV, DIVU, REM, REMU (funct7 `0000001`, funct3 `100`–`111`) | Illegal |
| Whole SYSTEM opcode `0x73`: ECALL, EBREAK, every CSR instruction (no Zicsr) | Illegal |
| Every other opcode, including 16-bit compressed words and the all-zero word | Illegal |
| Any reserved funct3/funct7 of a defined opcode (e.g. JALR funct3 ≠ 0, LOAD funct3 `011`/`110`/`111`, STORE funct3 > `010`, SLLI funct7 ≠ 0, OP funct7 other than `0000000`/`0100000`/`0000001`) | Illegal |

The legality check is a whitelist: `kc_isa_pkg::is_illegal()` returns 1 for anything it does not explicitly define. Software is built with `-march=rv32i_zmmul` (`mk/bench.mk`, `tb/core/tb.mk`).

Three illegal cases depend on runtime state rather than on the instruction word:

| Case | Rule | Where |
| --- | --- | --- |
| Misaligned data access | LW/SW not 4-aligned, LH/LHU/SH not 2-aligned, in any **active** lane | `is_misaligned()`, checked in EX before any bus access |
| Fetch outside instruction memory | PC ≥ `0x0000_8000` | `is_fetch_outside_imem()` |
| Misaligned jump target (D16) | A taken branch, JAL, JALR, or a DIF/DELSE that jumps, whose target has bit 1 set. JALR clears bit 0 first, as standard RISC-V. The core halts at the jump itself: the target is never fetched and the link is not written | `core.sv` / `core_pipe.sv`, EX |

A not-taken branch with a misaligned target falls through without error (`t_illegal` case 33, `sw/tests/t_illegal_misaligned_jalr.S`). Loads and stores to unmapped regions (address bits 31:28 = `0x7`–`0xF`) and loads from the imem region are not errors: loads return 0 and stores are dropped (`rtl/soc/decoder.sv`). Note that the comment in `kc_isa_pkg.sv` still says "0x8 to 0xF"; the decoder treats `0x7` as unmapped too.

## Custom instructions

### Custom instruction formats

R-type fields: funct7 `[31:25]` · rs2 `[24:20]` · rs1 `[19:15]` · funct3 `[14:12]` · rd `[11:7]` · opcode `[6:0]`. DIF and DELSE use the standard B-type immediate (`kc_isa_pkg::imm_b`: sign-extended, PC-relative, bit 0 always 0).

| Instruction | opcode | funct3 | funct7 | rd | rs1 | rs2 | Assembler (`.insn`) | Example word |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LANEID rd | `0x0B` | 000 | 0 | rd | – | – | `.insn r 0x0B, 0, 0, rd, x0, x0` | a0 → `0x0000050B` |
| LMASK rs1 | `0x0B` | 001 | 0 | – | rs1 | – | `.insn r 0x0B, 1, 0, x0, rs1, x0` | a1 → `0x0005900B` |
| QRCP rd, rs1 | `0x0B` | 010 | 0 | rd | rs1 | **0** | `.insn r 0x0B, 2, 0, rd, rs1, x0` | a0, a1 → `0x0005A50B` |
| BALLOT rd, rs1 | `0x0B` | 011 | 0 | rd | rs1 | – | `.insn r 0x0B, 3, 0, rd, rs1, x0` | a0, a1 → `0x0005B50B` |
| MASKGET rd | `0x0B` | 101 | 0 | rd | – | – | `.insn r 0x0B, 5, 0, rd, x0, x0` | a0 → `0x0000550B` |
| MASKSET rs1 | `0x0B` | 110 | 0 | – | rs1 | – | `.insn r 0x0B, 6, 0, x0, rs1, x0` | a1 → `0x0005E00B` |
| MASKALL | `0x0B` | 111 | 0 | – | – | – | `.insn r 0x0B, 7, 0, x0, x0, x0` | `0x0000700B` |
| VSET field, rs1 | `0x2B` | 000 | field 0–7 | – | rs1 | – | `.insn r 0x2B, 0, field, x0, rs1, x0` | 3, a1 → `0x0605802B` |
| VTRACE rd, rs1 | `0x2B` | 001 | 0 | rd | rs1 (step cap) | – | `.insn r 0x2B, 1, 0, rd, rs1, x0` | a0, a1 → `0x0005952B` |
| VGET rd, field | `0x2B` | 010 | field 0, 1, 3 | rd | – | – | `.insn r 0x2B, 2, field, rd, x0, x0` | a0, 1 → `0x0200252B` |
| DIF rs1, label | `0x5B` | 000 | B-imm | B-imm | rs1 | – | `.insn b 0x5B, 0, rs1, x0, label` | a1, +16 → `0x0005885B` |
| DELSE label | `0x5B` | 001 | B-imm | B-imm | – | – | `.insn b 0x5B, 1, x0, x0, label` | +8 → `0x0000145B` |
| DENDIF | `0x5B` | 010 | – | – | – | – | `.insn r 0x5B, 2, 0, x0, x0, x0` | `0x0000205B` |

"–" marks a field the assembler emits as 0 and the decoder ignores: a non-zero value there never makes the instruction illegal and is never used. The only exception is QRCP's rs2, which must be 0. Instructions without an rd never write a register, whatever the rd field holds (`inst_decoder.sv`: custom-0 writes rd only for LANEID, BALLOT, MASKGET and QRCP; custom-1 only for VTRACE and VGET; custom-2 never).

The example words come from `sw/tests/encoding.S`, which `scripts/check_encoding.py` assembles and compares word by word (`tb-isa-asm`). `tb/isa/test_encoding.cpp` (`tb-isa-encoding`) decodes every row through `rtl/isa_decode_check.sv`, checks the named illegal cases, and sweeps every opcode × funct3 × funct7 × `has_ray_unit` × `has_div_stack` × `has_qrcp`, with rs2 = 0 and ≠ 0, against an independent reference model.

### C and assembly wrappers

| Header | Provides |
| --- | --- |
| `sw/gpu.h` | `lane_id`, `lmask`, `ballot`, `mask_get`, `mask_set`, `mask_all`; `GPU_IF`/`GPU_ELSE`/`GPU_ENDIF` (DIF/DELSE/DENDIF via `asm goto`); `VSET(field, v)`, `VGET(field)`, `vtrace()`; `sel()`, `gpu_keep()` |
| `game/src/kc_lanes.h` | Same lane-control names and encodings, plus `qrcp_hw()`. With `KC_LANES=1` (host build and the 1-lane chip build) a software mask `kc_soft_mask` emulates them |
| `game/src/trace.h` | `KC_VSET`, `kc_vtrace_res`, `kc_vtrace_start` (VTRACE x0), `kc_vget_cell`, `kc_vget_t`, `kc_vget_res` when `KC_VTRACE=1` |
| `game/src/fixed.h` | `qrcp()` maps to `qrcp_hw()` when built with `KC_QRCP=1`, `KC_CHIP` and `KC_LANES=8` |
| `tb/core/sw/kc_lanes.h` | Assembler macros `LANEID`, `LMASK`, `BALLOT`, `MASKGET`, `MASKSET`, `MASKALL`, `DIF`, `DELSE`, `DENDIF`, `QRCP` |

Every `sw/gpu.h` and `kc_lanes.h` wrapper that reads or changes the mask (LMASK, BALLOT, MASKGET, MASKSET, MASKALL, DIF/DELSE/DENDIF), and `gpu.h`'s custom-1 wrappers, carry a `"memory"` clobber so the compiler cannot move loads and stores across them; `trace.h`'s `KC_VSET`, `kc_vget_cell`, `kc_vget_t` and `kc_vget_res` do not. `sw/gpu.h` places the else label *before* `GPU_ELSE`, so a then-body that DIF skips still executes DELSE. The game uses `fixed.h`'s `sel()` rather than `gpu.h`'s because, per `game/src/kc_lanes.h`, `gpu.h`'s version compiles to a branch under clang.

The game image that ships on the board (`kc_chip8_vtrace`, `tb/top/tb.mk`) is built with `-DKC_LANES=8 -DKC_VTRACE=1 -DKC_QRCP=1`.

## Illegal custom encodings

From `kc_isa_pkg::is_illegal()`:

| Space | Illegal |
| --- | --- |
| custom-0 `0x0B` | funct3 `100`; any funct7 ≠ 0; QRCP (funct3 `010`) with rs2 ≠ 0 or in a build with `HAS_QRCP=0` |
| custom-1 `0x2B` | funct3 `011`–`111`; VSET funct7 ≥ 8; VTRACE funct7 ≠ 0; VGET funct7 = 2 or ≥ 4; every custom-1 word when `HAS_RAY_UNIT=0` |
| custom-2 `0x5B` | funct3 `011`–`111`; every custom-2 word when `HAS_DIV_STACK=0` |

custom-0 lane control (all funct3 except QRCP) is legal in every build, including the 1-lane Stage 0 build (`fpga/top_s0`, `LANES=1 HAS_DIV_STACK=0`). VGET field 2 is reserved (the package comment names it for a fog extension); it is illegal. In the Stage 1 build (`top`, `LANES=8 HAS_DIV_STACK=1`) custom-1 and QRCP are illegal; in Stage 0 custom-2 is illegal too.

## Masking semantics

One LANES-bit active mask **M** decides which lanes an instruction affects; lane *i* is active when `M[i] = 1`. Reset sets M = `1` (lane 0 only), PC = `0x0000_0000` and empties the divergence stack (`core.sv`, `divstack.sv`). `sw/crt0.S` runs MASKALL, gives every lane its own 1 KB stack (`sp = 0x1000_8000 − 1024·lane`), then MASKSET 1 and calls `main` on lane 0 alone. The game kernel runs between `mask_all()` and `mask_set(1)` (`game/src/kc_main.c`, `game/src/render.h`).

**Scalar lane**: the lowest-numbered active lane, or lane 0 when M = 0. Anything that needs one value for the whole core (branch decision, JALR target, MASKSET value, VTRACE step cap) reads it from the scalar lane.

**Uniform check**: compares a per-lane result across the active lanes only. With M = 0 nothing is compared and the check passes; lane 0 decides.

**Register write rule** (`core.sv`): lane *n* writes rd when the instruction writes rd, rd ≠ x0, and `M[n] = 1` — or the instruction is BALLOT or MASKGET (`uniform_wr`), which write every lane.

### Per instruction class

| Class | Active lanes | Inactive lanes | Shared state, checks |
| --- | --- | --- | --- |
| ALU, LUI, AUIPC, MUL family, LANEID | Write rd | rd unchanged | – |
| QRCP rd, rs1 | rd = `qrcp(rs1)` | rd unchanged | Fixed latency; rd = x0 writes nothing |
| Loads | Access memory, write rd | No access, rd unchanged, no alignment check | Ascending lane order; lanes in the same dmem or framebuffer word share one bus access |
| Stores | Write memory | No access, no alignment check | Ascending lane order: on the same byte the highest active lane wins |
| MMIO loads and stores | One bus access per active lane | None | Never coalesced: side effects happen once per active lane, lowest lane first (a UART_RX read under M = `0x03` pops two bytes) |
| BEQ … BGEU | Compare | Ignored | Uniform check on taken/not-taken; disagreement halts with ERR.DIVERGE. Outcome from the scalar lane |
| JAL | Write link | Link unchanged | PC update is shared: JAL jumps even with M = 0 (and links nowhere) |
| JALR | Write link | Link unchanged | Target `(rs1 + imm) & ~1` from the scalar lane; uniform check on the target; mismatch halts with ERR.DIVERGE |
| BALLOT rd, rs1 | Contribute bit *i* = (rs1 ≠ 0) | Contribute 0 | rd = `{0, M & (rs1 ≠ 0)}` written in **every** lane; with M = 0 every lane gets 0 |
| MASKGET rd | Write M | Write M | rd = `{0, M}` in every lane |
| LMASK rs1 | Stays active only if rs1 ≠ 0 (any bit) | Stays inactive | M = M & {rs1ᵢ ≠ 0}. An inactive lane never wakes, whatever its rs1 |
| MASKSET rs1 | – | – | M = scalar lane's `rs1[LANES-1:0]`; can wake inactive lanes |
| MASKALL | – | – | M = all ones |
| VSET field, rs1 | That lane's ray field = rs1 | Ray state unchanged | – |
| VTRACE rd, rs1 | Ray walks; rd = `{16'b0, result}` | Ray state, results and rd unchanged | Step cap = scalar lane's `rs1[7:0]`. Cap 0 or M = 0 finishes at once and writes nothing. rd ≠ x0: the core waits for the walk. rd = x0: asynchronous (below) |
| VGET rd, field | Write rd | rd unchanged | – |
| DIF, DELSE, DENDIF | – | – | Divergence stack, below. No register write |
| x0 | Never written | Never written | – |

Sources: `rtl/core/core.sv` (header comment and EX logic), `rtl/core/lane.sv`, `rtl/core/lsu.sv`. The LSU's coalescing is described on [Core](Core); architecturally it equals one access per lane in ascending order (`lsu.sv`).

### QRCP

QRCP (D22) writes the Q16.16 reciprocal of rs1 to rd in each active lane. The normative definition is `qrcp()` in `game/src/fixed.c`; `rtl/core/qrcp.sv` (multi-cycle core) and `rtl/core_pipe/qrcp_pipe.sv` (pipelined core) are bit-exact with it. `tb/qrcp/qrcp_check.c` checks the register model `tb/qrcp/qrcp_model.h` against `fixed.c` over all 2³² inputs; `tb/qrcp/qrcp_unit_tb.sv` and `qrcp_pipe_eq_tb.sv` check the RTL.

Algorithm (`fixed.c`, `qrcp.sv`): x < 4, including every negative x, returns `Q16_BIG` = `0x4000_0000`. Otherwise normalize x (leading-zero shift clamped to 30), look up a 16-bit seed in a 256-entry ROM indexed by the top mantissa bits, apply one Newton step with two unsigned multiplies, shift back and saturate at `Q16_BIG`. Latency: 7 cycles per QRCP on the multi-cycle core; 8 MEM cycles on `core_pipe` (`tb/core_pipe/tb.mk`: 8 cycles after the previous retirement, 12 after a flush).

### Ray unit instructions

The ray unit is described on [Ray-Unit](Ray-Unit). ISA-level facts (`kc_isa_pkg.sv`, `core.sv`, `rtl/vtrace/vtrace.sv`, `game/src/trace.h`):

| VSET field | Content |
| --- | --- |
| 0 | Start cell, packed: x bits 5:0, y bits 10:6, z bits 16:11 |
| 1–3 | tMax x, y, z (Q16.16) |
| 4–6 | tDelta x, y, z (Q16.16) |
| 7 | Step signs: bit 0 x, 1 y, 2 z; 1 = negative |

| VGET field | Returns |
| --- | --- |
| 0 | Hit cell, packed like VSET field 0, zero-extended |
| 1 | t at the hit (Q16.16) |
| 3 | `{16'b0, result}` of the last walk: the value VTRACE rd would have written |

VTRACE result (16 bits, zero-extended in rd): bit 0 hit, bits 2:1 face axis (0 x, 1 y, 2 z), bit 3 face sign, bits 7:4 block type, bits 15:8 step count (`vtrace.sv`: `result = {steps, type, sign, axis, hit}`).

**Asynchronous VTRACE.** VTRACE with rd = x0 starts the walk and retires at once; later instructions run while the walk proceeds. Interlocks make it invisible to software: while the walk is pending (`vt_pend`), any custom-1 instruction waits in EX (so VSET cannot change the rays, a second VTRACE cannot start, VGET reads finished results), and any lane's world-region access or MMIO store waits in MEM (the ray unit owns the world port, and `WIN_ORIGIN`/`SLOT_VALID` steer its reads). Read the result with VGET field 3. Pinned by `tb/core/t_vtrace_async_tb.sv` on both cores.

## Divergence stack

Present when `HAS_DIV_STACK=1` (`rtl/core/divstack.sv`). Eight entries (`DIVSTACK_DEPTH`) of `{saved, else}`, each LANES bits, plus a pointer `sp` = 0…8. Exact behaviour, from `divstack.sv`:

```c
DIF rs1, L:   if (sp == 8) halt(DIVSTACK);
              t = M & lanes_where(rs1 != 0);
              push({ .saved = M, .else = M & ~t });
              M = t;
              if (t == 0) PC = L; else PC += 4;

DELSE L:      if (sp == 0) halt(DIVSTACK);
              M = top.else;
              if (M == 0) PC = L; else PC += 4;

DENDIF:       if (sp == 0) halt(DIVSTACK);
              M = top.saved;  pop();  PC += 4;
```

Consequences:

- DIF's label points at its DELSE, or at DENDIF when there is no else; DELSE's label points at DENDIF. A body whose lanes are all inactive is jumped over.
- DELSE does not pop; only DENDIF does. DELSE's rs1 is ignored.
- DENDIF restores the mask from before DIF, so any LMASK or MASKSET inside the then- or else-body is undone there.
- A DIF reached with M = 0 pushes `{0, 0}` and jumps, so nesting inside an empty body stays balanced.
- Uniform branch/JALR checks inside a body compare only the body's active lanes.
- A DIF/DELSE that would jump to a target with bit 1 set halts with ERR.ILLEGAL (D16); one that falls through does not. A halting custom-2 instruction changes neither the stack nor M.
- DIF tests the whole 32-bit rs1 (≠ 0), not bit 0.

The game kernel does not use DIF/DELSE/DENDIF: it is branch-free per lane and uses BALLOT/LMASK loops (below).

## Mask loops in C

The software DDA `vtrace_ref()` in `game/src/trace.c` is the reference mask loop:

```c
uint32_t saved = mask_get();
int32_t alive = max_steps > 0;
while (ballot(alive)) {     // uniform: any lane still walking?
    lmask(alive);           // finished lanes freeze
    ... one step ...
    s.idx = idx; ...        // volatile stores: results go to memory every step
    alive = ...;
}
mask_set(saved);
```

Rules this loop follows, each documented in the code:

1. **BALLOT before LMASK (D20).** The exit test is a BALLOT of the predicate, taken before LMASK applies it, so the loop never ends with M = 0 and `mask_set(saved)` always runs with a lane active. This matters because with M = 0 loads and stores touch nothing and JAL writes no link: a spilled saved mask or return address could not be reloaded (`tb/core/sw/t_mask_zero.S` shows the M = 0 behaviour).
2. **Results that must survive an LMASK go to memory first.** Once LMASK freezes a lane, the compiler may already have reused its registers for the next step's values; `vtrace_ref` stores the per-step results to a `volatile` struct inside the loop, and LMASK drops those stores for frozen lanes (comment in `trace.c`).
3. **No data-dependent branches in per-lane code.** A branch whose outcome differs between active lanes halts with ERR.DIVERGE, so kernel code uses `sel()` and mask arithmetic, with an empty `asm` to stop clang from turning them back into branches (`game/src/fixed.h`, `trace.c`, `render.c`). Branches are fine when the condition is uniform, either by construction (all lanes share a 4x2 block in `render.c`, `entity.c`) or through `ballot()`.
4. **Lane lint.** `game/tools/lane_lint.sh` disassembles the per-lane kernel functions (`qrcp`, `ray_setup`, `kc_shade_pixel`, `kc_shade_pixel_ent`, `ent_box_hit`, `vtrace_ref`) and fails the build if any has a branch; `vtrace_ref` is allowed exactly two (the BALLOT loop test and its rotated copy). It runs on every 8-lane chip ELF (`game/Makefile`, `tb/top/tb.mk`).

## Errors

An error halts the core: the FSM (or pipeline) stops fetching, nothing more is written, the mask and stack stay as they were, and only reset recovers. The halted signal drives the board's error LED (`rtl/soc/kc_soc.sv` `err_led`, `rtl/top.sv` pin H5).

| ERR bit | Name | Cause |
| --- | --- | --- |
| 0 | DIVERGE | Branch outcome or JALR target differs across active lanes |
| 1 | DIVSTACK | DIF with 8 entries on the stack, or DELSE/DENDIF with an empty stack |
| 2 | ILLEGAL | Illegal word, fetch outside imem, misaligned load/store in an active lane, taken jump to a target with bit 1 set |

MMIO registers (`rtl/soc/mmio.sv`, offsets from `0x5000_0000`):

| Offset | Register | Access |
| --- | --- | --- |
| `0x1C` | ERR | Read: bits 2:0 above. Write 1 to clear; a new error in the same cycle wins |
| `0x20` | ERR_PC | PC of the faulting instruction, latched whenever any ERR bit is set |

Reset clears ERR and ERR_PC. One bit is set per halt, with priority: an illegal word or fetch fault (found in ID) first; otherwise DIVERGE, then DIVSTACK, then ILLEGAL (`core.sv`). So a divergent branch to a misaligned target reports DIVERGE only, and a DIVSTACK halt wins over a misaligned DIF label. ERR_PC is the faulting instruction's own PC in every case. On `core_pipe` the halt is detected in EX (a JALR's DIVERGE in MEM) and ERR is set from MEM after every older instruction has retired; the reported bit and PC are the same.

## Width with LANES < 8

`core.sv` and `core_pipe.sv` accept LANES 1 to 8 (`$error` otherwise). M, BALLOT and MASKGET are LANES bits wide, zero-extended to 32. MASKALL sets all LANES bits; MASKSET keeps `rs1[LANES-1:0]`. LANEID returns the lane index, so with LANES = 1 it always returns 0, and branches and JALR never diverge. `lint-core` (`tb/core/tb.mk`, multi-cycle core) and `lint-core-pipe` (`tb/core_pipe/tb.mk`, `PIPELINED=1`) lint at LANES = 1, 3 and 8.

## Tests that pin the rules

`tb/core/*_tb.sv` run `tb/core/sw/*.S` on the core (most at LANES = 1 and as `-l8` at LANES = 8, and again on `core_pipe` via `tb/core_pipe/tb.mk`). `sw/tests/*.S` are self-checking programs printing PASS/FAIL over the UART, run on the Verilated chip by `scripts/run_tests.py`.

| Rule | Tests |
| --- | --- |
| Encodings, whitelist decode | `tb-isa-encoding` (`tb/isa/test_encoding.cpp`), `tb-isa-asm` (`sw/tests/encoding.S`) |
| Illegal words, misaligned access/targets, fetch outside imem, unit-absent rule | `tb/core/sw/t_illegal.S` (+ `-ray`, `-qrcp` variants); `sw/tests/t_illegal_{div,ecall,csr,unknown,misaligned,misaligned_branch,misaligned_jal,misaligned_jalr,vget2,vset8}.S` |
| Illegal raised by lanes other than 0; inactive misaligned lane is no error | `t_trap_lanes` |
| Zmmul results | `t_zmmul` (both trees) |
| LANEID, MASKALL, per-lane writes | `t_laneid` |
| Custom-0 at LANES = 1, M = 0 gating | `t_lanectl` |
| LMASK | `t_mask` |
| BALLOT (every lane written, inactive lanes contribute 0) | `t_ballot` |
| MASKGET/MASKSET (scalar lane, wake-up, upper bits dropped) | `t_maskgetset` |
| Mask loop to M = 0; M = 0 makes no access, JAL links nowhere | `t_mask_zero` |
| Lane-ordered loads/stores, coalescing, highest lane wins | `t_lsu_order` |
| MMIO once per active lane | `t_mmio_lanes` |
| Branch uniform check, scalar lane decides, D16 vs DIVERGE priority | `t_branch_uniform` |
| JALR uniform check, bit 0 ignored, link only in active lanes | `t_jalr_uniform` |
| Divergence stack: masks, nesting, uniform checks inside bodies | `t_divstack` |
| DIF/DELSE jumps, DIF at M = 0 pushes `{0,0}` | `t_divskip` |
| LMASK/MASKSET inside a body undone by DENDIF | `t_div_nested_lmask` |
| DIF tests whole rs1 ≠ 0 | `t_div_cond` |
| DIVSTACK overflow/underflow, misaligned DIF/DELSE labels | `t_divstack_overflow` |
| Halt priorities inside bodies, reserved custom-2 funct3 | `t_div_halts` |
| QRCP bit-exact, inactive lanes, rd = x0, rd = rs1, latency | `t_qrcp` (both trees), `tb/core_pipe/t_qrcp_pipe_tb.sv`, `tb/qrcp/*` |
| Asynchronous VTRACE and its interlocks, VGET field 3 | `t_vtrace_async` |
| VSET/VTRACE/VGET results | `sw/tests/t_vtrace.S` (expected values in `t_vtrace_expected.inc`), `tb/vtrace/vtrace_tb.sv` (golden vectors from `tb/vtrace/golden.c`) |
