# EmlaLock ESP32 Dashboard

[![Downloads](https://img.shields.io/github/downloads/jonny5509/EmlaLock-ESP32/total?label=downloads)](https://github.com/jonny5509/EmlaLock-ESP32/releases) [![Version](https://img.shields.io/github/v/release/jonny5509/EmlaLock-ESP32?display_name=tag&sort=semver)](https://github.com/jonny5509/EmlaLock-ESP32/releases/latest)

ESP32 dashboard for [EmlaLock](https://www.emlalock.com), inspired by the style/flow of [jonny5509/emlalock-esp321](https://github.com/jonny5509/emlalock-esp321), using the EmlaLock API (`https://api.emlalock.com`).

Features:
- Captive-portal setup AP with Wi-Fi scan (`lockdash` / `lockdash`, `http://192.168.4.1`)
- Wearer and Key Holder modes
- Wearer-to-keyholder handover flow (wearer User ID/API key kept privately in NVS; keyholder provides their own Wi-Fi + holder API key)
- Live session dashboard (time passed/left, status, min/max, session ID) via local `/api/status` proxying EmlaLock `/info`
- Duration changes with required reason: **Add time** (wearer credentials) and **Subtract time** in Key Holder mode (wearer credentials + holder API key), subject to EmlaLock API rules
- Multi-board PlatformIO environments

## Handover flow

1. Wearer configures Wi-Fi, wearer User ID, and wearer API key.
2. Wearer selects **Hand Over**.
3. Firmware preserves wearer User ID/API key in ESP32 NVS, clears saved Wi-Fi and any previous holder API key, marks handover pending, and restarts setup AP.
4. Keyholder connects to setup network and enters their Wi-Fi and **Key Holder API key** (wearer credentials are not shown/requested).
5. Dashboard runs in locked Key Holder mode (wearer identity/credential controls hidden, clear-credentials control hidden, handover control hidden).

Notes:
- Subtract is only available in Key Holder mode and uses the documented `holderapikey` parameter together with wearer credentials.
- Add uses wearer credentials (EmlaLock’s documented add flow does not take a holder API key) — this is an API constraint.
- Role/keys are locked once configured; use **Clear credentials** (available in wearer/settings contexts as exposed by UI) to reset as designed.

## Security

- Credentials are stored locally in ESP32 NVS and not committed to the repo.
- Wearer identifiers/credentials are not exposed to the keyholder UI during handover; local status responses remove sensitive ID fields from proxied session data where applicable.
- Setup AP uses default credentials `lockdash` / `lockdash` — change for real deployments.
- Uses `WiFiClientSecure::setInsecure()` and serves an unauthenticated local HTTP dashboard. **Do not expose the device or setup AP to untrusted networks.**
- Not a certified security product.

## Build

Install PlatformIO and run (from `emlalock-esp32-dashboard/`):

```sh
pio run -e esp32dev
pio run -e esp32-c3-devkitm-1
pio run -e esp32-s2-saola-1
pio run -e esp32-s3-devkitc-1
```

Upload/monitor for a specific env, e.g.:
```sh
pio run -e esp32dev -t upload -t monitor
```

## Project layout

- `platformio.ini` - multi-board environments
- `partitions/esp32c3_ota.csv` - partition table for ESP32-C3 env
- `src/main.cpp` - firmware (WiFi/AP/captive portal, local API, EmlaLock proxy, embedded dashboard UI)

## Notes

- EmlaLock API behavior/fields may vary; dashboard is defensive and shows API errors.
- If Wi-Fi connection fails after saving, the setup AP remains available for reconfiguration.
- GitHub-release OTA update flow from the reference project is not included here (no release assets configured for this workspace project). If you want, I can add OTA support targeting your own release source.