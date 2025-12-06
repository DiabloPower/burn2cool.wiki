# Ncurses TUI — `cpu_throttle_tui`

An optional ncurses TUI provides an in-terminal interface for runtime control and profile management. The TUI uses the same Unix socket as `cpu_throttle_ctl`.

Running the TUI
```bash
# If you have a prebuilt TUI binary
chmod +x cpu_throttle_tui
./cpu_throttle_tui

# Or build from source
gcc -std=c11 -Wall -Wextra -pthread cpu_throttle_tui.c -lncurses -o cpu_throttle_tui
./cpu_throttle_tui
```

Keybindings summary
- `/` — filter profiles
- `UP`/`DOWN` — select profiles
- `l` — load selected profile
- `c` — create profile
- `e` — edit inline
- `d` — delete profile
- `S` — restart/start service (foreground)
- `D` — send `quit` to daemon
- `h` — help pane

Notes
- Minimum terminal size: 80×24
- TUI may optionally be installed by the installer when `--install-tui` is used and a prebuilt TUI is available in release assets.
