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

# Thermal zone selection (-1 = auto-detect, 0..N to select specific zone)
thermal_zone=-1

# Use average temperature across CPU zones (0=no, 1=yes)
avg_temp=0

# Comma-separated list of thermal types to exclude from averaging/reporting
excluded_types=int3400,int3402

Skins
-----

- `skin=<id>` — When set in `/etc/cpu_throttle.conf`, the daemon will attempt to serve static assets (index.html, styles.css, favicon.ico) and optionally inject `extra.js` from the active skin. The `id` is the subdirectory name under `/usr/local/share/burn2cool/skins` (system-wide). Example:

```ini
skin=example
```

Notes and behavior
- `SKINS_DIR`: System skins are installed under `/usr/local/share/burn2cool/skins` by default. Each subdirectory is a single skin. The daemon looks for `manifest.json`, `styles.css`, `extra.js`, `index.html`, `favicon.ico`, `preview.png` under each skin folder.
- Archive formats supported for installation: gzip-compressed tar (tar.gz), plain tar, and zip.
 - CLI/Daemon startup options (non-exhaustive):
	- `--dry-run` — Do not write frequency changes to the system (simulate only)
	- `--log <path>` — Append verbose log messages to a file (e.g., `/var/log/cpu_throttle.log`)
	- `--sensor <path>` — Use a custom sensor path (overrides `sensor` config)
	- `--sensor-source <auto|hwmon|thermal>` — Prefer a sensor source type (overrides auto-detect)
	- `--sensor [path|list]` — Manually set a sensor path (overrides auto-detect); use `list` to enumerate available sensors
	- `--avg-temp` — Use average temperature across CPU-related thermal zones
	- `--safe-min <freq>` / `--safe-max <freq>` — Overrides for frequency min/max
	- `--temp-max <temp>` — Max temperature threshold in °C
	- `--web-port [port]` — Start the web UI on `port` (or use default `8086` if no argument)
	- `--test` — Run unit tests and exit
	- `--verbose|--quiet|--silent` — Adjust log verbosity
- Upload/install semantics: Installing an uploaded skin will replace any existing skin with the same `id` (no automatic backup or versioning). The install process first extracts into a staging directory and then copies files over the existing destination. If the archive contains a single top-level folder (e.g., `example/`), that directory will be unwrapped to avoid creating `id/id/...` paths.
- `allow_extra_js`: If `manifest.json` contains `"allow_extra_js": true`, the daemon will inject `/skins/<id>/extra.js` into the default `index.html` (or serve the skin's own index if it's a full skin). This is to allow controlled JS injection from trusted skins only.
- Permissions: Install/remove/activate functionality requires administrative privileges. The installer or root-run of the daemon will commonly apply `chown -R root:root` ownership to installed skins.

Skin manifest format (manifest.json):
```json
{
	"id": "dark",
	"name": "Dark Skin",
	"allow_extra_js": true
}
```

Install a skin using the installer: `install_cpu-throttle.sh --install-skin <archive>` or use the daemon's HTTP `/api/skins` and the `cpu_throttle_ctl skins` commands to list/activate skins. The web UI also supports uploading a skin via the Skins modal (shows a progress bar for uploads and optionally activates the skin after install when checked).
```

Precedence
1. Command-line arguments (highest)
2. `/etc/cpu_throttle.conf` (global defaults)
3. Built-in defaults

Notes
- To disable the web UI: set `web_port=0` or launch the daemon with `--web-port 0`.
- The installer can write `web_port` into `/etc/cpu_throttle.conf` when you enable the web UI during setup.
