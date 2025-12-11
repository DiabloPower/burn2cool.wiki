# Burn2Cool GUI Tray Application

The Burn2Cool GUI tray application (`burn2cool_tray`) provides a system tray interface for monitoring and controlling the CPU throttling daemon. It offers real-time status updates, profile management, and quick access to the web UI.

## Features

- **System Tray Integration**: Runs in the system tray with a customizable icon (prefers larger `about.png` for better scalability).
- **Real-Time Monitoring**: Displays current CPU temperature and frequency in the tray menu.
- **Profile Management**: Load and switch between saved throttling profiles directly from the tray.
- **Web UI Access**: Open the embedded web dashboard with a single click.
- **Overview Window**: Launch a detailed overview window showing charts and controls.
- **Multi-Language Support**: Switch UI language from the tray menu (supports locales from `i18n/` directory).
- **Socket Communication**: Uses efficient Unix socket communication with the daemon by default, falls back to HTTP when `--port` is specified.

## Installation

The GUI is included in the installer. Select "GUI" during installation to build and install the tray application.

## Usage

Launch the tray application:

```bash
burn2cool_tray [OPTIONS]
```

### Command-Line Options

- `--port <port>`: Set the daemon HTTP port (default: 8086). Forces HTTP communication instead of socket.
- `--lang <code>`: Force UI language (overrides environment and saved preference). Examples: `en`, `de`.
- `--config <path>`: Use a custom per-user config file path (reads/writes JSON with `{"lang": "<code>"}`).
- `--help`, `-h`: Show help and exit.
- `--version`, `-V`: Print version and exit.

### Tray Menu

Right-click the tray icon to access:

- **Status**: Shows current temperature and frequency (updates every 5 seconds).
- **Version**: Displays the application version.
- **Profiles**: Submenu to load saved profiles.
- **Overview**: Opens the detailed overview window.
- **Open Web UI**: Launches the web dashboard in your default browser.
- **Language**: Switch UI language (populated from available `i18n/*.json` files).
- **About**: Shows application info and logo.
- **Quit**: Exit the tray application.

## Configuration

- **Language**: Saved in `~/.config/cpu_throttle_gui/.config` as JSON. Can be overridden with `--config`.
- **Icons**: Uses `about.png` for the tray icon if available (larger and sharper). Falls back to `icon.png` or embedded favicon.
- **Communication**: Prefers Unix socket (`/tmp/cpu_throttle.sock`) for status and commands. Use `--port` to force HTTP.

## Dependencies

- GTK 3
- Ayatana AppIndicator
- libcurl
- libjson-c
- libnotify
- libgdk-pixbuf

## Notes

- The tray application communicates with the daemon via socket for better performance.
- Icon theming: Copies icons to `~/.local/share/icons/hicolor/` for system integration.
- Notifications: Uses libnotify for profile load feedback.
- Overview window: Implemented in `overview.c`, shows real-time data.</content>
<parameter name="filePath">/mnt/ada/devel/coding/C/Linux_cpu_throttle/WIKI_DRAFT/GUI_Tray.md