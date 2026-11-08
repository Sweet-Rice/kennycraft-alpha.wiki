# DDR3 Chunk Store

The Arty A7-100T's 256 MB DDR3L holds the whole world: 256 × 256 chunks of 16 × 32 × 16 blocks at 4 bits per block, 4 KB per chunk (D14). Nothing renders from DDR3. A hardware chunk engine copies whole chunks between DDR3 and the 4 × 4-chunk BRAM window (`world_mem`, see [Memory and Display](Memory-and-Display)), and the game's chunk manager (`game/src/chunks.c`) decides which chunks are in the window. VTRACE and the core only ever see the window.

```mermaid
flowchart LR
  CPU["core (lane 0)<br/>MMIO 0x2C..0x3C"] --> ENG["chunk_engine<br/>core clock"]
  ENG <-->|"cmd / wdata / rdata<br/>XPM async FIFOs"| BR["ddr_bridge"]
  BR <-->|"native UI, ui_clk 83.33 MHz"| MIG["mig_ddr3"]
  MIG <--> DDR[("DDR3L 256 MB")]
  ENG -->|"physical addr, port A"| WM["world_mem (2 copies)"]
  CPU -->|"window-relative"| RM["world_remap"] --> WM
  VT["VTRACE lanes"] --> RM
```

| Module | File | Clock |
| --- | --- | --- |
| `mig_ddr3` | generated from `rtl/ddr/mig/mig_ddr3.prj` by `rtl/ddr/mig/mig_ddr3.tcl` | ui_clk |
| `ddr_clk` | `rtl/ddr/ddr_clk.sv` | 100 MHz in |
| `ddr_bridge` (instance `u_bridge`) | `rtl/ddr/ddr_bridge.sv`, constraints `rtl/ddr/ddr_bridge.xdc` | core clock and ui_clk |
| `chunk_engine` (instance `u_eng`) | `rtl/ddr/chunk_engine.sv` | core clock |
| `world_remap` | `rtl/ddr/world_remap.sv` | core clock |
| `ddr_model` (simulation only) | `rtl/ddr/ddr_model.sv` | ui_clk |

All of it is instantiated in `rtl/top.sv` and is present in every board target (`top`, `top_s0`, `top_s2`, `top_s2p`, `top_s2p100`): `fpga/sources.tcl` reads the four RTL files, sources `mig_ddr3.tcl` and reads `ddr_bridge.xdc` for all of them. Within this subsystem the only per-target differences are the engine's `RD_BUF` parameter (below) and the core clock frequency.

## MIG configuration

`rtl/ddr/mig/mig_ddr3.prj` is Digilent's published Arty MIG project (`digilent_arty_mig.prj`, kept verbatim) with only `ModuleName` (`mig_ddr3`) and `TargetFPGA` (`xc7a35ti-csg324/-1L` → `xc7a100t-csg324/-1`) changed; it is never hand-tuned (D14). A third file, `digilent_vivado_boards_arty_a7_100_E0_mig.prj` (AXI port, 100 MHz single-ended sys clock), is kept for reference only and is not used. `fpga/build.tcl`'s flow regenerates the IP from the `.prj` on every build (`mig_ddr3.tcl`: `create_ip mig_7series`, `CONFIG.XML_INPUT_FILE`, no synthesis checkpoint).

| Setting | Value |
| --- | --- |
| Memory part | `MT41K128M16XX-15E` (DDR3L, 1.35 V), one component |
| Data width | 16 bits (`ddr3_dq[15:0]`, 2 DQS pairs, data mask on) |
| Geometry | 14 row, 10 column, 3 bank address bits; address map `BANK_ROW_COLUMN` |
| tCK | 3000 ps (333 MHz memory clock, 667 MT/s) |
| PHY ratio | 4:1, so `ui_clk` = 83.33 MHz |
| Burst | BL8 fixed, sequential; CAS latency 5, CAS write latency 5 |
| User interface | Native (`app_*`), 128-bit data, `app_addr` 28 bits counting 16-bit words |
| `sys_clk_i` | 166.666 MHz, "No Buffer" (from `ddr_clk`) |
| `clk_ref_i` | 200 MHz, "No Buffer" (IDELAYCTRL reference, from `ddr_clk`) |
| `sys_rst` | active low; `rtl/top.sv` drives it with `ddr_locked & ck_rst` |
| ECC | disabled |
| I/O | SSTL135 / DIFF_SSTL135, internal Vref, 50 Ω DCI; pins come from the IP's own XDC |
| Other | low-power option on, XADC enabled, debug off |

The IP's XDC places and standardizes the `ddr3_*` pins, so `rtl/top.sv` only declares ports with those names. `app_sr_req`, `app_ref_req` and `app_zq_req` are tied to 0 (the controller manages refresh and ZQ itself).

## Clocks (`ddr_clk`)

`rtl/ddr/ddr_clk.sv` is a second MMCM (`MMCME2_BASE`) beside the core-clock MMCM `clk_gen`. Both take the 100 MHz board clock after the same BUFG in `rtl/top.sv` (two MMCMs in different clock regions cannot both use the IBUF's dedicated routing).

| Output | Derivation | Use |
| --- | --- | --- |
| VCO | 100 MHz × 10 = 1000 MHz | |
| `clk_sys` | VCO / 6 = 166.67 MHz | MIG `sys_clk_i` |
| `clk_ref` | VCO / 5 = 200 MHz | MIG `clk_ref_i` |
| `ui_clk` | MIG internal MMCM, 333 MHz / 4 = 83.33 MHz | bridge's DDR side |

The core clock is `CORE_MHZ` (50 MHz on `top`, `top_s0`, `top_s2`, `top_s2p`; 100 MHz on the board build `top_s2p100`). The chunk engine runs on it, and `ddr_bridge` crosses between it and `ui_clk`.

## `ddr_bridge`

`rtl/ddr/ddr_bridge.sv` converts chunk commands into MIG commands and crosses the clock domains with three XPM async FIFOs (all first-word-fall-through, 2 CDC sync stages):

| FIFO | Direction | Width | Depth | Memory | Reset |
| --- | --- | --- | --- | --- | --- |
| `u_cmd_fifo` | core → ui | 17 bits `{store, chunk[15:0]}` | 16 | distributed | `rst \| ~calib` |
| `u_wdata_fifo` | core → ui | 128 bits (one STORE beat) | 512 | block RAM | `rst \| ~calib` |
| `u_rdata_fifo` | ui → core | 128 bits (one LOAD beat) | 512 | block RAM | `ui_rst` |

**Calibration gating.** `init_calib_complete` crosses into the core domain through an `xpm_cdc_single` (3 flops) and becomes `calib`. The two core-side FIFOs are held in reset until `calib` is 1, so XPM only resets them while `ui_clk` is running; `cmd_ready` and `wr_ready` are 0 during that time. On the ui side, a command is popped only while `init_calib_complete` is 1.

**ui-side FSM.** One chunk command becomes 256 MIG commands, one per 128-bit beat (one BL8 burst on the 16-bit bus):

- `app_addr = {1'b0, chunk[15:0], beat[7:0], 3'b000}`, so beat *b* of chunk *c* is at DDR3 byte `c × 4096 + b × 16`.
- LOAD (`U_READ`): issues 256 read commands back to back; `app_rd_data` goes straight into the rdata FIFO.
- STORE (`U_WRITE`): issues a write command only together with or after its data (`app_wdf_wren`, `app_wdf_end` every beat, mask 0). UG586 allows data to trail the command by at most two cycles, which a stalled `app_wdf_rdy` could exceed, so the command never goes first. Command and data acceptance are tracked separately (`w_cmd_done`, `w_dat_done`) and the beat retires when both are taken.

The rdata FIFO has no back-pressure to the MIG. That is safe because the engine runs one command at a time to completion, so the FIFO never holds more than 256 beats of its 512 (`rf_full` is unused for this reason). Both data FIFOs hold a full chunk.

**Constraints** (`rtl/ddr/ddr_bridge.xdc`, read by every `sources.tcl` that builds the bridge). The core clock and the MIG's `ui_clk` both derive from the 100 MHz input, so Vivado would time their crossings as synchronous. The file:

- declares the core clock (found through `u_cmd_fifo`'s write-pointer gray flops) and the MIG MMCM's clock (`u_ddr3_infrastructure/gen_mmcm.mmcm_i/CLKFBOUT`) as asynchronous clock groups;
- restates the gray-pointer `set_bus_skew` limits XPM would normally add, because `fpga/build.tcl`'s non-project flow does not load the XPM macros' own constraints. XPM uses the faster clock's period: 12 ns (ui_clk) on the 50 MHz builds, 10 ns (core) on `top_s2p100`. The file uses 10 ns for every build, which on the 50 MHz builds is only tighter.

## `chunk_engine`

`rtl/ddr/chunk_engine.sv` owns MMIO offsets 0x2C..0x3C (`rtl/soc/mmio.sv` forwards that range on the `ddr_reg_*` port; MMIO base is `0x5000_0000`, `game/src/kc_hal.h`). Register reads are combinational with no side effects; a write takes effect on the edge where `reg_en & reg_we & !reg_stall`.

| Offset | Name | Access | Fields |
| --- | --- | --- | --- |
| 0x2C | `DDR_STATUS` | R | bit 0 calibrated (`calib`), bit 1 busy (command running or queued), bit 2 queue full |
| 0x30 | `CHUNK_CMD` | W | bit 31 op (0 LOAD, 1 STORE), 15:8 `cz`, 7:0 `cx`; reads return 0 |
| 0x34 | `CHUNK_DONE` | R | count of finished commands, wraps at 2^32 |
| 0x38 | `SLOT_VALID` | R/W | bit *s* = slot *s* (*s* = sz × 4 + sx) holds a valid chunk; 16 bits |
| 0x3C | `WIN_ORIGIN` | R/W | bits 5:0 x, 13:8 z: window corner in blocks, mod 64 |

`CHUNK_CMD` bits 30:16 are ignored. A command never names a slot: chunk (cx, cz) always goes to slot (cx mod 4, cz mod 4).

**Queue.** `CHUNK_CMD` writes go into a FIFO of `QDEPTH = 8` entries of `{op, cz, cx}`. A write while the queue is full raises `reg_stall`, which holds the core's MMIO access (`mmio.sv`: `ready = req && !(is_ddr && ddr_reg_stall)`) until there is room. Commands are popped only while `calib` is 1, so commands written before calibration wait in the queue.

**Command flow.** One command runs at a time, in order (`S_IDLE → S_ISSUE → S_LOAD | S_STORE → S_DONE`):

- **LOAD**: after the bridge accepts the command, each 128-bit beat from the rdata FIFO is written out as 32 nibbles, one block per cycle, into every world copy at once (`eng_we`). `CHUNK_DONE` increments once all 8,192 blocks are in the window.
- **STORE**: reads the slot from copy 0 only (`eng_re`, data on `a_rdata` one cycle later), packs 32 nibbles into a 128-bit beat and pushes it to the wdata FIFO. `CHUNK_DONE` increments once the whole slot has been read out, so the slot may be reused immediately; the last beats reach DDR3 through the bridge right after, ahead of any later command's DDR3 access (the bridge FIFOs and FSM are in order).

**Address mapping.** The block index inside a chunk is `i = {beat, nib} = {y[4:0], z[3:0], x[3:0]}`. The engine writes it to the physical window address

```
eng_addr = {y[4:0], cz[1:0], z[3:0], cx[1:0], x[3:0]}   // = {y, z6, x6}
```

It bypasses `world_remap`: no window origin, no slot-valid check.

**Port sharing.** `world_mem` port A is shared: VTRACE while `vt_busy`, else a core world access, else the engine. The engine drives `eng_we` / `eng_re` only in cycles where `grant = ~vtrace_busy & ~core_world_req`, so it pauses while VTRACE runs and yields to every core access, and never loses the port mid-access (`rtl/mem/world_mem.sv`). LOAD and STORE simply hold their nibble counter until the next granted cycle.

**`RD_BUF`.** `rtl/top.sv` sets `RD_BUF = PIPELINED`, so it is 1 on `top_s2p` and the board build `top_s2p100`, and 0 on the multi-cycle-core builds. With `RD_BUF = 0` the rdata FIFO's read enable is `eng_we & (nib == 31)`, which depends on `grant` and therefore on the core's world-request decode. With `RD_BUF = 1` LOAD beats go through a two-entry beat buffer: a beat is popped into a free entry the cycle the FIFO shows it, and nibbles are written from the oldest full entry, so the FIFO read enable comes from registers. Write order and data are unchanged; each LOAD writes its first block one cycle later.

## `world_remap`

`rtl/ddr/world_remap.sv` sits between the requesters (the core and each of the 8 VTRACE lanes) and `world_mem`. Addresses are `{y[4:0], z[5:0], x[5:0]}`, 17 bits.

- Requesters use window-relative x, z (0..63). Physical x = (x + `WIN_ORIGIN.x`) mod 64, same for z; y is unchanged.
- The slot of a physical address is `{z[5:4], x[5:4]}` (s = sz × 4 + sx).
- Reads in a slot whose `SLOT_VALID` bit is 0 return 0 (air). Because `world_mem` reads have one cycle of latency, the slot-valid bit is registered with the address and applied to the data the next cycle: for the core when `core_en` is high, for each VTRACE lane every cycle.
- Writes always go through, even into an invalid slot, so software can generate or tag a chunk while the hardware still reads it as air.

With `WIN_ORIGIN` moved and slot (cx & 3, cz & 3) holding chunk (cx, cz), the 64 × 64 window acts as a ring buffer: moving the window reloads only the slots on the new edge and nothing shifts. The core reaches the window at `0x2000_0000` (`KC_WORLD`, index `y << 12 | z << 6 | x`); DDR3 itself is not in the CPU memory map (`rtl/soc/decoder.sv`).

## DDR3 chunk format

Only the chunk engine reads or writes DDR3, so this layout is internal to it (`rtl/ddr/chunk_engine.sv`):

| Item | Value |
| --- | --- |
| Chunk id | c = cz × 256 + cx (cx, cz in 0..255) |
| Location | DDR3 bytes `c × 4096` .. `c × 4096 + 4095` |
| Block order | i = (y × 16 + z) × 16 + x (y-major, then z, then x), the same order as the window address |
| Block encoding | nibble at byte i / 2, low nibble for even i |
| Beat | 128-bit beat b (b = 0..255) holds blocks 32b .. 32b + 31; block 32b + n in bits [4n + 3 : 4n] |

256 × 256 chunks × 4 KB = 256 MB, the whole device: every DDR3 byte belongs to some chunk. MIG calibration writes its training pattern over DDR3 bytes 0..63, i.e. the first 128 nibbles of chunk (0, 0) (y = 0, z = 0..7); `game/host/hal_host.c` emulates this on every reset and `game/src/chunks.c` keeps its boot counter out of that chunk for this reason.

## Software policy (`game/src/chunks.c`)

The chunk manager runs on lane 0 only, inside `world_update`, before the render kernel. Game code never touches the registers; it calls `world_update`, `world_get`, `world_set` (absolute block coordinates). The low-level calls are one MMIO access each:

| Call | Does |
| --- | --- |
| `chunk_load(cx, cz)` / `chunk_store(cx, cz)` | write `CHUNK_CMD`; return a ticket (= commands issued so far) |
| `chunk_done(t)` | `(int32_t)(CHUNK_DONE - t) >= 0`, wrap-safe |
| `chunk_wait(t)` | spin on `chunk_done` |
| `slot_valid(cx, cz, on)` | read-modify-write of `SLOT_VALID` |
| `window_origin(x, z)` | write `WIN_ORIGIN` with `x & 63`, `z & 63` |

### Window and margins

The wanted window is 4 × 4 chunks starting at chunk `clamp((p − 24) >> 4, 0, 252)` on each axis, which equals round((p − 32) / 16): the player stays 24 to 40 blocks from every window edge, except where the window is clamped at the world border.

Each slot has a state (`S_EMPTY`, `S_NEED`, `S_LOAD`, `S_GEN`, `S_READY`), a chunk id, a ticket and a dirty bit. Per frame:

1. **New target → evict.** For each slot holding the wrong chunk: clear its `SLOT_VALID` bit (hardware now reads air), mark it `S_NEED`. If it was `S_READY` and dirty, write its tag cells (below) and `chunk_store` it.
2. **Start loads.** Every `S_NEED` slot gets a `chunk_load` (the engine is in order, so it runs after any store from that slot) and becomes `S_LOAD`. Without storage, it goes straight to `S_GEN`.
3. **Land loads.** When a load's ticket is done, check the tag. Match: restore the tag cells to bedrock, set `SLOT_VALID`, `S_READY`. No match: `S_GEN`.
4. **Generate.** An `S_GEN` slot first waits for any store still reading it, sets `SLOT_VALID` (the tree code reads back what it wrote), runs `terrain_gen_chunk` into the slot and marks it dirty, so generated chunks are stored when they leave the window.
5. **Commit.** When all 16 slots are `S_READY`, `WIN_ORIGIN` moves to the new corner.

The CPU addresses a block at `(abs − committed_corner) & 63`, which reaches the correct physical cell even for a chunk the committed window does not cover yet. That is what lets the new edge fill in before `window_origin()` moves. `world_get` returns air for any chunk that is not `S_READY` (and bedrock below y = 0); `world_set` is ignored there and otherwise marks the slot dirty.

**Generation budget.** The first call generates or loads all 16 slots. After that at most one chunk is generated per `world_update` call; loads are not limited.

### Tags instead of a bitmap

DDR3 is random at power-on, so a loaded chunk must prove it was stored. By default (`KC_GEN_BITMAP=0`) a stored chunk carries a 128-bit tag in 32 of its y = 0 cells (z = 0..1, x = 0..15). y = 0 is bedrock in every chunk and the game cannot change it, so these cells carry no information while the chunk is in the window. The tag is a hash of (world seed, chunk id, `TAG_FORMAT = 0x4B430001`, boot nonce).

- **Store:** `SLOT_VALID` cleared → tag cells written → `chunk_store`. Since the engine counts a STORE done when the slot has been read out, any later command on that slot sees the tagged data.
- **Load:** ticket done → `SLOT_VALID` on only for the 32 tag reads (reads of an invalid slot return air) → off → on a match, bedrock written back → `SLOT_VALID` on, `S_READY`.

All of this happens on lane 0 before the kernel runs, and `world_get` only sees `S_READY` slots, so nothing that draws or collides reads a tag nibble. Random DRAM matches with probability 2^-128 per load; a constant fill or another chunk's data (address mix-up) does not match because the chunk id is hashed in. Cost: a never-seen chunk takes one extra LOAD before it is generated; revisits cost nothing extra.

### Boot nonce and boot counter

Without a per-boot nonce, a reset would load chunks stored by the previous boot as if they were current. The nonce is

```
nonce = h32(CYCLES ^ 0x6B637467) ^ h32(boot_count * 0x9E3779B1)
```

sampled after the startup loads have landed (they cross into the ui_clk domain, so `CYCLES` jitters per boot), and `tag_key = h32(h32(WORLD_SEED ^ TAG_FORMAT) + nonce)`. When storage is on, it is printed at boot as `kc: chunk tag nonce 0x........`.

`CYCLES` alone can repeat exactly between boots, so the nonce also hashes a boot counter kept in DDR3:

- **Location:** chunk (1, 0) (`BOOT_ID = 1`), y = 0, z = 2, x = 0..15 (`BOOT_CELLS = 16` nibbles: 8 nibbles count, 8 nibbles check hash `h32(count ^ 0x6B63626F)`). Not chunk (0, 0), because MIG calibration overwrites DDR3 bytes 0..63.
- **Bump:** at startup, before any window chunk is requested, `boot_count_bump()` loads chunk (1, 0), reads the cells, increments the count if the check hash matches (otherwise starts from a hash of the garbage), writes the cells back and stores the chunk. Its tag cells get a key-0 tag no boot will match.
- **Later:** whenever chunk (1, 0) is stored, its tag write also writes the current count; tag clear and generation turn those cells into bedrock like the tag cells.
- **Use:** `world_boot_count()` is also reported in the CR6 `HELLO_ACK` (`game/src/cr6.c`).

### Fallback and options

| Condition / flag | Effect |
| --- | --- |
| Calibration timeout | On the first `world_update`, wait for `DDR_STATUS` bit 0 up to `CAL_TIMEOUT_CYCLES = 2 × CORE_HZ` `CYCLES` ticks (2 s). If it never sets, storage is off. |
| No storage (`KC_NO_DDR=1` build, or timeout) | `chunk_load` / `chunk_store` are no-ops that return an already-done ticket, every chunk is generated, no tags are written, edits are lost when a chunk leaves the window. UART prints `kc: no ddr3, generating every chunk` instead of `kc: ddr3 chunk store ready`. |
| `KC_TAG_PERSIST=1` | Nonce fixed at 0 and no boot counter: stored chunks survive a reset. |
| `KC_GEN_BITMAP=1` | Replaces tags with an 8 KB "generated" bitmap in dmem: a chunk is loaded only if its bit is set, otherwise generated; loads become valid as soon as they land. |
| `KC_FIXED_DT=1` | Calibration wait has no timeout; a load issued in a frame is waited for in that frame, so slot states, generation order and the window commit depend only on the frame number. Replay builds pair it with `KC_TAG_PERSIST=1` (no `CYCLES` in the nonce). |

The laptop build (`game/host/hal_host.c`) emulates the window, engine and calibration overwrite; `KC_DDR_FILL=random|zero|bedrock|ones` sets the power-on DDR3 contents and `KC_NO_STORAGE` makes `DDR_STATUS` never calibrate.

## Throughput

The figures below are **derived** from the RTL, not measured, unless stated.

| Quantity | Derivation | Value |
| --- | --- | --- |
| Chunk size | 16 × 32 × 16 blocks × 4 bits | 4,096 B = 256 beats of 16 B |
| MIG UI peak | 16 B per `ui_clk` at 83.33 MHz | ≈ 1.33 GB/s; one chunk ≈ 3.1 µs |
| Engine LOAD rate | 1 block (4 bits) per granted core cycle | 25 MB/s at 50 MHz, 50 MB/s at 100 MHz |
| One LOAD, no port contention | ≥ 8,192 core cycles | ≈ 164 µs at 50 MHz, ≈ 82 µs at 100 MHz |
| One STORE, no contention | 32 read cycles + capture + FIFO push ≈ 34 cycles per beat × 256 | ≈ 8,700 cycles: ≈ 174 µs at 50 MHz, ≈ 87 µs at 100 MHz |
| New window edge (4 LOADs) | 4 × one LOAD | ≈ 0.66 ms at 50 MHz, ≈ 0.33 ms at 100 MHz |
| Whole window (16 LOADs) | 16 × one LOAD | ≈ 2.6 ms at 50 MHz, ≈ 1.3 ms at 100 MHz |

The engine, not DDR3, is the bottleneck: it writes one 4-bit block per cycle through a single BRAM port, about 53× (50 MHz) or 27× (100 MHz) below the MIG UI peak. Every cycle VTRACE is busy or the core touches the world adds a cycle to a LOAD or STORE.

Measurements: `tb/ddr/t_chunk_roundtrip.sv` prints the cycles of one LOAD and one STORE against `ddr_model`, and the standalone board test reports the longest LOAD on the UART (`load=` field). The top-level README reports the board printing `kc: ddr3 chunk store ready` at boot (`README.md`, 100 MHz section).

## Verification

`tb/ddr/tb.mk` (run through `make check`) builds the engine, bridge and remap with `rtl/ddr/ddr_model.sv` in place of the MIG and `tb/ddr/xpm_sim.sv` in place of the XPM macros (Verilator cannot parse Vivado's XPM sources). `ddr_model` is a sparse 256 MB array with the same `app_*` ports, a fixed read latency (default 20 cycles), calibration after 64 cycles, and optional random `app_rdy` / `app_wdf_rdy` stalls.

| Test | Checks |
| --- | --- |
| `t_chunk_roundtrip` | LOADs at corners and middle of DDR3 into both world copies; STORE reads copy 0 only; VTRACE busy pauses the engine; 12 back-to-back commands with the engine paused: once one command is in the engine and 8 are queued, `DDR_STATUS` shows full and busy and further `CHUNK_CMD` writes stall; `CHUNK_DONE` counts every command and data stays correct under random VTRACE/core interference |
| `t_slot_valid` | `SLOT_VALID` / `WIN_ORIGIN` read back; reads through `world_remap` return data only in valid slots for the core and all 8 VTRACE lanes; writes into invalid slots land |
| `t_ring` | a chunk-manager model moves the window around DDR3; every window read equals the absolute world including edits, so edits survive leaving and returning |
| `t_ddr_test` | `fpga/ddr_test/ddr_test_top.sv` end to end with `ddr_model` |
| `-rdbuf` variants | the three engine tests again with `RD_BUF = 1` (`+define+KC_RD_BUF`) |
| `lint-ddr` | `verilator -Wall` over every `rtl/ddr` module and the test top |

On the board, `KC_TARGET=ddr_test` (`fpga/ddr_test/`) is a standalone DDR3 test: a 50 MHz tester drives the real engine, bridge and MIG with one world copy. Each pass stores 64 chunks spread over all 256 MB with pattern data, then reloads and compares them, reporting `DDR3 cal=… pass=… err=… load=… fk=… fi=…` over UART at 1 Mbaud; LEDs show calibrated, heartbeat, pass and fail. See [Build and Verification](Build-and-Verification).

Related pages: [Architecture](Architecture), [Memory and Display](Memory-and-Display), [Game](Game), [Performance](Performance), [Decisions](Decisions).
