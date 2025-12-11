# Ncurses TUI — `cpu_throttle_tui`

An optional ncurses TUI provides an in-terminal interface for runtime control, profile management, zone exclusion, skin management, and limit configuration. The TUI uses the same Unix socket as `cpu_throttle_ctl`.

## Running the TUI

```bash
# If you have a prebuilt TUI binary
chmod +x cpu_throttle_tui
./cpu_throttle_tui

# Or build from source
gcc -std=c11 -Wall -Wextra -pthread cpu_throttle_tui.c -lncurses -o cpu_throttle_tui
./cpu_throttle_tui
```

## Interface Overview

The TUI consists of multiple panes:

- **Status Pane** (top): Shows current daemon status, temperatures, CPU frequencies, and daemon user.
- **Data Pane** (center): Displays information based on the current mode (Limits, Zones, Profiles, or Skins).
- **Footer** (bottom): Shows available keybindings for the current mode.
- **Help Pane** (optional, toggled with 'h'): Displays detailed help text.

The interface supports horizontal scrolling for long lines using Left/Right arrows (or `<` `>` `,` `.`).

## Modes

The TUI operates in four modes, switched with `Tab`:

### Mode 1: Limits
Displays current CPU frequency limits and temperature sensor configuration.

- **Data Display**: CPU Min Freq, CPU Max Freq, Temp Sensor path
- **Keybindings**:
  - `UP`/`DOWN` — Select limit line
  - `s` — Set safe_max frequency
  - `m` — Set safe_min frequency
  - `t` — Set temp_max threshold
  - `f` — Show full selected line in popup
  - `Left`/`Right` (or `<` `>` `,` `.`) — Horizontal scroll

### Mode 2: Zones
Displays thermal zones with current temperatures and exclusion status.

- **Data Display**: Zone number, type, temperature, exclusion status
- **Keybindings**:
  - `UP`/`DOWN` — Select zone
  - `Page Up`/`Page Down` — Page through zones
  - `x` — Toggle exclusion for selected zone type
  - `v` — Toggle use of average temperature
  - `f` — Show full selected zone info in popup
  - `Left`/`Right` (or `<` `>` `,` `.`) — Horizontal scroll

### Mode 3: Profiles
Lists available profiles for loading and management.

- **Data Display**: Profile names (filtered if filter active)
- **Keybindings**:
  - `UP`/`DOWN` — Select profile
  - `l` — Load selected profile
  - `c` — Create new profile
  - `e` — Edit selected profile inline
  - `d` — Delete selected profile
  - `/` — Filter profiles by substring
  - `g` — Clear profile filter
  - `f` — Show full selected profile name in popup
  - `Left`/`Right` (or `<` `>` `,` `.`) — Horizontal scroll

### Mode 4: Skins
Lists installed skins for the web UI.

- **Data Display**: Skin names
- **Keybindings**:
  - `UP`/`DOWN` — Select skin
  - `i` — Install skin from archive path
  - `x` — Delete selected skin
  - `d` — Reset to default skin
  - `a` — Activate selected skin
  - `u` — Deactivate selected skin
  - `f` — Show full selected skin name in popup
  - `Left`/`Right` (or `<` `>` `,` `.`) — Horizontal scroll

## Global Keybindings

These work in all modes:

- `Tab` — Switch to next mode
- `r` — Refresh data
- `h` — Toggle help pane
  - In help pane: `Space`/`Page Down`/`n` — Next page
  - In help pane: `Page Up`/`p` — Previous page
- `R` — Show raw status JSON in popup
- `S` — Start daemon (foreground, with optional sudo)
- `D` — Stop daemon (send quit command)
- `q` — Quit TUI

## Status Display

The top status pane shows:

- Daemon user (root vs non-root, indicates config location)
- Current temperatures and CPU frequencies
- Update timestamp
- Last message from operations

Temperatures are shown in °C, frequencies in kHz.

## Excluded Zones Management

In Zones mode, pressing `x` toggles exclusion for the selected zone's type. This merges changes into the existing `excluded_types` list without overwriting other exclusions set by the CLI or web UI.

- Exact matches are added/removed first
- If no exact match when excluding, substring matches are attempted
- Use `v` to toggle whether average temperature calculation includes all zones or only non-excluded zones

## Profile Management

- **Create**: Prompts for name, safe_min, safe_max, temp_max
- **Edit**: Shows current values and allows inline editing
- **Filter**: Type `/` to filter profiles by substring, `g` to clear

## Skin Management

- **Install**: Provide path to skin archive (.tar.gz)
- **Activate/Deactivate**: Enable/disable skins for web UI
- **Delete**: Remove installed skin
- **Default**: Reset to built-in default skin

## Notes

- Minimum terminal size: 80×24
- TUI may optionally be installed by the installer when `--install-tui` is used and a prebuilt TUI is available.
- All changes are sent asynchronously to the daemon and UI refreshes automatically.
- Use the CLI (`cpu_throttle_ctl`) for similar operations: `toggle-excluded <token>`, `set-excluded-types --merge <csv>`, `get-excluded-types`.
