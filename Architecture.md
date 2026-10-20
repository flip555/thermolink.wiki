# Architecture

```text
camera driver ──► supervisor ──► FrameHub ──► render / video ──► HTTP ──► browser
 (vendor I/O)     (open/read)    (fan-out)     (JPEG/H.264)      (Axum)     (UI)
```

ThermoLink is one process: camera loop, rendering, recording, auth and HTTP.
The desktop app runs the same process and points a Tauri webview at
`127.0.0.1:<ephemeral>`.

## Driver boundary

Drivers implement:

```rust
#[async_trait]
pub trait CameraDriver: Send + Sync {
    fn id(&self) -> &'static str;
    fn spec(&self) -> CameraSpec;
    async fn open(&self) -> Result<Box<dyn CameraSession>>;
}

#[async_trait]
pub trait CameraSession: Send {
    fn spec(&self) -> &CameraSpec;
    async fn next_frame(&mut self) -> Result<CameraFrame>;
    async fn close(&mut self);
}
```

A driver owns transport, framing, pixel layout and calibration. The server only
sees `CameraSpec`, `CameraFrame` and capabilities. **`src/server/` never imports
a concrete driver.**

## Runtime and hot-swap

- `CameraRuntime` (`driver` + `spec`) is held in an `ArcSwap`; request handlers
  read it synchronously.
- A supervisor opens the active session, reads frames, and selects on a
  generation watch.
- `POST /api/camera/select` writes `camera.json`, swaps the runtime, and bumps
  the generation. The supervisor closes the old session and opens the new one
  without restarting the process.

## Frame path

`FrameHub` keeps the latest thermal and visible frame and broadcasts to
subscribers. Slow consumers are dropped rather than back-pressuring the camera.

- Thermal frames are `ThermalImage` (raw u16 + calibration). JPEG rendering is
  cached by `(seq, display, calibration)`.
- Visible frames are H.264 `Bytes`. `/api/raw.h264` feeds WebCodecs; MJPEG is
  produced by a supervised FFmpeg process and published on a watch channel.
- One FFmpeg process serves all MJPEG viewers. The desktop bundles it; the CLI
  resolves `THERMOLINK_FFMPEG` or `PATH`.
- `/api/video/capabilities` reports the cached decode source and whether the
  active camera can provide raw H.264/MJPEG.

## Rendering

`src/render.rs` owns palettes, clip/span, isotherm bands, peaks and JPEG output.
ΔT and A/B comparison are derived from saved references. Re-analysis re-renders
a stored raw frame with current display/calibration settings and an optional
saved visible still.

## Persistence

JSON state lives in `--data-dir`; writes use a temp file + rename (`write_atomic`)
so a crash leaves the old or new file, never a truncated one. Accounts use
Argon2; sessions persist in `sessions.json`.

## HTTP

Axum serves the UI, API, images/streams and i18n JSON. Auth accepts a cookie,
Bearer header or `?token=` for image URLs. Admin/guest permissions are checked
per route and per capability.

## Desktop

Tauri starts the same `runtime::start`, stores the server address, and loads it
in a webview. The app bundles LGPL FFmpeg in its resources and sets
`THERMOLINK_FFMPEG`/`THERMOLINK_FFMPEG_BUNDLED` before starting the runtime.
Updater controls are hidden because the desktop updater is not implemented.

## Failure model

- Camera disconnect: supervisor retries with backoff; `/api/health` exposes
  connection and video errors.
- FFmpeg exit: visible transcoder restarts with backoff; MJPEG viewers recover
  from the watch channel.
- WebCodecs failure: UI falls back to MJPEG and retries the visible path on
  focus/timeout.
- Restart: sessions persist, so users stay signed in.
