# Web UI & REST API

The daemon embeds a small web dashboard and exposes a JSON REST API. By default the web UI listens on port `8086`.

## Security & Installation

**Default behavior (v4.0+):**
- Web API is **enabled by default** for local access
- Firewall ports are **closed by default** to prevent network exposure
- Use `--enable-firewall` during installation to allow network access

**Installation examples:**
```bash
# Local access only (recommended)
./install_cpu-throttle.sh --yes

# Network access (requires --enable-firewall)
./install_cpu-throttle.sh --yes --enable-firewall
```

**Security recommendations:**
- Use only on trusted local networks
- Consider VPN or authentication for remote access
- The API has no built-in authentication

The GUI tray application (`burn2cool_tray`) communicates with the daemon primarily via Unix socket for efficiency, with HTTP as fallback when `--port` is specified.

## Web UI Assets

The web UI serves embedded assets and supports skinning:

- `GET /` — Main dashboard (index.html)
- `GET /favicon.ico` — Favicon
- `GET /main.js` — JavaScript
- `GET /styles.css` — Stylesheet
- `GET /skins/<id>/<file>` — Skin assets (styles.css, extra.js, index.html, favicon.ico, preview.png)

Skins can inject custom CSS and JavaScript into the dashboard.

## REST API Endpoints

All API responses are JSON. Settings changes include `saved` and `saved_to` fields indicating where the configuration was persisted.

### Status & Information

- `GET /api/status` — Current temperature, frequency, settings, excluded types, running user
- `GET /api/limits` — CPU frequency limits
- `GET /api/metrics` — Per-core CPU frequencies
- `GET /api/zones` — Thermal zones information
- `GET /api/daemon/version` — Daemon version

### Daemon Control

- `POST /api/daemon/shutdown` — Shutdown daemon
- `POST /api/daemon/restart` — Restart daemon

### Profiles

- `GET /api/profiles` — List saved profiles
- `POST /api/profiles` — Create profile (body: `{"name": "profile_name", "content": "settings_text"}`)
- `GET /api/profiles/<name>` — Get profile content
- `POST /api/profiles/<name>` — Create/update profile (body: profile content as text)
- `PUT /api/profiles/<name>` — Update profile (body: `{"content": "settings_text"}`)
- `DELETE /api/profiles/<name>` — Delete profile
- `POST /api/profiles/<name>/load` — Load profile settings

### Settings

- `POST /api/settings/safe-max` — Set max frequency (body: `{"value": 3500000}`)
- `POST /api/settings/safe-min` — Set min frequency (body: `{"value": 800000}`)
- `POST /api/settings/temp-max` — Set max temperature (body: `{"value": 95}`)
- `POST /api/settings/thermal-zone` — Set thermal zone (body: `{"value": -1}` for auto)
- `POST /api/settings/use-avg-temp` — Use average temperature (body: `{"value": 1}`)
- `GET /api/settings/excluded-types` — Get excluded types CSV
- `POST /api/settings/excluded-types` — Set excluded types (body: `{"value": "int3400,wifi"}`)

### Skins

- `GET /api/skins` — List installed skins
- `POST /api/skins/upload` — Upload skin archive (body: `{"archive": "<base64>", "activate": true}`)
- `POST /api/skins/default` — Reset to built-in default
- `POST /api/skins/<id>/activate` — Activate skin
- `POST /api/skins/<id>/deactivate` — Deactivate skin
- `POST /api/skins/<id>/remove` — Remove skin (admin-only)

### Command Execution

- `POST /api/command` — Execute daemon command (body: `{"cmd": "status"}`)

## Examples

### Status & Info

Get current status:
```bash
curl -s http://localhost:8086/api/status | jq .
```

Get thermal zones:
```bash
curl -s http://localhost:8086/api/zones | jq .
```

### Profiles

List profiles:
```bash
curl -s http://localhost:8086/api/profiles | jq .
```

Load a profile:
```bash
curl -X POST http://localhost:8086/api/profiles/gaming/load
```

Create profile:
```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"name": "custom", "content": "safe_min=800000\nsafe_max=3000000\ntemp_max=90"}' \
  http://localhost:8086/api/profiles
```

### Settings

Set safe max frequency:
```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"value": 3500000}' \
  http://localhost:8086/api/settings/safe-max
```

Set excluded types:
```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"value": "int3400,wifi"}' \
  http://localhost:8086/api/settings/excluded-types
```

### Skins

List skins:
```bash
curl -s http://localhost:8086/api/skins | jq .
```

Activate skin:
```bash
curl -X POST http://localhost:8086/api/skins/dark/activate
```

Upload skin (base64 encoded):
```bash
# Encode archive
B64=$(base64 -w 0 skin.tar.gz)
curl -X POST -H "Content-Type: application/json" \
  -d "{\"archive\": \"$B64\", \"activate\": true}" \
  http://localhost:8086/api/skins/upload
```

### Commands

Execute status command:
```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"cmd": "status"}' \
  http://localhost:8086/api/command
```

## Configuration

- Default port: 8086
- Configure with `web_port` in `/etc/cpu_throttle.conf` or `--web-port` flag
- Assets are embedded in binary (no external files needed)

## Security & Firewall

- The installer can optionally open firewall ports for `ufw` or `firewalld`
- For public-facing deployments, run behind a reverse proxy with TLS and access controls
- Skin uploads limited to 10MB decoded size
- Admin operations (skin removal) may require elevated privileges

## Notes

- The REST API is intentionally minimal for local programmatic automation
- Settings changes are saved to `/etc/cpu_throttle/config` (root) or `~/.config/cpu_throttle/config` (user)
- Profiles stored in `/var/lib/cpu_throttle/profiles`
- Skins stored in `/var/lib/cpu_throttle/skins`
- Excluded types are normalized (trimmed, lowercased, deduplicated)
- Tray application prefers socket communication for performance
