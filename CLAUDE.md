# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ESP32-S3 ASCOM Alpaca **ObservingConditions** device using an MLX90640 32×24 infrared thermal camera and TSL2591 sky brightness sensor.  Exposes a standards-compliant Alpaca API for sky temperature, cloud cover, sky brightness, and sky quality monitoring, plus a live thermal viewer and trend charts in the browser.

## Development Environment

Arduino IDE 2.x project (`.ino` entry point).  Build and flash:
1. Open `SkyConditions_90640.ino` in Arduino IDE 2.x
2. Board: **ESP32S3 Dev Module**
3. Enable **PSRAM** in board settings (thermal JPEG staging buffer is 230 KB)
4. Install all required libraries (see below)
5. Set port, then Upload

No CLI build system — use Arduino IDE or `arduino-cli`.

## Required Libraries

| Library | Source |
|---------|--------|
| Adafruit MLX90640 | Library Manager |
| Adafruit TSL2591 | Library Manager |
| Adafruit BMP085 Unified | Library Manager (BMP180 support) |
| Adafruit BMP280 | Library Manager (BMP280 support) |
| Adafruit BME280 | Library Manager (BME280 support) |
| DHT sensor library (Adafruit) | Library Manager |
| WiFiManager (tzapu) | Library Manager |
| arduinoWebSockets (Markus Sattler) | Library Manager |
| ElegantOTA | Library Manager |
| ArduinoJson | Library Manager |
| PubSubClient | **Bundled** (`PubSubClient.h/.cpp` in project root – no Library Manager install needed) |

The ASCOM Alpaca protocol is implemented directly using the Arduino `WebServer` and `WiFiUDP` classes — no external Alpaca framework library is used.

## Architecture

### File Map

| File | Purpose |
|------|---------|
| `SkyConditions_90640.ino` | Entry point: WiFi, NTP, sensor init, main loop |
| `config.h` | All compile-time constants (pins, ports, FOV bounds, frame format) |
| `config_store.h/.cpp` | `DeviceConfig` struct + NVS Preferences load/save |
| `debug.h/.cpp` | Conditional serial debug wrapper (`Debug.print*`) |
| `sky_sensor.h/.cpp` | `SkyConditions` class – sensor data, stats, cloud cover, WebSocket frame |
| `cloud_model.h/.cpp` | Pure cloud-cover maths (no Arduino deps): effective thresholds, per-pixel cover, ambient EMA, AveragePeriod median window |
| `tools/cloud_replay/` | Desktop g++ harness for `cloud_model.cpp`: `--selftest` unit checks + replay of CloudRoll CSV / calibration data |
| `alpaca.h/.cpp` | ASCOM Alpaca HTTP server (port 11111) + UDP discovery FreeRTOS task |
| `web_ui_handler.h/.cpp` | Arduino `WebServer` (port 80) + `WebSocketsServer` (port 81) |
| `html_templates.h` | Inline HTML/CSS/JS generators for all pages, shared stylesheet, status bar (see `WEB_UI_STYLE_GUIDE.md`) |
| `history.h/.cpp` | Dual-resolution history ring buffers (30 s / 15 min buckets) |
| `sky_history.h/.cpp` | Persistent 90-day hourly rain/SQM/clear-sky history (NVS-backed), backs the Sky History calendar page |
| `mqtt_handler.h/.cpp` | MQTT client + Home Assistant autodiscovery (PubSubClient) |
| `dht_sensor.h/.cpp` | Optional ambient sensor: DHT11/22, BMP180, BMP280, BME280 |
| `rain_sensor.h/.cpp` | Two-pin relay rain/snow detection |
| `ntp_sync.h/.cpp` | SNTP start/stop from `DeviceConfig` (`ntpApply()`), last-sync time |
| `PubSubClient.h/.cpp` | Bundled MQTT client library (copied from ror_controller) |

### Communication Stack

```
MLX90640 ──[I2C SDA=8/SCL=9 @ 400kHz]──┐
TSL2591  ──[I2C SDA=8/SCL=9 @ 400kHz]──┴──> ESP32-S3 ──[WiFi]──>
    Port     80: Web UI (Arduino WebServer)
    Port     81: Live thermal WebSocket (binary, 784 bytes/frame @ 2 Hz)
    Port  11111: ASCOM Alpaca API (Arduino WebServer, custom implementation)
    UDP   32227: Alpaca discovery (FreeRTOS task, Core 0)
```

### ASCOM Alpaca Implementation

The Alpaca protocol is implemented from scratch in `alpaca.cpp` using the Arduino `WebServer` on port 11111.  There is no external Alpaca framework dependency.

**Implemented ASCOM properties/methods:**

| Property / Method | Source | Notes |
|-------------------|--------|-------|
| `SkyTemperature` | MLX90640 | Average of center 16×12 = 192 pixels |
| `Temperature` | Ambient sensor / MLX90640 | `dhtData` when `dhtType != 0` (1026 until a valid read); MLX90640 die temp otherwise |
| `CloudCover` | MLX90640 | Linear interp on ambient−sky delta (ambient-compensated thresholds); median over `AveragePeriod` |
| `SkyBrightness` | TSL2591 | Broadband lux, auto-gain |
| `SkyQuality` | TSL2591 | SQM mag/arcsec² |
| `Humidity` | DHT11/22, BME280 | Implemented only for `dhtType` 1, 2, 5 |
| `Pressure` | BMP180/280, BME280 | hPa, station pressure; `dhtType` 3–5 |
| `DewPoint` | DHT11/22, BME280 | Magnus formula from `dhtData` temperature + humidity |
| `TimeSinceLastUpdate(name)` | — | All implemented sensors + `""` (LatestUpdateTime, includes `dhtData.lastUpdateMs`) |
| `SensorDescription(name)` | — | All implemented sensors |
| `AveragePeriod` | NVS | **Hours** (ASCOM); persisted across reboots; median window for `CloudCover` |
| `Refresh` | — | Forces immediate sensor read |

All other `ObservingConditions` properties return `NotImplementedException` (error 1024).

**Key Alpaca protocol details:**
- `ClientID` / `ClientTransactionID` are matched case-insensitively; all other PUT parameters (e.g. `AveragePeriod`, `Connected`) are case-sensitive per spec
- Syntactically malformed requests (missing parameter, non-numeric value) → HTTP 400
- Semantically invalid values (e.g. negative `AveragePeriod`) → HTTP 200 + `ErrorNumber: 1025`
- `LatestUpdateTime` is tested by Conform as `TimeSinceLastUpdate("")` — returns a `double` (seconds since most recent sensor update across all sensors), not a DateTime string
- `SensorDescription` and `TimeSinceLastUpdate` for valid-but-unimplemented sensor names return error 1024, which prevents Conform's 6-retry loop

### UDP Discovery

Discovery runs in a dedicated FreeRTOS task pinned to Core 0 (`alpaca_disc`, stack 2048 bytes, priority 1).  This ensures immediate responses even while `mlx.getFrame()` blocks Core 1 for ~500 ms at 2 Hz.  The task owns its own `WiFiUDP` object; `handleAlpacaDiscovery()` in the main loop is a no-op.

### Cloud Cover Model

All maths lives in `src/sensors/cloud_model.cpp` (no Arduino deps, so `tools/cloud_replay` builds it with desktop g++ — run `--selftest` after changing it).  Per frame, `SkyConditions::update()`:

1. Smooths the ambient used for cloud cover (`AmbientSmoother`, EMA with `alpha = dt/(tau+dt)` from real frame spacing, `tau = cloudAmbTau`; resets on first frame, ambient-source change (env sensor ↔ MLX die), or a jump > `CLOUD_AMB_RESET_C`).  `getAmbientTemperature()` stays raw; `getCloudAmbient()` is the smoothed value.
2. Computes effective thresholds: `offset = cloudAmbSlope × (ambCloud − cloudAmbRef) [+ cloudDewSlope × (dewPoint − cloudDewRef)]`, added to both `cloudClearDelta` and `cloudOvercastDelta`.  Dew point comes from `dhtData` (NAN without humidity → dew term skipped).  Slopes of 0 = legacy fixed thresholds.
3. Mean and per-pixel cover from those thresholds; `getDisplayRange()` floating mode uses the same ambient/thresholds.
4. Pushes both into `CloudCoverWindow` (`CLOUD_AVG_SAMPLES` = 400 frames ≈ 33 min at 5 s) and caches the median over `AveragePeriod` hours (newest frame always included; longer periods use the whole ring).

`getCloudCover()` = reported median (Alpaca `CloudCover`, Switch device, MQTT `cloud_cover`); `getCloudCoverInstant()` = latest frame (Sky History clear-sky accumulation); `getCloudCoverMean()/Pixel()` = latest per-method values (trends, home page).

### Thread Safety

Both the ASCOM HTTP handlers and the Web UI handlers run on Core 1 (Arduino main loop) — no locking is needed between them.  The UDP discovery task on Core 0 does not access any shared data.

The `_frame[768]` array in `SkyConditions` is only written from `readSensor()` and only read from the same main loop, so no mutex is needed.

### WebSocket Binary Frame Format (784 bytes)

| Bytes | Content |
|-------|---------|
| 0–3 | float32 – frame minimum temperature |
| 4–7 | float32 – frame maximum temperature |
| 8–11 | float32 – frame median temperature |
| 12–15 | float32 – sky temperature (center 50% FOV average) |
| 16–783 | uint8 × 768 – palette index: 0–254 = position on the heatmap display range, 255 = "hot" (only with `heatmapHotMarker`; see below) |

**Heatmap display range** (`SkyConditions::getDisplayRange()`, shared by the WebSocket frame and `/thermal.jpg`): in floating mode (default) palette 0 = cloud ambient − effective clear threshold and 1 = cloud ambient − effective overcast threshold (see *Cloud Cover Model*); in fixed mode it spans `heatmapFixedMin`..`heatmapFixedMax`. Display only — cloud-cover calculations never use it.

**Heatmap palette** (`heatmapColor()` in `sky_sensor.cpp` is the single source of truth): floating mode uses the ClearDarkSky blue→white palette across the range; fixed mode uses blue→white from `heatmapFixedMin` up to `HEATMAP_WARM_START_C` (0 °C), then a white→yellow→orange→red warm tail up to `heatmapFixedMax`; values beyond either end clamp to the end colour. An optional hot-pixel marker (`heatmapHotMarker`, Setup → Imaging, **off by default**) uses index 255 (magenta) for pixels above `heatmapFixedMax` in fixed mode or ambient + `HEATMAP_HOT_MARGIN_C` (20 °C) in floating mode, and adds a magenta cap to the colour bar. The home page receives the 256-entry lookup table generated by `heatmapColor()`, so the live view and `/thermal.jpg` always match; the vertical colour bar beside the live view shows the scale.

### Center FOV Definition

32 cols × 24 rows.  Center 50% of each linear dimension:
- Columns 8–23 (16 cols), Rows 6–17 (12 rows) = 192 pixels total

Constants in `config.h`: `CENTER_COL_START`, `CENTER_COL_END`, `CENTER_ROW_START`, `CENTER_ROW_END`.

### History Ring Buffers

Two resolutions in `history.h/.cpp`:
- **Hi-res**: 120 buckets × 30 s = 60 minutes
- **Lo-res**: 96 buckets × 15 min = 24 hours

Each bucket stores avg/lo/hi for 8 metrics: sky temp, frame min/max, median, ambient, cloud cover, lux, SQM.  Served as JSON from `GET /history.json?minutes=N`.

### Sky History Calendar

`sky_history.h/.cpp` maintains five separate, NVS-persisted rings of `RAIN_HIST_RING_HOURS` (2160 = 90 days × 24 h) buckets, all indexed by `epochHour % RAIN_HIST_RING_HOURS`. Unlike the RAM-only buffers in `history.h`, these rings are written to NVS on every hour rollover so they survive reboot. The NVS namespace/keys are unchanged from the module's original rain-only version (`RAIN_HIST_NAMESPACE = "rainHist"`, key `wetSec`) so already-accumulated rain data survives the broadened scope; new rings use their own keys (`clearDay`, `clearNight`, `sqmAvg`, `sqmPeak`).

| Ring | Type | Meaning |
|------|------|---------|
| wet-seconds | `uint16_t` (0–3600) | rain/snow wet time, gated on `deviceConfig.rainEnabled` |
| clear-day-seconds | `uint16_t` (0–3600) | time with cloud cover < `clearCloudThreshold` while lux ≥ `nightLuxThreshold` |
| clear-night-seconds | `uint16_t` (0–3600) | same, while lux < `nightLuxThreshold` |
| SQM average | `int16_t` (mag/arcsec² × 100), sentinel `INT16_MIN` | average of night-only (lux < `nightLuxThreshold`) SQM samples that hour |
| SQM peak | `int16_t` (mag/arcsec² × 100), sentinel `INT16_MIN` | darkest (highest) night SQM sample that hour |

- The hour clock (`skyHistoryLoop()`, called unconditionally every `loop()`) requires a synced clock (`time(nullptr) >= RAIN_HIST_MIN_VALID_EPOCH`) and is otherwise a no-op; it advances regardless of `rainEnabled` so SQM/clear-sky tracking works without a rain sensor. `skyHistoryAccumulateCloud()` (called from `readSensor()`) and `skyHistoryAccumulateSqm()` (called from `readBrightness()`) feed the current hour's clear-sky and SQM accumulators independently of that tick, using their own elapsed-time deltas.
- Day/night classification is a simple instantaneous lux threshold (`deviceConfig.nightLuxThreshold`), not true sunrise/sunset — twilight samples can land on either side.
- A gap in operation (device off, or clock not yet synced) is zero/sentinel-filled for the missed hours rather than left undefined — the log only ever expresses "seconds observed" / "sample seen," so no reading is equivalent to no rain, no clear sky, and no SQM data.
- Served as JSON from `GET /skyhistory.json?days=N` (N = 1–90): `rainSec`, `clearDaySec`, `clearNightSec`, `sqmAvg`, `sqmPeak` — hourly UTC buckets, oldest first, plus `t0Epoch`/`nowEpoch` so the browser can re-bucket into its own local calendar days. `sqmAvg`/`sqmPeak` entries are JSON `null` when no night sample landed in that hour.
- The `/skyhistory` page (nav label "Sky History") renders a month-view calendar with a Rain / SQM (night) / Clear Sky mode toggle — each mode drives its own day-cell shading, labels, and monthly summary — plus prev/next navigation bounded to the 90-day window and a client-side CSV export (all metrics, regardless of the active mode) built from the already-fetched data.

### Persistent Configuration (`DeviceConfig`)

All runtime-tunable settings are stored in NVS under the `"skyCond"` namespace (keys ≤ 15 chars).  Loaded in `setup()` before `ntpApply()` and the Alpaca server start so the NTP sources are available.

| Field | NVS key | Default |
|-------|---------|---------|
| `sqmOffset` | `sqmOffset` | 0.0 |
| `sqmReference` | `sqmRef` | 108000.0 lux |
| `cloudClearDelta` | `cldClear` | 20.0 °C |
| `cloudOvercastDelta` | `cldOvercast` | 5.0 °C |
| `snapshotIntervalSec` | `snapSec` | 30 s |
| `jpegQuality` | `jpegQuality` | 80 |
| `heatmapRangeMode` | `heatMode` | 0 (floating: ambient − cloud deltas); 1 = fixed |
| `heatmapFixedMin` | `heatMin` | −45.0 °C |
| `heatmapFixedMax` | `heatMax` | +60.0 °C |
| `heatmapHotMarker` | `heatHot` | false |
| `tsl2591Integration` | `tslInteg` | 2 (300 ms) |
| `averagePeriod` | `avgPeriodH` | 0.0 h (latest frame). Old `avgPeriod` key (seconds, never applied) is ignored |
| `location` | `location` | "Observatory" |
| `ntpEnabled` | `ntpEn` | true |
| `ntpServer` / `ntpServer2` / `ntpServer3` | `ntpServer` / `ntpServer2` / `ntpServer3` | "time.google.com" / "" / "" (all blank → time.google.com) |
| `utcOffsetMin` | `utcOffMin` | 0 min (Web UI display only; −720 … 840) |
| `mqttEnabled` | `mqttEn` | false |
| `mqttServer` | `mqttServer` | "" |
| `mqttPort` | `mqttPort` | 1883 |
| `mqttUser` | `mqttUser` | "" |
| `mqttPassword` | `mqttPass` | "" |
| `mqttTopicPrefix` | `mqttTopicPfx` | "skyconditions" (+ MAC suffix if unchanged) |
| `cloudCoverMethod` | `cloudMethod` | 0 (mean) |
| `cloudPixelRegion` | `cloudPxRgn` | 0 (center FOV) |
| `cloudEdgeExclude` | `cloudEdge` | 2 px |
| `cloudAmbSlope` | `cldAmbSlope` | 0.0 (clamped −2 … 2) |
| `cloudAmbRef` | `cldAmbRef` | 0.0 °C |
| `cloudDewSlope` | `cldDewSlope` | 0.0 (clamped −2 … 2) |
| `cloudDewRef` | `cldDewRef` | 0.0 °C |
| `cloudAmbTau` | `cldAmbTau` | 0 s (off; max `CLOUD_AMB_TAU_MAX_S` = 1800) |
| `rainMode` | `rainMode` | 0 (relay) |
| `rainEnabled` | `rainEn` | true |
| `dhtType` | `dhtType` | 0 (disabled); 1=DHT11, 2=DHT22, 3=BMP180, 4=BMP280, 5=BME280 |
| `bmp280Addr` | `bmp280Addr` | 0x76 |
| `nightLuxThreshold` | `nightLux` | 1.0 lux |
| `clearCloudThreshold` | `clearCloud` | 20.0 % |

### Web UI conventions

Follows `WEB_UI_STYLE_GUIDE.md` (shared with ror_controller):
- Every page is `getPageHeader()` → `getPageTitle()` (h1 + version line) → `getNavBar()` (nav links + live status bar) → cards. All CSS is in `getCommonStyles()`; template strings are ASCII-only (HTML entities, `\uXXXX` in JS).
- The status bar polls `GET /api/status` every 2 s. It is the page's only poll: it fills the bar items (`statusItems()`), the red error line (`statusErrorText()`), every `data-live='<key>'` cell (`liveItems()`, the same helpers render the cell at page load) and ticks every `data-clock='utc-time|utc-date|local-time|local-date'` element from the device's `unix_ms` (0 until NTP sync).
- `/setup` is tabbed and streamed tab by tab (`buildSetupPage(emit, saved)`). The Cloud Cover … Network tabs are one `<form>`, so any Save Settings button saves all of them. WiFi and Device tabs sit outside it.
- `/firmware` frames ElegantOTA's `/update` in dark mode; the nav's **Update** link points there.

### `/save_config` checkboxes

The Setup form posts a hidden `form=full` field.  Only then does a missing checkbox (`heatHot`, `mqttEnabled`, `rainEnabled`, `safetyBcastEnabled`, `ntpEnabled`) mean "off"; a script posting a subset of fields leaves unmentioned checkboxes unchanged (`readCheckbox()` in `web_ui_handler.cpp`).  After saving, the handler 303-redirects to `/setup?saved=1#<tab>` (hidden `tab` field) so the same tab reopens with a "Settings saved" banner.

### NTP

`ntpApply()` (`src/time/ntp_sync.cpp`) runs after WiFi connects and again from `/save_config` when the NTP settings change, so no reboot is needed.  With `ntpEnabled` it calls `configTime(0, 0, ...)` with the non-blank `ntpServer`/`2`/`3` in order (SNTP keeps the pointers, which point into the static `deviceConfig`); all blank falls back to `NTP_DEFAULT_SERVER` (time.google.com).  Disabled stops SNTP, so after a reboot the clock is never set and Sky History records nothing.  A sync callback records `ntpLastSyncMs()` for the Network tab's status row.

The system clock always runs in UTC.  `utcOffsetMin` only shifts Web UI displays: `/api/status` sends it as `total_offset` and `data-clock='local-*'` elements apply it (no DST).  When it is non-zero the status bar and Home show local time labelled e.g. `UTC+05:30`.  Setup → Network → Time.

### MQTT / Home Assistant Autodiscovery

Implemented in `mqtt_handler.h/.cpp` using the bundled PubSubClient library.

**State topic:** `<prefix>/state` — JSON payload published every `MQTT_PUBLISH_INTERVAL` (30 s) and on reconnect.

```json
{
  "sky_temp": -12.5,    "ambient_temp": 18.2,
  "frame_min": -18.0,   "frame_max": 25.0,   "frame_median": 4.3,
  "cloud_cover": 35.0,  "cloud_cover_mean": 35.0, "cloud_cover_pixel": 32.1,
  "cloud_clear_eff": 27.7, "cloud_overcast_eff": 17.7, "amb_cloud": 18.1,
  "lux": 0.0023,        "sqm": 21.5,
  "humidity": 62.4,     "pressure": 889.0,
  "has_data": true,     "has_brightness": true,
  "ip": "192.168.x.x",  "version": "0.7.0"
}
```

`cloud_cover` is the `AveragePeriod` median of the selected method; `cloud_cover_mean` / `cloud_cover_pixel` are the latest frame.  `cloud_clear_eff` / `cloud_overcast_eff` are the ambient-compensated thresholds and `amb_cloud` the (optionally smoothed) ambient they were computed from.

`humidity` / `pressure` are present only when the configured ambient sensor provides them (`envHasHumidity()` / `envHasPressure()` in `dht_sensor.h`, shared with Alpaca and the Web UI) **and** it has had a first valid read.

**Value topics:** `<prefix>/sky_temp`, `<prefix>/cloud_cover`, `<prefix>/lux`, `<prefix>/sqm` — the same values as the JSON keys, as bare-number payloads (`publishValue()`), not retained, published right after state. `lux`/`sqm` are skipped until `hasBrightnessData()`. For clients that only accept numeric payloads (indi-allsky `mqtt_broker_sensor`).

**Image topic:** `<prefix>/thumbnail` — retained binary JPEG (the same image served at `/thermal.jpg`), published alongside state.

**Availability topic:** `<prefix>/availability` — LWT publishes `"offline"`, normal connect publishes `"online"` (retained).

**Publish rate:** state + thumbnail published together, at most once every 30 s (`MQTT_PUBLISH_INTERVAL`).  Also published once on (re)connect.

**HA discovery entities** (published with retain):
- `sky_temperature` — °C, device_class temperature
- `ambient_temperature` — °C, device_class temperature
- `cloud_cover` / `cloud_cover_mean` / `cloud_cover_pixel` — %
- `sky_brightness` — lx, device_class illuminance
- `sky_quality` — mag/arcsec²
- `frame_min_temp` / `frame_max_temp` / `frame_median_temp` — °C
- `humidity` — %, device_class humidity (`dhtType` 1, 2, 5)
- `pressure` — hPa, device_class atmospheric_pressure (`dhtType` 3–5)
- `rain_wet` — `binary_sensor`, device_class moisture
- `sky_thermal_image` — `image` entity, `image/jpeg`, points to thumbnail topic. `image_encoding` is omitted (raw binary); HA only accepts `"b64"` or `"raw"` and rejects anything else.

All `sensor` entities carry `state_class: measurement`. Discovery is published on every (re)connect; when the sensor type doesn't provide humidity/pressure, an empty retained config is published instead so HA removes the stale entity.

**Topic prefix default:** `skyconditions` auto-appended with the lowercase MAC hex to avoid broker collisions.  Set a custom prefix in Setup → MQTT to override.

**No inbound command topic** — this is a read-only sensor device.

## WiFi

Credentials managed by WiFiManager.  On first boot (or after `POST /reset_wifi`) the device creates captive portal AP **SkyCond-Setup** (password: `skycond123`).

To change the network without a full reset: `GET /wifi/scan` returns a JSON array of nearby APs; `POST /wifi/connect` (fields: `ssid`, `password`) calls `WiFi.begin()` which persists credentials to NVS, then reconnects in place.  On next reboot `autoConnect()` uses the updated credentials.

## CONFORM Status

Passes ASCOM Conform Universal 4.2.1 with **0 errors, 0 issues**.  The Alpaca Protocol Check also passes with 0 errors, 0 issues (2 INFO messages about case-insensitive `ClientTransactionID` handling, which is correct per spec and cannot be suppressed).
