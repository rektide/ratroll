# Ghostty Terminal Mousewheel and Scrolling Configuration

## Overview

Ghostty is a fast, feature-rich terminal emulator written in Zig by Mitchell Hashimoto. This document explores the mousewheel/scrolling controls, velocity, and scrollback configuration options available in Ghostty.

---

# journal - Tech Stack Review

**Research Direction**: Understanding the underlying systems that enable scroll/mouse configuration in Ghostty.

**Findings**:

Ghostty's input handling stack consists of:

| Component | Purpose |
|-----------|---------|
| **Zig** | Primary language; type-safe config system with compile-time validation |
| **GTK4/libadwaita** | Linux UI framework; scroll event handling via GTK signals |
| **AppKit/SwiftUI** | macOS UI framework; native NSScrollView for scrollbar integration |
| **xev** | Cross-platform event loop; timer-based selection scrolling |
| **Config.zig** | Declarative config with rich type definitions and CLI parsing |

**Key Source Files**:
- [`src/config/Config.zig`](https://github.com/ghostty-org/ghostty/blob/main/src/config/Config.zig) - Config struct with scroll-related options
- [`src/input/Binding.zig`](https://github.com/ghostty-org/ghostty/blob/main/src/input/Binding.zig) - Action definitions (scroll_page_up, scroll_page_down, etc.)
- [`src/Surface.zig`](https://github.com/ghostty-org/ghostty/blob/main/src/Surface.zig) - Mouse scroll event handling, alternate scroll mode
- [`src/terminal/Terminal.zig`](https://github.com/ghostty-org/ghostty/blob/main/src/terminal/Terminal.zig) - ScrollViewport enum, scrollViewport method
- [`src/terminal/PageList.zig`](https://github.com/ghostty-org/ghostty/blob/main/src/terminal/PageList.zig) - Scrollbar state structure
- [`src/terminal/modes.zig`](https://github.com/ghostty-org/ghostty/blob/main/src/terminal/modes.zig) - mouse_alternate_scroll mode (DEC 1007)
- [`src/apprt/gtk/class/surface_scrolled_window.zig`](https://github.com/ghostty-org/ghostty/blob/main/src/apprt/gtk/class/surface_scrolled_window.zig) - GTK scrollbar wrapper
- [`macos/Sources/Ghostty/Surface View/SurfaceScrollView.swift`](https://github.com/ghostty-org/ghostty/blob/main/macos/Sources/Ghostty/Surface%20View/SurfaceScrollView.swift) - macOS native scrollbar

---

# journal - Scroll Speed/Velocity Configuration

**Research Direction**: What controls does Ghostty provide for adjusting scroll speed/velocity?

**Findings**:

Ghostty provides **device-type-specific scroll multipliers**:

### mouse-scroll-multiplier

```
mouse-scroll-multiplier = 3
mouse-scroll-multiplier = precision:1,discrete:3
```

**Behavior**:
- Controls how much scroll distance is applied per wheel event
- Supports separate multipliers for precision (trackpad) vs discrete (wheel) devices
- Prefix `precision:` or `discrete:` to set device-specific values
- Comma-separated for both: `precision:0.5,discrete:5`
- Clamped to range [0.01, 10,000]
- Default: `precision:1, discrete:3`

**Code Reference**: [`src/config/Config.zig:8611-8711`](https://github.com/ghostty-org/ghostty/blob/main/src/config/Config.zig#L8611-L8711)
```zig
pub const MouseScrollMultiplier = struct {
    precision: f64 = 1,
    discrete: f64 = 3,

    pub fn parseCLI(self: *Self, alloc: Allocator, input_: ?[]const u8) !void {
        // Parse "precision:N,discrete:M" or bare value for both
    }
}
```

**Scroll Processing** ([`src/Surface.zig:3393-3414`](https://github.com/ghostty-org/ghostty/blob/main/src/Surface.zig#L3393-L3414)):
```zig
const yoff_adjusted: f64 = if (scroll_mods.precision)
    yoff * self.config.mouse_scroll_multiplier.precision
else yoff_adjusted: {
    // Round out the yoff to an absolute minimum of 1
    const yoff_max: f64 = if (yoff > 0)
        @max(yoff, 1)
    else
        @min(yoff, -1);

    break :yoff_adjusted yoff_max * cell_size * self.config.mouse_scroll_multiplier.discrete;
};
```

---

# journal - Scroll Direction (Natural Scrolling)

**Research Direction**: Can scroll direction be inverted (natural scrolling)?

**Findings**:

**No dedicated natural scroll option exists in Ghostty.**

Unlike Kitty (negative multipliers) or Niri (`natural-scroll` boolean), Ghostty does not support inverting scroll direction through configuration.

Platform-specific behavior:
- Relies on OS-level natural scroll settings
- macOS: Respects system preferences
- Linux (GTK): Uses compositor/desktop settings

This is a notable gap compared to other terminals. The multiplier is always positive; there's no mechanism to invert direction.

---

# journal - Mousewheel Bindings/Actions

**Research Direction**: Can mouse wheel be bound to actions?

**Findings**:

**No direct mouse wheel binding support.**

Ghostty's keybind system (`keybind = trigger=action`) supports keyboard keys but not mouse wheel events. The wheel behavior is controlled via:
1. `mouse-scroll-multiplier` for scroll speed
2. Built-in alternate scroll mode (cursor key emulation)

### Available Scroll Actions

| Action | Description |
|--------|-------------|
| `scroll_to_top` | Scroll to top of scrollback |
| `scroll_to_bottom` | Scroll to bottom (active area) |
| `scroll_to_selection` | Scroll to make selection visible |
| `scroll_to_row:N` | Scroll to absolute row N |
| `scroll_page_up` | Scroll up one page |
| `scroll_page_down` | Scroll down one page |
| `scroll_page_fractional:F` | Scroll by fraction of page (positive=down, negative=up) |
| `scroll_page_lines:N` | Scroll by N lines (positive=down, negative=up) |
| `jump_to_prompt:N` | Jump N prompts (requires shell integration) |

**Code Reference**: [`src/input/Binding.zig:420-451`](https://github.com/ghostty-org/ghostty/blob/main/src/input/Binding.zig#L420-L451)
```zig
scroll_to_bottom,
scroll_to_selection,
scroll_to_row: usize,
scroll_page_up,
scroll_page_down,
scroll_page_fractional: f32,
scroll_page_lines: i16,
```

### ScrollToViewport Enum

**Code Reference**: [`src/terminal/Terminal.zig:1616-1634`](https://github.com/ghostty-org/ghostty/blob/main/src/terminal/Terminal.zig#L1616-L1634)
```zig
pub const ScrollViewport = union(enum) {
    top,
    bottom,
    delta: isize,
};

pub fn scrollViewport(self: *Terminal, behavior: ScrollViewport) !void {
    self.screens.active.scroll(switch (behavior) {
        .top => .{ .top = {} },
        .bottom => .{ .active = {} },
        .delta => |delta| .{ .delta_row = delta },
    });
}
```

---

# journal - Scrollback Buffer Configuration

**Research Direction**: What scrollback buffer controls exist?

**Findings**:

### scrollback-limit

```
scrollback-limit = 10000000  # 10MB (default)
```

**Behavior**:
- Size of scrollback buffer in **bytes**, not lines
- Includes both visible screen and history
- Oldest lines removed when limit reached
- Scrollback allocated lazily up to limit
- Per-terminal surface, not global
- **No unlimited scrollback option** (planned future feature)

**Code Reference**: [`src/config/Config.zig:1306-1325`](https://github.com/ghostty-org/ghostty/blob/main/src/config/Config.zig#L1306-L1325)
```zig
/// The size of the scrollback buffer in bytes. This also includes the active
/// screen. No matter what this is set to, enough memory will always be
/// allocated for the visible screen and anything leftover is the limit for
/// the scrollback.
@"scrollback-limit": usize = 10_000_000, // 10MB
```

---

# journal - Scrollbar Configuration

**Research Direction**: What scrollbar options are available?

**Findings**:

### scrollbar

```
scrollbar = system  # Options: system, never
```

| Value | Behavior |
|-------|----------|
| `system` | Respect OS scrollbar behavior settings (default) |
| `never` | Never show scrollbar |

**Important Limitations**:
- **macOS only currently** - GTK scrollbar support is minimal
- On macOS, uses native NSScrollView with overlay scrollers
- GTK uses GtkScrolledWindow with automatic policy

**Code Reference**: [`src/config/Config.zig:1327-1343`](https://github.com/ghostty-org/ghostty/blob/main/src/config/Config.zig#L1327-L1343)
```zig
/// Control when the scrollbar is shown to scroll the scrollback buffer.
/// Valid values:
///   * `system` - Respect the system settings for when to show scrollbars.
///   * `never` - Never show a scrollbar.
scrollbar: Scrollbar = .system,
```

**Scrollbar Type** ([`src/config/Config.zig:9697-9700`](https://github.com/ghostty-org/ghostty/blob/main/src/config/Config.zig#L9697-L9700)):
```zig
pub const Scrollbar = enum {
    system,
    never,
};
```

### Scrollbar State Structure

**Code Reference**: [`src/terminal/PageList.zig:2901-2945`](https://github.com/ghostty-org/ghostty/blob/main/src/terminal/PageList.zig#L2901-L2945)
```zig
pub const Scrollbar = struct {
    /// The maximum value for the viewport (total scrollback rows)
    max: usize,
    /// The current viewport value (top visible row in scrollback)
    viewport: usize,
    /// The height of the visible portion in rows
    height: usize,

    pub const zero: Scrollbar = .{
        .max = 0,
        .viewport = 0,
        .height = 0,
    };
};
```

---

# journal - Scroll-to-Bottom Behavior

**Research Direction**: When does the terminal scroll to bottom?

**Findings**:

### scroll-to-bottom

```
scroll-to-bottom = keystroke  # Default: keystroke, no-output
```

**Options**:
- `keystroke` - Scroll to bottom when user types (default: enabled)
- `output` - Scroll to bottom when new output arrives (default: disabled)

Prefix with `no-` to disable: `scroll-to-bottom = no-keystroke`

**Code Reference**: [`src/config/Config.zig:855-869`](https://github.com/ghostty-org/ghostty/blob/main/src/config/Config.zig#L855-L869)
```zig
/// When to scroll the surface to the bottom.
/// Available options:
/// - `keystroke` Scroll to bottom when user presses a key
/// - `output` Scroll to bottom if there is new data to display
@"scroll-to-bottom": ScrollToBottom = .default,
```

**Type Definition** ([`src/config/Config.zig:9702-9708`](https://github.com/ghostty-org/ghostty/blob/main/src/config/Config.zig#L9702-L9708)):
```zig
pub const ScrollToBottom = packed struct {
    keystroke: bool = true,
    output: bool = false,

    pub const default: ScrollToBottom = .{};
};
```

---

# journal - Alternate Buffer Scroll Behavior

**Research Direction**: How does scrolling work in alternate buffer (full-screen apps)?

**Findings**:

When an application activates the Alternate Screen Buffer (vim, less, tmux):

1. **If mouse reporting is enabled**: Scroll events encoded and sent to application
2. **If mouse reporting is NOT enabled but alternate scroll mode is on**: Cursor key emulation
3. **Otherwise**: Normal viewport scroll (unusual in alt screen)

### mouse_alternate_scroll Mode (DEC 1007)

**Code Reference**: [`src/terminal/modes.zig:218`](https://github.com/ghostty-org/ghostty/blob/main/src/terminal/modes.zig#L218)
```zig
.{ .name = "mouse_alternate_scroll", .value = 1007, .default = true },
```

### Alternate Scroll Implementation

**Code Reference**: [`src/Surface.zig:3477-3509`](https://github.com/ghostty-org/ghostty/blob/main/src/Surface.zig#L3477-L3509)
```zig
// If we're in alternate screen with alternate scroll enabled, then
// we convert to cursor keys. This only happens if we're:
// (1) alt screen (2) no explicit mouse reporting and (3) alt scroll mode enabled
if (self.io.terminal.screens.active_key == .alternate and
    self.io.terminal.flags.mouse_event == .none and
    self.io.terminal.modes.get(.mouse_alternate_scroll))
{
    if (y.delta != 0) {
        const seq = if (self.io.terminal.modes.get(.cursor_keys)) seq: {
            break :seq switch (y.direction()) {
                .up_right => "\x1bOA",  // Application cursor mode
                .down_left => "\x1bOB",
            };
        } else seq: {
            break :seq switch (y.direction()) {
                .up_right => "\x1b[A",  // Normal cursor mode
                .down_left => "\x1b[B",
            };
        };
        for (0..y.magnitude()) |_| {
            self.queueIo(.{ .write_stable = seq }, .locked);
        }
    }
    return;
}
```

---

# journal - Mouse Reporting Configuration

**Research Direction**: How can mouse reporting be controlled?

**Findings**:

### mouse-reporting

```
mouse-reporting = true  # Default
```

- When enabled, terminal applications can request mouse events
- When disabled, mouse events never sent to applications
- Can be toggled at runtime with `toggle_mouse_reporting` action

**Code Reference**: [`src/config/Config.zig:898-908`](https://github.com/ghostty-org/ghostty/blob/main/src/config/Config.zig#L898-L908)
```zig
/// Enable or disable mouse reporting. When set to `false`, mouse events will
/// not be reported to terminal applications even if they request it.
@"mouse-reporting": bool = true,
```

### mouse-shift-capture

```
mouse-shift-capture = false  # Default
```

Controls whether shift key is sent with mouse events or used to extend selection:
- `false` - Shift extends selection (default)
- `true` - Shift sent with mouse protocol
- `always` / `never` - Prevent application override

**Code Reference**: [`src/config/Config.zig:871-896`](https://github.com/ghostty-org/ghostty/blob/main/src/config/Config.zig#L871-L896)

### mouse-hide-while-typing

```
mouse-hide-while-typing = false  # Default
```

Hides mouse cursor when typing; shows again on mouse movement.

---

# journal - Default Keybindings for Scrolling

**Research Direction**: What are the default scroll keybindings?

**Findings**:

### Linux/GTK Defaults

**Code Reference**: [`src/config/Config.zig:6360-6389`](https://github.com/ghostty-org/ghostty/blob/main/src/config/Config.zig#L6360-L6389)

| Key | Modifiers | Action |
|-----|-----------|--------|
| Home | Shift | `scroll_to_top` |
| End | Shift | `scroll_to_bottom` |
| PageUp | Shift | `scroll_page_up` |
| PageDown | Shift | `scroll_page_down` |
| PageUp | Shift+Ctrl | `jump_to_prompt -1` |
| PageDown | Shift+Ctrl | `jump_to_prompt 1` |

### macOS Defaults

**Code Reference**: [`src/config/Config.zig:6560-6593`](https://github.com/ghostty-org/ghostty/blob/main/src/config/Config.zig#L6560-L6593)

| Key | Modifiers | Action |
|-----|-----------|--------|
| Home | Cmd | `scroll_to_top` |
| End | Cmd | `scroll_to_bottom` |
| PageUp | Cmd | `scroll_page_up` |
| PageDown | Cmd | `scroll_page_down` |
| J | Cmd | `scroll_to_selection` (performable) |
| Up | Cmd+Shift | `jump_to_prompt -1` |
| Down | Cmd+Shift | `jump_to_prompt 1` |

---

# journal - File Structure Review

**Research Direction**: Where is scroll/mouse configuration implemented?

**Findings**:

```
ghostty/src/
├── config/
│   └── Config.zig              # All config options:
│                               #   - scrollback-limit (line 1306)
│                               #   - scrollbar (line 1327)
│                               #   - scroll-to-bottom (line 855)
│                               #   - mouse-scroll-multiplier (line 910)
│                               #   - mouse-reporting (line 898)
│                               #   - mouse-shift-capture (line 871)
│                               #   - mouse-hide-while-typing (line 849)
│
├── input/
│   ├── Binding.zig             # Action definitions:
│   │                           #   - scroll_page_up/down (line 430-433)
│   │                           #   - scroll_page_fractional (line 442)
│   │                           #   - scroll_page_lines (line 451)
│   │                           #   - scroll_to_top/bottom (line 418-420)
│   │                           #   - jump_to_prompt (line 490)
│   │                           #   - toggle_mouse_reporting (line 741)
│   └── command.zig             # Default keybinding setup
│
├── terminal/
│   ├── Terminal.zig            # ScrollViewport (line 1616)
│   ├── PageList.zig            # Scrollbar struct (line 2901)
│   ├── modes.zig               # mouse_alternate_scroll (line 218)
│   └── Screen.zig              # Scroll operations
│
├── apprt/
│   ├── Surface.zig             # Mouse scroll handling (line 3380-3547)
│   └── gtk/class/
│       └── surface_scrolled_window.zig  # GTK scrollbar wrapper
│
├── termio/
│   ├── message.zig             # scroll_viewport message
│   ├── Thread.zig              # Selection scroll timer
│   └── Termio.zig              # scrollViewport method
│
└── Surface.zig                 # Main surface scroll handling

macos/Sources/Ghostty/Surface View/
├── SurfaceScrollView.swift     # Native NSScrollView wrapper
├── SurfaceView_AppKit.swift    # scrollWheel handler (line 986)
└── SurfaceView.swift           # SwiftUI integration
```

---

# journal - API Surfaces

**Research Direction**: What configuration API surfaces are available?

**Findings**:

### Ghostty Config Format

Primary user interface via `~/.config/ghostty/config`:

```
# Scroll speed
mouse-scroll-multiplier = precision:1,discrete:3

# Scrollbar
scrollbar = system                    # system or never

# Scrollback
scrollback-limit = 10000000           # bytes

# Scroll behavior
scroll-to-bottom = keystroke          # keystroke, output

# Mouse
mouse-reporting = true
mouse-shift-capture = false
mouse-hide-while-typing = false

# Keybindings for scrolling (Linux)
keybind = shift+home=scroll_to_top
keybind = shift+end=scroll_to_bottom
keybind = shift+page_up=scroll_page_up
keybind = shift+page_down=scroll_page_down
keybind = shift+ctrl+page_up=jump_to_prompt:-1
keybind = shift+ctrl+page_down=jump_to_prompt:1

# Fractional scrolling
keybind = ctrl+up=scroll_page_lines:-3
keybind = ctrl+down=scroll_page_lines:3
keybind = alt+page_up=scroll_page_fractional:-0.5
keybind = alt+page_down=scroll_page_fractional:0.5

# Toggle mouse reporting
keybind = ctrl+shift+m=toggle_mouse_reporting
```

---

# journal - Summary and Reference Links

## What Ghostty Provides

| Feature | Support Level |
|---------|---------------|
| Scroll speed adjustment | Via `mouse-scroll-multiplier` (precision/discrete) |
| Scroll direction inversion | **Not available** |
| Wheel event binding | **Not available** |
| Scrollbar | Limited: macOS only, `system`/`never` options |
| Scrollback buffer | Size in bytes via `scrollback-limit` |
| Shell integration scroll | `jump_to_prompt` with OSC 133 |
| Keyboard scroll actions | Line, page, fractional, top, bottom, row |
| Mouse reporting toggle | Via `toggle_mouse_reporting` action |
| Alternate scroll mode | Native DEC 1007 support |
| Selection scroll | Timer-based auto-scroll during drag |

## What Ghostty Does NOT Provide

- **Natural scroll / direction inversion** configuration
- **Direct mouse wheel binding** to arbitrary actions
- **Per-device scroll configuration** (global settings only)
- **GTK scrollbar** (macOS only currently)
- **Unlimited scrollback** (planned future feature)
- **Scroll acceleration** (scroll faster = scroll more)

## Reference Links

- **Official Documentation**: https://ghostty.org
- **GitHub Repository**: https://github.com/ghostty-org/ghostty
- **Configuration Reference**: https://ghostty.org/docs/config/reference

---

## Discussion Questions

1. **No natural scroll option**: Unlike Kitty (negative multipliers) or Niri (`natural-scroll`), Ghostty has no way to invert scroll direction. Is this a deliberate simplicity choice or a missing feature?

2. **Bytes-based scrollback limit**: Ghostty uses bytes instead of lines for scrollback. This is memory-predictable but makes it harder for users to estimate how much history they're keeping. Is this the right tradeoff?

3. **Device-specific multipliers**: Ghostty's `precision:`/`discrete:` prefixes for scroll multipliers is more nuanced than Kitty's approach. Is this complexity worth it?

4. **GTK scrollbar limitation**: Scrollbar is macOS-only. Is this a technical limitation of GTK or just not implemented?

5. **No wheel binding**: Unlike WezTerm which allows binding wheel to arbitrary actions, Ghostty's wheel behavior is multiplier-only. Would custom wheel bindings be useful?

## Decision Points

1. **For trackpad users**: Use `mouse-scroll-multiplier = precision:0.5` if scrolling feels too fast

2. **For gaming mice** with free-spinning wheels: Lower discrete multiplier to prevent excessive scrolling

3. **For natural scrolling**: Currently not possible - configure at OS level

4. **For large scrollback**: Increase `scrollback-limit` (in bytes, ~100 bytes per line for ASCII)

5. **For alternate buffer apps** (vim, less): Ensure `mouse_alternate_scroll` mode is enabled (default)

---

# journal - Investigation Process

## Initial Exploration

1. Cloned ghostty repository from https://github.com/ghostty-org/ghostty
2. Identified Zig as primary language with GTK (Linux) and AppKit (macOS) backends
3. Located main config file at `src/config/Config.zig`

## Configuration Discovery

1. Searched for `scroll` and `wheel` patterns in Zig files
2. Found `mouse-scroll-multiplier` with precision/discrete variants
3. Found `scrollback-limit` using bytes (not lines)
4. Found `scrollbar` enum with system/never options (macOS only)
5. Found `scroll-to-bottom` packed struct for keystroke/output behavior

## Scroll Actions

1. Located action definitions in `src/input/Binding.zig`
2. Found scroll_page_up/down, scroll_page_fractional, scroll_page_lines
3. Found jump_to_prompt for shell integration
4. Found scroll_to_selection and scroll_to_row

## Implementation Details

1. Traced scroll event flow through `Surface.zig:mouseScroll`
2. Found alternate scroll mode handling (DEC 1007)
3. Found ScrollViewport enum in Terminal.zig
4. Found Scrollbar state struct in PageList.zig
5. Found platform-specific implementations in apprt/

## Platform Differences

1. macOS uses native NSScrollView with full scrollbar support
2. GTK uses GtkScrolledWindow but scrollbar config is limited
3. Both platforms use same core scroll logic in Zig
