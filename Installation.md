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

Service installation (manual)
- Download sources or use the installer
- Build (if required) and copy binaries to `/usr/local/bin/`
- Create systemd unit (see Installer page for generated example)
- `sudo systemctl daemon-reload && sudo systemctl enable --now cpu_throttle.service`

See also: [Installer](https://github.com/DiabloPower/burn2cool/wiki/Installer-(install_cpu%E2%80%90throttle.sh)) (flags & examples) for advanced options and Configuration for `/etc/cpu_throttle.conf`.
