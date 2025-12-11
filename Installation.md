# Installation

This page summarizes recommended installation methods and links to deeper guides.

Recommendations
- For end users: use prebuilt binaries from the Releases page. This is simplest and safest.
- For package maintainers or developers: build from source (see Build & Development page).

Quick Start — prebuilt binary
```bash
# Replace <tag> with the chosen release tag (e.g. v3.0)
wget -O cpu_throttle https://github.com/DiabloPower/burn2cool/releases/download/<tag>/cpu_throttle
chmod +x cpu_throttle
sudo ./cpu_throttle
```

Installer — one-liner (preferred for installations requiring a service)

```bash
# The installer automatically handles remote execution
bash -c "$(curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh)" -- --yes
```

For network access to the web UI, explicitly enable firewall configuration:

```bash
# Enable firewall for web UI access (use only on trusted networks)
bash -c "$(curl -fsSL https://raw.githubusercontent.com/DiabloPower/burn2cool/main/install_cpu-throttle.sh)" -- --yes --enable-firewall
```

Service installation (manual)
- Download sources or use the installer
- Build (if required) and copy binaries to `/usr/local/bin/`
- Create systemd unit (see Installer page for generated example)
- `sudo systemctl daemon-reload && sudo systemctl enable --now cpu_throttle.service`

**Security note**: The web API is enabled by default for local access. If network access is required, use `--enable-firewall` during installation to open the necessary ports.

See also: Installer (flags & examples) for advanced options and Configuration for `/etc/cpu_throttle.conf`.

Skins installation
- The installer can install a skin via `--install-skin <archive>` (admin-only) into `/usr/local/share/burn2cool/skins`.
- The web UI also supports uploading a skin (via the Skins modal) and shows a progress bar during upload.
