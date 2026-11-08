# KennyCraft

A voxel game that runs on one Digilent Arty A7-100T FPGA. The chip is a RISC-V (RV32I + Zmmul) core grown into an 8-lane SIMD processor with a hardware ray unit, a per-lane reciprocal unit, triple-buffered VGA, a DDR3 world store and a UART link to a laptop. The game is plain C that builds both for the chip and for a laptop. On the laptop side, a companion host runs a KennyCoin ledger (Capital One Nessie dollars, Solana devnet token) and NVIDIA Nemotron agents that drive the villagers.

This wiki describes the code on `main` as it is. Where a page gives a number, it says where the number comes from.

## Pages

| Page | What it covers |
| --- | --- |
| [Architecture](Architecture) | Board I/O, top-level blocks, clocks and resets, memory map, MMIO registers, boot, build targets |
| [Core](Core) | Multi-cycle and pipelined cores, SIMD lanes, LSU, branch target buffer, multiplier and QRCP pipelines, cycle costs |
| [ISA](ISA) | RV32I + Zmmul subset, custom instructions and encodings, masking semantics, divergence stack, errors |
| [Ray-Unit](Ray-Unit) | VTRACE voxel traversal unit, world memory ports, how the render kernel drives it |
| [Memory-and-Display](Memory-and-Display) | World memory, framebuffers, palette, VGA timing, triple buffering, pixel format |
| [DDR3-Chunk-Store](DDR3-Chunk-Store) | MIG, DDR bridge, chunk engine, window remap, chunk streaming policy |
| [Game](Game) | Game software: builds and options, frame loop, renderer, entities, terrain, memory budget |
| [Host-and-Agents](Host-and-Agents) | kc-host, CR6 UART protocol, ledger and banking, Nemotron agents, dashboard, window apps |
| [Build-and-Verification](Build-and-Verification) | Toolchain, make targets, `make check`, golden shots, FPGA build, patching and programming |
| [Performance](Performance) | Frame cycles and fps per configuration, resources and timing, how to reproduce |
| [Decisions](Decisions) | Decision (D) and change-request (CR) numbers cited in code, and where old wiki references now point |

## Configurations

| Target | Core | Lanes | Ray unit | QRCP | Framebuffers | Core clock |
| --- | --- | --- | --- | --- | --- | --- |
| `top_s0` | multi-cycle | 1 | no | no | 2 | 50 MHz |
| `top` (Stage 1) | multi-cycle | 8 | no | no | 2 | 50 MHz |
| `top_s2` | multi-cycle | 8 | yes | yes | 3 | 50 MHz |
| `top_s2p` | pipelined | 8 | yes | yes | 3 | 50 MHz |
| **`top_s2p100`** (board build) | pipelined | 8 | yes | yes | 3 | 100 MHz |

Source: `fpga/sources.tcl` and `fpga/top_*/sources.tcl`. Details on [Architecture](Architecture).

## Repository layout

| Path | What |
| --- | --- |
| `rtl/` | SystemVerilog: `core/` (multi-cycle core and shared leaf modules), `core_pipe/` (pipelined core), `soc/`, `mem/`, `display/`, `ddr/`, `vtrace/`, `top.sv` |
| `tb/` | Testbenches; each `tb/<area>/tb.mk` adds its targets to `make check` |
| `sw/` | Bench software: `crt0.S`, `kc.ld`, `gpu.h`, arena allocator, self-checking tests |
| `game/` | The game, for the laptop and the chip |
| `host/` | Laptop companion: kc-host, CR6 bridge, ledger, Nessie client, orchestrator, dashboard |
| `kc_agents/` | Nemotron and rule-based agents for mobs, villagers and the builder |
| `fpga/` | Vivado flow, constraints, per-target sources, bitstream patching and programming |
| `scripts/` | Bench, golden-shot, trace and board scripts, window apps |
