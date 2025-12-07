The daemon embeds a small web dashboard and exposes a JSON REST API. By default the web UI listens on port `8086`.

The GUI tray application (`burn2cool_tray`) communicates with the daemon primarily via Unix socket for efficiency, with HTTP as fallback when `--port` is specified.

## Endpoints (examples)

- `GET /api/v1/status` — returns JSON with current temperature, frequency, and settings
- `POST /api/v1/control` — send control commands (see examples)
- `GET /api/v1/profiles` — list saved profiles
- `POST /api/v1/profiles` — create/save a profile

## Basic curl examples

- Get status (requires `jq` to pretty print):
```bash
curl -sS http://localhost:8086/api/v1/status | jq .
```

- Example control request (change safe max frequency):
```bash
curl -X POST http://localhost:8086/api/v1/control -H 'Content-Type: application/json' \
  -d '{"command":"set-safe-max","args":["3500000"]}'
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