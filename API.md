# HTTP API

Base URLs:

- `http://<host>:8099`
- `https://<host>:8443` (self-signed)

JSON unless the response is an image/stream. Errors are plain text with a 4xx
or 5xx status.

## Authentication

Send one of:

```http
Authorization: Bearer <session-token>
Cookie: thermolink_session=<session-token>
GET /api/thermal.jpg?token=<session-token>
```

Login:

```bash
curl -sk https://host:8443/api/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"…"}'
# {"ok":true,"token":"…"}
```

The query form exists for `<img>`/MJPEG URLs, which cannot set headers. It can
leak through history/logs/Referer, so prefer the header or cookie.

Public paths: `/`, `/i18n/*`, `/api/health`, `/api/version`, `/api/whoami`,
`/api/setup`, `/api/login`.

## Roles

- **admin** — everything, including accounts, notifications, camera settings,
  driver selection, update and restart.
- **guest** — only granted capabilities: `measure`, `snapshot`, `display`,
  `reference`, `calibration`, `alarms`, `prerecord`.

## State and rendering

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/spec` | driver, streams, capabilities, calibration |
| GET | `/api/thermal.json` | stats, peaks, display, connection, sequence |
| GET | `/api/thermal.jpg` | one rendered thermal JPEG |
| GET | `/api/thermal.mjpg` | thermal MJPEG |
| GET | `/api/video.jpg` | one visible JPEG (FFmpeg) |
| GET | `/api/video.mjpg` | visible MJPEG |
| GET | `/api/raw.h264` | live Annex-B H.264 for WebCodecs |
| GET | `/api/video/capabilities` | decode source and visible-path availability |
| GET | `/api/display`, `/api/align`, `/api/calibration` | live settings |
| POST | same | update settings (admin/role-gated) |

`/api/video/capabilities` returns:

```json
{
  "server_decode": "bundled",
  "server_decode_working": true,
  "raw_h264": true,
  "mjpeg": true
}
```

`server_decode` is `bundled`, `env`, `path` or `none`. No absolute filesystem
path is exposed. `raw_h264`/`mjpeg` are false when the active camera has no
visible stream.

## Measurement and history

| Method | Path | Purpose |
|---|---|---|
| GET/POST/DELETE | `/api/regions`, `/api/regions/{id}` | point/box/polygon regions |
| GET | `/api/regions/{id}/ref` | set/use a region reference |
| GET | `/api/regions.csv` | region stats CSV |
| GET | `/api/point?x=&y=` | point temperature |
| GET | `/api/history.json` | samples (`t`, min/mean/max °C) |
| GET | `/api/history.csv` | history CSV |
| POST | `/api/history.json?clear=1` | clear history |
| GET | `/api/references` | saved ΔT references |
| POST | `/api/references` | save current frame |
| POST | `/api/references/{id}/activate` | activate reference |
| GET | `/api/reference`, `/api/dt.*` | active ΔT image/stats |

## Snapshots and captures

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/snapshot` | write jpg/raw/json/vis |
| GET | `/api/snapshots` | list |
| GET | `/api/snapshots/{name}.jpg/.raw/.json/.vis` | files |
| GET | `/api/snapshots.zip` | zip |
| DELETE | `/api/snapshots/{name}` | delete |
| GET | `/api/reanalyze.jpg`, `/api/reanalyze.json` | stored-view render |
| GET | `/api/captures` | pre-record clips |
| GET | `/api/captures/{name}.mjpg`, `.zip` | clip |
| GET | `/api/captures.zip` | all clips |
| GET/POST | `/api/prerecord` | before/after settings |

Snapshot names are restricted to ASCII letters/digits/`-`/`_`. Re-analysis
accepts palette, clip/span, calibration and display overrides.

## Camera and drivers

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/drivers` | compiled drivers, profiles, current driver/host |
| POST | `/api/camera/select` | hot-swap driver/profile |
| GET | `/api/camera/detect` | UVC candidates + ambiguity |
| GET | `/api/discover` | Qianli `/24` discovery |
| GET/POST | `/api/camera/settings` | camera network settings |
| POST | `/api/camera/reboot` | reboot camera |
| GET | `/api/events` | alarm events |
| GET/POST/DELETE | `/api/alarms` | alarm rules |
| GET/POST | `/api/notifications` | notification targets |

## Relay and account

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/health` | liveness, camera/video state, restarts |
| GET | `/api/version` | version, Git SHA, update support |
| GET | `/api/update` | check latest release |
| POST | `/api/update` | install binary (CLI/server) |
| POST | `/api/restart` | re-exec the binary |
| GET/POST | `/api/account` | accounts/permissions |
| POST | `/api/login`, `/api/logout` | session |
| GET | `/api/whoami` | current role |

## Examples

```bash
# health
curl -s http://host:8099/api/health

# login and snapshot
TOKEN=$(curl -s http://host:8099/api/login -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"…"}' | jq -r .token)
curl -s -X POST http://host:8099/api/snapshot -H "Authorization: Bearer $TOKEN"

# visible MJPEG with a query token
curl -s "http://host:8099/api/video.mjpg?token=$TOKEN" -o visible.mjpg
```

Status codes: `400` bad input, `401` missing/invalid session, `403` role or
capability, `404` missing, `409` setup conflict, `501` unsupported by the driver.
