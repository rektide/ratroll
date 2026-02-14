# OpenCode IDE Mousewheel and Scrolling Configuration

## Overview

OpenCode is an AI-powered code editor/IDE with a TUI (Terminal User Interface) built with SolidJS and OpenTUI, plus a web app built with SolidJS. This document explores the mousewheel/scrolling controls, velocity, and scroll configuration options available in OpenCode.

---

# journal - Tech Stack Review

**Research Direction**: Understanding the underlying systems that enable scroll/mouse configuration in OpenCode.

**Findings**:

OpenCode's input handling stack consists of:

| Component | Purpose |
|-----------|---------|
| **TypeScript/Bun** | Primary language/runtime; Zod schemas for config validation |
| **SolidJS** | Reactive UI framework for both TUI and web app |
| **OpenTUI** | Terminal UI framework with scroll acceleration support |
| **Zod** | Schema validation for configuration parsing |
| **JSONC** | Config file format with comments support |

**Key Source Files**:
- [`packages/opencode/src/config/config.ts`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/config/config.ts) - Config schema with TUI settings (scroll_speed, scroll_acceleration)
- [`packages/opencode/src/cli/cmd/tui/routes/session/index.tsx`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/cli/cmd/tui/routes/session/index.tsx) - TUI scroll implementation with ScrollBoxRenderable
- [`packages/ui/src/hooks/create-auto-scroll.tsx`](https://github.com/anomalyco/opencode/blob/main/packages/ui/src/hooks/create-auto-scroll.tsx) - Web app auto-scroll hook
- [`packages/app/src/pages/session/message-timeline.tsx`](https://github.com/anomalyco/opencode/blob/main/packages/app/src/pages/session/message-timeline.tsx) - Web app message scroll handling
- [`packages/app/src/pages/session/message-gesture.ts`](https://github.com/anomalyco/opencode/blob/main/packages/app/src/pages/session/message-gesture.ts) - Wheel delta normalization
- [`packages/app/src/pages/session/scroll-spy.ts`](https://github.com/anomalyco/opencode/blob/main/packages/app/src/pages/session/scroll-spy.ts) - Scroll position tracking
- [`packages/opencode/src/util/keybind.ts`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/util/keybind.ts) - Keybind parsing and matching

---

# journal - Scroll Speed/Velocity Configuration

**Research Direction**: What controls does OpenCode provide for adjusting scroll speed/velocity?

**Findings**:

OpenCode provides **TUI-specific scroll configuration** through the `tui` config section:

### scroll_speed (TUI only)

```json
{
  "tui": {
    "scroll_speed": 3
  }
}
```

**Behavior**:
- Controls how many lines/items scroll per tick in the terminal UI
- Minimum value: 0.001
- Default: 3
- Used when `scroll_acceleration.enabled` is false
- Only affects the TUI, not the web app

**Code Reference**: [`packages/opencode/src/config/config.ts:920`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/config/config.ts#L920)
```typescript
export const TUI = z.object({
  scroll_speed: z.number().min(0.001).optional().describe("TUI scroll speed"),
  scroll_acceleration: z
    .object({
      enabled: z.boolean().describe("Enable scroll acceleration"),
    })
    .optional()
    .describe("Scroll acceleration settings"),
  diff_style: z
    .enum(["auto", "stacked"])
    .optional()
    .describe("Control diff rendering style: 'auto' adapts to terminal width, 'stacked' always shows single column"),
})
```

### scroll_acceleration (TUI only)

```json
{
  "tui": {
    "scroll_acceleration": {
      "enabled": true
    }
  }
}
```

**Behavior**:
- When enabled, uses macOS-style scroll acceleration via `MacOSScrollAccel` from OpenTUI
- Provides smooth, momentum-based scrolling in the terminal
- Only affects the TUI

**Code Reference**: [`packages/opencode/src/cli/cmd/tui/routes/session/index.tsx:84-92`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/cli/cmd/tui/routes/session/index.tsx#L84-L92)
```typescript
class CustomSpeedScroll implements ScrollAcceleration {
  constructor(private speed: number) {}

  tick(_now?: number): number {
    return this.speed
  }

  reset(): void {}
}
```

**Implementation** ([`packages/opencode/src/cli/cmd/tui/routes/session/index.tsx:166-176`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/cli/cmd/tui/routes/session/index.tsx#L166-L176)):
```typescript
const scrollAcceleration = createMemo(() => {
  const tui = sync.data.config.tui
  if (tui?.scroll_acceleration?.enabled) {
    return new MacOSScrollAccel()
  }
  if (tui?.scroll_speed) {
    return new CustomSpeedScroll(tui.scroll_speed)
  }

  return new CustomSpeedScroll(3)
})
```

---

# journal - Scroll Direction (Natural Scrolling)

**Research Direction**: Can scroll direction be inverted (natural scrolling)?

**Findings**:

**No dedicated natural scroll option exists in OpenCode.**

Unlike terminal emulators like Kitty (negative multipliers) or Niri (`natural-scroll`), OpenCode does not expose scroll direction configuration. The scroll implementation:

1. **TUI**: Uses OpenTUI's ScrollBoxRenderable with no direction inversion option
2. **Web App**: Relies on browser/OS-level natural scroll settings

This is likely intentional as:
- TUI scroll is keyboard-driven primarily
- Web app inherits browser behavior

---

# journal - Keyboard Scroll Bindings/Actions

**Research Direction**: Can scroll be bound to keyboard shortcuts?

**Findings**:

**Yes! OpenCode has extensive keyboard scroll bindings.**

### Available Scroll Actions

| Keybind Config | Default | Action |
|----------------|---------|--------|
| `messages_page_up` | `pageup,ctrl+alt+b` | Scroll messages up by half page |
| `messages_page_down` | `pagedown,ctrl+alt+f` | Scroll messages down by half page |
| `messages_line_up` | `ctrl+alt+y` | Scroll messages up by one line |
| `messages_line_down` | `ctrl+alt+e` | Scroll messages down by one line |
| `messages_half_page_up` | `ctrl+alt+u` | Scroll messages up by quarter page |
| `messages_half_page_down` | `ctrl+alt+d` | Scroll messages down by quarter page |
| `messages_first` | `ctrl+g,home` | Navigate to first message |
| `messages_last` | `ctrl+alt+g,end` | Navigate to last message |
| `messages_next` | `none` | Navigate to next message |
| `messages_previous` | `none` | Navigate to previous message |
| `messages_last_user` | `none` | Navigate to last user message |
| `scrollbar_toggle` | `none` | Toggle session scrollbar |

**Code Reference**: [`packages/opencode/src/config/config.ts:785-803`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/config/config.ts#L785-L803)
```typescript
messages_page_up: z.string().optional().default("pageup,ctrl+alt+b").describe("Scroll messages up by one page"),
messages_page_down: z.string().optional().default("pagedown,ctrl+alt+f").describe("Scroll messages down by one page"),
messages_line_up: z.string().optional().default("ctrl+alt+y").describe("Scroll messages up by one line"),
messages_line_down: z.string().optional().default("ctrl+alt+e").describe("Scroll messages down by one line"),
messages_half_page_up: z.string().optional().default("ctrl+alt+u").describe("Scroll messages up by half page"),
messages_half_page_down: z.string().optional().default("ctrl+alt+d").describe("Scroll messages down by half page"),
messages_first: z.string().optional().default("ctrl+g,home").describe("Navigate to first message"),
messages_last: z.string().optional().default("ctrl+alt+g,end").describe("Navigate to last message"),
```

### TUI Scroll Command Implementation

**Code Reference**: [`packages/opencode/src/cli/cmd/tui/routes/session/index.tsx:596-682`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/cli/cmd/tui/routes/session/index.tsx#L596-L682)
```typescript
{
  title: "Page up",
  value: "session.page.up",
  keybind: "messages_page_up",
  onSelect: (dialog) => {
    scroll.scrollBy(-scroll.height / 2)
    dialog.clear()
  },
},
{
  title: "Page down",
  value: "session.page.down",
  keybind: "messages_page_down",
  onSelect: (dialog) => {
    scroll.scrollBy(scroll.height / 2)
    dialog.clear()
  },
},
{
  title: "Line up",
  value: "session.line.up",
  keybind: "messages_line_up",
  onSelect: (dialog) => {
    scroll.scrollBy(-1)
    dialog.clear()
  },
},
{
  title: "First message",
  value: "session.first",
  keybind: "messages_first",
  onSelect: (dialog) => {
    scroll.scrollTo(0)
    dialog.clear()
  },
},
{
  title: "Last message",
  value: "session.last",
  keybind: "messages_last",
  onSelect: (dialog) => {
    scroll.scrollTo(scroll.scrollHeight)
    dialog.clear()
  },
},
```

---

# journal - Scrollbar Configuration

**Research Direction**: What scrollbar options are available?

**Findings**:

### scrollbar_toggle (TUI only)

```json
{
  "keybinds": {
    "scrollbar_toggle": "ctrl+s"
  }
}
```

**Behavior**:
- Toggles visibility of the session scrollbar in the TUI
- Default keybind: `none` (disabled by default)
- Persistent state via key-value store
- Scrollbar shows on the right side with customizable track colors

**Code Reference**: [`packages/opencode/src/cli/cmd/tui/routes/session/index.tsx:151`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/cli/cmd/tui/routes/session/index.tsx#L151)
```typescript
const [showScrollbar, setShowScrollbar] = kv.signal("scrollbar_visible", false)
```

**Code Reference**: [`packages/opencode/src/cli/cmd/tui/routes/session/index.tsx:576-584`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/cli/cmd/tui/routes/session/index.tsx#L576-L584)
```typescript
{
  title: "Toggle session scrollbar",
  value: "session.toggle.scrollbar",
  keybind: "scrollbar_toggle",
  category: "Session",
  onSelect: (dialog) => {
    setShowScrollbar((prev) => !prev)
    dialog.clear()
  },
},
```

### Scrollbox Configuration

**Code Reference**: [`packages/opencode/src/cli/cmd/tui/routes/session/index.tsx:979-995`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/cli/cmd/tui/routes/session/index.tsx#L979-L995)
```tsx
<scrollbox
  ref={(r) => (scroll = r)}
  viewportOptions={{
    paddingRight: showScrollbar() ? 1 : 0,
  }}
  verticalScrollbarOptions={{
    paddingLeft: 1,
    visible: showScrollbar(),
    trackOptions: {
      backgroundColor: theme.backgroundElement,
      foregroundColor: theme.border,
    },
  }}
  stickyScroll={true}
  stickyStart="bottom"
  flexGrow={1}
  scrollAcceleration={scrollAcceleration()}
>
```

---

# journal - Web App Scroll Handling

**Research Direction**: How does scrolling work in the web application?

**Findings**:

### createAutoScroll Hook

The web app uses a custom `createAutoScroll` hook for managing chat scroll behavior:

**Code Reference**: [`packages/ui/src/hooks/create-auto-scroll.tsx:12-244`](https://github.com/anomalyco/opencode/blob/main/packages/ui/src/hooks/create-auto-scroll.tsx#L12-L244)

Key features:
- **Auto-follow mode**: Automatically scrolls to bottom during streaming
- **User scroll detection**: Detects when user scrolls away from bottom
- **Overflow anchor management**: Controls CSS overflow-anchor behavior
- **Threshold detection**: Configurable bottom threshold (default 10px)

```typescript
export function createAutoScroll(options: AutoScrollOptions) {
  // ...
  const threshold = () => options.bottomThreshold ?? 10

  const distanceFromBottom = (el: HTMLElement) => {
    return el.scrollHeight - el.clientHeight - el.scrollTop
  }

  const handleWheel = (e: WheelEvent) => {
    if (e.deltaY >= 0) return
    // If the user is scrolling within a nested scrollable region, don't treat it as leaving "follow bottom" mode
    const nested = target?.closest("[data-scrollable]")
    if (el && nested && nested !== el) return
    stop()
  }
  // ...
}
```

### Wheel Delta Normalization

**Code Reference**: [`packages/app/src/pages/session/message-gesture.ts:1-21`](https://github.com/anomalyco/opencode/blob/main/packages/app/src/pages/session/message-gesture.ts#L1-L21)
```typescript
export const normalizeWheelDelta = (input: { deltaY: number; deltaMode: number; rootHeight: number }) => {
  if (input.deltaMode === 1) return input.deltaY * 40  // DOM_DELTA_LINE
  if (input.deltaMode === 2) return input.deltaY * input.rootHeight  // DOM_DELTA_PAGE
  return input.deltaY  // DOM_DELTA_PIXEL
}

export const shouldMarkBoundaryGesture = (input: {
  delta: number
  scrollTop: number
  scrollHeight: number
  clientHeight: number
}) => {
  const max = input.scrollHeight - input.clientHeight
  if (max <= 1) return true
  if (!input.delta) return false

  if (input.delta < 0) return input.scrollTop + input.delta <= 0

  const remaining = max - input.scrollTop
  return input.delta > remaining
}
```

### Scroll Spy for Message Tracking

**Code Reference**: [`packages/app/src/pages/session/scroll-spy.ts:61-275`](https://github.com/anomalyco/opencode/blob/main/packages/app/src/pages/session/scroll-spy.ts#L61-L275)

The scroll spy tracks which message is currently visible:
- Uses IntersectionObserver for visibility detection
- Falls back to offset-based calculation when IO unavailable
- Uses ResizeObserver and MutationObserver for layout change detection
- Binary search for efficient offset ID lookup

---

# journal - File Structure Review

**Research Direction**: Where is scroll/mouse configuration implemented?

**Findings**:

```
opencode/
├── packages/
│   ├── opencode/src/
│   │   ├── config/
│   │   │   └── config.ts              # All config options:
│   │   │                               #   - scroll_speed (line 920)
│   │   │                               #   - scroll_acceleration (line 921)
│   │   │                               #   - scrollbar_toggle (line 768)
│   │   │                               #   - messages_page_* (line 785-803)
│   │   │
│   │   ├── cli/cmd/tui/
│   │   │   ├── routes/session/
│   │   │   │   └── index.tsx          # TUI scroll implementation:
│   │   │   │                           #   - CustomSpeedScroll class (line 84)
│   │   │   │                           #   - scrollAcceleration memo (line 166)
│   │   │   │                           #   - Scroll commands (line 596-730)
│   │   │   │                           #   - scrollbox component (line 979)
│   │   │   │
│   │   │   ├── event.ts               # TUI event definitions
│   │   │   ├── app.tsx                # Main TUI app
│   │   │   └── component/
│   │   │       ├── textarea-keybindings.ts
│   │   │       └── prompt/
│   │   │           └── autocomplete.tsx
│   │   │
│   │   ├── server/routes/
│   │   │   └── tui.ts                 # TUI API routes for scroll commands
│   │   │
│   │   └── util/
│   │       └── keybind.ts             # Keybind parsing
│   │
│   ├── app/src/pages/session/
│   │   ├── message-timeline.tsx       # Message scroll container
│   │   ├── message-gesture.ts         # Wheel delta normalization
│   │   ├── scroll-spy.ts              # Scroll position tracking
│   │   ├── use-session-hash-scroll.ts # Hash-based scroll navigation
│   │   └── file-tab-scroll.ts         # Tab list horizontal scroll
│   │
│   ├── ui/src/hooks/
│   │   └── create-auto-scroll.tsx     # Auto-scroll hook for web
│   │
│   └── sdk/js/src/
│       └── gen/types.gen.ts           # Generated SDK types
```

---

# journal - API Surfaces

**Research Direction**: What configuration API surfaces are available?

**Findings**:

### OpenCode Config Format

Primary user interface via `~/.config/opencode/opencode.json` or project `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",

  "tui": {
    "scroll_speed": 3,
    "scroll_acceleration": {
      "enabled": false
    },
    "diff_style": "auto"
  },

  "keybinds": {
    "leader": "ctrl+x",
    "scrollbar_toggle": "ctrl+s",
    "messages_page_up": "pageup,ctrl+alt+b",
    "messages_page_down": "pagedown,ctrl+alt+f",
    "messages_line_up": "ctrl+alt+y",
    "messages_line_down": "ctrl+alt+e",
    "messages_half_page_up": "ctrl+alt+u",
    "messages_half_page_down": "ctrl+alt+d",
    "messages_first": "ctrl+g,home",
    "messages_last": "ctrl+alt+g,end"
  }
}
```

### TUI Event Bus

**Code Reference**: [`packages/opencode/src/cli/cmd/tui/event.ts:5-48`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/cli/cmd/tui/event.ts#L5-L48)
```typescript
export const TuiEvent = {
  CommandExecute: BusEvent.define(
    "tui.command.execute",
    z.object({
      command: z.union([
        z.enum([
          "session.page.up",
          "session.page.down",
          "session.line.up",
          "session.line.down",
          "session.half.page.up",
          "session.half.page.down",
          "session.first",
          "session.last",
          // ...
        ]),
        z.string(),
      ]),
    }),
  ),
}
```

### Server API for Scroll Commands

**Code Reference**: [`packages/opencode/src/server/routes/tui.ts:267-288`](https://github.com/anomalyco/opencode/blob/main/packages/opencode/src/server/routes/tui.ts#L267-L288)
```typescript
.post("/execute-command", async (c) => {
  const command = c.req.valid("json").command
  await Bus.publish(TuiEvent.CommandExecute, {
    command: {
      messages_page_up: "session.page.up",
      messages_page_down: "session.page.down",
      messages_line_up: "session.line.up",
      messages_line_down: "session.line.down",
      messages_half_page_up: "session.half.page.up",
      messages_half_page_down: "session.half.page.down",
      messages_first: "session.first",
      messages_last: "session.last",
    }[command],
  })
  return c.json(true)
})
```

---

# journal - Examples of Use

### Custom Scroll Speed

```json
{
  "tui": {
    "scroll_speed": 5
  }
}
```

Scrolls 5 lines per tick in the TUI.

### Enable macOS-style Scroll Acceleration

```json
{
  "tui": {
    "scroll_acceleration": {
      "enabled": true
    }
  }
}
```

Enables smooth, momentum-based scrolling (macOS-style).

### Custom Keybindings for Scroll

```json
{
  "keybinds": {
    "messages_page_up": "ctrl+u",
    "messages_page_down": "ctrl+d",
    "messages_first": "gg",
    "messages_last": "G",
    "scrollbar_toggle": "ctrl+b"
  }
}
```

Vim-style navigation bindings.

### Leader-based Scroll Bindings

```json
{
  "keybinds": {
    "leader": "space",
    "messages_page_up": "<leader>k",
    "messages_page_down": "<leader>j"
  }
}
```

---

# journal - Summary and Reference Links

## What OpenCode Provides

| Feature | Support Level |
|---------|---------------|
| Scroll speed adjustment (TUI) | Via `tui.scroll_speed` |
| Scroll acceleration (TUI) | Via `tui.scroll_acceleration.enabled` |
| Scroll direction inversion | **Not available** |
| Keyboard scroll bindings | Extensive: page, line, half-page, first/last, next/prev |
| Scrollbar toggle (TUI) | Via `scrollbar_toggle` keybind |
| Auto-follow chat (Web) | Via `createAutoScroll` hook |
| Message tracking (Web) | Via scroll spy with IntersectionObserver |
| Nested scrollable regions | Via `data-scrollable` attribute |

## What OpenCode Does NOT Provide

- **Natural scroll / direction inversion** configuration
- **Mouse wheel binding** to arbitrary actions (keyboard only)
- **Web app scroll speed** configuration (browser-controlled)
- **Per-device scroll configuration** (global settings only)
- **Scroll momentum customization** (only on/off for acceleration)

## Reference Links

- **Official Website**: https://opencode.ai
- **GitHub Repository**: https://github.com/anomalyco/opencode
- **Configuration Docs**: https://opencode.ai/docs/config

---

## Discussion Questions

1. **No natural scroll option**: Unlike terminal emulators (Kitty, Ghostty) or window managers (Niri), OpenCode doesn't expose scroll direction configuration. Is this acceptable since scroll is primarily keyboard-driven in the TUI?

2. **TUI-only scroll config**: The `scroll_speed` and `scroll_acceleration` options only affect the TUI. Should the web app have similar configuration options?

3. **MacOSScrollAccel external dependency**: The acceleration implementation comes from OpenTUI. How much control does OpenCode actually have over scroll behavior?

4. **No wheel event binding**: Unlike WezTerm which allows binding wheel to actions, OpenCode's wheel handling is fixed (auto-scroll detection). Would custom wheel bindings be useful?

5. **Scroll speed default of 3**: Is this a good default? Terminal emulators like Ghostty use different defaults for precision vs discrete devices.

## Decision Points

1. **For smooth TUI scrolling**: Enable `tui.scroll_acceleration.enabled` for macOS-style momentum scrolling

2. **For faster/slower TUI scroll**: Adjust `tui.scroll_speed` (default 3)

3. **For scrollbar visibility**: Bind `scrollbar_toggle` to a key or use command palette

4. **For vim-style navigation**: Configure `messages_page_up`, `messages_page_down`, `messages_first`, `messages_last` keybinds

5. **For web app scroll**: No configuration available - relies on browser/OS settings

---

# journal - Investigation Process

## Initial Exploration

1. Cloned opencode repository from https://github.com/anomalyco/opencode
2. Identified TypeScript/Bun as primary stack with SolidJS for UI
3. Located main config file at `packages/opencode/src/config/config.ts`

## Configuration Discovery

1. Searched for `scroll` and `wheel` patterns in TypeScript files
2. Found `tui.scroll_speed` and `tui.scroll_acceleration` in config schema
3. Found `scrollbar_toggle` keybind (default: `none`)
4. Found extensive keyboard scroll keybinds: page, line, half-page, first/last

## TUI Implementation

1. Located TUI session at `packages/opencode/src/cli/cmd/tui/routes/session/index.tsx`
2. Found `CustomSpeedScroll` class implementing `ScrollAcceleration` interface
3. Found `MacOSScrollAccel` from OpenTUI for acceleration mode
4. Found `ScrollBoxRenderable` with `scrollAcceleration` prop

## Web App Implementation

1. Located auto-scroll hook at `packages/ui/src/hooks/create-auto-scroll.tsx`
2. Found wheel event handling in `message-timeline.tsx`
3. Found scroll spy implementation for message tracking
4. Found wheel delta normalization in `message-gesture.ts`

## Event System

1. Found TUI events in `packages/opencode/src/cli/cmd/tui/event.ts`
2. Found server routes for scroll commands in `packages/opencode/src/server/routes/tui.ts`
3. Found keybind parsing in `packages/opencode/src/util/keybind.ts`

## Key Findings

1. OpenCode has **excellent keyboard scroll bindings** with granular control
2. **TUI scroll configuration** is well-designed with speed and acceleration options
3. **Web app scroll** has no configuration - relies on browser behavior
4. **No natural scroll** or direction inversion option anywhere
5. **No mouse wheel binding** capability - fixed behavior
