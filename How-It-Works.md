# How It Works

This page explains the internal workings of the burn2cool CPU throttle daemon, including where temperature data comes from, when it's read, why throttling occurs, how frequencies are calculated, and what actions are taken.

## Data Sources

Temperature data is sourced from the system sensor interfaces. On modern kernels the daemon prefers HWMon sensors (files like `/sys/class/hwmon/hwmon*/temp*_input`) and will use them when they appear to be CPU/package sensors. If no suitable HWMon sensor is found it falls back to thermal zones like `/sys/class/thermal/thermal_zone*/temp`.

- **Default behavior**: The daemon auto-detects the best CPU sensor — it prefers HWMon sensors when available and otherwise auto-detects a CPU thermal zone (typically `thermal_zone0`) by scanning available zones and preferring those with "cpu" or "x86_pkg_temp" in their type.
- **Manual override**: Use `--sensor <path>` to explicitly choose a sensor path, or use `--sensor-source <auto|hwmon|thermal>` to prefer a source type. The web UI exposes the detected `sensor` path and `Sensor Source` (HWMon vs Thermal) in the status panel so you can verify which input is used. You can also reset the sensor to `auto` from the web UI (via the Sensor settings modal) to re-enable HWMon-first auto-detection. The Sensor modal (⚙) lets you pick a specific HWMon input or reset to auto, and also manage which sensors/devices are excluded from averaging.

### UI behavior
- When using thermal zones: the Settings panel shows available thermal zones and the `Excluded Types` input applies to thermal zone types.
- When using HWMon: the Settings panel shows a summary of available HWMon devices; open the Sensor modal (⚙) to pick a specific device or manage exclusions. The `Excluded Types` control will act on HWMon device names/labels when HWMon mode is active.
- The `Use Avg Temp` toggle always controls averaging in the currently active mode (thermal zones or HWMon sensors).
- **Average mode**: With `--avg-temp`, the daemon averages temperatures across all CPU-related thermal zones for more accurate readings. Certain types can be excluded via `excluded_types` (e.g., "int3400,wifi").

## Timing

- **Temperature polling**: Every 1000 ms (1 second) in the main daemon loop.
- **Socket polling**: Every 250 ms for handling control commands via Unix socket or HTTP.
- **Frequency updates**: Only when the calculated frequency changes significantly (>10% of the frequency range) to avoid excessive writes.

## Why Throttling?

The daemon dynamically adjusts the CPU's maximum frequency to prevent overheating while maintaining performance. Throttling starts early (30°C below `temp_max`) for a gentle curve, reducing power consumption and heat generation as temperatures rise.

## Calculation Logic

The daemon uses linear scaling with hysteresis:

- **Throttling range**: From `temp_max - 30°C` (e.g., 65°C) to `temp_max` (e.g., 95°C).
- **Frequency scaling**: Linear from 100% of max_freq at the start to 50% of max_freq at `temp_max`.
- **Formula**:
  ```
  throttle_start = temp_max - 30
  if temp >= temp_max:
      target_freq = min_freq (or safe_min if set)
  elif temp >= throttle_start:
      temp_range = temp_max - throttle_start
      freq_range = max_freq / 2
      temp_above_start = temp - throttle_start
      target_freq = max_freq - (freq_range * temp_above_start) / temp_range
      if target_freq < safe_min: target_freq = safe_min
  else:
      target_freq = max_freq
  ```
- **Hysteresis**: Changes only occur if the temperature deviates by ≥3°C from the last throttle point, preventing oscillations.
- **Safe limits**: `safe_min` and `safe_max` clamp the frequency range.

## What Happens

- **Frequency adjustment**: Writes the target frequency to `/sys/devices/system/cpu/cpu*/cpufreq/scaling_max_freq` for each CPU core.
- **Logging**: Outputs to console or log file (e.g., "Temp: 75°C → MaxFreq: 2500000 kHz").
- **Runtime control**: Accepts commands via Unix socket (`/tmp/cpu_throttle.sock`) or HTTP API for live adjustments.
- **Emergency mode**: At ≥`temp_max`, immediately drops to minimum frequency.

This ensures smooth, efficient CPU management without abrupt performance drops.