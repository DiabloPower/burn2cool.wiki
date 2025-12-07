This document describes the JSON-based localization system used by the native tray application (`gui_tray`). The goal is to keep the UI text externalized so new languages can be added without changing code.

## File layout

- `gui_tray/i18n/en.json` — default English file shipped with the repo.
- `gui_tray/i18n/<lang>.json` — additional language files, where `<lang>` is a short code like `de`, `fr`, `es`.

All language files must be valid JSON and follow the same key structure.

## Top-level sections and keys

The files organize strings into these top-level objects:

- `menu` — static menu labels and short messages
  - `status_initializing` — initial status label
  - `language` — language submenu label
  - `profiles_label` — label for the profiles submenu
  - `overview` — overview menu item
  - `open_web_ui` — open web UI item
  - `quit` — quit label
  - `failed_fetch_profiles` — message shown when profiles fetch fails
  - `no_profiles_available` — when no profiles are returned
  - `version_label` — version display format (e.g. "Version: %s")
  - `about` — about menu item

- `about` — about dialog
  - `title` — about dialog title

- `status` — strings used for the status line
  - `offline` — shown if daemon unreachable
  - `temperature_na` — temperature not available
  - `frequency_na` — frequency not available
  - `format` — printf-style format string for temperature and frequency (e.g. `"Status: %d°C, %.1f MHz"`)

- `messages` — notifications (titles and bodies)
  - `loaded_profile_title` — short title for a successful load notification
  - `loaded_profile_body` — printf-style body, expects profile name (`"Profile '%s' is now active."`)
  - `load_failed_title` — title for failure notifications
  - `load_failed_body` — printf-style body: expects profile name and error message
  - `contact_failed_body` — body when daemon cannot be reached
  - `no_response` — body when daemon returned no parseable response
  - `language_changed_title` — title for language change notification
  - `language_changed_body` — printf-style body: expects language name
  - `version_title` — title for version notification
  - `version_body` — printf-style body: expects version and port

- `meta` — metadata (optional, not required for validation)
  - `code` — language code
  - `name` — human-readable language name

## How the tray loads locale

1. On startup, the tray calls `load_locale_from_env()`:
   - First it checks `CPU_THROTTLE_LANG` environment variable.
   - If unset, it falls back to `LANG` and extracts the initial language code (e.g., `en_US.UTF-8` → `en`).
2. The tray attempts to read `i18n/<code>.json` and parse it with `json-c`.
3. If parsing fails or the file is missing, the tray falls back to `i18n/en.json` automatically.
4. For individual missing keys the code uses hard-coded English fallback strings.

### CLI override & per-user persistence

- The tray supports `--lang <code>` to force a language at startup. This overrides any persisted user choice and environment variables.
- When the user selects a language from the Language menu, the choice is written to a per-user config file at `~/.config/cpu_throttle_gui/.config` as JSON: `{ "lang": "de" }`.
- Startup preference order: `--lang` (CLI) → persisted user config → environment (`CPU_THROTTLE_LANG` / `LANG`) → fallback `en`.

### Validation script

- The repository includes `gui_tray/scripts/validate-i18n.sh` which validates JSON syntax for all files in `gui_tray/i18n/` and checks that each file contains the same keys as `en.json` (excluding optional `meta.name`).

### Custom config file (`--config`)

- Use `--config /path/to/file` to read/write the per-user config from a custom path (useful for testing). If not provided the default is `~/.config/cpu_throttle_gui/.config`.

## Adding a new language

1. Create `gui_tray/i18n/<code>.json` by copying `en.json` and translating strings.
2. Validate the JSON syntax (e.g. `jq . gui_tray/i18n/de.json`).
3. Start the tray with `CPU_THROTTLE_LANG=<code>` to verify:

```bash
CPU_THROTTLE_LANG=de ./gui_tray/burn2cool_tray --port 8086 &
```

## Best practices

- Avoid changing keys or removing keys from `en.json` after initial commitment — changing keys requires updating all translations.
- Use the same placeholders and ordering in format strings. The code uses `snprintf` with these placeholders.
- Keep translations short for menu items where space is limited.

## Debugging

- If a string is missing, the app will show an English fallback. To debug, run the tray in foreground and check the loaded `i18n/<code>.json` file with `jq`.
- Use `--lang <code>` to force a specific language for testing.
- Custom config with `--config /tmp/test.json` allows isolated testing of persistence.

## Future work

- Add more robust pluralization support if needed for complex messages.
- Optionally integrate with external i18n libraries for advanced features like parameter interpolation beyond printf-style.
- Expand validation script to check format string compatibility across locales.