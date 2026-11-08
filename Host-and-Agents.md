# Host and Agents

The laptop side of KennyCraft. One asyncio process, **kc-host** (`host/kchost.py`), links to the game over the CR6 UART protocol. It also runs a KennyCoin (KCN) ledger that settles on Solana devnet and a dollar account on Capital One's Nessie sandbox, and it hosts the villager agents from `kc_agents/`. A browser dashboard (`host/companion.html`) and two pygame window apps (`scripts/kc.py`, `scripts/kc_live.py`) are the player's front ends.

The chip has no network access and keeps no money. It only draws the HUD that the host sends (balance, quote, contract bars). It checks every world edit itself, so a faulty host can't corrupt the world (`game/src/cr6.c`).

```mermaid
flowchart LR
  subgraph laptop[kc-host, host/kchost.py]
    B[cr6.Bridge] --- O[Orchestrator]
    O --- L[(Ledger bank.db)]
    L --> S[Settler] --> SOL[Solana devnet]
    O --- N[Nessie] --> NES[Nessie API]
    O --- A[kc_agents: builder, banker, trader, mobs]
    A --> LLM[Nemotron APIs]
  end
  B <-->|CR6 frames + key bytes| CHIP[Board UART / kc_host link / FakeChip]
  PAGE[companion.html] <-->|HTTP + SSE :8000| O
  KC[scripts/kc.py --kchost] -->|/api/input| B
```

## kc-host

Run from the repo root: `python host/kchost.py`. It serves on `http://127.0.0.1:8000` (uvicorn). Dependencies are listed in `host/requirements.txt`: fastapi, httpx, openai, pyserial, solders, uvicorn.

### Chip modes (`KC_CHIP`)

| `KC_CHIP` | What the bridge talks to | Input path |
|---|---|---|
| unset (default) | `cr6.FakeChip` in `host/cr6.py`: a byte-level stand-in with a world dict, HUD state and the chip-side checks | Page buttons stand in for E (talk to builder/banker/trader) and Y/N |
| `host` | The laptop build of the game, `game/build/kc_host link out/link`, started through `wsl -e bash -lc` in `KC_GAME_DIR` (default `game/`). Its stdin is the UART RX and its stdout the UART TX | Keys from the page (`/api/key`) or from `scripts/kc.py --kchost` (`/api/input`) |
| `serial` | The Arty board's USB UART at 1,000,000 baud, port `KC_PORT` (default `COM3`), read on its own thread | Keys from the page only. kc-host owns the port, so `scripts/kc.py` can't open it |

The `host` mode builds a WSL path from the Windows drive letter, so it runs kc-host on Windows with the game built inside WSL (`make -C game`). It sets `KC_RAW=out/window/frame.rgb` on `kc_host` and passes `KC_LINK_FPS` and `KC_REC` through when they are set. In `game/host/main_host.c`, `link` writes `<dir>/live.png` every 4th frame. `KC_LINK_FPS=n` runs the game clock at n real frames per second (default: a 20 fps loop with 1/30 s of game time per frame). `KC_REC=<dir>` saves every frame there as a numbered PNG.

### Startup (`Host.start`)

1. Opens the ledger (`bank.db`). Seeds the trader's material stock (`STOCK` in `host/orchestrator.py`) if the trader has none.
2. With `KC_DEMO=1`, tops the player up to `DEMO_START` = 300 KCN with a `grant` from the treasury.
3. Calls `Settler.reconcile()`: on an empty ledger, records the on-chain balances as settled `mint` entries. It logs any wallet where the chain and the settled ledger disagree.
4. Opens the bridge for the selected `KC_CHIP` mode and builds the `Orchestrator`.
5. If `NANO_BASE_URL` is set, villagers use `kc_agents.llm.nano_json()`; otherwise they use rules only.
6. Starts four background tasks: the settler, the CR6 event loop, a Nessie balance poll (every 5 s), and the villager brains. In `host` mode it also starts a reader for the game process's stdout.
7. Sends `HELLO`, retransmitting it every 1 s until the chip answers. On every `HELLO_ACK`, `Orchestrator.resync()` respawns the villagers and resends the balance, the open contract bars and any pending quote. kc-host sends `HELLO` only at startup.

### Environment and keys

All values are read from the environment, or else from `.env` at the repo root (`env()` in `host/nessie.py`, last line wins). At import, kc-host copies `NVIDIA_API_KEY`, `NEMOTRON_API_KEY`, `NEMOTRON_BASE_URL`, `NEMOTRON_MODEL`, `NANO_BASE_URL`, `NANO_MODEL` and `NANO_API_KEY` from `.env` into `os.environ`, because `kc_agents/llm.py` only reads `os.environ`. `NEMOTRON_THINKING` is not copied, so it only works from the real environment. `env()` opens `.env` whenever a variable is missing from the environment, so the file must exist.

| Variable / file | Used by | Needed for |
|---|---|---|
| `kcn.json`, `keys/<wallet>.json` (from `scripts/setup_kcn.sh`) | `host/bank.py` `Ledger`, `Settler` | Always: the ledger takes its wallet list from `kcn.json`, and the settler loads every wallet key at startup |
| `RPC_URL` (default: `rpc_url` in `kcn.json`), `RPC_URL_2` | `Settler` | Solana RPC. kc-host awaits `reconcile()` against it at startup |
| `NESSIE_KEY`, `NESSIE_ACCOUNT` | `host/nessie.py` | Dollar balance and exchanges. Without them the page shows "bank closed" and exchanges fail |
| `KC_CHIP`, `KC_PORT`, `KC_GAME_DIR` | `host/kchost.py` | Chip mode (table above) |
| `KC_LINK_FPS`, `KC_REC` | passed to `kc_host link` | `KC_CHIP=host` frame pacing and recording |
| `KC_DEMO=1` | `host/orchestrator.py`, `host/kchost.py` | Demo village layout. The game must be built with `make KC_DEMO=1` too |
| `NVIDIA_API_KEY` or `NEMOTRON_BASE_URL` | `orchestrator.chat()` | Model-driven builder, banker and trader. Without either, every job gets the scripted builder (see Tool models below) |
| `NEMOTRON_MODEL`, `NEMOTRON_API_KEY`, `NEMOTRON_THINKING` | `kc_agents/llm.py` | Tool-model endpoint details |
| `NANO_BASE_URL`, `NANO_MODEL`, `NANO_API_KEY` | `kc_agents/llm.py` | Villager brains on Nemotron Nano (rules without it) |

### HTTP API

| Route | Effect |
|---|---|
| `GET /` | `companion.html` |
| `GET /events` | Server-sent events: `Host.snapshot()` as JSON, polled every 0.25 s and sent only when it changed |
| `GET /live.png` | `<game>/out/link/live.png` from `KC_CHIP=host`, no-cache |
| `POST /api/key {code, down}` | One key byte to the chip (bit 7 = down). Host or serial mode only |
| `POST /api/input {hex}` | Raw input bytes (keys and mouse-look bytes), at most 256 per call. Host or serial mode only |
| `POST /api/interact {role}` | Fake chip: sends an `INTERACT` event for that villager, like pressing E |
| `POST /api/confirm {yes}` | Fake chip: Y/N through its `CONFIRM` event. Otherwise answers every pending quote directly |
| `POST /api/request {kind, text}` | Starts a contract or a banker/trader visit. Text is cut to 200 characters |
| `POST /api/cancel {id}` | Cancels an open contract |
| `POST /api/close` | Closes the talk prompt |
| `POST /api/exchange {dollars, to_game}` | Direct dollar/KCN exchange from the page, without the banker agent |

## CR6 protocol

CR6 command frames share the UART with key bytes and debug text. The chip is `game/src/cr6.c` (lane 0 game code). The laptop ends are `host/cr6.py` (kc-host's `Bridge` and `FakeChip`) and `kc_agents/cr6.py` (a credit-paced `Link`, `Cr6Chip` and `FakeUartChip` for the agent tests). The UART is 8N1 at 1 Mbaud with a 16-entry RX FIFO that drops bytes when full (`rtl/soc/uart.sv`, `RX_DEPTH(16)` in `rtl/soc/kc_soc.sv`).

### Frame

```
A5 | len | seq | op | payload | crc8
```

| Field | Meaning |
|---|---|
| `A5` | Sync byte. A byte that isn't part of a frame is a key (`cr6_byte()` returns 0 and `game_key()` handles it) |
| `len` | Bytes in seq + op + payload. The chip accepts 2..9 (payload 0..7). Replies from the chip carry up to 40 bytes of payload |
| `seq` | Command sequence number. The bridge counts 1..255. Events use seq 0 |
| `crc8` | CRC-8, poly 0x07, init 0, over len..payload |

Multi-byte fields are little-endian. Block coordinates: x, z u16, y u8. Entity positions: x, z u16 in 1/16 block, y u8 in 1/8 block.

### Pacing and acknowledgement

- The game drains the RX FIFO once per frame. It feeds each byte to `cr6_byte()`, then calls `cr6_end_drain()` (`game/src/game.c`), so commands run before `world_update` and picking.
- Once linked, after each drain the chip sends one `STATUS`: `[result of last command, frame number (u8), credit, drained byte count (u8)]`. Credit is `RX_DEPTH − RX_RESERVE` = 16 − 4 = 12 bytes. The reserve leaves room for key bytes already in flight.
- A bad length or CRC drops the rest of that drain, releases every held key (so a lost key-up can't leave W stuck), and sets the result to `CRC`. The laptop resends.
- Retransmits: a frame with the same seq as the last one, for ops `PLACE`..`MOVE`, is acknowledged again but not re-run.
- `host/cr6.py` `Bridge` keeps one command in flight (all 7-byte-payload frames fit the credit). It waits for the `STATUS` with its seq, with a 1 s timeout, and retransmits the same seq on timeout. `kc_agents/cr6.py` `Link` paces by credit instead (sent − drained ≤ credit, keys included).

### Ops implemented on the chip

| Op | Code | Payload (laptop → chip) | Reply / effect |
|---|---|---|---|
| HELLO | 0x01 | `'K' 'C' 0x01` | `HELLO_ACK` 0x82: `[CR6_VER=1, RX_DEPTH=16, 1, ENT_MAX=8, 0, boot count u16]`; sets linked |
| BYE | 0x02 | — | Unlinks |
| PLACE | 0x10 | x u16, z u16, y, type | One block, into air only |
| BREAK | 0x11 | x u16, z u16, y | One block to air |
| FILL | 0x12 | x u16, z u16, y, `(sx−1) \| (sz−1)<<4`, `(sy−1) \| type<<4` | Box up to 16×16×16 and at most 256 cells. Never overwrites a solid block, never touches bedrock. Type 0 clears |
| SPAWN | 0x20 | `id \| kind<<4`, x u16, z u16, y | Entity add. Id must equal the current entity count; kind < 4 (trader, contractor, chicken, zombie in `game/src/entity.h`) |
| MOVE | 0x21 | id (bit 7 = teleport), x u16, z u16 | Walk to the target, or teleport if bit 7 is set |
| Q_PLAYER | 0x30 | — | `R_PLAYER` 0x83: x u16, z u16 (1/16), y (1/8) |
| Q_BLOCKS | 0x31 | x u16, z u16, y, `(sx−1) \| (sy−1)<<2 \| (sz−1)<<4` | `R_BLOCKS` 0x84: up to 4×4×4 cells as nibbles, low nibble first, x fastest, then z, then y |
| Q_ENTITY | 0x33 | id | `R_ENTITY` 0x86: id, x u16, z u16, y, state (always 0) |
| SET_BALANCE | 0x40 | KCN u16 | HUD balance |
| SET_QUOTE | 0x41 | quote id, KCN u16 | HUD prompt "`<kcn>`? Y/N". Id 0 clears it |
| SET_CONTRACT | 0x42 | type (0 builder, 1 miner, 2 farmer), `state<<6 \| progress` | HUD bar. State 1 working, 2 checking, 3 paid (green full bar); progress 0..63 |

`kc_agents/cr6.py` also names `STATE` 0x22, `Q_INV` 0x32 and `R_INV` 0x85. The chip has no handler for them and answers `BAD_OP`.

### Events (chip → laptop, `EVENT` 0x8F, seq 0, payload `code, arg u16`)

| Code | When | Arg |
|---|---|---|
| 3 INTERACT | Key E, with an entity within 3 blocks horizontally and 2 vertically | Entity id |
| 4 CONFIRM | Key Y or N while a quote is shown | `quote_id \| (1 if Y) << 8` |

Codes 1 (EDIT) and 2 (HIT) are named on the laptop side, but `cr6.c` never sends them.

Pressing E next to an entity also sets the **contract zone**. Normally this is a 16³ box with corner (player x − 8, max(1, player y − 4), player z − 8). In a `KC_DEMO` build it is the demo plot plus one block around it. The laptop can't set or widen the zone.

### Result codes and chip-side validation

| # | Name | Raised when (`game/src/cr6.c`) |
|---|---|---|
| 0 | OK | |
| 1 | CRC | Bad length or CRC in the last drain |
| 2 | BAD_OP | Unknown op, wrong payload length, FILL over 256 cells, bad HELLO |
| 3 | OUT_OF_ZONE | No zone set yet, box outside the 16³ zone, or y outside 1..`BUILD_MAX_Y` (28, `game/src/blocks.h`) |
| 4 | BAD_BLOCK | Type > 9 (bedrock and above), or PLACE with type 0 |
| 5 | PROTECTED | Solid block into the player's box, PLACE onto a non-air cell, BREAK on bedrock |
| 6 | RATE | A second edit command in the same frame, or more cells than the bucket holds. The bucket holds up to 512 cells and refills 16 per drain |
| 7 | BUSY | A corner of the box is in a chunk that isn't loaded |
| 8 | NOT_LINKED | Any command before HELLO |
| 9 | BAD_ENTITY | SPAWN/MOVE target more than 32 blocks from the player (per axis), bad id or kind, Q_ENTITY of a missing id |

The orchestrator retries `RATE` and `BUSY` up to 100 times at 50 ms intervals (`Orchestrator.edit`). `host/cr6.py` `FakeChip` applies the same zone, block, player-box, air-only and one-edit-per-frame rules. It has no cell bucket, no 256-cell `FILL` limit and no `BUSY`, and its zone is fixed around the player's start position instead of being set by E.

### HUD (`cr6_draw_hud`)

Drawn only while linked: the KCN balance in gold, the pending quote, and one bar per active contract type (builder, miner, farmer).

## Orchestrator (`host/orchestrator.py`)

### Villagers

After linking, `spawn_villagers()` sends `SPAWN` for each villager and records its role per entity id:

| Layout | Entities |
|---|---|
| Default | banker (kind 0) at (−1, +3) blocks from the player, builder (kind 1) at (−1, −3), trader (kind 0) at (−4, 0) |
| `KC_DEMO=1` | Fixed spots in the village around (2048, 2048) at ground height 14: banker, builder and trader behind their stalls (leash 1 block) and three chickens in the pen (leash 1.5). Every build goes on the 14×14 plot |

An `INTERACT` event on a banker, builder or trader opens the talk prompt for that role and marks the zone on the laptop side to match the chip. The player then types a request on the page or in `kc.py --kchost`.

### Jobs

| Kind | Class | Limits |
|---|---|---|
| `builder` (also `miner`, `farmer`, the contract types indexing the HUD bars) | `Job` + `kc_agents.builder.Contract` | One open contract per type. Price cap 200 KCN, or 400 with `KC_DEMO` |
| `banker` | `BankerJob` (`VisitJob`) + `kc_agents.banker.Visit` | One active visit |
| `trader` | `TraderJob` (`VisitJob`) + `kc_agents.trader.Visit` | One active visit |

Only the builder has a villager. A miner or farmer contract would run the same builder agent and be paid to that wallet.

The agent runs in a worker thread. Each tool call comes back to the event loop through `Job.sync()`. Chip calls become CR6 commands, and the result waits at most `stall_s` = 20 s. Money calls become ledger posts.

### Contract flow

States, from `kc_agents/builder.py`: `SURVEY → PLANNED → FUNDED → BUILT → VERIFIED → PAID`, plus `DECLINED`, `CANCELLED`, `REFUNDED`.

1. **Survey.** The site is 2 blocks east of where the player pressed E: an area of `SITE` = 6×6 (12×12 inside the plot border with `KC_DEMO`). `Job.scan()` reads 17 layers from one below the zone floor with 4×4×4 `Q_BLOCKS` calls.
2. **Plan and quote.** The agent plans and prices the build. `Orchestrator.ask()` shows the quote with `SET_QUOTE` (id = contract id & 0xFF) and waits up to `quote_s` = 30 s for Y/N. On timeout it records "quote expired". Afterwards it clears the quote with `SET_QUOTE 0`.
3. **Fund.** On Y, the ledger posts `fund` player → escrow.
4. **Build.** `PLACE`, `BREAK` and single-layer `FILL` commands go to the chip. The contractor teleports onto each piece (`MOVE` with bit 7). Acknowledged edits are mirrored locally. `SET_CONTRACT` progress counts mirrored cells that match the target.
5. **Inspect and pay.** Inspection reads sampled cells back with `Q_BLOCKS`. On pass, `release` sends escrow → contractor wallet (price − fee) and `fee` sends escrow → treasury (10%, `FEE` in `kc_agents/bank.py`).
6. **Stop.** If the agent errors, stalls, is cancelled or stops while open, `Orchestrator.stop()` releases `price × placed // total` to the contractor and refunds the rest to the player (state `REFUNDED`). Before funding, the state becomes `CANCELLED`.

Contract ids continue from the highest `contract_id` in the ledger, so the `KC#<id>` memos on chain stay unique across restarts.

## Bank

### Ledger (`host/bank.py`)

SQLite `bank.db` at the repo root, WAL mode. The ledger is authoritative: `Ledger.post()` checks the source balance and inserts a `queued` entry in one `BEGIN IMMEDIATE` transaction, so the game sees the new balance at once. A balance can never go negative. Balances are sums over entries.

| Entry kind | From → to |
|---|---|
| `exchange_in` / `exchange_out` | treasury → player / player → treasury |
| `fund`, `release`, `fee`, `refund` | contract escrow flow above |
| `trade_buy` / `trade_sell` | player → treasury / treasury → player, with item moves in the same transaction |
| `grant` | treasury → player (demo top-up) |
| `mint` | Seed rows from the chain on an empty ledger (settled, never sent) |

Building materials exist only on the laptop, in an `items (owner, item, qty)` table. The chip has no inventory.

### Settlement on Solana devnet (`Settler`)

- Drains `queued` entries strictly in id order. Each entry becomes one SPL `TransferChecked` (0 decimals) plus a Memo instruction `KC#<contract> <kind> e<id>` (just `KC` when the entry has no contract), signed by the source wallet. The treasury pays every fee.
- The signed transaction and its `lastValidBlockHeight` are saved before sending. A retry rebroadcasts the same transaction until its blockhash expires, and only then rebuilds it, so a timeout can't pay twice. Confirmation waits up to 15 s.
- On failure it backs off for `min(2^(fails−1), 10)` s. After every 3 consecutive failures it switches between `RPC_URL` and `RPC_URL_2`.
- Mode, shown as the dashboard badge: `OFFLINE` after ≥ 3 consecutive failures. `ONLINE` when fewer than 3 entries are queued and either none is queued or the last success was under 20 s ago. Otherwise `DEGRADED`.
- `python host/bank.py` runs the settler alone and prints the mode every 5 s.

### KCN setup (`scripts/setup_kcn.sh`)

A one-time script that is safe to rerun (devnet by default, or `RPC_URL=` for a local validator). It creates `keys/<wallet>.json` for treasury, escrow, player, builder, miner, farmer and banker, plus `keys/mint.json`. It airdrops 2 SOL to the treasury if it holds less than 1 SOL. It creates the KCN token (0 decimals, treasury as mint authority and fee payer) and one associated token account per wallet. It mints a supply of 1,000,000 to the treasury and writes `kcn.json`. It uses a repo-local CLI config, `keys/cli.yml`.

### Dollars (`host/nessie.py`)

A Nessie v2 client against `https://v2-prod-api.nessieisreal.com`. `python host/nessie.py setup` creates a customer and a $50 checking account and appends `NESSIE_ACCOUNT` to `.env`.

`exchange()` in `host/bank.py` converts at `RATE` = 10 KCN per dollar, in whole dollars only. Nessie goes first: a withdrawal for dollars → KCN, a deposit for KCN → dollars. The ledger entry is written only after Nessie accepts. If the KCN was spent in the meantime, the opposite Nessie transaction undoes it. Nessie calls have no idempotency key. When a create times out, `move()` looks for the unique description in recent transactions before reporting failure.

## Agents (`kc_agents/`)

The model only chooses tools and arguments. The code in each agent decides what is allowed.

### Mob brains (`kc_agents/mobs.py`)

| Mobs | Brain |
|---|---|
| Chickens, zombies | Rules only: a zombie chases within 12 blocks, a chicken flees within 3, otherwise idle (30%) or wander ±4 |
| Villagers (trader/contractor kinds) within 24 blocks of the player | `nano_json()`: one JSON call per two villagers, with each villager's last 3 actions and a game context line. Actions: wander, idle, greet, follow, go_home, offer_job. Any timeout (3 s), error or bad answer falls back to the rules |

Limits that every decision passes through `validate()`: at most 8 blocks per axis per decision, villagers kept within the leash of home (16 blocks by default), unknown actions become idle, and `say` is cut to 40 characters. A villager thinks every 2 s on the model and every 4 s on rules. In kc-host the loop runs every 0.5 s, and villagers that are talking or working a contract are skipped. Decisions become CR6 `MOVE` commands. Speech goes only to the dashboard and never over the UART.

### Tool models (`kc_agents/llm.py`)

| Function | Defaults |
|---|---|
| `nemotron_chat()` (builder, banker, trader) | `NEMOTRON_BASE_URL` = `https://integrate.api.nvidia.com/v1`, `NEMOTRON_MODEL` = `nvidia/nemotron-3-ultra-550b-a55b`. Key: `NEMOTRON_API_KEY`, else `NVIDIA_API_KEY`. Temperature 0.2. Reasoning off unless `NEMOTRON_THINKING=1` |
| `nano_json()` (villagers) | `NANO_BASE_URL` = `http://127.0.0.1:8080/v1`, `NANO_MODEL` = `nemotron-nano`, `NANO_API_KEY` = `none`. JSON mode, 200 tokens, temperature 0.7, 3 s timeout, reasoning off |

With both `NEMOTRON_BASE_URL` and `NVIDIA_API_KEY` set, a connection error, timeout or 5xx on the own server falls back to hosted Ultra for 120 s. `scripts/brev_serve.sh` serves `nvidia/NVIDIA-Nemotron-3-Super-120B-A12B-FP8` with vLLM on one H200 as such an own server.

`orchestrator.chat()` uses `nemotron_chat()` when `NVIDIA_API_KEY` or `NEMOTRON_BASE_URL` is set. Otherwise it uses `kc_agents.demo.scripted_builder()`, which replays a fixed hut contract (survey, plan, quote 60 KCN, build, inspect, pay) without any network. It is handed to every job, so without a key banker and trader visits just get "no tool" errors and finish without a deal. Exchanges still work through the page's buttons.

### Tool agents: builder, banker, trader

All three use the loop in `builder.run()`. It allows at most 20 steps for the builder and 10 for visits. When the builder's model replies with text instead of a tool call, the loop nudges it up to twice toward the next tool; visits get no nudges. The builder's site survey is included with the first request.

**Builder** (`kc_agents/builder.py`, `kc_agents/blueprints.py`)

- Tools: `look_at_site`, `use_blueprint` (cottage, tower, stall, longhouse, fitted to the zone, with per-part materials for floor, walls, roof and trim), `submit_plan` (box ops fill, hollow, walls, clear, block), `quote`, `build`, `inspect`, `request_payment`, `cancel`.
- A plan is rejected if it is outside y 1..28, changes nothing, or floats.
- Rule price: `max(5, 5 + cells + 2·breaks − discount)`, where `rule_price()` in `kc_agents/bank.py` gives `5 + cells + 2·breaks` and `Contract.submit_plan()` subtracts the discount. The discount is half a KCN per block taken from the player's own materials.
- `clamp_price()` limits the quote to 0.5×–1.5× of the rule price, the cap and the player's balance.
- No build before funding, at most 3 builds, no payment before inspect passes.
- Inspect samples up to 8 target cells. It doesn't read back the whole build.
- kc-host runs it with `autopilot=True`: once the quote is accepted, `finish()` builds, inspects and collects without further model calls. After 3 failed builds it cancels with a pro-rata refund.

**Banker** (`kc_agents/banker.py`)

- Tools: `accounts`, `exchange`, `history` (n ≤ 12, with explorer links), `dollar_history` (n ≤ 10), `chain_lookup`. `chain_lookup` reads the transaction from devnet: status, slot, fee and memo.
- Exchanges: whole dollars 1..`MAX_DOLLARS` = 20, at most `MAX_EXCHANGES` = 2 per visit, checked against available dollars or KCN. Each needs the player's Y on the chip.
- The agent never holds keys.

**Trader** (`kc_agents/trader.py`)

- Tools: `look`, `offer`.
- List prices are KCN per 10 blocks: dirt 2, grass 3, sand 4, cobble 4, stone 5, planks 6, leaves 2, log 8, brick 10.
- The player pays 0.8×–1.3× of list. The trader pays back 0.4×–0.7× of list.
- At most 200 blocks per deal and 3 deals per visit. Stock and balance are checked, and each deal needs the player's Y.

### Offline use

`python -m kc_agents.demo` runs 20 s of mob life on `world.FakeChip`, then a full builder contract on `FakeBank`. It uses rules and the scripted builder unless `NANO_BASE_URL` or `NVIDIA_API_KEY` is set.

The unit tests need no model, network, board or serial port:

```sh
python -m unittest kc_agents.test_builder kc_agents.test_mobs kc_agents.test_cr6 kc_agents.test_banker kc_agents.test_trader
```

`python host/test_bank.py` tests the ledger rules. The `devnet` and `nessie` arguments add live runs. `host/test_contract.py` covers the contract path.

## Dashboard (`host/companion.html`)

It subscribes to `/events` and re-renders on each snapshot.

| Card | Shows |
|---|---|
| Header | Settler mode badge (ONLINE/DEGRADED/OFFLINE) and the number of payments waiting to settle |
| KennyCraft (host build / Arty board) | `KC_CHIP=host`: `/live.png` refreshed every 200 ms; click it to play. Board: a key-capture box only, since the board draws on its own monitor. Keys go to `/api/key`, with no auto-repeat, and every held key is released on blur |
| Chip (simulated) | Fake chip only: HUD balance, quote, contract bars, Y/N buttons, and Builder/Banker/Trader buttons in place of E |
| World near the player | Fake chip only: a top-down view of the 16×16 zone with the player dot |
| Talk | Open after E: a text request to the villager. For the banker, also a dollar field with Dollars → KCN / KCN → Dollars buttons |
| Contracts | The last 5 jobs: text, price and rule price, state, placed/total blocks, note, and a Cancel button while open |
| Wallets | player, escrow, builder, miner, farmer and treasury balances, a chart of the player balance this session, Nessie checking, and the player's materials |
| Villagers | Each role's last line of speech, and brain stats (model / rules / fallbacks / moves) |
| Host log | The last 8 host messages |
| Ledger (Solana devnet) | The last 14 non-mint entries with kind, contract tag, wallets, amount, status and an explorer link |

## Window apps

Both send the key byte protocol from `game/src/game.h`: bit 7 = down, bits 6:0 = code. Mouse look is sent as `MOUSE_LEFT/RIGHT/UP/DOWN` (0x14–0x17) bytes. Left click sends J (break) and right click sends K (place). The first click captures the mouse, Esc releases it, and Esc again quits. Losing focus releases all held keys.

### `scripts/kc.py`

| Mode | Behaviour |
|---|---|
| default (`make keys PORT=...`) | Board UART, default `/dev/ttyUSB1`, 1 Mbaud. Runs only under `scripts/board.sh keys`, which claims the board on issue #1 and holds the hardware lock. Run directly, it re-executes itself through `board.sh`. Prints the board's text output |
| `--host` | Starts `game/build/kc_host link` itself with `KC_RAW` and `KC_LINK_FPS` (default 50). Shows its raw RGB frames in a 640×480 window |
| `--kchost [URL]` | Plays the game kc-host runs (`KC_CHIP=host`, default `http://127.0.0.1:8000`). Shows `game/out/window/frame.rgb`, sends input to `/api/input`, and follows `/events`. When a talk prompt opens, keystrokes type the request (Enter → `/api/request`, Esc → `/api/close`). Shows the last two host log lines over the frame |

Mouse sensitivity is 4 pointer pixels per look byte. `python scripts/kc.py --selftest` checks that conversion.

### `scripts/kc_live.py`

One window for the real board. It shows the HDMI output through a capture card (ffmpeg, V4L2 MJPEG, `--video /dev/video2`, `--capture 1280x720`, `--fps 60`, scaled to `--size 960x720`) and sends keyboard and mouse to the board UART (`--port /dev/ttyUSB1`, 1 Mbaud). Other controls: the mouse wheel cycles the hotbar, and `--sens` sets pixels per look step.

While open it holds the fpga-tools hardware lock (`HARDWARE_LOCK` or `<workspace>/.fpga-state/hardware.lock`; `--no-lock` skips it). It doesn't post on issue #1. It clears `HUPCL` on the port so DTR stays up after close, which keeps later opens from resetting the Arty.

See also: [Game](Game) for keys, entities and the demo village, and [Build-and-Verification](Build-and-Verification) for `kc_host` and board programming.
