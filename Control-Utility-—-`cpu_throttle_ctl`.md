# Control Utility — `cpu_throttle_ctl`

`cpu_throttle_ctl` is the runtime control utility that communicates with the daemon over a Unix socket (default: `/tmp/cpu_throttle.sock`). It provides a small set of commands for on-the-fly adjustments and profile management.

Usage
```
cpu_throttle_ctl <command> [args]
```

Commands
- `set-safe-max <freq>` — Set maximum frequency in kHz
- `set-safe-min <freq>` — Set minimum frequency in kHz
- `set-temp-max <temp>` — Set maximum temperature in °C
- `status` — Show current status (temperature, frequency, settings)
- `quit` — Shutdown the daemon

Profile commands
- `save-profile <name>` — Save current settings to a named profile
- `load-profile <name>` — Load settings from a named profile
- `list-profiles` — List saved profiles
- `delete-profile <name>` — Delete a saved profile

Notes
- On some systems the binary may be packaged as `cpu-throttle-ctl` (hyphenated). Use `which cpu_throttle_ctl || which cpu-throttle-ctl` to find the installed name.
- Socket permission issues: if you get a permission error, either run with `sudo` or check the socket's mode and owner. The daemon attempts to create the socket with mode `0666`.
