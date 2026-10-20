# Using the view

The main viewer is the same for desktop and browser. The header contains the
mode selector, quick controls and account/snapshot actions; the right rail holds
the detailed panels.

## Header

- **Thermal / Visible / Wipe / PiP / Fusion** switch the view mode.
- **Quick controls:** ΔT-reference toggle and thermal-opacity slider. They stay
  in sync with the Measure and Display panels.
- **°C/°F** converts the readout, peaks, history chart and region labels.
- **Full** enters fullscreen.
- **Snapshot** captures the current frame.

The quick ΔT control disables when no reference is active. Labels collapse on
narrow windows.

## Thermal

Choose a palette in **Display → Palette**:

- rainbow, ironbow, white-hot, black-hot
- isotherm

For normal palettes, set **clip** and **span** bands. The scale is °C; the
readout shows min/mean/max, hot/cold peaks and history.

### Isotherm

The isotherm palette replaces clip/span with editable bands. Each band has a
low/high temperature and a colour. **Apply bands** updates the live table;
**Save as…** stores a named profile.

Built-in profiles in 0.4.1:

- `pcba 25-60`
- `fine 1C`
- `body 30-40`
- `electronics 20-80`
- `building 5-35`
- `fire 100-600`

Profiles are stored in `isotherm.json`. A saved profile with the same name
overrides the built-in for that installation.

## Measurement

Use **Measure** for point, box and polygon regions. Each region reports min,
mean and max; regions are persisted and appear in the overlay. A point readout
is available for a single click.

Hot/cold peaks are computed from the live thermal image. Clicking a peak or
region can copy its statistics. History is sampled once per second; the chart
shows max/mean/min and supports 5m, 1h and all. It needs at least two samples.

## Visible

Visible requires a driver that advertises a visible stream (Qianli today).

- The browser tries **WebCodecs** H.264 from `/api/raw.h264`.
- If unavailable/rejected, it uses **MJPEG** from `/api/video.mjpg`.
- `?video=webcodecs`, `?video=mjpeg` or `?video=auto` override; `?mjpeg=1` is
  the legacy alias.
- The Video label shows `WebCodecs` or `MJPEG`; hover for the fallback reason.

Desktop bundles FFmpeg. The CLI needs `ffmpeg` on `PATH` for MJPEG; thermal still
works without it.

### Wipe, PiP and Fusion

- **Wipe:** choose which side is thermal and drag the divider.
- **PiP:** thermal full-frame with visible inset; choose small/medium/large.
- **Fusion:** overlay visible with **Thermal opacity** (0–100%).

Alignment lives in **Display → Align** (offset, scale, flip, rotation). It
applies to visible/wipe/PiP/fusion.

## ΔT references

1. Open **Capture → References**.
2. Save the current frame with a name.
3. Press **●** on the reference to activate it.
4. Enable **Show ΔT image** (header quick control or Measure).
5. Set **Span ±** in °C.

The ΔT view compares live thermal against the stored reference. A small span
saturates quickly; widen it if the image is mostly one colour. The stats and
peaks refer to the live frame unless you are in re-analysis.

## Snapshots and re-analysis

**Snapshot** writes JPEG, raw frame, JSON metadata and, for Qianli, a visible
still. The Capture list exposes `jpg`, `raw`, `json` and `vis` links.

**re** opens a snapshot as a stored view in the main window: thermal is
re-rendered with the current palette/bands, the saved visible still is available,
and stored peaks/regions stay frozen. **Exit** returns to live.

Known issue: opening a second re-analysis before the visible feed recovers can
lock video on Windows, macOS and the browser; macOS also stops Snapshot. See
[Known issues](Known-Issues).

## Account and language

Admin can manage accounts, notifications, camera settings, drivers and updates.
Guest permissions are granted individually: measure, snapshot, display,
reference, calibration, alarms and prerecord.

The UI ships in nine languages, including RTL Arabic. Language is saved in the
browser; direction and labels update immediately.
