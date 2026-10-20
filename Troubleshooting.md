# Troubleshooting

Start with:

```bash
curl -s http://127.0.0.1:8099/api/health
curl -s http://127.0.0.1:8099/api/version
```

`/api/health` reports camera connection, visible video, restarts and
`video_error`. `/api/version` reports version, Git SHA and update support. Browser
console logs `visible_path=webcodecs` or `visible_path=mjpeg reason=…`.

## macOS or Windows blocked the app

The builds are unsigned.

- macOS: right-click **ThermoLink.app → Open**, or **System Settings → Privacy &
  Security → Open Anyway**.
- Windows: SmartScreen → **More info → Run anyway**.
- Linux AppImage: `chmod +x` before running.

Verify `SHA256SUMS-*.txt` first. Notarization/signing is pending.

## macOS first start has no video

Allow **Local Network** access:

**System Settings → Privacy & Security → Local Network → ThermoLink**.

Then relaunch. The 0.4.1 UI retries a blank visible path on focus/timeout, but if
the permission was denied the feed cannot recover until it is granted. Check
`/api/health` for `video` and `video_error`.

## Visible video is blank or frozen

1. Is the camera’s visible stream present? Qianli only today.
2. Check `/api/video/capabilities`. `raw_h264`/`mjpeg` are false if the camera
   has no visible stream.
3. Over HTTPS, WebCodecs should be tried; over plain LAN HTTP it falls back to
   MJPEG because the page is not a secure context.
4. Force MJPEG with `?video=mjpeg` (or `?mjpeg=1`) and check the Video label.
5. On CLI, ensure `ffmpeg` is on `PATH` or set `THERMOLINK_FFMPEG`. Desktop
   bundles it.
6. `video_error` showing an H.264 SPS error usually means the camera stream is
   corrupt/restarting; the transcoder should restart.

## Re-analysis locks video

Known issue on Windows, macOS and the browser:

- open a snapshot, **Exit**, then open a second snapshot before the live feed has
  recovered.

Windows locks video; macOS locks video and the Snapshot action; the browser locks
video. Avoid opening a second re-analysis until the live view is back. Tracked in
[Known issues](Known-Issues).

## Qianli camera not connecting

- Camera IP is correct; use `Camera IP` field, not the camera's own network
  settings.
- TCP 3001 (control) and 3000 (media) reachable from the relay.
- `ping <camera>`; try `thermolink probe --host <camera>`.
- Discovery probes the local `/24`; a camera on another subnet needs an explicit
  host.
- A stale `camera.json` can point at the wrong host; check **Camera → Driver**.

## P3/P1 selected but no frames

- udev rule installed and replugged:

```ini
SUBSYSTEM=="usb", ATTR{idVendor}=="3474", ATTR{idProduct}=="45a2", MODE="0666"
```

Use `45c2` for P1.
- Check `dmesg` for USB errors and that the user can open the device.
- Try a powered hub.
- Switch to `mock` to prove the UI path.
- P3/P1 are thermal-only; no Visible/Wipe/PiP/Fusion.

## UVC camera / profile problems

- List devices: `v4l2-ctl --list-devices`.
- Check formats: `ffmpeg -f v4l2 -list_formats all -i /dev/video0`.
- Ensure the service user can read `/dev/video*`.
- Select the exact profile in **Camera → Driver**.
- `0bda:5830` is ambiguous across TC001/P2 Pro/TS001/MaAnt/UTi261M; auto-detect
  reports ambiguity instead of guessing.
- `uvc_generic` has no calibrated temperature; measurement is disabled.
- Profiles are ported, not hardware-validated. Use **Report hardware / capture**
  with VID:PID, profile and a raw frame.

## Login works but API calls are 401

Hard-refresh; the page should store `thermolink.token` and send it as a Bearer
header. Log in again if the tab predates the token build. Use one hostname
consistently. Self-signed HTTPS must not use a `Secure` cookie.

## Image streams 401

`<img>` cannot set headers. Append `?token=<session>` or use the cookie. Prefer
the header for API calls.

## Chart is empty

It needs at least two one-second samples. Check `ready: true` in
`/api/thermal.json`; choose 5m/1h/all. `clear` removes history.

## No thermal frames

- Check **Camera → Source** and `/api/health`.
- Ping the camera; try `thermolink probe --host …`.
- Switch to `mock` to prove the UI path.
- Check `video_error` only affects visible; thermal can still work.

## Disk full

The relay writes snapshots, clips, history and logs. Check the data directory:

```bash
du -sh thermolink-data/*
```

Prune old `snapshots/` and `captures/` according to your evidence policy. Build
artifacts are separate: `cargo clean --profile dev` frees the debug tree.

## Updates disabled

Desktop builds report `update_supported: false` and hide update controls; install
a newer release package. CLI/server can use **Camera → Relay** or
`/api/update` + `/api/restart`.

## Logs

- systemd: `journalctl -u thermolink -f`
- CLI: `RUST_LOG=thermolink=info ./thermolink serve …`
- desktop: start from a terminal when possible, or inspect the app’s stderr/log.
