# Installer (install_cpu-throttle.sh)

## Notable changes (v4 installer)

- **Security improvements**: Web API is now enabled by default for local access, but firewall ports remain disabled by default. Firewall configuration requires explicit opt-in via `--enable-firewall` flag to prevent accidental exposure.
- **Backward compatibility**: Existing installations are detected and use conservative defaults (Web API disabled) to prevent unexpected changes during updates.
- **Legacy file cleanup**: Automatically detects and removes old binaries and services from v1 installations with inconsistent naming (cpu-throttle, cpu_throttle-ctl, cpu-throttle-ctl, etc.).
- **Improved remote execution**: Script now downloads and executes locally before requesting sudo privileges, ensuring consistent behavior across different execution methods (curl/wget/bash one-liners).
- **Privileges handling**: Root privileges are always required and requested after local script execution to prevent issues with remote execution environments.
- **Component defaults**: Interactive installation enables web API by default but disables firewall. Non-interactive (`-y`) installations follow the same secure defaults.
- **Remote execution support**: The installer automatically detects remote execution (via curl/bash one-liners) and downloads itself locally for proper execution, avoiding issues with subshell environments.
- **Self-download mechanism**: When executed remotely, the script creates a temporary local copy and re-executes itself to ensure consistent behavior.
- **Conditional daemon management**: Daemon stopping is skipped during remote execution to prevent self-termination, but works normally for local installations.
- **Automatic cleanup**: Temporary files from remote execution are automatically cleaned up.
- Distro compatibility: The installer maps common dependency names to distro-specific packages (Debian/Ubuntu, RHEL/Fedora, SUSE, Alpine, Arch) and improves detection of `ncurses`/`ncursesw` for reliable TUI builds.
- Firewall idempotency: Firewall rules are checked before being added (ufw, firewalld, nftables, iptables) to avoid duplicate entries.
- Privileges: The installer no longer auto re-execs with `sudo`. Run the one-liner or the script and it will request privileges only where required.

This page documents the installer script shipped with the project. It supports multiple workflows:
- Prefer prebuilt release binaries (download & install)
- Build from source (fallback or forced)
- Install companion binaries (`cpu_throttle_ctl`, `cpu_throttle_tui`)
- Create and enable a systemd service and optionally open firewall ports for the web UI

## Web API and Firewall Security

Starting with v4.0, the installer follows secure defaults:
- **Web API**: Enabled by default for local access (port 8086)
- **Firewall**: Disabled by default to prevent accidental network exposure

To enable firewall configuration, you must explicitly use the `--enable-firewall` flag. This prevents security issues where automated installations (`-y`) would unintentionally expose the web interface to the network.

**Security recommendations:**
- Use the web API only on trusted local networks
- If network access is required, explicitly enable firewall rules with `--enable-firewall`
- Consider additional security measures (VPN, authentication) for remote access

Common flags (installer)
- `-y`, `--yes`, `--non-interactive` — accept defaults, run without prompts
- `--tui`, `--enable-tui` — request building/installing the TUI from source
- `--install-tui` — prefer installing prebuilt TUI companion if present in release assets
- `--force-build` — force build from source even if prebuilt binaries are available
- `--force-binaries` — force install of prebuilt binaries if available
- `--release-tag <tag>` — pin a specific release tag to use for prebuilt assets
- `--fetch-url <url>` — supply an explicit URL (tarball, zip, or binary)
- `--quiet` — reduce output
- `--debug-install` — save debug artifacts for the build to `/tmp` (built binary copy, generated `include/` and a `sha256.sum`) for reproducibility checks
- `--web-port <port>` — enable web API with a specific port (default: 8086)
- `--enable-firewall` — enable firewall port configuration (requires explicit opt-in for security)
- `--install-skin <archive>` — install a skin archive (tar.gz or zip) into the system skins directory and activate it (admin only)

Typical flows
1. Prebuilt binary available: installer downloads binary, installs to `/usr/local/bin/`, installs companion ctl/tui if present, sets up systemd unit and optionally enables web UI.
2. No prebuilt binary: installer will offer to download sources and build (asks to install build deps first unless `-y`).

Examples
- Non-interactive install using prebuilt assets (auto-detect latest release):
```bash
curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh | bash -s -- --yes
```

- Non-interactive install with firewall enabled (for network access):
```bash
curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh | bash -s -- --yes --enable-firewall
```

- Force build from source and enable TUI build:
```bash
curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh | bash -s -- --yes --force-build --tui
```

- Install prebuilt TUI companion:
```bash
curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh | bash -s -- --yes --install-tui
```

- Install and activate a skin (archive should contain a manifest.json with an 'id' value):
```bash
curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh | bash -s -- --yes --install-skin burn2cool_darkskin.tar.gz
```

Web API: upload a skin archive via the HTTP API to the daemon (admin-only). The request must be a JSON object like:
```json
{
	"archive": "<base64-encoded tar.gz or zip file>",
	"activate": true
}
```
Send this JSON payload to `POST /api/skins/upload` and the daemon will install the skin. On success the daemon returns `201 Created` with a JSON body like:

```json
{"ok":true, "installed":"<id>"}
```

Additional notes for HTTP uploads
- The server accepts `tar.gz` (gzip tar), `tar` (plain tar), and `zip` archive formats; it autodetects archive type by magic bytes and falls back through extraction strategies.
- The daemon will extract uploaded archives into a staging directory first, then copy into `SKINS_DIR/<id>` (where `<id>` is read from `manifest.json` or the directory name). If the archive contains a single top-level folder (e.g., `example/`), the installer strips that leading directory so `example` doesn't end up nested twice (no `example/example` path).
- Maximum decoded upload size configured in daemon is ~10MB (decoded bytes). The web UI prevents very large uploads (client side check at ~15MB accounting for base64). To upload larger skins, use the installer script (which can accept larger archives locally) or increase server limits.
- Upload returns `201 Created` on success and a JSON body of the form above. If `activate` is set to a boolean `true` or the string `"true"` in the request JSON body, the daemon will also activate the skin by writing `skin=<id>` into `/etc/cpu_throttle.conf`.
- The daemon's `install_skin` behavior is to overwrite existing skins with the same id; backups are not performed by default (production-ready upgrade workflow should use package-managed backups or copies if required).
- The server also exposes: `GET /api/skins` (list), `POST /api/skins/<id>/activate`, `POST /api/skins/<id>/deactivate`, `POST /api/skins/<id>/remove`, and `POST /api/skins/default`.

Safety notes
- **Security defaults**: Web API is enabled by default for local access, but firewall ports remain closed. Use `--enable-firewall` only when network access is explicitly required and secured.
- **Backward compatibility**: Existing installations are automatically detected and use conservative defaults to prevent unexpected changes during updates.
- **Remote execution reliability**: The installer downloads itself locally before requesting privileges, ensuring consistent behavior regardless of how it's executed (curl, wget, local file).
- **Privileges requirement**: Root privileges are always required for installation and are requested after local execution to avoid issues with remote environments.
- **Remote execution**: The installer automatically handles remote execution by downloading itself locally, ensuring consistent behavior regardless of how it's invoked.
- **Daemon management**: The installer stops running services before overwriting binaries (avoids "Text file busy"). This is skipped during remote execution to prevent self-termination.
- **Automatic cleanup**: Temporary files from remote execution are automatically removed after completion.
- Service files are backed up before replacement: `/etc/cpu_throttle.service.backup.<timestamp>`
- The installer will ask before installing packages for your distro unless run with `-y`.

Debug / reproducibility
- `--debug-install` tells the installer to preserve debugging artifacts in `/tmp` so you can compare builds and verify reproducibility. When enabled the installer will:
	- copy the built binary to `/tmp/cpu_throttle.<label>` where `<label>` is one of `forced`, `interactive`, or `built` depending on how the build was triggered
	- save a timestamped debug directory `/tmp/cpu_throttle_debug_<ts>_<label>/` containing the `include/` headers used for the build and a `sha256.sum`
	- print the built binary's sha256 to the console for quick comparison

Example: compare an interactive build vs `--force-build`
```bash
# force build (non-interactive)
./install_cpu-throttle.sh --force-build -y --debug-install

# interactive build (choose 'b' when prompted to build)
./install_cpu-throttle.sh --debug-install

# compare sha256s
sha256sum /tmp/cpu_throttle.forced /tmp/cpu_throttle.interactive
```

Note: if you publish release assets that contain generated files (for example pre-generated headers under `include/`), these can produce stale or divergent builds compared to the repository HEAD. Prefer releasing only source inputs (and run `make assets` as part of your release build pipeline) or ensure generated files are kept in sync.

For full behavior and edge-cases see the script header in `install_cpu-throttle.sh`.
