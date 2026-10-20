# Desktop app

The Tauri 2 desktop app runs the same Rust relay and web UI in a native window.
It binds the server to `127.0.0.1` on an ephemeral port and loads that page.

Current release: **0.4.1**.

## Install

Use the [releases page](https://github.com/flip555/thermolink/releases) or the
[Installation](Installation) page.

The builds are unsigned:

- **macOS:** ad-hoc signed, not notarized. Right-click **Open** or use
  **System Settings → Privacy & Security → Open Anyway**.
- **Windows:** SmartScreen → **More info → Run anyway**.
- **Linux:** `.deb` or a `chmod +x` AppImage.

Verify the release checksum before running.

## First run

1. Launch the app.
2. Create the admin account.
3. Open **Camera → Driver**.
4. For Qianli, enter the camera IP in the **Camera IP** field and press
   **Use driver**. The field replaced the old `window.prompt` dialog, which
   WKWebView does not implement.
5. For UVC, choose `uvc_radiometric`, pick a profile, then **Use driver**.
6. Pick a palette and take a snapshot to verify storage.

On macOS, allow **Local Network** access when prompted. Without it the camera
connection fails; the UI retries the visible path after focus/timeouts.

## Visible video

The desktop bundles LGPL FFmpeg in the app resources. The UI prefers WebCodecs
when the webview supports H.264, otherwise it uses MJPEG from the bundled
FFmpeg. No system FFmpeg is needed.

Useful overrides:

- `?video=auto`
- `?video=webcodecs`
- `?video=mjpeg`
- `?mjpeg=1` (legacy alias)

`GET /api/video/capabilities` reports the server decode source and whether the
active camera supports raw H.264/MJPEG. It never includes a filesystem path.

## Data and backup

| OS | Data directory |
|---|---|
| macOS | `~/Library/Application Support/dev.flipa.thermolink` |
| Windows | `%APPDATA%\dev.flipa.thermolink` |
| Linux | `~/.local/share/dev.flipa.thermolink` |

Back up this directory. It contains the account database, camera selection,
calibration, regions, references, alarms, snapshots, captures and the TLS key.

## Updates

The desktop app currently has no in-app updater. Update controls are hidden when
`/api/version` reports `update_supported: false`; install a newer release over
the old one. The CLI/server on Linux retains the self-update/restart flow.

## Current limitations

- Unsigned builds; macOS notarization and Windows signing pending.
- Linux interactive desktop pass still pending.
- Opening a second re-analysis before the visible feed recovers can lock video;
  macOS also blocks the Snapshot action. Tracked in [Known issues](Known-Issues).
- macOS is Apple Silicon only in the current release.
