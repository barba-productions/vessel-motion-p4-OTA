# Vessel Motion P4 — OTA releases

Public OTA channel for the Vessel Motion P4 firmware (ESP32-P4-Nano).
Source code lives in the private repo `barba-productions/vessel-motion-p4`.

## Layout

- `wifi/manifest.json` — Wi-Fi-enabled channel for protected OTA clients
- `wifi/vessel_motion_p4-<version>-<sha256>.bin` — versioned application image
- `radio-off/` — separate channel for protected radio-disabled clients, when published

- `stable/manifest.json` and `stable/vessel_motion_p4.bin` — legacy 1.0.5
  channel, retained unchanged for older firmware

The channels are not interchangeable. Older firmware uses `stable` and does
not enforce the new protection checks. Install protected firmware over USB
before relying on upgrade-only or channel validation. A device already labelled
1.1.0 must also be flashed over USB to install this corrected 1.1.0 build.

## Protected manifest schema (v2)

The current Wi-Fi 1.1.0 revision adds MPU-6500-compatible identity `0x70`
support and factory defaults of fullscreen HIDE, reload on tab NO, blank
product name and Roboto. It fixes the Settings/Advanced product-name header.
Existing saved settings and per-device calibration are preserved. Calibrate
each unit separately; calibration is not part of the application image.
Earlier builds also labelled 1.1.0 need USB flashing, not OTA reinstallation.

In addition to product, architecture, version, size, SHA-256 and binary URL,
schema 2 contains a `channel` and a `webAssets` object. The latter lists exact
SHA-256 hashes for seven critical web files; all must match the installed web
partition before OTA proceeds. This is a conservative exact-match check, not
proof that every web file is present. Web assets are not installed by OTA.
Stage the appropriate assets separately and confirm they work with the running
firmware before updating. SHA-256 detects corruption but is not a signature.

## Legacy manifest schema (v1)

```json
{
  "schema": 1,
  "product": "vessel-motion-p4",
  "architecture": "esp32p4",
  "version": "x.y.z",
  "size": 123,
  "sha256": "...",
  "url": "https://raw.githubusercontent.com/barba-productions/vessel-motion-p4-OTA/main/stable/vessel_motion_p4.bin"
}
```

## Publishing a release

Run from the main project workspace:

```
powershell -NoProfile -ExecutionPolicy Bypass -File release_ota.ps1 -Version x.y.z
```

Set the version and wireless policy in `main/globals.h` first. The script builds
and prepares the matching local channel; it never commits or pushes. Validate
the release and publish this repository separately. It leaves `stable` alone.
Web dashboard assets are staged over HTTP by `upload_web.ps1`.

## Stable 1.0.5

- Installed firmware version is available on opening Settings -> Firmware;
  pressing UPDATE is not required.
- Adds configurable impact thresholds, vibration reduction, chart range,
  trip retention and centralized firmware defaults.
- This binary uses the wireless-disabled policy: no Wi-Fi or fallback AP.
  Use Ethernet for the web dashboard and OTA network access.
- The application image does not include browser assets; update them separately.
- Devices already running an earlier build labelled 1.0.5 must be USB-flashed
  to reinstall this corrected build because OTA skips matching version numbers.
