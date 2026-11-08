# Core

KennyCraft has two implementations of the same core: the multi-cycle `rtl/core/core.sv` and the five-stage pipelined `rtl/core_pipe/core_pipe.sv`. Both run the same ISA (RV32I + Zmmul + the custom lane-control, divergence, ray-unit and QRCP instructions, see [ISA](ISA)) on `LANES` SIMD lanes, have the same parameters and the same bus, error and ray-unit ports, and produce the same retired-instruction trace; `core_pipe` adds the `win_*` ports to the dmem window banks. `rtl/soc/kc_soc.sv` builds one or the other under the name `g_core.u_core`, selected by `PIPELINED`.

The board build `top_s2p100` (`fpga/top_s2p100/sources.tcl`) uses the pipelined core at 100 MHz:

| Generic | Value | Effect on the core |
| --- | --- | --- |
| `PIPELINED` | 1 | `core_pipe` instead of `core` |
| `CORE_MHZ` | 100 | core clock (`rtl/top.sv` default is 50) |
| `LANES` | 8 | eight lanes (legal range 1 to 8) |
| `HAS_DIV_STACK` | 1 | custom-2 DIF / DELSE / DENDIF |
| `HAS_RAY_UNIT` | 1 | custom-1 VSET / VTRACE / VGET to `rtl/vtrace/vtrace.sv` |
| `HAS_QRCP` | 1 | per-lane QRCP reciprocal unit (D22) |

Other targets (`fpga/sources.tcl`): `top_s2p` is the same design at 50 MHz; `top_s2` is Stage 2 on the multi-cycle core; Stage 1 `top` is the multi-cycle core with `LANES=8 HAS_DIV_STACK=1` and no ray unit or QRCP; `top_s0` is `LANES=1 HAS_DIV_STACK=0`. With a feature parameter at 0, its instructions decode as illegal (`rtl/core/inst_decoder.sv`).

## SIMD organisation

One control path drives every lane with the same instruction.

| Shared (one copy, in `core.sv` / `core_pipe.sv`) | Per lane (`lane.sv` / `lane_pipe.sv`) |
| --- | --- |
| PC, fetch, decode, immediate generation | 32 x 32 register file |
| FSM (multi-cycle) or pipeline control | ALU (adder/subtractor, barrel shifter, logic) |
| active mask `M` (`LANES` bits, reset value 1) | branch comparator |
| scalar-lane select | multiplier |
| uniform checks (DIVERGE) | QRCP unit (`HAS_QRCP`) |
| divergence stack (`rtl/core/divstack.sv`) | result register `res`, load holding register |
| LSU sequencer, ray-unit interface, BTB (pipelined) | |

Leaf modules shared by both cores: `rtl/core/addsub.sv`, `barrel_shifter.sv`, `immgen.sv`, `inst_decoder.sv`, `reg_module.sv`, `divstack.sv`. `rtl/core/alu.sv` is the multi-cycle lane's ALU; `lane_pipe.sv` builds its own from `addsub` and `barrel_shifter`.

**Register files.** `rtl/core/reg_module.sv`: 32 entries x 32 bits, one write port, two asynchronous read ports, forced into distributed (LUT) RAM with `ram_style = "distributed"`. The comment gives the reason: without it Vivado folds the ID-to-EX operand registers into a BRAM read whose clock-to-out lands on the branch/ALU path. x0 is not forced to zero in the RAM; the core masks reads of x0 and never writes it.

**Write enable.** Lane *n* writes rd when the instruction writes back, rd != x0, and `M[n]` is set or the write is uniform. Uniform writes are BALLOT and MASKGET only, so every lane receives their result.

**Scalar lane.** The lowest active lane, or lane 0 when `M = 0`. Branch decisions, JALR targets, the MASKSET value and the VTRACE step cap come from it.

**Uniform checks.** A conditional branch whose outcome differs between active lanes, or a JALR whose target differs, halts with ERR.DIVERGE before anything is written. With `M = 0` nothing is compared.

**Mask writers.** LMASK (`M &= rs1 != 0`), MASKSET (`M = scalar rs1[LANES-1:0]`), MASKALL (`M = all ones`), and DIF / DELSE / DENDIF through the divergence stack. The stack holds `DIVSTACK_DEPTH = 8` entries of {saved mask, else mask} (`rtl/kc_isa_pkg.sv`, `rtl/core/divstack.sv`); its semantics are on the [ISA](ISA) page.

**Loads and stores** touch memory for active lanes only, so an inactive lane's misaligned address raises no error.

## Multi-cycle core (`rtl/core/core.sv`)

No pipeline registers, no forwarding, no hazard logic. One FSM walks each instruction through these states:

| State | Work | Cycles |
| --- | --- | --- |
| IF | send PC to the instruction BRAM (only after reset) | 1 |
| ID | instruction arrives, decode once, read every lane's registers | 1 |
| EX | every lane's ALU, comparator and address; uniform checks; mask and divergence stack update; ray-unit strobes | 1 |
| MUL | second execute cycle, registered product | 1 |
| VT | VTRACE rd (rd != x0): wait for the ray unit's done | walk + 1 |
| QR | step every lane's QRCP unit | 4 |
| MEM | LSU, one bus access per group of coalesced lanes; a store retires on its last access | G + slave wait |
| WB | every lane writes rd, PC updates | 1 |

**Fetch overlap.** `next_pc` is registered in EX, and the retiring cycle (WB, or a store's last MEM cycle) already drives it to the instruction BRAM, so the FSM goes straight to ID. IF runs only after reset. This saves one cycle per instruction.

Cycle counts, from the `core.sv` header and `tb/core/t_cpi_tb.sv` (`tb/core_pipe/t_cpi_pipe_tb.sv` passes on this core with the same values as parameters):

| Class | CPI |
| --- | --- |
| ALU, LUI, AUIPC, branch (taken or not), JAL, JALR, lane control | 3 |
| MUL family | 4 |
| QRCP | 7 (ID, EX, 4 x QR, WB) |
| load | 3 + bus cycles (an 8-lane uncoalesced load: 11) |
| store | 2 + bus cycles |

*Bus cycles* is the time of the accesses themselves: 1 for dmem, MMIO and byte accesses, 4 for a word through the byte-wide world or texture bridge (`t_cpi_pipe_tb.sv`). An MMIO LW is 4 and an MMIO SW 3 on this core (`tb/core/t_mmio_tb.sv`).

The multiplier `rtl/core/mul.sv` is one 33 x 33 signed multiply covering MUL, MULH, MULHSU and MULHU, with a registered product. The QRCP unit `rtl/core/qrcp.sv` computes the Q16.16 reciprocal bit-exactly with `qrcp()` in `game/src/fixed.c` (the normative definition) in three phases on one shared multiplier.

## Pipelined core (`rtl/core_pipe/`)

### Stages

`core_pipe.sv` has five named stages plus a fetch-read stage (F2) between IF and ID:

| Stage | Work |
| --- | --- |
| IF | `imem_addr = pc_f` (a register). BTB lookup of `pc_f` picks the next `pc_f`. |
| F2 | The imem BRAM read lands in register `d_raw`, so the BRAM's clock-to-out ends there and ID decodes a register. |
| ID | Decode; every lane reads its register file with a WB bypass. Illegal words and fetches outside imem become a fault flag that halts in EX. |
| EX | Per-lane forwarding, ALU, branch compare, scalar lane, uniform checks, divergence stack, mask, lane control, ray-unit configuration/start, misaligned check. Branches, JAL, JALR and all mask writers resolve here. |
| MEM | The only multi-cycle stage; EX, ID and IF wait for it. LSU, MUL, QRCP, VTRACE rd. **Retirement happens here.** |
| WB | Every lane writes rd. |

`lane_pipe.sv` is one lane's datapath cut into ID / EX / MEM / WB, with that lane's forwarding. Its ALU matches `rtl/core/alu.sv` except that the barrel shifter reads `rs1` directly (only AUIPC, JAL and JALR take PC as operand a), and a separate adder computes `ea = rs1 + imm` for load/store addresses, the misaligned check, the dmem window, coalescing compares and the JALR target.

### Hazards and forwarding

- **Forwarding** MEM to EX and WB to EX in every lane, each gated by that lane's write enable, so an inactive lane sees its older value. The MEM select (`fm1`/`fm2`) is a register computed one cycle early and already holds the per-lane `M[i] | uniform` term; the WB compare (`fw1`/`fw2`) is registered too.
- **ID bypass.** The register file writes on the clock edge ending WB; ID reads the WB value directly when rd matches.
- **Load-use and mul-use.** A load or MUL in EX whose rd the instruction in ID reads holds ID for one cycle. Neither result is forwarded from MEM (the product is ready only in MEM's second cycle), so the reader takes it from WB.
- **Long MEM.** While EX waits for MEM, the lane recaptures its forwarded operands every cycle, so a WB result is not lost.

### Redirects and flush

Branches, JAL, JALR, LMASK, MASKSET, MASKALL, DIF, DELSE and DENDIF resolve in EX, so EX always sees the mask and divergence stack of every older instruction. The redirect is **registered**: `flush` is high the cycle after the redirecting (or halting) instruction leaves EX. That cycle it kills the instruction in EX, drops ID, F2 and the fetch in flight, and loads `pc_f` from `m_next`. Every mask writer redirects, whether or not the PC changes.

The penalty is 4 cycles ("flush 4"): a mispredicted branch, JAL or JALR, or a mask writer has a CPI of 5.

### Branch target buffer (`rtl/core_pipe/btb.sv`)

| Property | Value |
| --- | --- |
| Entries | 64, distributed RAM, indexed by `pc[7:2]` |
| Entry | tag `pc[14:8]`, target `pc[14:2]`, 2-bit saturating counter |
| Valid bits | flip-flops cleared at reset |
| Lookup | asynchronous on `pc_f`; predicted taken when the entry is valid, the tag matches and the counter is 2 or 3 |
| Predicted | conditional branches and JAL only; JALR, DIF/DELSE/DENDIF and mask writers never |
| Update | the cycle after EX, one write per resolved branch or JAL (not if it halted). A taken one allocates (counter 2) or strengthens; a not-taken one weakens a hit and leaves a miss alone |

The tag ignores `pc[31:15]` because imem is read-only for the core and a fetch outside imem halts anyway. The prediction and the predicted target (as `target - pc`) ride with the instruction; ID compares that offset with the B or J immediate into the `e_pok` flag, so EX needs no target compare. EX redirects only when the prediction was wrong: taken without `e_pok`, or predicted taken and not taken. Only the fetch path depends on the BTB; PC, retire order and values do not.

### Multiplier (`rtl/core_pipe/mul_pipe.sv`)

The same 33 x 33 signed multiply as `rtl/core/mul.sv`, split into four partial products of 17-bit low and 16-bit high halves, each one DSP48E1:

1. MEM cycle 0: the four products into their output registers.
2. MEM cycle 1: a 3:2 carry-save step, one 47-bit adder, and the selected half.

A MUL occupies MEM for 2 cycles.

### QRCP pipeline (`rtl/core_pipe/qrcp_pipe.sv`)

Bit-exact with `rtl/core/qrcp.sv` (and so with `game/src/fixed.c`), spread over seven register stages so every register-to-register segment stays well below 10 ns. MEM holds a QRCP for eight cycles:

| MEM cycle | Work |
| --- | --- |
| 0 | leading zeros of `x \| 2`, coarse shift by `8 * n[4:3]`, `sh = 30 - n`, `lt4 = x < 4` (registered; only stage with an enable) |
| 1 | fine shift to the 17-bit mantissa `m`, seed ROM read `r = SEED[m[15:8]]` |
| 2 | `p1 = m * r` into the DSP48E1 MREG |
| 3 | `f = 2^17 - p1[32:16]` |
| 4 | `p2 = f * r` into the second multiplier's MREG |
| 5 | shift back by `sh` |
| 6 | saturate at `Q16_BIG = 0x4000_0000` (`Q16_BIG` when `lt4`) |
| 7 | `y` valid: MEM's result for forwarding and WB |

The seed ROM is generated at elaboration by the same function as `qrcp.sv` (constants `KC_RCP_K0/K1/N1/N2` = 92000, 60, 8, 3). `tb/core_pipe/t_qrcp_pipe_tb.sv` checks the latency: a QRCP retires 8 cycles after the previous retirement when the pipe is full, 12 after a mask writer's flush (the multi-cycle core: 7 in both cases).

### Ray-unit interface

The core drives `rtl/vtrace/vtrace.sv` through the `vt_*` ports (see [Ray-Unit](Ray-Unit)). `vt_lane_mask` is `M`; VSET sends `vt_cfg_field = funct7[2:0]` and every lane's rs1; VTRACE sends `vt_max_steps = scalar rs1[7:0]`. A cap of 0 writes nothing.

| | Multi-cycle | Pipelined |
| --- | --- | --- |
| Strobes | VSET / VTRACE pulse in EX | registered: reach the ray unit the cycle after EX |
| VTRACE rd (rd != x0) | waits in VT until `vt_done`, writes `{16'b0, result}` | stays in MEM until done plus one cycle |
| VTRACE x0 (asynchronous) | goes straight to WB | leaves MEM in one cycle |
| VGET | latches field 0 (hit cell), 1 (`t_hit`) or 3 (result) in EX | same, in EX |

`vt_pend` is high from VTRACE's start until `vt_done`. The interlock makes an asynchronous walk invisible to software:

- a custom-1 instruction waits in EX while `vt_pend` is high, so VSET cannot change the rays, a second VTRACE cannot start and VGET reads finished results. On the pipelined core a VGET right after a VSET also waits one cycle for VSET's registered strobe;
- a lane's world access or MMIO store waits in MEM (`vt_block`, `bus_req` low), because the ray unit owns the world port while busy and `WIN_ORIGIN` / `SLOT_VALID` steer its reads.

## Load/store units

### Coalescing (`rtl/core/lsu.sv`, both cores)

A load or store with at least one active lane and no misaligned active lane loads a pending set with `M`. A priority encoder picks the lowest pending lane; its group goes out in one bus access:

- If the lane targets **dmem or the framebuffer** and no pending lane targets MMIO, the group is every pending lane in the same physical word: same region and word index (`addr[14:2]` in dmem, which aliases every 32 KB; `addr[16:2]` in the framebuffer).
- Otherwise the group is that lane alone. MMIO, world, textures, imem, palette and unmapped addresses stay lane-serial, lowest lane first.

Groups go out in ascending order of their lowest lane, which is architecturally identical to one access per lane in lane order: two groups never share a word and no access moves across an MMIO access (an `FB_SWAP` store changes which buffer later framebuffer stores reach). For stores, byte enables are ORed and each byte comes from the highest lane that writes it. Each lane's data is replicated across the word (SB four times, SH twice). World stores reach both world copies through the SoC (`world_remap`, D17); the LSU issues one access.

The multi-cycle LSU drives the bus combinationally from the current group; G groups of a load take G + 1 bus cycles when every slave is ready at once.

### Registered LSU (`rtl/core_pipe/lsu_pipe.sv`)

Same groups, order, byte enables and data as `lsu.sv`, but the bus request comes straight from a request register `q` and the read data is registered (`rdata_q`) before the byte extract. Costs:

- one MEM cycle to load the first group into `q`; later groups back to back (G groups take G + 1 cycles);
- a load's data reaches the lanes two cycles after the accept (G groups of a load take G + 3 MEM cycles);
- a store waits one tail cycle, except a store whose bus lanes all go to dmem or the framebuffer (`fast_nx`): `rtl/soc/decoder.sv` answers `ready = req` for both, so it finishes in the cycle its last group is accepted.

`idle_nx` and `fast_nx` give next cycle's completion status so the core's MEM-done signal (`m_done`, the clock enable of EX, ID and IF) reads only registers.

### dmem window (`rtl/core_pipe/win_lsu.sv`, `rtl/mem/dmem_win.sv`)

On the pipelined core, dmem offsets 0x6000 to 0x7FFF (where crt0 puts the eight 1 KB per-lane stacks) live in `DWIN_BANKS = 8` distributed-RAM banks of `DWIN_DEPTH = 256` words instead of the dmem BRAM (`rtl/kc_isa_pkg.sv`). Bank = `addr[12:10]`, word = `addr[9:2]`, so the same stack slot of every lane falls in a different bank. It is invisible to software: same addresses (any 32 KB alias), same values. With the multi-cycle core the window is unused and removed by synthesis (`rtl/soc/kc_soc.sv`).

`win_lsu` serves window lanes in parallel next to the bus LSU, which skips them (`skip`):

| Mode | Condition (decided in EX) | Cost |
| --- | --- | --- |
| fast | every active window lane *i* is in bank `7 - i`, its own stack's bank | all served in MEM's first cycle |
| slow | anything else | each cycle picks one word per bank (its lowest pending lane's); lanes on that word are served, conflicting lanes wait. One cycle more than the busiest bank's word count |

Bank reads are asynchronous, so a window load has no load tail. `tb/core_pipe/sw/t_dwin.S` tests bank conflicts, coalescing, mixed window and BRAM lanes, aliases and initial contents on both cores.

## Cycle costs of the pipelined core

From `tb/core_pipe/t_cpi_pipe_tb.sv` (defaults are the pipelined core's) and `tb/core_pipe/t_mmio_pipe_tb.sv`:

| Class | CPI |
| --- | --- |
| ALU, LUI, AUIPC, not-taken branch, FENCE, MASKGET | 1 |
| branch or JAL predicted taken to the right target (BTB hit) | 1 |
| MUL, MULHU (no dependent reader) | 2 |
| taken branch / JAL that is a BTB miss, JALR, predicted-taken branch that falls through | 5 |
| MASKALL and other mask writers | 5 |
| load | 3 + bus cycles (dmem or MMIO LW: 4; world or texture LW: 7) |
| store | 2 + bus cycles (world SW: 6; MMIO SW: 3) |
| store whose bus lanes all go to dmem or the framebuffer | 1 + bus cycles (dmem SW: 2) |
| QRCP | 8 behind a full pipe, 12 after a flush |

An instruction that reads the rd of a load or MUL directly ahead of it is held in ID for one cycle, which puts a bubble into EX (load-use / mul-use).

## Retirement and trace

Both cores expose `retire_*` observation wires (unused by logic): `retire_valid`, `retire_pc`, `retire_inst`, `retire_mask`, lane 0's rd write (`retire_rd_*`) and every lane's (`retire_lane_we/wdata`).

| | Multi-cycle | Pipelined |
| --- | --- | --- |
| Retires | in WB; a store in the cycle the bus accepts its last lane | in its last MEM cycle; a store in the cycle the bus accepts its last lane (or the window serves its last lanes) |
| `pc` port | the instruction's PC | architectural PC: the next PC of the last retired instruction, same sequence as the multi-cycle `pc`; fetch PC is the internal `pc_f` |

`tb/core/soc_harness.svh` prints one `trace` line per retirement with `+trace`. `tb/core_pipe/tracediff_pipe.py` compares the multi-cycle and pipelined traces of every `tb/core` test without cycle numbers, collapsing listed poll loops and masking listed `CYCLES` values. See [Build-and-Verification](Build-and-Verification).

## Error detection

Three halt causes, bit positions from `rtl/kc_isa_pkg.sv`, one bit per halt with priority DIVERGE, then DIVSTACK, then ILLEGAL:

| Bit | Name | Cause |
| --- | --- | --- |
| 0 | `ERR_DIVERGE` | active lanes disagree on a branch outcome or JALR target |
| 1 | `ERR_DIVSTACK` | DIF on a full stack, DELSE or DENDIF on an empty one |
| 2 | `ERR_ILLEGAL` | illegal word (including custom instructions whose unit is absent); fetch at or above 0x8000 (outside imem); taken jump, branch, JALR, DIF or DELSE to a target with bit 1 set (D16: never fetched, link not written); misaligned load/store in an active lane (LW/SW 4-aligned, LH/LHU/SH 2-aligned) |

A halting instruction never retires and has no side effect. `err_pc` is the faulting instruction's own PC and stays there; `err_set` feeds the MMIO `ERR` and `ERR_PC` registers (`rtl/soc/mmio.sv`), and `halted` drives the error LED (`rtl/soc/kc_soc.sv`).

- Multi-cycle: ID faults and EX faults pulse `err_set` there and the FSM parks in `S_HALT` until reset.
- Pipelined: EX detects halts and runs no side effect; the registered flush kills younger instructions and `pc_f` stops. A JALR's DIVERGE check is done in MEM from registers (each lane's `rs1 + imm` against the scalar lane's target); since a JALR always redirects, the same flush covers it. `err_set` pulses in MEM after every older instruction has retired. `tb/core_pipe/core_pipe_halt_check.sv` asserts that `err_pc` and `pc` hold and `imem_addr` does not move while halted.

## Meeting 100 MHz

`top_s2p100` sets `kc_timing_opt 1`, which makes `fpga/build.tcl` run `synth_design -directive PerformanceOptimized -retiming`, `opt_design -directive Explore`, `place_design -directive ExtraTimingOpt`, `phys_opt_design -directive AggressiveExplore`, `route_design -directive AggressiveExplore` and a post-route `phys_opt_design -directive AggressiveExplore`.

Design choices in the pipelined core that the code comments tie to timing:

- **F2 stage:** the imem BRAM output is registered before decode.
- **Registered redirect:** branch compare, uniform checks and target end in registers (`flush`, `m_next`, `m_halt`) instead of reaching IF and ID's enables; the cost is the 4-cycle flush.
- **BTB target check in ID** (`e_pok`, against `d_imm == target - pc`), so EX has no target compare and `take` reaches `flush` through one LUT.
- **JALR uniform check in MEM** from registers instead of in EX after the adders.
- **Registered forwarding selects** (`fm*`, `fw*`) computed a cycle early.
- **MEM completion from registers only** (`m_bidle`, `m_bfast`, `win_fin`), since `m_done` is the clock enable of EX, ID and IF.
- **Fast-path signals that skip the uniform-check cone:** the LSU start, mask write and ray-unit strobes use reduced halt conditions valid for their instruction class.
- **Registered ray-unit strobes:** `adv` feeds two flops, not the ray unit's clock enables.
- **Registered LSU request and read data:** no lane select reaches a slave's address, and the decoder's read mux ends at a flop.
- **Dedicated `ea` adder** and the shifter on `rs1` directly, off the ALU operand muxes.
- **QRCP in seven stages and MUL in two**, with DSP48E1 output registers.
- **Register files and BTB in distributed RAM.**

Outside the core, `rtl/top.sv` sets the framebuffer read latency to 3 cycles on pipelined tops (`FB_RD_LAT`) and the chunk engine buffers its DDR3 reads (`RD_BUF = PIPELINED`); see [Memory-and-Display](Memory-and-Display) and [DDR3-Chunk-Store](DDR3-Chunk-Store).

Measured result reported in `README.md` for `top_s2p100` (build `build_20261108_115553_1f9ddd`): core clock WNS +0.100 ns at 10 ns, hold +0.030 ns, every clock met; 27,340 LUT, 14,971 FF, 111.5 BRAM36, 48 DSP. See [Performance](Performance) for frame rates.
