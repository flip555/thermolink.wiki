# Known issues

Updated: 2026-10-20 · release 0.4.1

## Re-analysis locks the visible feed

**Platforms:** Windows, macOS, browser.

Repro:

1. Open a snapshot in re-analysis.
2. Press **Exit**.
3. Open a second snapshot before the live visible feed has recovered.

Result:

- Windows: visible video stays frozen.
- macOS: visible video freezes and the Snapshot action stops responding.
- Browser: visible video locks.

Workaround: wait for the live feed to recover before opening another snapshot.
The reset/retry logic in 0.4.1 helps normal recovery but does not serialize two
re-analysis entries. This is the next planned video fix.

## Unsigned desktop builds

- macOS: ad-hoc signed, not notarized.
- Windows: unsigned; SmartScreen warning.
- Linux: checksum only.

Use right-click **Open** / **Open Anyway** on macOS and **More info → Run
anyway** on Windows. Signing is blocked on an Apple Developer Program membership
and a Windows OV/EV certificate.

## Experimental camera drivers

- P3/P1 USB: parser and transport implemented; **no hardware validation**.
- UVC profiles (`topdon_tc001`, `infiray_p2pro`, `topdon_tc002c`, `ht301`,
  `xtherm_t2s`, `hik_mini2`, `uvc_generic`): ported/researched; **no hardware
  validation**.
- `uvc_generic` has no calibrated temperature.
- `0bda:5830` is ambiguous across several models; choose a profile explicitly.

Use **Report hardware / capture** with VID:PID, profile and a raw frame.

## Linux desktop interactive pass

The 0.4.1 `.deb`/`.AppImage` pass checksum and package verification. A full
interactive Linux desktop pass is still pending.

## Desktop updater unavailable

The desktop app has no in-app updater. Update controls are hidden
(`update_supported: false`); install the newer release package. CLI/server on
Linux retains the self-update/restart flow.

## Upstream `glib` warning

RustSec flags `glib 0.18.5` as unsound (`VariantStrIter`), transitive via
Tauri/wry/GTK. The affected API is not used; upgrading requires a GTK-rs/Tauri
stack jump. It is documented as risk-accepted and does not fail the audit.
