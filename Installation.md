# Installation

ThermoLink ships as a desktop app, a headless Linux server and a Linux CLI. All
artifacts are on the [releases page](https://github.com/flip555/thermolink/releases).

Current release: **0.4.1**.

## Signing status

| Platform | Status | What to do |
|---|---|---|
| macOS | Ad-hoc signed, **not notarized** | Right-click **Open**, or **System Settings → Privacy & Security → Open Anyway** |
| Windows | **Unsigned** | SmartScreen: **More info → Run anyway** |
| Linux | No OS-level signature | Verify the SHA-256 checksum; `chmod +x` the AppImage |

macOS notarization needs an Apple Developer Program membership; Windows needs an
OV/EV code-signing certificate. Those are not in place yet. Only run artifacts
from the official release and verify the checksum first.

## Verify checksums

Each release includes `SHA256SUMS-*.txt`.

```bash
# Linux CLI
sha256sum -c SHA256SUMS-x86_64-unknown-linux-gnu.txt

# Linux desktop
sha256sum -c SHA256SUMS-linux-x86_64-unknown-linux-gnu.txt

# macOS
shasum -a 256 -c SHA256SUMS-aarch64-apple-darwin.txt
```

Windows PowerShell:

```powershell
Get-FileHash .\ThermoLink_0.4.1_x64-setup.exe -Algorithm SHA256
```

Compare the output with the matching line in the release checksum file.

## Desktop

The desktop app bundles the LGPL FFmpeg used for the visible stream. No system
FFmpeg is required.

### macOS

1. Download `ThermoLink-macos-aarch64-apple-darwin.zip` (Apple Silicon).
2. Unzip and move `ThermoLink.app` to Applications if you want.
3. First launch: right-click **ThermoLink.app → Open**. If macOS still blocks
   it, use **System Settings → Privacy & Security → Open Anyway**.
4. Allow ThermoLink in **Privacy & Security → Local Network**, then relaunch if
   needed.
5. Create the admin account.

The Local Network prompt is expected: the app runs a local server and talks to
the camera. The build is ad-hoc signed, not notarized.

### Windows

1. Run `ThermoLink_0.4.1_x64-setup.exe` (recommended) or the MSI.
2. SmartScreen: **More info → Run anyway**.
3. Launch ThermoLink and create the admin account.
4. Open **Camera → Driver**, choose `qianli`, enter the camera IP, then press
   **Use driver**.

`ffmpeg.exe` is bundled; no separate install is needed.

### Linux

Debian/Ubuntu:

```bash
sudo apt install ./ThermoLink_0.4.1_amd64.deb
thermolink-desktop
```

AppImage:

```bash
chmod +x ThermoLink_0.4.1_amd64.AppImage
./ThermoLink_0.4.1_amd64.AppImage
```

If FUSE is unavailable:

```bash
./ThermoLink_0.4.1_amd64.AppImage --appimage-extract-and-run
```

The `.deb` installs the WebKitGTK runtime dependencies. The AppImage still needs
the normal GTK/WebKit libraries on the target system.

## CLI and server

Download the matching Linux tarball:

```bash
tar -xzf thermolink-x86_64-unknown-linux-gnu.tar.gz
cd thermolink-x86_64-unknown-linux-gnu
./thermolink --help
```

Simulator:

```bash
./thermolink serve --demo --bind 0.0.0.0:8099
```

Qianli:

```bash
RUST_LOG=thermolink=info ./thermolink serve \
  --driver qianli --host 192.168.1.64 \
  --control-port 3001 --media-port 3000 \
  --data-dir /var/lib/thermolink --bind 0.0.0.0:8099
```

Open `http://<host>:8099` or `https://<host>:8443` (self-signed). The first
visitor creates the admin account. For a service, reverse proxy, USB permissions
and backups, see [Server setup](Server-Setup).

The CLI needs `ffmpeg` on `PATH` for visible MJPEG. Thermal works without it.
`THERMOLINK_FFMPEG` can point at a specific binary.

## First run

1. Open the UI and create the admin account.
2. Choose **Camera → Driver**:
   - `qianli`: enter the camera IP and use port 3001.
   - `p3`/`p1`: USB; see USB permissions.
   - `uvc_radiometric`: choose a profile or let auto-detect fill it.
   - `mock`: simulator, no hardware.
3. Open **Display** and pick a palette.
4. Capture a snapshot to verify storage before relying on alarms.

## UVC cameras

UVC support is experimental. In **Camera → Driver**:

1. Select `uvc_radiometric`.
2. Pick the closest profile; the selector shows its validation state.
3. Click **Use driver**.
4. If it works or fails, click **Report hardware / capture** with the VID:PID,
   profile and a raw frame.

`uvc_generic` is a best-effort fallback with temperature measurement disabled.
`0bda:5830` is shared by several models; auto-detect reports ambiguity instead of
guessing. See [Drivers](Drivers).

## Data directories

Desktop:

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/dev.flipa.thermolink` |
| Windows | `%APPDATA%\dev.flipa.thermolink` |
| Linux | `~/.local/share/dev.flipa.thermolink` |

CLI: `./thermolink-data`, or the directory passed with `--data-dir`.

Back up the directory to preserve accounts, camera selection, calibration,
regions, references, alarms, snapshots and TLS keys.
