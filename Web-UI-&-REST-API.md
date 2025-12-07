# Web UI & REST API

The daemon embeds a small web dashboard and exposes a JSON REST API. By default the web UI listens on port `8086`.

The GUI tray application (`burn2cool_tray`) communicates with the daemon primarily via Unix socket for efficiency, with HTTP as fallback when `--port` is specified.

## Endpoints (examples)

- `GET /api/status` — returns JSON with current temperature, frequency, and settings
- `GET /api/limits` — returns JSON with current frequency limits
- `GET /api/daemon/version` — returns daemon version info
- `POST /api/daemon/shutdown` — shuts down the daemon
- `GET /api/profiles` — list saved profiles
- `POST /api/profiles` — create a new profile (body: `{"name": "profile_name", "content": "settings_json"}`)
- `GET /api/profiles/<name>` — get profile content
- `PUT /api/profiles/<name>` — update profile (body: `{"content": "settings_json"}`)
- `DELETE /api/profiles/<name>` — delete profile
- `POST /api/profiles/<name>/load` — load profile by name
- `POST /api/command` — execute a command (body: `{"cmd": "command_string"}`)
- `POST /api/settings/<setting>` — update a setting (body: `{"value": number}`)

## Basic curl examples

- Get status (requires `jq` to pretty print):
```bash
curl -sS http://localhost:8086/api/status | jq .
```

- Get profiles:
```bash
curl -sS http://localhost:8086/api/profiles | jq .
```

- Load a profile:
```bash
curl -X POST http://localhost:8086/api/profiles/myprofile/load
```

- Execute a command (e.g., set max frequency):
```bash
curl -X POST http://localhost:8086/api/command -H 'Content-Type: application/json' \
  -d '{"cmd":"set-safe-max 3500000"}'
```

- Update a setting (e.g., safe max):
```bash
curl -X POST http://localhost:8086/api/settings/safe_max -H 'Content-Type: application/json' \
  -d '{"value": 3500000}'
```

## Security & firewall

- The installer can optionally open firewall ports for `ufw` or `firewalld` during install.
- For public-facing deployments, run the web UI behind a reverse proxy with TLS and access controls.

## Configuration

- Use `web_port` in `/etc/cpu_throttle.conf` or pass `--web-port` when launching.

## Notes

- The web UI resources are embedded in the binary (no external files required at runtime).
- The REST API is intentionally minimal; it is suitable for local programmatic automation and dashboards.
- The tray application uses socket communication by default for better performance and reliability.
