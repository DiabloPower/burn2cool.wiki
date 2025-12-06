## Notable changes (v2 installer)

- Distro compatibility: The installer maps common dependency names to distro-specific packages (Debian/Ubuntu, RHEL/Fedora, SUSE, Alpine, Arch) and improves detection of `ncurses`/`ncursesw` for reliable TUI builds.
- Firewall idempotency: Firewall rules are checked before being added (ufw, firewalld, nftables, iptables) to avoid duplicate entries.
- Privileges: The installer no longer auto re-execs with `sudo`. Run the one-liner or the script and it will request privileges only where required.

This page documents the installer script shipped with the project. It supports multiple workflows:
- Prefer prebuilt release binaries (download & install)
- Build from source (fallback or forced)
- Install companion binaries (`cpu_throttle_ctl`, `cpu_throttle_tui`)
- Create and enable a systemd service and optionally open firewall ports for the web UI

Common flags (installer)
- `-y`, `--yes`, `--non-interactive` — accept defaults, run without prompts
- `--tui`, `--enable-tui` — request building/installing the TUI from source
- `--install-tui` — prefer installing prebuilt TUI companion if present in release assets
- `--force-build` — force build from source even if prebuilt binaries are available
- `--force-binaries` — force install of prebuilt binaries if available
- `--release-tag <tag>` — pin a specific release tag to use for prebuilt assets
- `--fetch-url <url>` — supply an explicit URL (tarball, zip, or binary)
- `--quiet` — reduce output

Typical flows
1. Prebuilt binary available: installer downloads binary, installs to `/usr/local/bin/`, installs companion ctl/tui if present, sets up systemd unit and optionally enables web UI.
2. No prebuilt binary: installer will offer to download sources and build (asks to install build deps first unless `-y`).

Examples
- Non-interactive install using prebuilt assets (auto-detect latest release):
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh)" -- -y
```

- Force build from source and enable TUI build:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh)" -- --force-build --tui
```

Safety notes
- The installer stops a running service before overwriting the binary (avoids "Text file busy").
- Service files are backed up before replacement: `/etc/cpu_throttle.service.backup.<timestamp>`
- The installer will ask before installing packages for your distro unless run with `-y`.

For full behavior and edge-cases see the script header in `install_cpu-throttle.sh`.
