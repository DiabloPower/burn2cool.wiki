## Notable changes (v3 installer)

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

Typical flows
1. Prebuilt binary available: installer downloads binary, installs to `/usr/local/bin/`, installs companion ctl/tui if present, sets up systemd unit and optionally enables web UI.
2. No prebuilt binary: installer will offer to download sources and build (asks to install build deps first unless `-y`).

Examples
- Non-interactive install using prebuilt assets (auto-detect latest release):
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh)" -- --yes
```

- Force build from source and enable TUI build:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh)" -- --force-build --tui
```

- Install prebuilt TUI companion:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh)" -- --install-tui
```

Safety notes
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
