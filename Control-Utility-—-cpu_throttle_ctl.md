# Control Utility — `cpu_throttle_ctl`

`cpu_throttle_ctl` is the runtime control utility that communicates with the daemon over a Unix socket (default: `/tmp/cpu_throttle.sock`). It provides commands for on-the-fly adjustments, profile management, skin management, and system control.

## Usage

```
cpu_throttle_ctl <command> [args] [--json|-j] [--pretty|-p]
```

Many commands support `--json`/`-j` for JSON output and `--pretty`/`-p` for formatted JSON output.

## Commands

### Basic Settings

- `set-safe-max <freq>` — Set maximum CPU frequency in kHz
- `set-safe-min <freq>` — Set minimum CPU frequency in kHz
- `set-temp-max <temp>` — Set maximum temperature threshold in °C
- `set-use-avg-temp <0|1>` — Use average CPU temperature (0=no, 1=yes)
- `set-sensor-source <auto|hwmon|thermal>` — Set preferred sensor source (persisted)
- `set-sensor <path|auto|list>` — Set an explicit sensor path, reset to `auto`, or use `list` to enumerate available sensors

### Information

- `status [--json|-j|--pretty|-p]` — Show current status (temperature, frequency, settings)
- `limits [--json|-j]` — Print CPU min/max frequency limits
- `zones [--json|-j]` — Print thermal zones information
- `sensors [--json|-j|--pretty|-p]` — Print combined sensors JSON (HWMon devices and thermal zones)
- `version` — Print daemon version

## Examples

Set sensor source to hwmon and list sensors:
```
cpu_throttle_ctl set-sensor-source hwmon
cpu_throttle_ctl sensors --pretty
```
Set explicit sensor path to a hwmon input file:
```
cpu_throttle_ctl set-sensor /sys/class/hwmon/hwmon7/temp1_input
```

### Excluded Types Management

- `get-excluded-types [--json|-j|--pretty|-p]` — Print current excluded thermal zone types CSV
- `set-excluded-types <csv>` — Set comma-separated list of thermal zone types to exclude (replaces entire list)
  - `--merge <csv>` — Merge supplied tokens into existing excluded types
  - `--remove <csv>` — Remove tokens from existing excluded types (substring matching by default)
    - `--exact` — Use exact matching instead of substring matching
- `toggle-excluded <token> [--exact]` — Toggle presence of token in excluded types (fetches current list, modifies, and updates)

### Profiles

- `save-profile <name>` — Save current settings to a profile
- `load-profile <name>` — Load settings from a profile
- `list-profiles [--json|-j]` — List all saved profiles
- `delete-profile <name>` — Delete a profile
- `get-profile <name>` — Print profile contents
- `put-profile <name> <file>` — Upload profile contents from a local file

### Skins

- `skins list [--json|-j|--pretty|-p]` — List installed system-wide skins
- `skins install <archive> [--activate|-a]` — Install a local skin archive (tar.gz, tar, zip)
- `skins activate <id>` — Activate a skin by ID
- `skins deactivate <id>` — Deactivate a skin by ID
- `skins remove <id>` — Remove a skin (admin-only, deletes files)
- `skins default` — Reset UI to built-in default (clear active skin)

### System Control

- `restart` — Restart the daemon (if running)
- `start` — Start the daemon (systemctl or background launch)
- `quit` — Shutdown the daemon

### Information

- `status [--json|-j|--pretty|-p]` — Show current status (temperature, frequency, settings)
- `limits [--json|-j]` — Print CPU min/max frequency limits
- `zones [--json|-j]` — Print thermal zones information
- `version` — Print daemon version

## Examples

Set frequency limits:
```
cpu_throttle_ctl set-safe-max 3000000
cpu_throttle_ctl set-safe-min 800000
```

Manage profiles:
```
cpu_throttle_ctl save-profile gaming
cpu_throttle_ctl load-profile powersave
cpu_throttle_ctl list-profiles
cpu_throttle_ctl delete-profile old_profile
```

Excluded types:
```
cpu_throttle_ctl get-excluded-types
cpu_throttle_ctl set-excluded-types wifi,sen3
cpu_throttle_ctl set-excluded-types --merge INT3400
cpu_throttle_ctl set-excluded-types --remove wifi
cpu_throttle_ctl toggle-excluded wifi
```

Skins:
```
cpu_throttle_ctl skins list --pretty
sudo cpu_throttle_ctl skins install /tmp/example.tar.gz --activate
cpu_throttle_ctl skins activate example
cpu_throttle_ctl skins deactivate example
sudo cpu_throttle_ctl skins remove example
```

Status and info:
```
cpu_throttle_ctl status --json
cpu_throttle_ctl limits
cpu_throttle_ctl zones --pretty
cpu_throttle_ctl version
```

System control:
```
cpu_throttle_ctl restart
cpu_throttle_ctl quit
```

## Notes

- On some systems the binary may be packaged as `cpu-throttle-ctl` (hyphenated). Use `which cpu_throttle_ctl || which cpu-throttle-ctl` to find the installed name.
- Socket permission issues: if you get a permission error, either run with `sudo` or check the socket's mode and owner. The daemon creates the socket with mode `0666`.
- Settings are saved to `/etc/cpu_throttle/config` (root) or `~/.config/cpu_throttle/config` (user), depending on daemon user.
- Profiles are stored in `/var/lib/cpu_throttle/profiles`.
- For scriptable workflows, use `--json` to get structured output with save status and paths.
- Excluded types operations are normalized (trimmed, lowercased, deduplicated) by the daemon.
- Skin operations may require admin privileges for installation/removal.
