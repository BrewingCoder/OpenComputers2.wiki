# Architecture

OpenComputers2 is a Kotlin/NeoForge mod for Minecraft 1.21.1 that ships a
programmable-computer platform with four block kinds and a dual-language
scripting surface. This page is the engineering-facing tour of what those
blocks are and how they talk to each other. For the script API reference see
[Core-API](Core-API); for the UI widget library see [UI-V1](UI-V1).

## The four blocks

| Block | Role | Peripheral? |
|---|---|---|
| [Computer](#computer) | Script host — runs Lua + JavaScript | no |
| [Monitor](#monitor) | Display + touch surface, multi-block | `monitor` |
| [Adapter](#adapter) | Multipart mount for up to six peripheral parts | per-part |
| WiFi | Implicit — every computer and every adapter part has a channel | — |

A Computer with no Monitor is a headless worker. A Monitor with no Computer
is a dumb display. Adapters only do anything when a Computer on their
channel calls their peripheral methods.

## Computer

A terminal-style block. Opens a GUI with the text-mode shell + power button +
reset button + channel field.

**Scripting**
- Dual host: **Lua** (Cobalt 5.2) and **JavaScript** (Rhino ES6, interpreter
  mode). Pick by file extension — `.lua` or `.js`. Both see the same
  peripheral / filesystem / network surface.
- Each script runs on its own worker thread. `sleep` and `os.pullEvent`
  park the worker; the server never blocks.
- Peripheral method calls marshal to the server thread internally. Typical
  latency 0–50ms per call (one tick).
- `sleep(ms)` is bounded to 60 seconds per call.
- Globals do **not** persist across `run` invocations — each launch is a
  fresh VM.

**Multi-script execution**
- One foreground script plus any number of background scripts per computer.
- `run <file>` starts foreground; `bg <file>` starts background.
- `jobs` / `ps` list running scripts; `fg <pid>` promotes a bg to fg;
  `kill [pid]` terminates.
- Foreground output streams live to the terminal.
- Background output goes to a per-script 200-line tail buffer — read with
  `tail [pid] [-n N]`.
- Background scripts that crash with an unhandled error surface a
  `[bg pid=N name] crashed: <msg>` banner in the foreground terminal.
  `pcall` and `try/catch` still suppress as expected.

**Power state**
- A freshly placed Computer is **OFF**. The terminal shows
  `[ powered off — press Power ]` and shell commands are rejected.
- **Power off** kills every running script and clears the recent-output
  buffer.
- **Reset** (red square) kills scripts and wipes the terminal but leaves
  power state alone — stops a runaway without a full shutdown. Greyed out
  when the computer is off.
- Power state persists across save/load.

**Per-computer filesystem**
- Default capacity: 2 MiB. Paths are relative to the script's cwd.
- Same mount as the shell. See [Core-API#fs](Core-API#fs) for the API.

## Monitor

A multi-block display. Place monitor blocks adjacent to each other and the
mod automatically merges them into the largest rectangle containing all
placed blocks — no manual bind step.

**Display surface — two layers**
- **Text grid.** Character cells with per-cell ARGB foreground, background,
  and glyph. 12 px per cell. `setBackgroundColor(0)` makes the cell
  transparent so the pixel layer below shows through.
- **HD pixel layer.** A raster bitmap behind the text grid, addressable by
  `setPixel` / `drawRect` / `drawLine` / `drawGradientV` / `fillCircle` /
  `drawRectOutline` / `clearPixels`. Full pixel resolution is
  `(cols × 12) × (rows × 12)`; e.g. an 80×27 monitor is 960×324 px.
- Pixel buffer is NBT-persisted (deflate-compressed) and survives save/load.
- Rendering is a three-pass immediate-mode pipeline: bg fills → HD pixel
  quad → glyph quads. Pass ordering drives layering; depth-writes are off.
  Works under both vanilla and Iris/Embeddium (Bliss, Complementary, etc.)
  shader packs.

**Touch**
- Right-click a monitor cell to fire a `monitor_touch` event into every
  script on the monitor's channel.
- Payload: `(col, row, px, py, player)`. Cell coords for text-grid hit
  testing, pixel coords for HD-layer hit testing, player name for filter-
  by-user patterns.
- Legacy `m.pollTouches()` returns the same events as an array — works
  alongside `os.pullEvent("monitor_touch")` for scripts that prefer
  polling.

**ANSI escapes**
`m.write` parses a CSI subset: SGR colors (standard + bright + 24-bit),
cursor move (`\27[r;cH`), clear screen (`\27[2J`), cursor up/down/left/
right. Useful for porting `bash`/`vim`-style output.

**Implicit peripheral lease (load-bearing)**
The first script to mutate a monitor (or any peripheral routed through it)
holds an implicit lease for that script's lifetime. A second script trying
to mutate gets
```
peripheral monitor is held by pid=3 (reactor.lua) -- kill it or wait
```
thrown as `LuaError` / `js error`. Lease auto-releases on script kill /
crash / exit. Read-only methods (`getSize`, `getPixelSize`, `pollTouches`)
bypass the lease — many readers, one writer.

**Channel**
Sneak + right-click any block in a monitor group opens the channel config
screen. The channel lives on the master BE only; slaves inherit via
propagation so master flips carry forward. The field includes a `▼`
dropdown of nearby computers' channels.

## Adapter

An **ID-style multipart block.** Small dark-grey core (6×6 voxels) at the
center of the block, thin cable arms (4×4) extending toward each face that
has an installed part. Up to six parts per adapter — one per face.

Each installed part registers as its own peripheral on its own per-part
WiFi channel. Two parts on the same adapter can sit on different channels.

### Install / configure / remove

| Action | Gesture |
|---|---|
| **Install** | Hold a part item, right-click the adapter face |
| **Configure** | Empty-hand right-click an installed part → Part Settings GUI |
| **Remove** | Sneak + empty-hand right-click an installed part → drops the part item back toward the player |

The Adapter block itself is inert geometry — break it (or sneak-remove the
part) and the parts pop out as item entities.

### Part Settings GUI

Empty-hand right-click on an installed part's outward face to open it.
Every kind shares the same panel:

| Field | Notes |
|---|---|
| **name** | Script-facing label (`peripheral.find(kind).name`). Auto-generated like `inv_north_3` until edited. |
| **channel** | Per-part WiFi channel. `▼` dropdown lists channels of computers within 32 blocks. |
| **access side** | Capability-backed parts only (inventory / fluid / energy). Which side of the adjacent block to read from. `auto` = install face's opposite (default); explicit pick (`up`, `down`, etc.) is useful for sided machines — furnace top = input slots, bottom = output, sides = fuel. |
| **kind-specific** | e.g. redstone `Inverted`. See each kind below. |

### The six part kinds

**`inventory`** — wraps any `IItemHandler` (chests, barrels, hoppers,
machines). Methods: `size`, `getItem(slot)`, `list`, `find(itemId)`,
`push(slot, target, count?, targetSlot?)`, `pull(source, slot, count?,
targetSlot?)`, `destroy(slot, count?)`. Slots are **1-indexed**.

**`fluid`** — wraps any `IFluidHandler` (tanks, machines). Methods:
`tanks`, `getFluid(tank)`, `list`, `push(target, amount?)`, `pull(source,
amount?)`, `destroy(amount)`. Amounts in mB.

**`energy`** — wraps any `IEnergyStorage` (FE buffers, generators).
Methods: `stored`, `capacity`, `push(target, amount?)`, `pull(source,
amount?)`, `destroy(amount)`. Amounts in FE.

**`redstone`** — vanilla redstone on this face (not a NeoForge capability).
Methods: `getInput`, `getOutput`, `setOutput(level)`. Levels 0–15.
`Inverted` option in the Part Settings flips both directions — useful for
"do X when not powered" without writing the inversion in every script.

**`block`** — reads adjacent block state (id, NBT, light, redstone, hardness,
position). Methods: `read()` → `{id, isAir, lightLevel, redstonePower,
hardness, pos:{x,y,z}, nbt?}`; `harvest(target)` → break the block and
route loot into `target` (an inventory peripheral) atomically. No copy
path — harvest is a *move*. Pass `null` as target to break the block and
drop loot on the ground (purely destructive).

**`bridge`** — universal protocol shim. Routes calls through
`BridgeDispatcher` → `ProtocolAdapter` SPI. Today: ZeroCore (Big/Extreme
Reactors, turbines, energizers). Queued: CC `IPeripheral`, NeoForge capability
fallback, ID adapter. Surfaces `protocol`, `target`, `methods()`, `call(name,
args)`, `describe()`. Method names + value shapes are **mod-specific** — the
bridge does no normalization. Use `bridge.describe()` for structured discovery.

See [Core-API#peripherals](Core-API#peripherals) for full method signatures.

## WiFi

Every Computer has built-in WiFi — no separate adapter block. Every Adapter
part has its own WiFi channel. A Monitor group has a single channel on the
master BE.

**Routing**
- Peripherals on channel `C` are discoverable by any script on a computer
  whose channel is also `C`.
- `peripheral.find(kind)` / `peripheral.list(kind)` walk the channel to
  find matching peripherals.
- Channel dropdowns (Adapter Part Settings, Monitor config, Computer GUI)
  list channels of computers within 32 blocks — no typing required.

**Messaging**
- `network.send(msg)` broadcasts on the computer's own channel.
- `network.send(msg, channel)` sends on a specific channel.
- Self-exclusion: `network.send` skips the sender's own inbox. Two computers
  on the same channel see each other's broadcasts but never their own.
- Inboxes are **in-memory** and cleared on server restart. Use `fs` for
  durable state.
- Inbox bounded: 32 messages per computer, drop-oldest.
- Per-message limit: 4 KiB UTF-8.

**Delivery**
- `network.recv()` pops the oldest pending message (or `nil` / `null`).
- `network.peek()` reads the oldest without consuming.
- `os.pullEvent("network_message")` delivers `(from, body)` as an event —
  preferred for event-loop daemons.

## Anti-dupe rule (load-bearing)

Scripts can only **move** or **destroy** items, fluids, and energy. There is
**no** `setItem`, no `drop`, no `copy`, no `fill`. Every transferable kind
exposes `push` / `pull` / `destroy`:

- `push(slot/amount, target, …)` — atomic transfer from this peripheral to
  another. Count returned is what actually moved (may be < requested).
- `pull(source, slot/amount, …)` — the inverse.
- `destroy(slot/amount, …)` — void the items/fluid/energy entirely.

This is an **architectural exclusion**, not a deferred feature. OC2 is
logistics orchestration, not storage virtualization. Items always live in
real inventories; the scripting API only moves them between real handlers.

`block.harvest(target)` is a move — the block ceases to exist atomically
with the items appearing in `target`. Items that don't fit drop on the
ground (still no duplication — the loot table fires exactly once).

## Event sources

Three event names fire into scripts via `os.pullEvent` / touch polling:

| Event | Args | Fires when |
|---|---|---|
| `monitor_touch` | `(col, row, px, py, player)` | Right-click on any monitor sharing the script's channel |
| `network_message` | `(from, body)` | `network.send` arrives at this computer |
| `timer` | `(timerId)` | `os.startTimer(secs)` delay elapses |

`os.pullEvent(filter)` drops non-matching events in R1 — no CC:Tweaked-style
requeue yet. See [Core-API#events](Core-API#events) for payloads and
patterns.

## See also

- [Core-API](Core-API) — namespace-by-namespace reference for the scripting
  surface.
- [UI-V1](UI-V1) — widget library shipped in the ROM for building monitor
  UIs.
