# ratroll Research: Mousewheel/Scroll Configuration Across Applications

> Summary of scroll/mousewheel configuration capabilities across window managers, terminals, and IDEs.

---

# journal - Research Overview

**Research Direction**: Understand how different applications handle mousewheel/scroll configuration to identify patterns, gaps, and opportunities for a unified scroll configuration tool.

**Topics Researched**:
1. [Niri](./niri.md) - Wayland compositor
2. [Kitty](./kitty.md) - GPU-accelerated terminal
3. [WezTerm](./wezterm.md) - GPU-accelerated terminal
4. [Ghostty](./ghostty.md) - Zig-based terminal
5. [OpenCode](./opencode.md) - AI-powered IDE

---

# Feature Comparison Matrix

| Feature | Niri | Kitty | WezTerm | Ghostty | OpenCode |
|---------|------|-------|---------|---------|----------|
| **Scroll Speed Multiplier** | `scroll-factor` (device + per-window) | `wheel_scroll_multiplier`, `touch_scroll_multiplier` | Limited (alternate buffer only) | `mouse-scroll-multiplier` (precision/discrete) | `scroll_speed` (TUI only) |
| **Natural Scroll Toggle** | `natural-scroll` boolean | Negative multiplier | Not available | Not available | Not available |
| **Per-Device Settings** | Planned (all mice share settings) | Single settings | Single settings | Single settings | N/A |
| **Wheel Key Bindings** | Yes, with `cooldown-ms` | Scroll actions only | Yes, via `mouse_bindings` | Not available | Not available |
| **Scroll Acceleration** | Not available | `momentum_scroll` (Wayland) | Not available | Not available | `scroll_acceleration.enabled` (TUI) |
| **Hi-Res Scroll Support** | Full (v120 protocol) | Full | Yes | Yes | N/A |
| **Scrollbar Config** | N/A | 15+ options | `enable_scroll_bar` | macOS only | Toggle keybind |
| **Config Format** | KDL | conf | Lua | Custom | JSON/JSONC |

---

# journal - Common Patterns

## 1. Scroll Speed Control

All applications provide some form of scroll speed adjustment, but the approach varies:

**Multiplier-based** (Kitty, Ghostty, Niri):
- Apply a numeric multiplier to scroll delta
- Kitty: `wheel_scroll_multiplier 5.0`
- Ghostty: `mouse-scroll-multiplier = precision:1,discrete:3`
- Niri: `scroll-factor 2.0`

**Fixed speed** (WezTerm, OpenCode):
- WezTerm: Only for alternate buffer (`alternate_buffer_wheel_scroll_speed`)
- OpenCode: Fixed `scroll_speed` lines per tick

## 2. Natural Scroll Direction

Only Niri and Kitty support direction inversion:

| App | Approach | Config |
|-----|----------|--------|
| Niri | Boolean toggle | `natural-scroll` |
| Kitty | Negative multiplier | `wheel_scroll_multiplier -5.0` |
| WezTerm | None | Relies on OS/compositor |
| Ghostty | None | Relies on OS |
| OpenCode | None | N/A |

## 3. Device Type Awareness

Ghostty and Kitty distinguish between precision (trackpad) and discrete (wheel) devices:

- **Ghostty**: Separate multipliers via `precision:` and `discrete:` prefixes
- **Kitty**: Separate `wheel_scroll_multiplier` vs `touch_scroll_multiplier`

## 4. High-Resolution Scrolling

Modern scroll wheels (Logitech MX, etc.) provide sub-tick scroll events:

- **Niri**: Full v120 protocol support, accumulated via `ScrollTracker`
- **Kitty**: Pixel scrolling via `pixel_scroll yes`
- **WezTerm**: Handles smooth deltas
- **Ghostty**: Precision vs discrete distinction

---

# journal - Identified Gaps

## 1. No Unified Configuration

Each application requires its own config file:
- Niri: `~/.config/niri/config.kdl`
- Kitty: `~/.config/kitty/kitty.conf`
- WezTerm: `~/.wezterm.lua`
- Ghostty: `~/.config/ghostty/config`
- OpenCode: `~/.config/opencode/opencode.json`

A unified tool could manage scroll settings across all these.

## 2. Missing Features by Application

| Feature | Niri | Kitty | WezTerm | Ghostty | OpenCode |
|---------|:----:|:-----:|:-------:|:-------:|:--------:|
| Per-device config | Missing | - | - | - | N/A |
| Scroll acceleration | Missing | Wayland only | Missing | Missing | TUI only |
| Custom accel curves | Missing | Missing | Missing | Missing | Missing |
| Natural scroll toggle | Supported | Supported (via neg) | Missing | Missing | Missing |
| General scroll multiplier | Supported | Supported | Missing | Supported | TUI only |
| Wheel binding to actions | Supported | Missing | Supported | Missing | Missing |
| Linux scrollbar | N/A | Supported | Supported | Missing | N/A |
| Web app scroll config | N/A | N/A | N/A | N/A | Missing |

## 3. Natural Scroll Inconsistency

Natural scroll settings don't propagate consistently:
- Wayland compositors (Niri) set natural scroll for Wayland-native apps
- X11/XWayland apps use separate settings
- Terminals on X11 have no way to set natural scroll internally

---

# Tech Stack Summary

| App | Language | UI Framework | Config Format |
|-----|----------|--------------|---------------|
| Niri | Rust | Smithay/Wayland | KDL |
| Kitty | Python + C | GLFW | conf |
| WezTerm | Rust | winit/glfw | Lua |
| Ghostty | Zig | GTK4/macOS native | Custom |
| OpenCode | TypeScript | SolidJS + OpenTUI | JSON/JSONC |

---

# Decision Points for ratroll

## 1. Configuration Layer

Where should ratroll operate?

- **Compositor level (Niri)**: Affects all Wayland-native apps
- **Application level**: Per-app config generation
- **libinput level**: System-wide via `libinput configure`

## 2. Target Features

Based on research, these features would provide the most value:

1. **Unified scroll factor**: Set once, apply everywhere
2. **Natural scroll toggle**: Single setting for direction
3. **Per-device profiles**: Different settings for different mice
4. **Application profiles**: Different scroll behavior per app (via window rules)

## 3. Implementation Approach

Options:
1. **Config generator**: Read single ratroll config, write to each app's format
2. **Runtime daemon**: Intercept scroll events, apply transformations
3. **Hybrid**: Generate configs + IPC hooks for supported apps

---

# Reference Links

- [Niri Research](./niri.md)
- [Kitty Research](./kitty.md)
- [WezTerm Research](./wezterm.md)
- [Ghostty Research](./ghostty.md)
- [OpenCode Research](./opencode.md)

## External Resources

- [libinput documentation](https://wayland.freedesktop.org/libinput/doc/latest/)
- [Wayland v120 scroll protocol](https://wayland.app/protocols/pointer-constraints-unstable-v1)
- [Niri Input Configuration](https://niri-wm.github.io/niri/Configuration:-Input)
- [Kitty Scroll Documentation](https://sw.kovidgoyal.net/kitty/conf/#scrolling)
- [WezTerm Mouse Bindings](https://wezfurlong.org/wezterm/config/mouse.html)
- [Ghostty Configuration](https://ghostty.org/docs/config)
