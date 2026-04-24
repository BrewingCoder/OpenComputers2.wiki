# Core API

The scripting surface shipped by OpenComputers2. Both hosts — Lua (Cobalt 5.2)
and JavaScript (Rhino ES6, interpreter mode) — see the same namespaces and
the same semantics. Idiomatic syntax differs; behavior matches. This page is
the user-facing reference. For the block architecture see
[Architecture](Architecture); for the widget library see [UI-V1](UI-V1).

## Getting started

```lua
-- hello.lua
print("hello from Lua")
```

```js
// hello.js
print("hello from JavaScript");
```

Save to the computer's filesystem and run from the shell with `run
hello.lua` (or `.js`). Output flows to the terminal. Foreground scripts
block the shell until they exit; background scripts start via `bg` and
write to a per-script tail buffer.

## Execution model

Scripts run on per-script worker threads — they never run on the server
tick. `sleep(ms)` and `os.pullEvent(...)` park the worker; the server keeps
ticking; other scripts keep running. Peripheral method calls internally
marshal to the server thread, so individual calls cost ~0–50 ms. Globals
do **not** persist across `run` — each invocation is a fresh VM.

**Quotas**

| Quota | Limit |
|---|---|
| Filesystem capacity | 2 MiB per computer (default) |
| `sleep(ms)` | 0–60000, clamped |
| `network.send` payload | 4 KiB UTF-8 |
| Network inbox | 32 messages, drop-oldest |
| Touch event queue | 32 events per peripheral |

## Errors

| Host | Raise | Catch |
|---|---|---|
| Lua | `error("msg")` | `local ok, err = pcall(fn, ...)` |
| JavaScript | `throw new Error("msg")` | `try { … } catch (e) { … }` |

Errors from OC2 native methods (missing file, peripheral held, out-of-range
arg) raise through the same idiom — `pcall` and `try/catch` suppress them
the way you'd expect.

## Globals

### `print(...)`

Lua: variadic, tab-separated. JS: variadic, space-separated. Newline
appended.

```lua
print("hello", 42, true)         -- "hello\t42\ttrue\n"
```

```js
print("hello", 42, true);        // "hello 42 true\n"
```

### `sleep(ms)`

Block the worker for `ms` milliseconds. Range 0–60000 (clamped). Server
keeps ticking.

```lua
sleep(250)
```

```js
sleep(250);
```

### `require(name)` — Lua only

Loads a ROM library module. Most-used target today: `require("ui_v1")` for
the widget library. JavaScript has no `require` — use host-registered
globals or the future ROM modules as they land.

## `os` — scheduling + events

| Function | Returns | Notes |
|---|---|---|
| `os.pullEvent()` | `name, args...` | blocks until the next event |
| `os.pullEvent(filter)` | `name, args...` | blocks until an event matching `filter`. Non-matching events are **dropped** in R1 (no CC:Tweaked requeue yet). |
| `os.queueEvent(name, ...)` | void | enqueue an event into **this** script's queue |
| `os.startTimer(secs)` | timerId | fires `"timer", timerId` after `secs` seconds |

### Event sources in R1

| Event | Args | Fires when |
|---|---|---|
| `monitor_touch` | `col, row, px, py, player` | Right-click on any monitor sharing this script's channel |
| `network_message` | `from, body` | `network.send` arrives at this computer |
| `timer` | `timerId` | `os.startTimer` delay elapses |

```lua
local id = os.startTimer(5)
while true do
  local name, a, b, c, d, e = os.pullEvent()
  if name == "monitor_touch" then
    print("touch", a, b, "px", c, d, "by", e)
  elseif name == "network_message" then
    print("from", a, ":", b)
  elseif name == "timer" and a == id then
    print("5s tick")
    id = os.startTimer(5)
  end
end
```

```js
// JS: os.pullEvent ships in Phase 3. For now use setInterval + peripheral
// polling, or drive an event loop from monitor.pollTouches() /
// network.recv().
```

### JavaScript-only — host timers

JavaScript has no cooperative `pullEvent` yet (R2 Phase 3). In the meantime
Rhino exposes browser-style timers that spawn daemon threads:

```js
const id = setTimeout(() => print("fired"), 500);
// clearTimeout(id); cancels before it fires

const tick = setInterval(() => {
  print("tick at", Date.now());
}, 1000);
// clearInterval(tick); stops the recurring call
```

Prefer `os.startTimer` when the script is event-loop-driven — `setInterval`
callbacks run on a separate thread and don't serialize with the main
worker.

## `fs` — per-computer filesystem

All paths resolve **relative to the script's cwd** (the shell's current
directory). Default capacity is 2 MiB per computer.

| Function | Returns | Notes |
|---|---|---|
| `fs.list(path)` | array of names | throws on missing dir |
| `fs.exists(path)` | bool | never throws |
| `fs.isDir(path)` | bool | never throws |
| `fs.size(path)` | bytes | throws on missing |
| `fs.read(path)` | UTF-8 string | throws on missing or directory |
| `fs.write(path, text)` | void | overwrites; throws on capacity |
| `fs.append(path, text)` | void | extends; throws on capacity |
| `fs.mkdir(path)` | void | creates parent dirs as needed |
| `fs.delete(path)` | void | recursive on directories |
| `fs.capacity()` | total bytes | per-computer (default 2 MiB) |
| `fs.free()` | remaining bytes | live |
| `fs.combine(a, b)` | path string | pure string op |
| `fs.getName(path)` | last path segment | pure string op |
| `fs.getDir(path)` | parent path | pure string op |

```lua
if not fs.exists("/config.json") then
  fs.write("/config.json", '{"k":1}')
end
local txt = fs.read("/config.json")
print("config:", txt, "free:", fs.free())
```

```js
if (!fs.exists("/config.json")) {
  fs.write("/config.json", '{"k":1}');
}
const txt = fs.read("/config.json");
print("config:", txt, "free:", fs.free());
```

## `peripheral` — devices on this script's WiFi channel

| Function | Returns |
|---|---|
| `peripheral.find(kind)` | first handle of [kind] on this channel, or `nil` / `null` |
| `peripheral.list([kind])` | array of handles (filtered by kind if given) |

Every handle exposes `.kind` (always the type id) and `.name` (auto-
generated like `inv_north_3` or whatever the player labeled it). Use
`.name` to disambiguate when several adapters share a kind.

R1 ships these kinds: `monitor`, `inventory`, `fluid`, `energy`,
`redstone`, `block`, `bridge`. See [Architecture#the-six-part-kinds]
(Architecture#the-six-part-kinds) for what each kind wraps and
[Architecture#monitor](Architecture#monitor) for the monitor.

Both `m.foo(x)` and `m:foo(x)` work on Lua peripheral handles — colon-syntax
correctly strips the implicit receiver. The colon form is idiomatic; the dot
form exists because the binding layer needs both.

### `monitor` — display + touch

Output (text grid):

| Method | Notes |
|---|---|
| `m.write(text)` | append at cursor; wraps + scrolls; ANSI escapes parsed |
| `m.println(text)` | `write(text)` + newline |
| `m.clear()` | wipe buffer + reset cursor + reset colors |
| `m.setCursorPos(col, row)` | 0-indexed |
| `m.getCursorPos()` | returns `(col, row)` |
| `m.getSize()` | returns `(cols, rows)` |
| `m.setForegroundColor(c)` | ARGB int |
| `m.setTextColor(c)` | alias for `setForegroundColor` |
| `m.setBackgroundColor(c)` | ARGB int; `0` = transparent (pixel layer shows through) |

Output (HD pixel layer — 12 px/cell, renders **below** the text grid):

| Method | Notes |
|---|---|
| `m.getPixelSize()` | returns `(pxW, pxH)` |
| `m.clearPixels(argb)` | fill the whole pixel layer |
| `m.setPixel(x, y, argb)` | single pixel; out-of-range silently dropped |
| `m.drawRect(x, y, w, h, argb)` | filled rect, clipped to surface |
| `m.drawRectOutline(x, y, w, h, argb, thickness?)` | outlined rect; thickness defaults to 1 |
| `m.drawLine(x1, y1, x2, y2, argb)` | Bresenham line |
| `m.drawGradientV(x, y, w, h, topArgb, bottomArgb)` | vertical linear interpolation |
| `m.fillCircle(cx, cy, r, argb)` | filled circle |

Input:

```lua
-- Event-driven (preferred):
while true do
  local _, col, row, px, py, player = os.pullEvent("monitor_touch")
  print(col, row, "px", px, py, "by", player)
end

-- Polling (same events as an array):
for _, t in ipairs(m.pollTouches()) do
  print(t.col, t.row, t.px, t.py, t.player)
end
```

```js
// Polling only, until the JS event loop lands in R2 Phase 3:
const touches = m.pollTouches();
for (const t of touches) print(t.col, t.row, t.px, t.py, t.player);
```

See [Architecture#monitor](Architecture#monitor) for multi-block rules, the
implicit per-script lease, and the ANSI escape set.

### `inventory` / `fluid` / `energy` / `redstone` / `block` / `bridge`

See [Architecture#the-six-part-kinds](Architecture#the-six-part-kinds) for
the method table per part kind — the signatures are short enough to fit
there rather than duplicate here.

## `colors` — 16-color palette

CC:Tweaked-aligned names and ARGB values. Pass straight into any color-
setter.

```
colors.white      colors.orange     colors.magenta    colors.lightBlue
colors.yellow     colors.lime       colors.pink       colors.gray
colors.lightGray  colors.cyan       colors.purple     colors.blue
colors.brown      colors.green      colors.red        colors.black
```

```lua
m.setTextColor(colors.green);  m.write("OK")
m.setTextColor(colors.red);    m.write(" FAIL")
```

```js
m.setTextColor(colors.green);  m.write("OK");
m.setTextColor(colors.red);    m.write(" FAIL");
```

## `network` — WiFi messaging between computers

Routes by the sending computer's WiFi channel (`network.send(msg)` uses the
caller's own channel; the two-arg form sends on a specific channel).
Inboxes are in-memory and cleared on restart — use `fs` for durable state.

| Function | Returns | Notes |
|---|---|---|
| `network.id()` | int | this computer's id (same as `id` shell cmd) |
| `network.send(msg)` | void | broadcast on **own** channel |
| `network.send(msg, ch)` | void | send on a specific channel |
| `network.recv()` | `{from, body}` or `nil`/`null` | pop oldest pending |
| `network.peek()` | `{from, body}` or `nil`/`null` | read without consuming |
| `network.size()` | int | pending count |

Bounds: 32 messages per inbox, drop-oldest; 4 KiB UTF-8 per message.
Self-exclusion: `network.send` skips your own inbox.

```lua
network.send(json.encode({kind="alert", msg="intruder"}))
local m = network.recv()
if m then print(m.from, ":", m.body) end
```

```js
network.send(JSON.stringify({kind: "alert", msg: "intruder"}));
const m = network.recv();
if (m) print(m.from, ":", m.body);
```

### Event delivery — preferred for daemons

```lua
-- listen.lua — run via `bg listen.lua`
while true do
  local _, from, body = os.pullEvent("network_message")
  -- handle body
end
```

## `json` — Lua only

Lua has no native JSON. OC2 ships a Gson-backed binding.

| Function | Returns | Notes |
|---|---|---|
| `json.encode(value)` | string | tables with int keys 1..n → arrays; otherwise objects |
| `json.decode(text)` | LuaValue | objects → string-keyed tables; arrays → 1..n tables |

`json.decode` raises via `error(...)` on malformed input — wrap in `pcall`.

```lua
local t = json.decode('{"kind":"ping","ts":42}')
print(t.kind, t.ts)
print(json.encode(t))
```

### JavaScript — use native `JSON`

No OC2 binding needed; the standard `JSON` object is available:

```js
const t = JSON.parse('{"kind":"ping","ts":42}');
print(t.kind, t.ts);
print(JSON.stringify(t));
```

## Shell commands

| Command | Notes |
|---|---|
| `run <file>` | start script in foreground; output → terminal |
| `bg <file>` | start script in background; output → per-script tail buffer |
| `jobs` | list every running script: `[pid] fg/bg state name` |
| `ps` | foreground script only (alias for the fg row from `jobs`) |
| `fg <pid>` | promote a bg script to fg (only when no fg is running) |
| `kill` | terminate the foreground script |
| `kill <pid>` | terminate any running script by pid |
| `tail [pid] [-n N]` | show recent output (default: foreground, 20 lines) |

Foreground script output buffers and replays — close the Computer screen,
click monitor buttons, reopen, see the queued `print` lines.

## Common patterns

**Event-loop daemon (background-friendly):**
```lua
while true do
  local _, from, body = os.pullEvent("network_message")
  -- react
end
```

**Periodic poll without busy-loop:**
```lua
local id = os.startTimer(5)
while true do
  local _, t = os.pullEvent("timer")
  if t == id then
    -- 5s passed
    id = os.startTimer(5)
  end
end
```

**Item routing:**
```lua
local src = peripheral.find("inventory")
local dst
for _, p in ipairs(peripheral.list("inventory")) do
  if p.name == "smelter_in" then dst = p end
end
if src and dst then src.push(1, dst, 8) end
```

**Cross-computer chat:**
```lua
network.send(json.encode({kind="alert", msg="intruder"}))
```

## Limitations (R1)

- `os.pullEvent` filter drops non-matching events instead of requeueing.
- JavaScript doesn't ship `os.pullEvent` yet — Phase 3. Use `setTimeout` /
  `setInterval` + polling in the meantime.
- Globals don't persist across `run` invocations.
- Background-script per-pid log viewer (beyond 200-line tail) is TBD.
- `sleep` clamps to 60s per call — chain calls for longer waits.

For the followup roadmap see `docs/12-followups.md` in the main repo.

## See also

- [Architecture](Architecture) — block model and peripheral kinds.
- [UI-V1](UI-V1) — widget library for monitor UIs.
