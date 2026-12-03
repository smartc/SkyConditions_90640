# SkyConditions_90640

ESP32-S3 ASCOM Alpaca **ObservingConditions** device using an MLX90640 32×24 infrared thermal camera and TSL2591 sky brightness sensor.  Provides a fully standards-compliant Alpaca API for sky temperature, cloud cover, sky brightness, and sky quality monitoring — plus a live thermal viewer and trend charts in the browser.

**Current version: 0.7.2**

---

## Features

- **ASCOM Alpaca ObservingConditions** (device 0, port 11111, Interface v1)
  - SkyTemperature, Temperature, CloudCover, SkyBrightness, SkyQuality, plus Humidity / Pressure / DewPoint when an ambient sensor (DHT / BMP / BME280) is enabled
  - TimeSinceLastUpdate (all sensors, including LatestUpdateTime via empty SensorName)
  - SensorDescription, AveragePeriod, Refresh
- **ASCOM Alpaca SafetyMonitor** (device 0, port 11111, Interface v1)
  - IsSafe backed by rain/snow relay sensor; hidden from discovery when rain sensor is disabled
- **ASCOM Alpaca Switch** (device 0, port 11111, ISwitchV2)
  - One read-only analog switch: cloud cover percentage (0–100%), GetSwitch=true when ≥ 50%
- **UDP discovery** on port 32227 — runs on FreeRTOS Core 0 (independent of sensor reads)
- **Dual cloud cover calculation**
  - *Mean method*: linear interpolation on the center-FOV average ambient−sky delta
  - *Per-pixel method*: per-pixel interpolation across a configurable region, then averaged
  - Both methods trended simultaneously; Setup page toggle selects which value is reported to Alpaca
  - Live thermal view bounding box tracks the configured per-pixel region
- **Optional rain / snow sensor** — two-pin relay detection; relay closure = wet
- **DDA-compatible Safety Sensor UDP broadcast** — periodically broadcasts rain safety status on the local subnet in the Dark Dragon Astronomy park-sensor JSON format, allowing devices such as a Roll-Off Roof controller to discover the sensor and react to weather conditions automatically; port, interval, and enable state are runtime-configurable
- **Optional ambient sensor** — runtime-selectable: DHT11, DHT22, BMP180, BMP280, or BME280; replaces MLX90640 die temp as ambient reference for cloud cover calculations
- **MQTT / Home Assistant autodiscovery** — publishes all sensor values + thermal thumbnail; HA entities created automatically on connect
- **ClearDarkSky colormap** for the thermal heatmap — dark navy (clear/cold) through white (overcast/warm), anchored to calibration thresholds (floating) or a fixed °C range with a warm tail (default −45 … +60 °C, ending in red); a colour bar beside the live view shows the scale
- **Live thermal WebSocket stream** on port 81 — 784-byte binary frames at 2 Hz, bicubic-smoothed in the browser
- **Browser UI** on port 80
  - Home page: current readings, live thermal image, dual cloud cover values, brightness, rain status, humidity
  - Trends page: 60-min and 24-h charts for all sensors
  - Sky History page (`/skyhistory`): 90-day month calendar with Rain / SQM (night) / Clear Sky views — accumulated rain duration, night sky-quality average & peak, and day/night clear-sky hours — in the browser's local time zone, with CSV export
  - Setup page: full calibration, sensor enable/type selection, MQTT, NTP, network settings, WiFi scan & reconnect
  - Debug console (`/console`): live serial log with deduplication and copy button
- **Raw thermal matrix endpoint** — `GET /thermalmatrix` returns the full 32×24 temperature array as JSON
- **OTA firmware updates** via ElegantOTA, on the **Update** page (`/firmware`)
- **WiFi management** — scan for networks and reconnect without a full credential reset (Setup page → WiFi)
- **History ring buffers**: 30-second buckets (60 min hi-res) + 15-minute buckets (24 h lo-res)
- **Persistent sky history**: hourly rain wet-time, night SQM avg/peak, and day/night clear-sky-hours logs covering 90 days, survives reboot, backing the Sky History calendar
- Persistent configuration in NVS flash (survives reboots)
- Passes ASCOM Conform Universal 4.2.1 with **0 errors, 0 issues** on all three devices

---

## Hardware

### Supported Boards

| Board | Notes |
|-------|-------|
| **Seeed XIAO ESP32-S3 Sense Plus** + Grove Shield | Primary target (`#define BOARD_XIAO_SENSE` in `config.h`) |
| ESP32-S3 Dev Module | Alternate; comment out `BOARD_XIAO_SENSE` |

Enable **PSRAM** in board settings — the thermal JPEG staging buffer requires ~230 KB.

### Sensors

| Component | Part | I2C Address |
|-----------|------|-------------|
| Thermal camera | Melexis MLX90640 32×24 IR array | 0x33 |
| Sky brightness | AMS TSL2591 | 0x29 |
| Ambient (optional) | DHT11 / DHT22 / BMP180 / BMP280 / BME280 | GPIO or I2C |

### Wiring (XIAO ESP32-S3 Sense + Grove Shield)

| Signal | XIAO Pin | GPIO |
|--------|----------|------|
| I2C SDA | D4 | GPIO 5 |
| I2C SCL | D5 | GPIO 6 |
| Rain relay drive | D8 | GPIO 7 |
| Rain relay sense | D9 | GPIO 8 |
| DHT data | D7 | GPIO 44 |

The rain sensor uses two pins: drive pin is held OUTPUT HIGH; relay closure pulls the sense pin HIGH (INPUT_PULLDOWN).  No external components required.

BMP180 / BMP280 / BME280 share the existing I2C bus — no extra GPIO needed.

### Wiring (ESP32-S3 Dev Module)

| Signal | GPIO |
|--------|------|
| I2C SDA | GPIO 8 |
| I2C SCL | GPIO 9 |

---

## 3D-Printed Enclosure

The `Enclosure/` directory contains STL files and a master 3MF project for the weatherproof housing.  The design is sized for a **Seeed XIAO ESP32-S3** mounted on the **Grove Expansion Board**.

### Print Files

| File | Material | Notes |
|------|----------|-------|
| `Housing - Base.stl` | ASA or PETG | Main enclosure body |
| `Housing - Top.stl` | ASA or PETG | Lid |
| `Housing - Bracket.stl` | ASA or PETG | Mounting bracket |
| `Housing - Bracket Clamp.stl` | ASA or PETG | Bracket clamp |
| `Housing - Plug.stl` | ASA or PETG | Port plug |
| `Sensor Insert Plate.stl` | ASA or PETG | Sensor mounting plate |
| `Stevenson Screen.stl` | ASA or PETG | Stevenson radiation shield (requires supports) |
| `Stevenson Screen - Base Cap.stl` | ASA or PETG | Base cap for Stevenson screen |
| `TPU Housing Body Gasket.stl` | TPU | Weatherproof lid seal |
| `TPU Sensor Insert Gasket.stl` | TPU | Sensor plate seal |
| `TPU Cable Grommet.stl` | TPU | Cable entry grommet |
| `Sky Conditions 90640 - Enclosure.3mf` | — | Master 3MF project (all parts, orientations, materials) |

### Assembly Notes

- **Material:** Print structural parts in **ASA** (preferred outdoors) or **PETG**.  Print gaskets and grommets in **TPU**.
- **Stevenson screen:** Requires supports due to overhangs.
- **Heatset inserts required:**

  | Size | Location |
  |------|----------|
  | M3 | Lid-to-body and bracket fasteners |
  | M2.5 | PCB/expansion board mounting |
  | M2 | Sensor plate and smaller internal fasteners |

- **Fasteners:** Matching M3 / M2.5 / M2 socket-head or pan-head screws.
- **Lens holder:** The Uxcell 20 mm LED lens holder is glued into the top of the housing directly over the TSL2591.
- **Strain relief:** A 3/8″ PVC strain relief fitting is used for the MLX90640 cable entry.

---

## Bill of Materials

| Component | Part | Notes |
|-----------|------|-------|
| Microcontroller | Seeed XIAO ESP32-S3 | |
| Expansion board | Seeed Grove Expansion Board for XIAO | Provides I2C headers and convenient wiring |
| Thermal camera | MLX90640 (TO-92 can format) | I2C, 32×24 IR array |
| Sky brightness | Adafruit TSL2591 | I2C, auto-gain |
| Rain / snow sensor | Relay-based heated sensor | [AliExpress](https://www.aliexpress.com/item/1005005479538840.html) |
| Lens holder | Uxcell 20 mm LED lens holder | [Amazon](https://a.co/d/01UBlwtW) — glued over TSL2591 aperture |
| Strain relief | 3/8″ PVC strain relief fitting | MLX90640 cable entry |
| Hookup wire | 22–26 AWG | I2C bus, sensor connections |

---

## Required Libraries

Install via Arduino IDE Library Manager unless noted:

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
| **PubSubClient** | **Bundled** — `PubSubClient.h/.cpp` in project root |

---

## Build & Flash

1. Open `SkyConditions_90640.ino` in Arduino IDE 2.x
2. Select board: **XIAO_ESP32S3** or **ESP32S3 Dev Module**
3. Enable **PSRAM** in board settings
4. Select the correct port
5. Upload

---

## First Boot / WiFi Setup

On first boot (or after a full WiFi reset) the device creates a captive-portal access point:

- **SSID:** `SkyCond-Setup`
- **Password:** `skycond123`

Connect, choose your home network, and the device restarts and joins it.  The assigned IP is shown on the serial monitor.

To change the WiFi network without a full reset, use **Setup → WiFi → Scan for Networks**, select the target AP, enter the password, and click **Change WiFi**.  The device reconnects in place; credentials are persisted to NVS.

---

## ASCOM Alpaca Interface

All three devices are served on port **11111**.  Setup/UI URLs on port 11111 redirect to the web UI on port 80.

### ObservingConditions (device 0)

| ASCOM Property | Source | Notes |
|----------------|--------|-------|
| `SkyTemperature` | MLX90640 | Average of center 16×12 (192) pixels |
| `Temperature` | Ambient sensor / MLX90640 | Ambient sensor (DHT/BMP/BME280) when one is configured; MLX90640 die temp otherwise |
| `CloudCover` | MLX90640 | Configurable: mean or per-pixel method (Setup page) |
| `SkyBrightness` | TSL2591 | Broadband lux with auto-gain |
| `SkyQuality` | TSL2591 | mag/arcsec² from SQM formula |
| `Humidity` | DHT / BME280 | %RH — only implemented when a humidity-capable sensor is enabled |
| `Pressure` | BMP180 / BMP280 / BME280 | Station (unadjusted) pressure in hPa — only implemented when a pressure-capable sensor is enabled |
| `DewPoint` | DHT / BME280 | °C, calculated (Magnus formula) from ambient temperature and humidity |

Environmental properties report `ValueNotSetException` (1026) while the configured sensor has no valid reading; their `SensorDescription` / `TimeSinceLastUpdate` follow the same rules, and `TimeSinceLastUpdate("")` includes the ambient sensor's last read.

RainRate, StarFWHM, WindDirection, WindGust, WindSpeed return `NotImplementedException`.

### SafetyMonitor (device 0)

| Property | Behaviour |
|----------|-----------|
| `IsSafe` | `true` = relay open (dry); `false` = relay closed (wet/rain) |

Hidden from Alpaca discovery when the rain sensor is disabled in Setup.

### Switch (device 0) — Cloud Cover Indicator

| Switch | Name | Type | Range | Notes |
|--------|------|------|-------|-------|
| 0 | Cloud Cover | Analog, read-only | 0–100 | Same value as `CloudCover`; `GetSwitch` = true when ≥ 50% |

### Discovery

UDP discovery (port 32227) runs in a dedicated FreeRTOS task pinned to Core 0 so it responds immediately regardless of sensor read timing on Core 1.

---

## Web UI

| URL | Content |
|-----|---------|
| `http://<ip>/` | Live status: temperatures, cloud cover, lux/SQM, rain, humidity, thermal image |
| `http://<ip>/trends` | 60-min and 24-h trend charts |
| `http://<ip>/skyhistory` | 90-day Sky History calendar (Rain / SQM / Clear Sky views) |
| `http://<ip>/skyhistory.json?days=N` | Raw hourly rain/SQM/clear-sky JSON (N = 1–90) |
| `http://<ip>/setup` | Configuration, in tabs (Cloud Cover, Sky Quality, Imaging, Sensors, MQTT, Network, WiFi, Device) |
| `http://<ip>/console` | Live serial debug console |
| `http://<ip>/thermal.jpg` | Latest thermal JPEG snapshot |
| `http://<ip>/thermalmatrix` | Raw 32×24 temperature matrix as JSON |
| `http://<ip>/history.json?minutes=N` | Raw history JSON (N = 5–1440) |
| `http://<ip>/firmware` | Firmware update (ElegantOTA's `/update`, framed in the site layout) |
| `http://<ip>/update` | ElegantOTA firmware update (bare library page; scripts can still POST here) |
| `http://<ip>/api/status` | Status-bar JSON polled by every page (sky, rain, ambient, WiFi, MQTT, errors, device clock) |
| `http://<ip>/wifi/scan` | GET — JSON array of nearby WiFi networks |
| `http://<ip>/wifi/connect` | POST (ssid, password) — reconnect without credential reset |
| `http://<ip>/reset_wifi` | POST — clear WiFi credentials and restart |

WebSocket live stream: `ws://<ip>:81` — 784-byte binary frames (see below).

---

## WebSocket Frame Format (784 bytes)

| Bytes | Type | Content |
|-------|------|---------|
| 0–3 | float32 | Frame minimum temperature (°C) |
| 4–7 | float32 | Frame maximum temperature (°C) |
| 8–11 | float32 | Frame median temperature (°C) |
| 12–15 | float32 | Sky temperature — center 50% FOV average (°C) |
| 16–783 | uint8 × 768 | Palette index per pixel: 0–254 across the heatmap display range, 255 = above the "hot" threshold (optional, off by default) |

---

## MQTT / Home Assistant

Enable in Setup → MQTT.  The device publishes to `<prefix>/state` every 30 seconds and on reconnect, and sends a thermal thumbnail to `<prefix>/thumbnail`.  The same publish also sends `sky_temp`, `cloud_cover`, `lux` and `sqm` as bare numbers on `<prefix>/sky_temp`, `<prefix>/cloud_cover`, `<prefix>/lux` and `<prefix>/sqm` (lux/SQM only once the TSL2591 has a reading), for clients that can't parse JSON such as indi-allsky's MQTT Broker Sensor.  Home Assistant discovery entities are published automatically on connect.

**State payload (JSON):**
```json
{
  "sky_temp": -12.5,    "ambient_temp": 18.2,
  "frame_min": -18.0,   "frame_max": 25.0,   "frame_median": 4.3,
  "cloud_cover": 35.0,  "cloud_cover_mean": 35.0, "cloud_cover_pixel": 32.1,
  "cloud_clear_eff": 27.7, "cloud_overcast_eff": 17.7, "amb_cloud": 18.1,
  "lux": 0.0023,        "sqm": 21.5,
  "has_data": true,     "has_brightness": true,
  "ip": "192.168.x.x",  "version": "0.7.0"
}
```

**HA entities auto-created:** sky_temperature, ambient_temperature, cloud_cover, cloud_cover_mean, cloud_cover_pixel, sky_brightness, sky_quality, frame_min/max/median_temp, sky_thermal_image.

The topic prefix defaults to `skyconditions-<MAC>` to avoid broker collisions.  Override it in Setup → MQTT.

---

## Cloud Cover

Two methods run on every frame and are trended independently:

**Mean method** — computes a single ambient−sky delta using the center-FOV (16×12 pixel) average, then linearly interpolates to 0–100%.

**Per-pixel method** — applies the same interpolation to each pixel in the selected region, then averages the results.

Region options (Setup page): *Centre FOV* (192 pixels) or *Full Frame* with a configurable edge exclusion border.

The **Cloud Cover Method** toggle on the Setup page selects which value is reported to ASCOM Alpaca.  Both are always shown on the home page and in trend charts.  The red bounding box in the live thermal view tracks the per-pixel region.

**Ambient compensation (optional).**  A clear sky's ambient−sky delta grows with ambient temperature (≈ 0.6 °C per °C at the reference site), so fixed thresholds that suit a cold night report a warm overcast afternoon as clear.  Both thresholds can shift together:

```
offset   = Ambient Slope × (ambient − Ambient Ref) [+ Dew-Point Slope × (dew point − Dew-Point Ref)]
clear    = Cloud Clear Delta    + offset
overcast = Cloud Overcast Delta + offset
```

Slopes default to 0 (fixed thresholds).  The dew-point term needs a humidity sensor (DHT11/22, BME280).  The home page shows the effective thresholds; MQTT publishes them as `cloud_clear_eff` / `cloud_overcast_eff`.

**Ambient smoothing (optional).**  *Cloud Ambient Smoothing* applies an exponential average (time constant in seconds, 0 = off) to the ambient used for cloud cover only, so a brief gust or ground-level dip doesn't swing the reading.  It resets when ambient jumps by more than 3 °C or the ambient source changes.  Keep it short (60–180 s) where fronts or chinooks move ambient quickly.

**Averaging.**  Alpaca `CloudCover` (and the cloud-cover Switch) and MQTT `cloud_cover` report the median of per-frame cloud cover over the ASCOM **AveragePeriod**, which is in **hours**; 0 = latest frame.  The buffer holds 400 frames (≈ 33 min at the 5 s frame interval); longer periods use all of it.

**Testing changes on the desktop.**  `tools/cloud_replay` compiles the firmware's cloud maths (`src/sensors/cloud_model.cpp`) with g++ and replays CloudRoll recordings, scoring dark minutes against allsky star counts.  See the comment at the top of `cloud_replay.cpp`.

---

## Configuration (Setup Page)

| Setting | Default | Description |
|---------|---------|-------------|
| SQM Offset | 0.0 | Additive offset on SQM readings (mag/arcsec²) |
| SQM Reference | 108000 lux | Lux level that maps to SQM 0.0 |
| Cloud Clear Delta | 20 °C | Ambient−sky delta at which sky is 0% cloud |
| Cloud Overcast Delta | 5 °C | Ambient−sky delta at which sky is 100% cloud |
| Cloud Ambient Slope / Ref | 0 / 0 °C | Shift both thresholds by slope × (ambient − ref); 0 = fixed thresholds |
| Cloud Dew-Point Slope / Ref | 0 / 0 °C | Optional extra shift by slope × (dew point − ref); needs humidity |
| Cloud Ambient Smoothing | 0 s | EMA time constant on the cloud-cover ambient (0 = off) |
| Night Lux Threshold | 1.0 lux | Below this = "night" for Sky History SQM/clear-sky-night tracking |
| Clear-Sky Cloud Threshold | 20% | Below this cloud cover = "clear" for Sky History tracking |
| Cloud Cover Method | Mean | Selects mean or per-pixel value for Alpaca |
| Per-Pixel Region | Centre FOV | Region for per-pixel method |
| Edge Exclusion | 2 px | Pixels excluded per edge in Full Frame mode |
| Rain Sensor | Enabled | Enable/disable relay-based rain detection |
| Ambient Sensor | Disabled | Sensor type: Disabled / DHT11 / DHT22 / BMP180 / BMP280 / BME280 |
| Snapshot Interval | 30 s | Thermal JPEG refresh period |
| JPEG Quality | 80 | JPEG encoding quality (1–100) |
| TSL2591 Integration | 300 ms | Integration time for the brightness sensor |
| Average Period | 0 h | ASCOM ObservingConditions AveragePeriod (hours); median window for reported cloud cover |
| Location | Observatory | Shown in Alpaca management API |
| NTP Sync | Enabled | Set the clock from NTP; re-syncs hourly |
| NTP Server 1 / 2 / 3 | `time.google.com` / *(blank)* / *(blank)* | Sources tried in order; all blank = time.google.com |
| UTC Offset | 0 h | Shifts times shown in the Web UI only; the clock, Alpaca, MQTT and Sky History stay UTC |
| MQTT Enabled | false | Enable MQTT publishing |
| MQTT Server | *(blank)* | Broker hostname or IP |
| MQTT Port | 1883 | Broker port |
| MQTT User / Password | *(blank)* | Broker credentials |
| MQTT Topic Prefix | skyconditions-*mac* | Topic prefix (auto-suffixed with MAC if unchanged) |
| Safety Broadcast | Disabled | Broadcast rain safety status via UDP (DDA park-sensor protocol) |
| Safety Broadcast Port | 23435 | UDP destination port for safety broadcasts |
| Safety Broadcast Interval | 30 s | Keep-alive broadcast interval; immediate send on state change (min 5 s) |

All settings persist to NVS flash across reboots.

---

## Port Summary

| Port | Protocol | Purpose |
|------|----------|---------|
| 80 | HTTP | Web UI |
| 81 | WebSocket | Live thermal binary stream |
| 11111 | HTTP | ASCOM Alpaca API (all three devices) |
| 32227 | UDP | Alpaca discovery |
| 23435 | UDP broadcast | DDA-compatible safety sensor status (configurable) |

---

## File Structure

```
SkyConditions_90640/
├── SkyConditions_90640.ino       Entry point: WiFi, sensor init, main loop
├── config.h                      Compile-time constants (pins, ports, frame geometry, version)
├── config_store.h/.cpp           NVS persistent config load/save
├── tools/
│   ├── udp_monitor.py            Python listener for UDP safety broadcasts (testing)
│   └── cloud_replay/             Desktop replay of cloud-cover maths against CloudRoll data
└── src/
    ├── debug/                    Conditional serial debug wrapper
    ├── alpaca/                   ASCOM Alpaca HTTP server (port 11111) + UDP discovery
    ├── sensors/
    │   ├── sky_sensor            SkyConditions class — MLX90640, dual cloud cover, colormap
    │   ├── cloud_model           Pure cloud-cover maths (thresholds, smoothing, median window)
    │   ├── dht_sensor            Optional ambient sensor: DHT11/22, BMP180, BMP280, BME280
    │   ├── rain_sensor           Two-pin relay + RS485 Modbus rain/snow detection
    │   ├── history               Dual-resolution history ring buffers (30 s / 15 min)
    │   └── sky_history            Persistent 90-day hourly rain/SQM/clear-sky history (NVS-backed)
    ├── webserver/
    │   ├── web_ui_handler        HTTP server (port 80) + WebSocket server (port 81)
    │   └── html_templates        Inline HTML/CSS/JS for browser pages
    ├── mqtt/
    │   ├── mqtt_handler          MQTT client + Home Assistant autodiscovery
    │   └── PubSubClient          Bundled MQTT client library
    ├── safety/
    │   └── rain_safety_broadcast DDA-compatible safety sensor UDP broadcast
    └── watchdog/                 Heap monitor / periodic health log
```

---

## License

MIT – see [LICENSE](LICENSE).

The bundled [PubSubClient](https://github.com/knolleary/pubsubclient) library in `src/mqtt/PubSubClient.*` is © Nick O'Leary and distributed under its own MIT license.
