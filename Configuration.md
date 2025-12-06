# Configuration

Global config file: `/etc/cpu_throttle.conf`

Example file
```ini
# Temperature threshold (°C)
temp_max=85

# Frequency limits in kHz
safe_min=2000000
safe_max=3500000

# Optional: custom temperature sensor path
sensor=/sys/class/thermal/thermal_zone0/temp

# Web UI port (0 disables)
web_port=8086
```

Precedence
1. Command-line arguments (highest)
2. `/etc/cpu_throttle.conf` (global defaults)
3. Built-in defaults

Notes
- To disable the web UI: set `web_port=0` or launch the daemon with `--web-port 0`.
- The installer can write `web_port` into `/etc/cpu_throttle.conf` when you enable the web UI during setup.
