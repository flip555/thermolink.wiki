# Drivers and camera support

A driver owns everything vendor-specific: connection, framing, pixels and
calibration. The rest of ThermoLink consumes `CameraSpec`, `CameraFrame` and
`Capabilities`; `src/server/` never imports a concrete driver.

## Support matrix

| Driver | Transport | Thermal | Visible | Status |
|---|---|---|---|---|
| `qianli` | TCP 3001/3000 | 160×120 | 1920×1080 H.264 | **Validated** |
| `p3` | USB `3474:45a2` | 256×192 | — | Experimental; hardware validation pending |
| `p1` | USB `3474:45c2` | 160×120 | — | Experimental; hardware validation pending |
| `uvc_radiometric` | Linux UVC/V4L2 | 160×120–384×288 | — | Profiles experimental |
| `mock` | In-process | 160×120 | — | Simulator |

No driver is auto-detected into a model it cannot prove. The UI hides modes and
fields the active `CameraSpec` does not advertise.

## Capabilities

`CameraSpec.capabilities` includes thermal, visible, discovery, network settings,
reboot, radiometric calibration and the control list. The UI uses it to hide
inapplicable controls; the API still validates. Examples:

- P3/P1: thermal only, so Visible/Wipe/PiP/Fusion are hidden.
- `uvc_generic`: `radiometric: false`, so temperature measurement is disabled.
- Qianli: thermal + visible + discovery + network settings + reboot.

## Qianli SuperCam

- Control `:3001`, media `:3000`.
- Full handshake, settings read/write, reboot and `/24` discovery.
- Thermal 160×120 16-bit raw; visible 1920×1080 H.264 Annex-B.
- This is the only camera family validated end-to-end by the project.

The visible path prefers WebCodecs and falls back to MJPEG. The desktop app
bundles the FFmpeg needed for MJPEG; the CLI uses `ffmpeg` from `PATH` or
`THERMOLINK_FFMPEG`.

## P3 / P1 USB

- VID `0x3474`; P3 `0x45A2` (256×192), P1 `0x45C2` (160×120).
- `nusb` claims interfaces 0 and 1, sets interface 1 to alt 1, sends vendor
  controls and reads bulk endpoint `0x81`.
- Frame parser follows the public P3 protocol: start marker, pixel buffer,
  metadata rows, thermal rows, end marker; resynchronises after corrupt bytes.
- Raw values are 1/64 K (`scale = 1/64`, `offset = -273.15`).
- Offline parser/calibration/split-frame tests exist. **No hardware validation
  yet.**

Linux udev:

```ini
SUBSYSTEM=="usb", ATTR{idVendor}=="3474", ATTR{idProduct}=="45a2", MODE="0666"
SUBSYSTEM=="usb", ATTR{idVendor}=="3474", ATTR{idProduct}=="45c2", MODE="0666"
```

Replug after reloading udev. A powered hub may be needed.

## UVC radiometric family

One Linux driver, data-only profiles. Transport is V4L2 through FFmpeg; HT301
and T2S+ apply the UVC zoom-unit raw-mode command before streaming.

| Profile | VID:PID | Layout / calibration | Status |
|---|---|---|---|
| `topdon_tc001` | `0bda:5830` | 256×384 YUYV, bottom 256×192 u16; linear 1/64 K | Ported; needs device |
| `infiray_p2pro` | `0bda:5830` | Same as TC001 | Ported; needs device |
| `topdon_tc002c` | explicit profile | 256×392 YUYV packed raw16 + metadata; empirical fit | Needs hardware + VID/PID |
| `ht301` | `1514:0001` | 384×288 U16 + metadata; per-frame LUT | Ported; needs device |
| `xtherm_t2s` | v1 unpublished, v2 `04b4:0100` | 256×192 U16 + metadata; per-frame LUT | Ported; needs device |
| `hik_mini2` | probable `2bdf:0102` | 256×192 YUYV Y; relative only | Needs hardware + coefficients |
| `uvc_generic` | any UVC | best-effort raw view | Research |

Important:

- `0bda:5830` is shared by TC001, P2 Pro, TS001, MaAnt and UTi261M. Auto-detect
  returns both candidates and marks the result **ambiguous**; choose a profile
  explicitly.
- `uvc_generic` has no calibrated temperature; measurement is hidden/rejected.
- HIK Mini2 is relative-only until per-unit polynomial coefficients exist.
- All UVC profiles are `tested: false`. Ported code is not hardware validation.

### Test an unvalidated profile

1. **Camera → Driver → `uvc_radiometric`**.
2. Pick the closest profile; the dropdown shows `validated`,
   `ported — unvalidated`, `needs hardware` or `needs research`.
3. **Use driver**.
4. If it works or fails, **Report hardware / capture** with VID:PID, profile and
   a raw frame or short capture.

`GET /api/camera/detect` returns candidates, scores, reasons, `tested`,
`confidence` and `ambiguous`. `POST /api/camera/select` accepts `profile` and
`device`.

## Hot-swap

`GET /api/drivers` lists compiled drivers and the current selection.
`POST /api/camera/select` stores `camera.json`, swaps `CameraRuntime` and bumps a
generation watch; the supervisor closes the old session and opens the new one.
No process restart is required.

For Qianli:

```json
{"driver":"qianli","host":"192.168.1.64"}
```

For an explicit UVC profile:

```json
{
  "driver":"uvc_radiometric",
  "profile":"topdon_tc001",
  "auto_detect":false,
  "device":{"vid":3034,"pid":22576,"path":null}
}
```

## Adding a driver

1. Create `src/camera/<family>/` implementing `CameraDriver` and
   `CameraSession`.
2. Fill `CameraSpec` and `Capabilities` honestly.
3. Add one arm + id in `src/camera/registry.rs`.
4. Add parser/protocol tests; byte captures are ideal fixtures.
5. Do not import the driver from `src/server/`.

Full contract:
[`docs/DRIVERS.md`](https://github.com/flip555/thermolink/blob/main/docs/DRIVERS.md).
