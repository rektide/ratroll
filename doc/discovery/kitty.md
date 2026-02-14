# Kitty Terminal Mousewheel and Scrolling Configuration

## Overview

Kitty is a GPU-accelerated terminal emulator written in Python and C. This document explores the mousewheel/scrolling controls, velocity, and scrollback configuration options available in Kitty.

---

# journal - Tech Stack Review

**Research Direction**: Understanding the underlying systems that enable scroll/mouse configuration in Kitty.

**Findings**:

Kitty's input handling stack consists of:

| Component | Purpose |
|-----------|---------|
| **GLFW** | Cross-platform window/input library; provides scroll events via callbacks |
| **C layer** (mouse.c, glfw.c) | Low-level scroll event processing, multiplier application, platform-specific handling |
| **Python layer** (window.py, boss.py) | High-level scroll actions, key/mouse bindings, scrollback buffer management |
| **conf format** | Configuration file; human-readable declarative config files |

**Key Source Files**:
- [`kitty/mouse.c`](https://github.com/kovidgoyal/kitty/blob/master/kitty/mouse.c) - Scroll event processing, multiplier scaling, pixel scrolling
- [`kitty/options/definition.py`](https://github.com/kovidgoyal/kitty/blob/master/kitty/options/definition.py) - Configuration option definitions
- [`kitty/options/types.py`](https://github.com/kovidgoyal/kitty/blob/master/kitty/options/types.py) - Option type definitions and defaults
- [`kitty/window.py`](https://github.com/kovidgoyal/kitty/blob/master/kitty/window.py) - Scroll action methods (scroll_line_up, scroll_page_up, etc.)
- [`kitty/history.c`](https://github.com/kovidgoyal/kitty/blob/master/kitty/history.c) - Scrollback buffer implementation

---

# journal - Scroll Speed/Velocity Configuration

**Research Direction**: What controls does kitty provide for adjusting scroll speed/velocity?

**Findings**:

Kitty provides **three scroll multiplier options**:

### 1. wheel_scroll_multiplier (Low-precision devices)

```conf
wheel_scroll_multiplier 5.0
```

**Behavior**:
- Multiplier for number of lines scrolled by mouse wheel
- Used for low precision scrolling devices (traditional clicky wheels)
- Negative values invert scroll direction (natural scrolling)
- Range: Any float value
- Default: `5.0`

**Code Reference**: [`kitty/mouse.c:1181-1199`](https://github.com/kovidgoyal/kitty/blob/master/kitty/mouse.c#L1181-L1199)
```c
case GLFW_SCROLL_OFFEST_V120: {
    SCALE_SCROLL(wheel_scroll_multiplier);
    const double offset_lines = offset / 120.;
    // ...
}
case GLFW_SCROLL_OFFSET_LINES: {
    SCALE_SCROLL(wheel_scroll_multiplier);
    s = (int) round(offset);
    if (offset != 0) {
        const int min_lines = mouse_tracking_mode ? 1 : OPT(wheel_scroll_min_lines);
        if (min_lines > 0 && abs(s) < min_lines) s = offset > 0 ? min_lines : -min_lines;
        else if (min_lines < 0) s = offset > 0 ? s - min_lines : s + min_lines;
    }
}
```

### 2. wheel_scroll_min_lines

```conf
wheel_scroll_min_lines 1
```

**Behavior**:
- Minimum number of lines scrolled per wheel event
- Prevents tiny scroll amounts from high-DPI mice
- `wheel_scroll_multiplier` only takes effect after reaching this number
- Negative value: always add minimum (e.g., `-2` means always scroll at least 2 extra lines)
- Default: `1`

**Code Reference**: [`kitty/options/definition.py:573-582`](https://github.com/kovidgoyal/kitty/blob/master/kitty/options/definition.py#L573-L582)

### 3. touch_scroll_multiplier (High-precision devices)

```conf
touch_scroll_multiplier 1.0
```

**Behavior**:
- Multiplier for touchpad scrolling
- Used for high precision scrolling on macOS and Wayland
- Negative values invert direction
- Default: `1.0`

**Code Reference**: [`kitty/mouse.c:1296-1297`](https://github.com/kovidgoyal/kitty/blob/master/kitty/mouse.c#L1296-L1297)
```c
if (ev->offset_type == GLFW_SCROLL_OFFEST_HIGHRES) {
    delta_pixels = ev->y_offset * OPT(touch_scroll_multiplier);
}
```

---

# journal - Scroll Direction (Natural Scrolling)

**Research Direction**: Can scroll direction be inverted (natural scrolling)?

**Findings**:

**Yes, via negative multiplier values:**

```conf
# Invert wheel scroll direction (natural scrolling for mouse)
wheel_scroll_multiplier -5.0

# Invert touchpad scroll direction (natural scrolling for touchpad)
touch_scroll_multiplier -1.0
```

The negative sign inverts direction. Kitty does NOT have a dedicated `natural-scroll` boolean option like niri - instead, it uses the sign of the multiplier.

**Code Reference**: [`kitty/mouse.c:1166-1167`](https://github.com/kovidgoyal/kitty/blob/master/kitty/mouse.c#L1166-L1167)
```c
#define SCALE_SCROLL(which) { double scale = OPT(which); if (mouse_tracking_mode) scale /= fabs(scale); offset *= scale; }
```

---

# journal - Pixel Scrolling (High-Resolution)

**Research Direction**: Does kitty support per-pixel scrolling?

**Findings**:

**Yes, via the `pixel_scroll` option:**

```conf
pixel_scroll yes
```

**Behavior**:
- Enables per-pixel scrolling in kitty's scrollback buffer
- Works with high precision input devices (touchpads)
- Scrollback moves by sub-line increments instead of whole lines
- Does NOT affect applications running inside terminal (full-screen TUIs)
- Default: `yes`

**Code Reference**: [`kitty/mouse.c:1235-1303`](https://github.com/kovidgoyal/kitty/blob/master/kitty/mouse.c#L1235-L1303)
```c
static inline bool
pixel_scroll_enabled_for_screen(const Screen *screen) {
    return OPT(pixel_scroll) && screen->linebuf == screen->main_linebuf;
}

// In scroll_event():
if (screen->modes.mouse_tracking_mode == NO_TRACKING && pixel_scroll_enabled_for_screen(screen) 
    && (ev->offset_type == GLFW_SCROLL_OFFEST_HIGHRES || ev->offset_type == GLFW_SCROLL_OFFEST_V120)) {
    double delta_pixels;
    if (ev->offset_type == GLFW_SCROLL_OFFEST_HIGHRES) {
        delta_pixels = ev->y_offset * OPT(touch_scroll_multiplier);
    } else {
        const double offset_lines = (ev->y_offset / 120.) * OPT(wheel_scroll_multiplier);
        delta_pixels = offset_lines * global_state.callback_os_window->fonts_data->fcm.cell_height;
    }
    screen->pending_scroll_pixels_y = 0.0;
    if (screen_apply_pixel_scroll(screen, delta_pixels) && screen->selections.in_progress) update_drag(w);
}
```

---

# journal - Momentum Scrolling

**Research Direction**: Does kitty support momentum/inertial scrolling?

**Findings**:

**Yes, via the `momentum_scroll` option:**

```conf
momentum_scroll 0.96
```

**Behavior**:
- Controls friction for momentum (inertial) scrolling
- Range: 0 to 1
- `0`: No momentum scrolling
- `1`: Infinite scrolling (no friction)
- Only applies on Wayland (no native momentum support)
- On macOS, native OS momentum scrolling is used instead
- Changes require kitty restart
- Default: `0.96`

**Code Reference**: [`kitty/glfw.c:1504`](https://github.com/kovidgoyal/kitty/blob/master/kitty/glfw.c#L1504)
```c
glfwConfigureMomentumScroller(OPT(momentum_scroll), -1, -1, 0);
```

---

# journal - Scrollbar Configuration

**Research Direction**: What scrollbar options are available?

**Findings**:

Kitty has extensive scrollbar configuration:

### Visibility

```conf
scrollbar scrolled  # Options: scrolled, always, never, hovered, scrolled-and-hovered
```

| Value | Behavior |
|-------|----------|
| `scrolled` | Show when scrolling backwards (default) |
| `always` | Show whenever scrollback exists |
| `never` | Disable scrollbar |
| `hovered` | Show when mouse hovers right edge |
| `scrolled-and-hovered` | Show when scrolled AND mouse in scrollbar region |

### Dimensions and Styling

```conf
scrollbar_width 0.5                # Width in cell widths
scrollbar_hover_width 1            # Width when hovered
scrollbar_gap 0.1                  # Gap from window edge
scrollbar_radius 0.3               # Handle curvature
scrollbar_min_handle_height 1      # Minimum handle height in cell heights
scrollbar_hitbox_expansion 0.25    # Extra grab area around handle
```

### Opacity

```conf
scrollbar_handle_opacity 0.5       # Handle opacity (0-1)
scrollbar_track_opacity 0          # Track opacity (0-1)
scrollbar_track_hover_opacity 0.1  # Track opacity when hovered
```

### Colors

```conf
scrollbar_handle_color foreground  # Options: foreground, selection_background, or #RRGGBB
scrollbar_track_color foreground
```

### Interaction

```conf
scrollbar_interactive yes          # Allow mouse control
scrollbar_jump_on_click yes        # Click track to jump vs scroll one screenful
```

---

# journal - Scrollback Buffer Configuration

**Research Direction**: What scrollback buffer controls exist?

**Findings**:

### Buffer Size

```conf
scrollback_lines 2000  # Number of lines in memory (negative = infinite)
```

### Pager History

```conf
scrollback_pager_history_size 0  # Separate buffer for pager in MB (max 4GB)
scrollback_pager less --chop-long-lines --RAW-CONTROL-CHARS +INPUT_LINE_NUMBER
```

The pager history is a separate buffer used when viewing scrollback in external program. Approx 10000 lines per MB for ASCII.

### Fill Behavior

```conf
scrollback_fill_enlarged_window no  # Fill new space from scrollback after resize
```

---

# journal - Keyboard Scroll Actions

**Research Direction**: What keyboard actions exist for scrolling?

**Findings**:

### Basic Scroll Actions

| Action | Description | Default Bindings |
|--------|-------------|------------------|
| `scroll_line_up` | Scroll up one line | `kitty_mod+up`, `kitty_mod+k`, `cmd+up` (macOS) |
| `scroll_line_down` | Scroll down one line | `kitty_mod+down`, `kitty_mod+j`, `cmd+down` (macOS) |
| `scroll_page_up` | Scroll up one page | `kitty_mod+page_up`, `cmd+page_up` (macOS) |
| `scroll_page_down` | Scroll down one page | `kitty_mod+page_down`, `cmd+page_down` (macOS) |
| `scroll_home` | Scroll to top | `kitty_mod+home`, `cmd+home` (macOS) |
| `scroll_end` | Scroll to bottom | `kitty_mod+end`, `cmd+end` (macOS) |

### Shell Integration Actions (requires shell integration)

| Action | Description | Default Binding |
|--------|-------------|-----------------|
| `scroll_to_prompt -1` | Scroll to previous prompt | `kitty_mod+z` |
| `scroll_to_prompt 1` | Scroll to next prompt | `kitty_mod+x` |
| `scroll_to_prompt 0` | Scroll to last visited position | - |

### Clear Actions

```conf
map f1 clear_terminal scrollback active     # Clear scrollback buffer
map f1 clear_terminal scroll active         # Move screen to scrollback
map f1 clear_terminal to_cursor active      # Clear to cursor/prompt
map f1 clear_terminal to_cursor_scroll active  # Same but keep in scrollback
```

**Code Reference**: [`kitty/window.py:2258-2299`](https://github.com/kovidgoyal/kitty/blob/master/kitty/window.py#L2258-L2299)
```python
@ac('sc', 'Scroll up by one line when in main screen.')
def scroll_line_up(self) -> bool | None:
    if self.screen.is_main_linebuf():
        self.screen.scroll(SCROLL_LINE, True)
        return None
    return True
```

---

# journal - Mouse Event Bindings (mouse_map)

**Research Direction**: Can mouse wheel be bound to actions?

**Findings**:

**No direct wheel binding via mouse_map.**

Kitty's `mouse_map` directive supports button events (press, release, click, doublepress, triplepress) but NOT scroll/wheel events. The scroll wheel behavior is controlled via the multiplier options only.

### mouse_map Syntax

```conf
mouse_map button-name event-type modes action
```

Where:
- `button-name`: `left`, `middle`, `right`, `b1`-`b8` (with modifiers like `ctrl+shift+left`)
- `event-type`: `press`, `release`, `doublepress`, `triplepress`, `click`, `doubleclick`
- `modes`: `grabbed`, `ungrabbed`, or comma-separated combination
- `action`: Any mappable action

### Scroll Buttons in Events

When mouse tracking is enabled (program has grabbed mouse), scroll events are encoded as buttons 4-7:
- Button 4: Scroll up
- Button 5: Scroll down  
- Button 6: Scroll left
- Button 7: Scroll right

**Code Reference**: [`kitty/mouse.c:32-63`](https://github.com/kovidgoyal/kitty/blob/master/kitty/mouse.c#L32-L63)
```c
static unsigned int
encode_button(unsigned int button) {
    if (button >= 8 && button <= 11) {
        return (button - 8) | EXTRA_BUTTON_INDICATOR;
    } else if (button >= 4 && button <= 7) {
        return (button - 4) | SCROLL_BUTTON_INDICATOR;  // Scroll buttons
    } else if (button >= 1 && button <= 3) {
        return button - 1;
    }
    // ...
}
```

---

# journal - Remote Control Scroll API

**Research Direction**: Can scrolling be controlled via remote control API?

**Findings**:

**Yes, via the `scroll-window` command:**

```bash
kitten @ scroll-window 3        # Scroll down 3 lines
kitten @ scroll-window 2p       # Scroll down 2 pages
kitten @ scroll-window 1p-      # Scroll up 1 page
kitten @ scroll-window 0.5p     # Scroll down half page
kitten @ scroll-window 3u       # Unscroll 3 lines (from scrollback to screen)
kitten @ scroll-window 1r       # Scroll to next prompt
kitten @ scroll-window 1r-      # Scroll to previous prompt
kitten @ scroll-window start    # Scroll to top
kitten @ scroll-window end      # Scroll to bottom
```

**Code Reference**: [`kitty/rc/scroll_window.py:23-34`](https://github.com/kovidgoyal/kitty/blob/master/kitty/rc/scroll_window.py#L23-L34)
```python
desc = (
    'Scroll the specified windows, if no window is specified, scroll the window this command is run inside.'
    ' :italic:`SCROLL_AMOUNT` can be either the keywords :code:`start` or :code:`end` or an'
    ' argument of the form :italic:`<number>[unit][+-]`. :code:`unit` can be :code:`l` for lines, :code:`p` for pages,'
    ' :code:`u` for unscroll and :code:`r` for scroll to prompt.'
)
```

---

# journal - File Structure Review

**Research Direction**: Where is scroll/mouse configuration implemented?

**Findings**:

```
kitty/
├── kitty/
│   ├── options/
│   │   ├── definition.py     # Config option definitions (wheel_scroll_multiplier, etc.)
│   │   ├── types.py          # Option types and defaults
│   │   ├── parse.py          # Config parsing
│   │   └── utils.py          # Parsing utilities (scrollback_lines, etc.)
│   │
│   ├── mouse.c               # Scroll event handling, multipliers, pixel scrolling
│   ├── glfw.c                # GLFW scroll callbacks, momentum scroll config
│   ├── screen.c              # Screen scroll operations
│   ├── screen.h              # ScrollType enum (SCROLL_LINE, SCROLL_PAGE, SCROLL_FULL)
│   ├── history.c             # Scrollback buffer ring buffer implementation
│   ├── window.py             # Scroll action methods
│   ├── boss.py               # clear_terminal scroll actions
│   │
│   └── rc/
│       └── scroll_window.py  # Remote control scroll command
│
├── docs/
│   ├── basic.rst             # Default scroll shortcuts
│   ├── conf.rst              # Configuration overview
│   ├── mapping.rst           # Key/mouse mapping details
│   ├── shell-integration.rst # scroll_to_prompt docs
│   └── actions.rst           # Mappable actions reference
```

---

# journal - API Surfaces

**Research Direction**: What configuration API surfaces are available?

**Findings**:

### kitty.conf Format

Primary user interface via `~/.config/kitty/kitty.conf`:

```conf
# Scroll speed
wheel_scroll_multiplier 5.0        # Lines per wheel click (negative = inverted)
wheel_scroll_min_lines 1           # Minimum lines per scroll
touch_scroll_multiplier 1.0        # Touchpad multiplier (negative = inverted)

# Pixel/momentum scrolling
pixel_scroll yes                   # Sub-line scrolling on touchpads
momentum_scroll 0.96               # Inertial scroll friction (Wayland only)

# Scrollbar
scrollbar scrolled                 # Visibility mode
scrollbar_width 0.5                # Width in cells
scrollbar_hover_width 1            # Hover width
scrollbar_interactive yes          # Mouse controllable
scrollbar_jump_on_click yes        # Jump to clicked position

# Scrollback buffer
scrollback_lines 2000              # In-memory history lines
scrollback_pager_history_size 0    # Pager buffer in MB
scrollback_fill_enlarged_window no # Fill after resize

# Key bindings for scrolling
map kitty_mod+up scroll_line_up
map kitty_mod+down scroll_line_down
map kitty_mod+page_up scroll_page_up
map kitty_mod+page_down scroll_page_down
map kitty_mod+z scroll_to_prompt -1
map kitty_mod+x scroll_to_prompt 1
```

### Remote Control API

```bash
kitten @ scroll-window <amount>    # Scroll programmatically
kitten @ send-text --match=id:1 "text"  # Combined with other commands
```

---

# journal - Summary and Reference Links

## What Kitty Provides

| Feature | Support Level |
|---------|---------------|
| Scroll speed adjustment | Via `wheel_scroll_multiplier`, `touch_scroll_multiplier` |
| Scroll direction inversion | Via negative multiplier values |
| Minimum scroll threshold | Via `wheel_scroll_min_lines` |
| Per-pixel scrolling | Via `pixel_scroll` option |
| Momentum scrolling | Via `momentum_scroll` (Wayland only, macOS uses native) |
| Scrollbar | Full visibility/styling control |
| Scrollback buffer | In-memory + optional pager buffer |
| Shell integration scroll | `scroll_to_prompt` for prompt navigation |
| Keyboard scroll actions | Line, page, home, end |
| Remote control scroll | Via `scroll-window` command |

## What Kitty Does NOT Provide

- Direct mouse wheel event binding (wheel behavior is multiplier-based only)
- Per-device scroll configuration (global settings only)
- Scroll acceleration (scroll faster = scroll more)
- Dedicated natural scroll boolean (use negative multipliers)
- Scroll event as key binding trigger

## Reference Links

- **Official Documentation**: https://sw.kovidgoyal.net/kitty/conf/
- **GitHub Repository**: https://github.com/kovidgoyal/kitty
- **Remote Control API**: https://sw.kovidgoyal.net/kitty/remote-control/
- **Shell Integration**: https://sw.kovidgoyal.net/kitty/shell-integration/

---

## Discussion Questions

1. **Multiplier-based direction**: Kitty uses negative multipliers for direction instead of a separate boolean. Is this more or less intuitive than niri's `natural-scroll` option?

2. **No wheel binding**: Unlike niri, kitty doesn't allow binding scroll wheel to arbitrary actions. Would this be useful for terminal workflows?

3. **Platform differences**: Momentum scroll is Wayland-only, macOS uses native. Should cross-platform tools try to unify these behaviors?

4. **Scroll to prompt**: Kitty's shell integration enables prompt-based navigation. How does this compare to marks in editors?

5. **Pixel scrolling**: Sub-line scrolling provides smoother experience on touchpads. Is this worth the implementation complexity?

## Decision Points

1. **For gaming mice** with free-spinning wheels: Lower `wheel_scroll_min_lines` to prevent excessive scrolling
2. **For touchpads**: Enable `pixel_scroll yes` and tune `touch_scroll_multiplier`
3. **For natural scrolling**: Use negative multiplier values
4. **For large scrollback**: Use `scrollback_pager_history_size` instead of huge `scrollback_lines`
5. **For Wayland**: Tune `momentum_scroll` for desired inertial feel
