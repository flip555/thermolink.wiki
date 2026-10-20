# ThermoLink Wiki

**One browser UI for thermal cameras — live thermal and visible video, measurement, alarms and recording.**

ThermoLink is a Rust relay with a driver boundary. The server never imports a
specific camera driver; it asks for a `CameraSpec` and consumes frames. That
keeps vendor protocols out of the UI and lets drivers hot-swap without a restart.

Current release: **0.4.1** (2026-10-20).

![Thermal view](images/ui-thermal.png)

## Download

| Platform | Install | First run |
|---|---|---|
| **Windows** | [Installer (.exe)](https://github.com/flip555/thermolink/releases/download/v0.4.1/ThermoLink_0.4.1_x64-setup.exe) · [MSI](https://github.com/flip555/thermolink/releases/download/v0.4.1/ThermoLink_0.4.1_x64_en-US.msi) | **Unsigned** — SmartScreen: **More info → Run anyway** |
| **macOS** | [Apple Silicon app (.zip)](https://github.com/flip555/thermolink/releases/download/v0.4.1/ThermoLink-macos-aarch64-apple-darwin.zip) | **Unsigned/not notarized** — right-click **Open**, or **System Settings → Privacy & Security → Open Anyway** |
| **Linux** | [AppImage](https://github.com/flip555/thermolink/releases/download/v0.4.1/ThermoLink_0.4.1_amd64.AppImage) · [.deb](https://github.com/flip555/thermolink/releases/download/v0.4.1/ThermoLink_0.4.1_amd64.deb) | `chmod +x` the AppImage, or `apt install ./ThermoLink_*.deb` |
| **CLI / server** | [Linux x86_64](https://github.com/flip555/thermolink/releases/download/v0.4.1/thermolink-x86_64-unknown-linux-gnu.tar.gz) · [aarch64](https://github.com/flip555/thermolink/releases/download/v0.4.1/thermolink-aarch64-unknown-linux-gnu.tar.gz) | See [Server setup](Server-Setup) |

All releases include `SHA256SUMS-*.txt`. The desktop apps are currently
unsigned; macOS notarization and Windows code signing are pending. Only run
official release artifacts and verify the checksum. Details:
[Installation](Installation) and [Security](Security).

## What it does

- **Thermal:** palettes, clip/span, isotherm bands and presets, hot/cold peaks,
  temperature history, point/box/polygon measurement, ΔT references and A/B
  comparison.
- **Visible:** H.264 WebCodecs in the browser, with MJPEG fallback; Visible,
  Wipe, PiP and Fusion modes.
- **Operations:** snapshots (JPEG/raw/JSON + visible still), re-analysis,
  pre-record clips, alarms and events, CSV exports.
- **Access:** admin and guest roles, per-capability grants, persisted sessions,
  HTTPS and nine UI languages.
- **Desktop:** Tauri 2 app for Windows, macOS and Linux; same UI, localhost
  server, bundled LGPL FFmpeg.
- **Drivers:** Qianli TCP, P3/P1 USB, Linux UVC radiometric profiles, and a
  simulator; runtime hot-swap.

## Cameras at a glance

| Driver | Hardware | Status |
|---|---|---|
| `qianli` | Qianli SuperCam over TCP 3001/3000 | **Validated** |
| `p3` / `p1` | P3/P1 USB (VID `0x3474`) | Experimental; hardware validation pending |
| `uvc_radiometric` | Linux UVC: TC001, P2 Pro, TC002C, HT301, T2S+, HIK Mini2, generic | Experimental; profiles ported but not hardware-validated |
| `mock` | Built-in simulator | Development and tests |

Exact profile IDs, VID:PIDs and validation flags are in
[Drivers](Drivers) and [`docs/DRIVERS.md`](https://github.com/flip555/thermolink/blob/main/docs/DRIVERS.md).

## Start here

- [Installation](Installation) — desktop downloads, checksums, first run
- [Desktop app](Desktop) — macOS/Windows/Linux specifics
- [Server setup](Server-Setup) — systemd, ports, TLS, USB, backups
- [Drivers](Drivers) — camera support and profile testing
- [Using the view](Using-the-view) — modes, measurement, ΔT, re-analysis
- [Alarms and recording](Alarms-and-recording) — alarms, clips, snapshots
- [Configuration](Configuration) — flags and state files
- [HTTP API](API) — auth, endpoints and video capabilities
- [Architecture](Architecture) — how the relay fits together
- [Security](Security) — unsigned builds, roles, exposure
- [Troubleshooting](Troubleshooting) — common failures and diagnostics
- [Development](Development) — build, test, branches and releases
- [Known issues](Known-Issues) — current snagging list
- [Screenshots](Screenshots)

## Screenshots

| Thermal | Wipe | ΔT |
|---|---|---|
| ![Thermal](images/ui-thermal.png) | ![Wipe](images/ui-wipe.png) | ![ΔT](images/ui-dt.png) |

More: [Screenshots](Screenshots).
