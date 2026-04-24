# UI-V1 — retained-mode widget library

`ui_v1` is the ROM-shipped library for building dashboards on OC2 monitors.
Scripts describe the UI as a tree of widget tables; the library owns
rendering, layout, and event dispatch. The **v1 API is frozen** — breaking
changes land in a future `ui_v2` module, never in place.

- Main repo source: `src/main/resources/assets/oc2/rom/lib/ui_v1.{lua,js}`
- Study scripts in ROM: `/rom/examples/ui/<name>.{lua,js}`
- Headless test scripts in ROM: `/rom/tests/ui/<name>.{lua,js}`
- For the Monitor peripheral's own methods, see [Core-API#monitor]
  (Core-API#monitor); for block-level geometry see [Architecture#monitor]
  (Architecture#monitor).

## Getting started

```lua
-- hello_ui.lua
local ui = require("ui_v1")
local mon = peripheral.find("monitor")
if not mon then error("no monitor found") end

mon:clearPixels(0xFF000000)
mon:setBackgroundColor(0xFF000000)
mon:clear()

ui.mount(mon, ui.Label{
  x = 10, y = 10, width = 300, height = 20,
  text = "Hello, OC2!", color = "hi", align = "center",
})
ui.run()
```

```js
// hello_ui.js
const ui = require("ui_v1");
const mon = peripheral.find("monitor");
if (!mon) throw new Error("no monitor found");

mon.clearPixels(0xFF000000);
mon.setBackgroundColor(0xFF000000);
mon.clear();

ui.mount(mon, ui.Label({
  x: 10, y: 10, width: 300, height: 20,
  text: "Hello, OC2!", color: "hi", align: "center",
}));
ui.run();
```

Run these via `run hello_ui.lua` (or `.js`). Right-click on the monitor to
deliver a `monitor_touch` event — `ui.run()` dispatches it to the hit
widget's `onClick` handler.

## Widgets — the core 16

VBox, HBox, Spacer, Stack, Card, Label, Button, Toggle, Bar, Gauge,
Sparkline, Indicator, Banner, Divider, Icon, ItemSlot. Plus a 17th
container — [Flow](#flow) — that ships in v1 and is supported.

Every widget is a plain table with (at minimum) `x, y, width, height`
numbers in pixels and a `visible` boolean. Unknown props are silently
ignored — adding fields in a future v1 patch can't break existing scripts.
Colors accept either a **theme token** (`"good"`, `"hi"`, `"warn"`, etc.;
see [Theme tokens](#theme-tokens)) OR a raw ARGB integer like
`0xFF2ECC71`.

---

### Label

Text in a rect. Optional bg fill, left/center/right align. Non-interactive.

| Prop | Type | Default | Notes |
|---|---|---|---|
| `x, y, width, height` | int px | 0 | |
| `text` | string | `""` | |
| `color` | token/ARGB | `"fg"` | text color |
| `bg` | token/ARGB | nil | transparent when nil |
| `align` | string | `"left"` | `"left"` / `"center"` / `"right"` |
| `visible` | bool | true | |

```lua
local title = ui.Label{ x=10, y=10, width=300, height=20,
  text="Hello!", color="hi", align="center" }
```

```js
const title = ui.Label({ x:10, y:10, width:300, height:20,
  text:"Hello!", color:"hi", align:"center" });
```

Showcase: `/rom/examples/ui/label.{lua,js}` • Test: `/rom/tests/ui/label.{lua,js}`.

---

### Button

Clickable surface with a centered label. Styled with theme tokens
(`primary`, `ghost`, `danger`). `enabled=false` dims colors 50% and
filters `onClick` so disabled buttons don't fire.

| Prop | Type | Default |
|---|---|---|
| `x, y, width, height` | int px | 0 |
| `label` | string | `""` |
| `onClick` | function(event) | nil |
| `style` | string | `"primary"` (`primary` / `ghost` / `danger`) |
| `color` | token/ARGB | nil (overrides style base) |
| `textColor` | token/ARGB | `"fg"` |
| `borderColor` | token/ARGB | nil (auto: lightened base) |
| `borderThickness` | int px | 2 |
| `enabled` | bool | true |
| `visible` | bool | true |

```lua
ui.Button{ x=10, y=40, width=120, height=24, label="RUN",
  style="primary", onClick = function(e) print("clicked", e.player) end }
```

```js
ui.Button({ x:10, y:40, width:120, height:24, label:"RUN",
  style:"primary", onClick: e => print("clicked", e.player) });
```

Showcase: `/rom/examples/ui/button.{lua,js}`.

---

### Toggle

Boolean switch styled as a Button whose color and label track `value`.
Clicking flips the value and fires `onChange(newValue, event)`. Toggle
owns its own `onClick`, so setting `onClick` in props is ignored — use
`onChange`.

| Prop | Type | Default |
|---|---|---|
| `x, y, width, height` | int px | 0 |
| `value` | bool | false |
| `label` | string | nil (`"POWER"` → `"POWER: ON"`) |
| `onLabel` | string | `"ON"` |
| `offLabel` | string | `"OFF"` |
| `onColor` | token/ARGB | `"good"` |
| `offColor` | token/ARGB | `"ghost"` |
| `textColor` | token/ARGB | `"fg"` |
| `onChange` | function(value, event) | nil |
| `enabled` | bool | true |
| `visible` | bool | true |
| `borderThickness` | int px | 2 |

```lua
ui.Toggle{ x=10, y=80, width=160, height=24, label="POWER", value=true,
  onChange = function(v) print("now", v) end }
```

```js
ui.Toggle({ x:10, y:80, width:160, height:24, label:"POWER", value:true,
  onChange: v => print("now", v) });
```

---

### Bar

Horizontal or vertical fill bar. Maps `value` in `[min, max]` to a filled
region of `color` over a `bg` track, with optional `border` and `marker`
line. `showPct=true` overlays a pixel-centered percent label.

| Prop | Type | Default |
|---|---|---|
| `x, y, width, height` | int px | 0 |
| `value` | number | 0 |
| `min`, `max` | number | 0, 100 |
| `color` | token/ARGB | `"good"` |
| `bg` | token/ARGB | `"bgCard"` |
| `border` | token/ARGB | `"edge"` |
| `marker` | number | nil (threshold line) |
| `markerColor` | token/ARGB | `"fg"` |
| `orientation` | string | `"h"` (`"h"` / `"v"`) |
| `showPct` | bool | false |
| `visible` | bool | true |

Vertical bars fill bottom-up, matching player intuition for power/fuel.

```lua
ui.Bar{ x=10, y=120, width=200, height=12, value=72, marker=80, showPct=true }
ui.Bar{ x=220, y=120, width=12, height=60, value=45, orientation="v" }
```

Showcase: `/rom/examples/ui/bar.{lua,js}` • Test: `/rom/tests/ui/bar.{lua,js}`.

---

### Gauge

Circular dial — annular arc with fill scaled to `value` over a track. The
270° speedometer default starts lower-left and sweeps clockwise. Center
overlay is either a `label` or a numeric readout (`showValue=true`).

| Prop | Type | Default |
|---|---|---|
| `x, y, width, height` | int px | 0 |
| `value` | number | 0 |
| `min`, `max` | number | 0, 100 |
| `color` | token/ARGB | `"good"` |
| `bg` | token/ARGB | `"bgCard"` |
| `thickness` | int px | 6 |
| `startDeg` | degrees | 225 (0° = up, clockwise) |
| `sweepDeg` | degrees | 270 |
| `label` | string | nil |
| `labelColor` | token/ARGB | `"fg"` |
| `showValue` | bool | false (overlays floor(value)) |
| `enabled` | bool | true |
| `visible` | bool | true |

```lua
ui.Gauge{ x=10, y=10, width=120, height=120, value=68, label="RPM" }
```

---

### Sparkline

Time-series line chart on a ring buffer. `:push(v)` appends a sample; oldest
is dropped when `capacity` is exceeded. Auto-scales by default; explicit
`min`/`max` lock the axis. Optional baseline, area fill, and last-value
readout.

| Prop | Type | Default |
|---|---|---|
| `x, y, width, height` | int px | 0 |
| `capacity` | int | 64 |
| `values` | array | `[]` (defensive-copied) |
| `min`, `max` | number | nil (auto-scale) |
| `color` | token/ARGB | `"info"` |
| `bg` | token/ARGB | `"bgCard"` |
| `border` | token/ARGB | `"edge"` |
| `baseline` | number | nil |
| `baselineColor` | token/ARGB | `"muted"` |
| `fill` | bool | false |
| `fillColor` | token/ARGB | nil (dim(color)) |
| `showLast` | bool | false |
| `lastColor` | token/ARGB | `"fg"` |
| `enabled` | bool | true |
| `visible` | bool | true |

Methods: `sp:push(v)`, `sp:clear()`, `sp:setValues(arr)`.

```lua
local sp = ui.Sparkline{ x=10, y=150, width=260, height=60, capacity=120, fill=true }
-- each tick:
sp:push(math.random())
```

---

### Indicator

LED-style dot plus optional label. Semantic `state` maps to theme tokens;
explicit `color` overrides.

| Prop | Type | Default |
|---|---|---|
| `x, y, width, height` | int px | 0 |
| `size` | int px | 8 (diameter) |
| `state` | string | `"off"` (`on` / `off` / `warn` / `bad` / `info`) |
| `label` | string | nil |
| `color` | token/ARGB | nil |
| `offColor` | token/ARGB | `"muted"` |
| `labelColor` | token/ARGB | `"fg"` |
| `gap` | int px | 4 (LED↔label) |
| `visible` | bool | true |

```lua
ui.Indicator{ x=10, y=220, width=100, height=14,
  state="on", label="ONLINE" }
```

Showcase: `/rom/examples/ui/indicator.{lua,js}` • Test: `/rom/tests/ui/indicator.{lua,js}`.

---

### Banner

Horizontal status strip with a colored left-edge accent. `style` picks the
accent semantic (good / warn / bad / info / none); explicit `color` wins.

| Prop | Type | Default |
|---|---|---|
| `x, y, width, height` | int px | 0 |
| `text` | string | `""` |
| `style` | string | `"info"` |
| `color` | token/ARGB | nil |
| `textColor` | token/ARGB | `"fg"` |
| `bg` | token/ARGB | `"bgCard"` |
| `edgeAccent` | int px | 4 |
| `padding` | int px | 4 |
| `align` | string | `"left"` (`left` / `center` / `right`) |
| `visible` | bool | true |

```lua
ui.Banner{ x=10, y=10, width=300, height=22, style="bad",
  text="REACTOR FAULT" }
```

Showcase: `/rom/examples/ui/banner.{lua,js}`.

---

### Divider

Thin line separator.

| Prop | Type | Default |
|---|---|---|
| `x, y, width, height` | int px | 0 |
| `orientation` | string | `"h"` (`"h"` / `"v"`) |
| `color` | token/ARGB | `"edge"` |
| `thickness` | int px | 1 |
| `visible` | bool | true |

Showcase: `/rom/examples/ui/divider.{lua,js}` • Test: `/rom/tests/ui/divider.{lua,js}`.

---

### Icon

Small pixel-art symbol. `shape` picks the rendered form: `rect`, `circle`,
`diamond`, `triangle`, `bits` (custom bitmap), `item` / `fluid` / `chemical`
(registry id). `circle`, `item`, `fluid`, `chemical` are aspect-corrected
so they render round/square in world space (monitor pixels are non-square).

| Prop | Type | Default |
|---|---|---|
| `x, y, width, height` | int px | 0 |
| `shape` | string | `"rect"` |
| `color` | token/ARGB | `"info"` |
| `bg` | token/ARGB | nil |
| `border` | token/ARGB | nil |
| `bits` | 2D array of 0/1 | nil (shape="bits") |
| `item` | string | nil (`"minecraft:redstone"`) |
| `fluid` | string | nil (`"minecraft:water"`) |
| `chemical` | string | nil (`"mekanism:hydrogen"`) |
| `enabled` | bool | true |
| `visible` | bool | true |

```lua
ui.Icon{ x=10, y=10, width=32, height=32, shape="item",
  item="minecraft:diamond" }
```

---

### ItemSlot

Composite MC-inventory-slot look: bordered square with a centered texture,
count in the cell grid at bottom-right, optional caption row below.

| Prop | Type | Default |
|---|---|---|
| `x, y, width, height` | int px | 0 |
| `item` | string | nil (set exactly one of item/fluid/chemical) |
| `fluid` | string | nil |
| `chemical` | string | nil |
| `count` | number/string | nil (auto-formatted: 9876 → `"9.9k"`) |
| `caption` | string | nil |
| `size` | int px | 72 (icon pixel size) |
| `bg` | token/ARGB | `"bgCard"` |
| `border` | token/ARGB | `"edge"` |
| `countColor` | token/ARGB | `"hi"` |
| `captionColor` | token/ARGB | `"muted"` |
| `visible` | bool | true |

```lua
ui.ItemSlot{ x=10, y=10, width=72, height=88,
  item="minecraft:iron_ingot", count=1234, caption="Iron" }
```

---

## Containers

Containers own layout. Children with `flex > 0` share the remaining main-
axis space proportionally; children without `flex` keep their declared
size (or measure themselves if unsized). Every container supports
`padding`, `gap`, and `children`.

### VBox

Vertical stack. Main axis = Y. Invisible chrome unless `bg` or `border`
is set.

| Prop | Type | Default |
|---|---|---|
| `x, y, width, height` | int px | 0 |
| `padding` | int px | 0 |
| `gap` | int px | 0 |
| `children` | array | `[]` |
| `bg` | token/ARGB | nil |
| `border` | token/ARGB | nil |
| `visible` | bool | true |

### HBox

Horizontal stack. Main axis = X. Same prop shape as VBox.

### Card

A VBox with default chrome: `padding=4`, `bg="bgCard"`, `border="edge"`,
and cell-grid alignment on its outer rect so child Labels sit
symmetrically. All chrome props overridable.

### Spacer

Eats remaining space on a container's main axis — zero chrome.

| Prop | Type | Default |
|---|---|---|
| `flex` | number | 1 |
| `visible` | bool | true |

### Stack

Overlay container. Every child fills the Stack's inner rect. Drawn
back-to-front (first child behind, last child on top). Hit-test walks
front-to-back so the topmost hit wins. `flex` is ignored. Useful for
layering a Banner over a Card, a tint over an Icon, a Label over a Bar.

### Flow

Responsive row-wrap container. Packs children left-to-right; wraps to the
next row when the cursor would overflow `width`. Row height = tallest
child in the row. `flex` is ignored (wrap semantics don't mix with
flex-grow — use Spacer or explicit widths).

Showcase (covers VBox/HBox/Card/Stack): `/rom/examples/ui/container.{lua,js}` •
Test: `/rom/tests/ui/container.{lua,js}`.

```lua
ui.mount(mon, ui.VBox{
  padding = 8, gap = 6,
  children = {
    ui.Banner{ text = "STATUS", style = "info", height = 22 },
    ui.Divider{ height = 2 },
    ui.HBox{
      gap = 4, height = 40,
      children = {
        ui.Button{ label = "RUN", style = "primary", flex = 1 },
        ui.Button{ label = "STOP", style = "danger", flex = 1 },
      },
    },
  },
})
```

---

## Lifecycle

| Function | Purpose |
|---|---|
| `ui.mount(monitor, widget)` | Push a root widget onto the monitor's list. Auto-sizes container roots to full monitor pixel area on any unset axis. Returns the widget. |
| `ui.unmount(monitor)` | Drop every mounted widget from this monitor. |
| `ui.render([monitor])` | Draw every mounted widget. Clears the dirty flag. Pass `monitor` to render only that monitor; omit to render all. |
| `ui.run()` | Blocking event loop. Renders, then `os.pullEvent`s forever; dispatches touches; re-renders when dirty. Call `ui.exit()` to break. **Lua only** — JS lacks cooperative `os.pullEvent` in R1. |
| `ui.tick(event)` | One-shot: dispatch a single pulled event and re-render if dirty. Use when you own the event loop. |
| `ui.exit()` | Flip the running flag so `ui.run` returns on the next iteration. |
| `ui.invalidate()` | Mark the tree dirty so the next `run`/`tick` re-renders. |
| `ui.isDirty()` | Bool — is a re-render pending. |
| `ui.setTheme(theme?)` | Swap the active theme. Pass nil to reset to `ui.DEFAULT_THEME`. |
| `ui.getTheme()` | Return the active theme table. |

**JS without `ui.run`:** use `setInterval` + `monitor.pollTouches()` + a
tight `ui.render(monitor)` call (see [Core-API#javascript-only---host-
timers](Core-API#javascript-only--host-timers)). The proper JS event loop
ships in R2 Phase 3.

## Widget-level ops

Every widget inherits from the Widget base and exposes:

| Op | Notes |
|---|---|
| `w:set(props)` | Merge `props` table into the widget and mark dirty. Returns `self` for chaining. |
| `w:get(name)` | Read any single prop. |
| `w:hittest(px, py)` | Pixel-coord hit test. Containers extend this to walk their rect. |

Containers expose `.children` directly — iterate or mutate the array and
call `ui.invalidate()` to repaint. There's no explicit `byId` or `parent`
API in v1; keep references to widgets you'll update, or walk `.children`
yourself.

```lua
local status = ui.Label{ x=10, y=10, width=200, height=20, text="idle" }
ui.mount(mon, status)

-- later, when something changes:
status:set{ text = "RUNNING", color = "good" }
```

## Events

Click handlers receive one argument — an event table:

```lua
onClick = function(e)
  -- e.type       -- "click"
  -- e.widget     -- the hit widget (same as self)
  -- e.monitor    -- the monitor that fired the touch
  -- e.col, e.row -- cell-grid coords
  -- e.px, e.py   -- pixel coords
  -- e.player     -- player name
  e:stopPropagation()  -- rarely needed; stops further handlers
end
```

The dispatcher walks mounted roots front-to-back. The first widget whose
`hittest(px, py)` returns true AND whose `enabled` isn't false receives
`onClick`. Call `e:stopPropagation()` to prevent further dispatch within
that touch.

## Theme tokens

`ui.DEFAULT_THEME` (override with `ui.setTheme`):

| Token | ARGB | Role |
|---|---|---|
| `bg` | `0xFF0A0F1A` | page background |
| `bgCard` | `0xFF121827` | card surface |
| `fg` | `0xFFFFFFFF` | primary text |
| `hi` | `0xFFE6F0FF` | emphasized text / headers |
| `muted` | `0xFF7A8597` | secondary text / off states |
| `good` | `0xFF2ECC71` | success / on |
| `warn` | `0xFFF1C40F` | warnings / thresholds |
| `bad` | `0xFFE74C3C` | errors / alarms |
| `info` | `0xFF3498DB` | informational |
| `edge` | `0xFF2E3A4E` | borders / dividers |
| `primary` | `0xFF3498DB` | primary Button base |
| `ghost` | `0xFF2E3A4E` | ghost Button base |
| `danger` | `0xFFE74C3C` | danger Button base |

Any color prop accepts the token string (looked up at draw time, so theme
swaps take effect without mutating widgets) or a raw ARGB int. Unknown
token names fall back to the widget's built-in default.

```lua
ui.setTheme({
  bg = 0xFF1A0A0A, bgCard = 0xFF261212, fg = 0xFFFFE8E0,
  hi = 0xFFFFC8B0, muted = 0xFF9A7B70, good = 0xFFE69A3A,
  warn = 0xFFFFD94C, bad = 0xFFFF5A4C, info = 0xFFFFA050,
  edge = 0xFF4E2E2E, primary = 0xFFFFA050, ghost = 0xFF4E2E2E,
  danger = 0xFFFF5A4C,
})
ui.invalidate()
```

## Full dashboard example

```lua
local ui = require("ui_v1")
local mon = peripheral.find("monitor")
mon:clearPixels(0xFF000000); mon:setBackgroundColor(0xFF000000); mon:clear()

local spark = ui.Sparkline{ capacity=120, fill=true, border="edge" }
local pwrBar = ui.Bar{ height=14, value=0, showPct=true }
local status = ui.Indicator{ state="off", label="OFFLINE", height=16 }

ui.mount(mon, ui.VBox{
  padding = 8, gap = 6,
  children = {
    ui.Banner{ style="info", text="REACTOR DASH", height=22 },
    ui.Divider{ height=2 },
    ui.Card{ gap=4, children = { status, pwrBar, spark } },
    ui.HBox{
      gap=4, height=28,
      children = {
        ui.Toggle{ label="POWER", flex=1,
          onChange = function(v) status:set{ state = v and "on" or "off",
                                             label = v and "ONLINE" or "OFFLINE" } end },
        ui.Button{ label="RESET", style="ghost", flex=1 },
      },
    },
  },
})

while true do
  spark:push(math.random(0, 100))
  pwrBar:set{ value = math.random(0, 100) }
  ui.tick({ os.pullEvent() })
end
```

Use `ui.run()` instead of the hand-rolled loop when you don't need to
poll external state between events.

## See also

- [Architecture](Architecture) — blocks, monitor geometry, WiFi.
- [Core-API](Core-API) — the scripting surface `ui_v1` is built on top
  of (`peripheral`, `os.pullEvent`, `colors`, …).
