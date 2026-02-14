# Niri Mousewheel and Scrolling Configuration

## Overview

Niri is a scrollable-tiling Wayland compositor written in Rust. This document explores the mousewheel/scrolling controls, velocity, and acceleration configuration options available in Niri.

---

# journal - Tech Stack Review

**Research Direction**: Understanding the underlying systems that enable scroll/mouse configuration in Niri.

**Findings**:

Niri's input handling stack consists of:

| Component | Purpose |
|-----------|---------|
| **libinput** | Linux input device handling library; provides low-level event processing, acceleration profiles, scroll methods |
| **smithay** | Rust Wayland compositor framework; provides abstractions over libinput and Wayland protocols |
| **input crate** (v0.9.1) | Rust bindings for libinput; niri uses features up to libinput 1.21 |
| **KDL config** | Configuration format; human-readable declarative config files |

**Key Source Files**:
- [`niri-config/src/input.rs`](https://github.com/niri-wm/niri/blob/main/niri-config/src/input.rs) - Configuration structures for input devices
- [`src/input/mod.rs`](https://github.com/niri-wm/niri/blob/main/src/input/mod.rs) - Input event handling and libinput settings application
- [`src/input/scroll_tracker.rs`](https://github.com/niri-wm/niri/blob/main/src/input/scroll_tracker.rs) - Accumulates scroll events into discrete ticks
- [`resources/default-config.kdl`](https://github.com/niri-wm/niri/blob/main/resources/default-config.kdl) - Example configuration

---

# journal - Scroll Factor Configuration

**Research Direction**: What controls does niri provide for adjusting scroll speed/velocity?

**Findings**:

Niri provides **two levels** of scroll factor control:

### 1. Device-Level Scroll Factor

Configured per device type in the `input` block:

```kdl
input {
    mouse {
        scroll-factor 2.0                    // Both axes
        // or split:
        scroll-factor horizontal=2.0 vertical=-1.0
    }
    touchpad {
        scroll-factor 1.5
    }
}
```

**Behavior**:
- `scroll-factor` multiplies scroll event values before sending to applications
- Range: 0 to 100 (via `FloatOrInt<0, 100>`)
- Negative values invert direction (separate from `natural-scroll`)
- Default: `1.0` (no modification)
- Horizontal and vertical can be set independently (since v25.08)

### 2. Window-Rule Scroll Factor

Per-window override for scroll speed:

```kdl
window-rule {
    match app-id="some-app"
    scroll-factor 2.0
}
```

This multiplies scroll events **only for that specific window**, combined with device-level factor.

**Code Reference**: [`src/input/mod.rs:3462-3486`](https://github.com/niri-wm/niri/blob/main/src/input/mod.rs#L3462-L3486)

```rust
// Device scroll factor
let device_scroll_factor = match source {
    AxisSource::Wheel => config.input.mouse.scroll_factor,
    AxisSource::Finger => config.input.touchpad.scroll_factor,
    _ => None,
};

// Window-specific scroll factor  
let window_scroll_factor = pointer.current_focus()
    .and_then(|window| window.rules().scroll_factor)
    .unwrap_or(1.);

// Combined: device_factor * window_factor
let (horizontal_factor, vertical_factor) = (
    horizontal_factor * window_scroll_factor,
    vertical_factor * window_scroll_factor,
);
```

---

# journal - Natural Scroll Direction

**Research Direction**: Can scroll direction be inverted (natural scrolling)?

**Findings**:

Yes, via `natural-scroll` flag:

```kdl
input {
    mouse {
        natural-scroll    // Inverts scroll direction
    }
    touchpad {
        natural-scroll    // Often desired for touchpads
    }
    trackpoint {
        natural-scroll
    }
    trackball {
        natural-scroll
    }
}
```

This is passed directly to libinput via `device.config_scroll_set_natural_scroll_enabled()`.

---

# journal - Pointer Acceleration

**Research Direction**: What acceleration controls exist for mouse movement?

**Findings**:

Niri exposes libinput's pointer acceleration settings:

### accel-speed
```kdl
input {
    mouse {
        accel-speed 0.2    // Range: -1.0 to 1.0, default: 0.0
    }
}
```
- `-1.0`: Slowest acceleration
- `0.0`: Default acceleration  
- `1.0`: Fastest acceleration

### accel-profile
```kdl
input {
    mouse {
        accel-profile "flat"  // or "adaptive" (default)
    }
}
```

| Profile | Behavior |
|---------|----------|
| `adaptive` | Pointer speed varies with movement speed (default) |
| `flat` | Constant pointer speed; disables acceleration entirely |

Applied to: mouse, touchpad, trackpoint, trackball

**Code Reference**: [`src/input/mod.rs:4720-4724`](https://github.com/niri-wm/niri/blob/main/src/input/mod.rs#L4720-L4724)

---

# journal - Scroll Method Configuration

**Research Direction**: What scroll methods can be configured?

**Findings**:

```kdl
input {
    mouse {
        scroll-method "no-scroll"  // Disable scrolling
    }
    trackpoint {
        scroll-method "on-button-down"
        scroll-button 273          // Middle button
        scroll-button-lock         // Toggle mode
    }
    touchpad {
        scroll-method "two-finger"  // or "edge"
    }
}
```

| Method | Description |
|--------|-------------|
| `no-scroll` | Disable scroll events entirely |
| `two-finger` | Two-finger scroll (touchpad default) |
| `edge` | Edge scrolling |
| `on-button-down` | Scroll while button held |

Additional options:
- `scroll-button`: Button code for `on-button-down` method
- `scroll-button-lock` (v25.08): Toggle mode instead of hold

---

# journal - High-Resolution Scrolling

**Research Direction**: Does niri support hi-res scroll wheels?

**Findings**:

**Yes, niri has full support for high-resolution scrolling.**

The code uses the Wayland `v120` axis protocol where 120 units = 1 discrete scroll "tick":

**Code Evidence** ([`src/niri.rs:2527-2528`](https://github.com/niri-wm/niri/blob/main/src/niri.rs#L2527-L2528)):
```rust
vertical_wheel_tracker: ScrollTracker::new(120),
horizontal_wheel_tracker: ScrollTracker::new(120),
```

**Processing** ([`src/input/mod.rs:3098-3099`](https://github.com/niri-wm/niri/blob/main/src/input/mod.rs#L3098-L3099)):
```rust
let horizontal_amount_v120 = event.amount_v120(Axis::Horizontal);
let vertical_amount_v120 = event.amount_v120(Axis::Vertical);
```

**Forwarding to clients** ([`src/input/mod.rs:3498-3516`](https://github.com/niri-wm/niri/blob/main/src/input/mod.rs#L3498-L3516)):
```rust
let horizontal_amount_v120 = horizontal_amount_v120.map(|x| x * horizontal_factor);
// ...
if let Some(v120) = horizontal_amount_v120 {
    frame = frame.v120(Axis::Horizontal, v120 as i32);
}
```

**Key Points**:
- Hi-res scroll values are properly received from libinput
- Scroll factors are applied to hi-res values before forwarding
- Both discrete (for legacy) and v120 (for hi-res) are sent to clients
- No configuration needed - always enabled when hardware supports it

---

# journal - Wheel Scroll Key Bindings

**Research Direction**: Can mousewheel be bound to actions?

**Findings**:

Niri supports binding scroll wheel events to compositor actions:

```kdl
binds {
    Mod+WheelScrollDown      cooldown-ms=150 { focus-workspace-down; }
    Mod+WheelScrollUp        cooldown-ms=150 { focus-workspace-up; }
    Mod+Ctrl+WheelScrollDown cooldown-ms=150 { move-column-to-workspace-down; }
    Mod+Ctrl+WheelScrollUp   cooldown-ms=150 { move-column-to-workspace-up; }
    Mod+WheelScrollRight     { focus-column-right; }
    Mod+WheelScrollLeft      { focus-column-left; }
    
    // Touchpad scroll bindings also available:
    // Mod+TouchpadScrollDown { ... }
    // Mod+TouchpadScrollUp   { ... }
}
```

**Features**:
- `cooldown-ms`: Rate-limits how fast binds can trigger (essential for wheel)
- Direction respects `natural-scroll` setting
- Separate triggers for wheel vs touchpad scrolling

**Triggers Available**:
- `WheelScrollUp`, `WheelScrollDown`, `WheelScrollLeft`, `WheelScrollRight`
- `TouchpadScrollUp`, `TouchpadScrollDown`, `TouchpadScrollLeft`, `TouchpadScrollRight`

---

# journal - Scroll Tracker Implementation

**Research Direction**: How does niri accumulate scroll events?

**Findings**:

The `ScrollTracker` ([`src/input/scroll_tracker.rs`](https://github.com/niri-wm/niri/blob/main/src/input/scroll_tracker.rs)) accumulates high-resolution scroll events into discrete ticks:

```rust
pub struct ScrollTracker {
    tick: f64,   // 120 for wheel, 10 for touchpad finger scroll
    last: f64,   // Last scroll amount (for direction change detection)
    acc: f64,    // Accumulated value
}

impl ScrollTracker {
    pub fn accumulate(&mut self, amount: f64) -> i8 {
        // Reset on direction change
        if changed_direction { self.acc = 0.; }
        
        self.acc += amount;
        
        // Return discrete ticks when accumulated >= tick size
        let ticks = (self.acc / self.tick) as i8;
        self.acc %= self.tick;
        ticks
    }
}
```

**Purpose**: For wheel scroll bindings, accumulate hi-res scroll events until they represent a full "click" of the wheel, then trigger the bound action.

---

# journal - File Structure Review

**Research Direction**: Where is scroll/mouse configuration implemented?

**Findings**:

```
niri/
├── niri-config/src/
│   ├── input.rs          # Config structs: Mouse, Touchpad, ScrollFactor, AccelProfile
│   └── window_rule.rs    # Per-window scroll-factor rule
│
├── src/
│   ├── input/
│   │   ├── mod.rs        # Main input handling, scroll factor application, libinput settings
│   │   └── scroll_tracker.rs  # Hi-res to discrete scroll accumulation
│   │
│   ├── window/mod.rs     # ResolvedWindowRules with scroll_factor field
│   └── niri.rs           # ScrollTracker initialization (120 for wheel, 10 for finger)
│
├── resources/
│   └── default-config.kdl  # Example configuration
│
└── docs/wiki/
    └── Configuration:-Input.md  # User-facing documentation
```

---

# journal - API Surfaces

**Research Direction**: What configuration API surfaces are available?

**Findings**:

### KDL Configuration

Primary user interface via `~/.config/niri/config.kdl`:

```kdl
input {
    mouse {
        off                           // Disable device
        natural-scroll                // Invert direction
        accel-speed 0.2               // -1.0 to 1.0
        accel-profile "flat"          // "adaptive" or "flat"
        scroll-factor 2.0             // Speed multiplier
        scroll-factor horizontal=2 vertical=-1  // Split axis
        scroll-method "no-scroll"     // Scroll method
        scroll-button 273             // Button for on-button-down
        scroll-button-lock            // Toggle mode
        left-handed                   // Swap buttons
        middle-emulation              // L+R = middle click
    }
}
```

### Window Rules

Per-window override:

```kdl
window-rule {
    match app-id="firefox"
    scroll-factor 2.0
}
```

### IPC / CLI

Niri's IPC doesn't expose direct scroll factor changes, but config can be reloaded.

---

# journal - Summary and Reference Links

## What Niri Provides

| Feature | Support Level |
|---------|---------------|
| Scroll speed adjustment | Via `scroll-factor` (device + per-window) |
| Scroll direction inversion | Via `natural-scroll` |
| Pointer acceleration speed | Via `accel-speed` |
| Pointer acceleration profile | Via `accel-profile` (adaptive/flat) |
| High-resolution scrolling | Full support via v120 protocol |
| Scroll method selection | `no-scroll`, `two-finger`, `edge`, `on-button-down` |
| Button-based scrolling | `scroll-button` + `scroll-button-lock` |
| Wheel key bindings | Yes, with `cooldown-ms` rate limiting |

## What Niri Does NOT Provide

- Per-device configuration (all mice share same settings) - planned feature
- Custom acceleration curves
- Scroll acceleration (scroll faster = scroll more)
- Per-axis natural scroll (direction inversion is global per device)

## Reference Links

- **Official Wiki**: https://niri-wm.github.io/niri/Configuration:-Input
- **GitHub Repository**: https://github.com/niri-wm/niri
- **Libinput Docs**: https://wayland.freedesktop.org/libinput/doc/latest/
- **Wayland Protocol**: wp_pointer_axis_v120 (hi-res scroll)

---

## Discussion Questions

1. **Per-device config**: Would you need different scroll factors for different mice (e.g., gaming mouse vs productivity mouse)?

2. **Scroll acceleration**: Some users prefer scroll acceleration (scroll faster = page moves faster). Should this be a feature request?

3. **Hi-res threshold**: The 120-unit threshold is standard, but some apps may benefit from configurable sensitivity.

4. **Window-rule granularity**: Currently scroll-factor is per-window; would per-app or per-output be useful?

## Decision Points

1. **For gaming**: Use `accel-profile "flat"` to disable mouse acceleration for consistent aiming
2. **For productivity**: Default `adaptive` acceleration + appropriate `scroll-factor` 
3. **For trackpoints**: Consider `scroll-method "on-button-down"` with middle button
4. **For touchpads**: `natural-scroll` is typically enabled by default
