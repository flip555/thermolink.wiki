# Configuration

ThermoLink is configured by CLI flags, `camera.json`, and the JSON files in the
data directory. The GUI writes the same files; there is no separate database.

## CLI

```text
thermolink serve [OPTIONS]

--driver <DRIVER>        qianli | p3 | p1 | uvc_radiometric | mock
--host <HOST>            camera address for network drivers
--control-port <PORT>    default 3001
--media-port <PORT>      default 3000
--profile <ID>           UVC profile (e.g. topdon_tc001)
--bind <ADDR>            HTTP bind, default 0.0.0.0:8099
--demo                   force the simulator
--data-dir <PATH>        state directory, default thermolink-data
```

HTTPS always listens on `:8443` in the same process. Useful environment:

```bash
RUST_LOG=thermolink=info
THERMOLINK_FFMPEG=/usr/bin/ffmpeg
```

`THERMOLINK_FFMPEG` overrides the server-side FFmpeg used for MJPEG. Desktop
sets it to the bundled binary; the CLI falls back to `ffmpeg` on `PATH`.

## Data directory

Everything stateful lives in `--data-dir`:

```text
auth.json                 Argon2 account, guest permissions
sessions.json             persisted sessions
camera.json               selected driver/profile/host
calibration.json          thermal scale/offset
display.json              palette, clip/span, ΔT span, isotherm bands
align.json                visible offset/scale/flip/rotation
regions.json              measurement regions
alarms.json               alarm rules and state
references.json           saved ΔT references
reference-active.json     active reference
isotherm.json             named isotherm profiles
prerecord.json            before/after/settings
notifications.json        Discord/Slack/Telegram/webhook targets
snapshots/                jpg/raw/json/vis
captures/                 prerecord clips + json
tls-cert.pem/tls-key.pem  self-signed HTTPS
```

Back up the directory. It contains credentials and the TLS private key.
Sessions survive a restart.

## camera.json

The GUI persists the driver selection. Example Qianli:

```json
{
  "driver": "qianli",
  "host": "192.168.1.64",
  "control_port": 3001,
  "media_port": 3000,
  "reconnect_secs": 8,
  "options": {},
  "profile": null,
  "auto_detect": true,
  "device": {"vid": null, "pid": null, "serial": null, "path": null}
}
```

Example explicit UVC profile:

```json
{
  "driver": "uvc_radiometric",
  "profile": "topdon_tc001",
  "auto_detect": false,
  "device": {"vid": 3034, "pid": 22576, "path": null}
}
```

`camera.json` overrides the `--driver/--host` defaults on boot. The GUI
**Camera → Driver** writes it and hot-swaps without a restart.

## Display and measurement

- `display.json` stores palette, clip/span, ΔT span and isotherm bands.
- `align.json` stores visible alignment for Wipe/PiP/Fusion.
- `calibration.json` stores thermal scale/offset.
- `regions.json` stores point/box/polygon regions.
- `isotherm.json` stores named band profiles. Built-in profiles are always
  available; a saved profile with the same name overrides one.

## Alarms, notifications and pre-record

`alarms.json` stores above/below rules, thresholds, dwell and state.
`notifications.json` stores notification targets; the API never returns stored
credentials. `prerecord.json` stores before/after seconds and enable state.

## HTTPS

On first start the app generates a self-signed certificate/key in the data
directory. The certificate covers localhost and common LAN addresses; replace it
or terminate TLS at a trusted reverse proxy for public access.

The app does not expose a CLI flag for a custom certificate path; put a reverse
proxy in front if you need a CA-issued certificate. Keep `tls-key.pem`
permission-restricted.

## Updates

- CLI/server: **Camera → Relay** or `/api/update` + `/api/restart`.
- Desktop: updater controls are hidden (`update_supported: false`); install the
  new release package.
- `GET /api/version` includes the version, short Git SHA, repository and update
  support flag.

## Desktop paths

| OS | Data |
|---|---|
| macOS | `~/Library/Application Support/dev.flipa.thermolink` |
| Windows | `%APPDATA%\dev.flipa.thermolink` |
| Linux | `~/.local/share/dev.flipa.thermolink` |
