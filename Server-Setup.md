# Server setup

The server is a single Rust process: camera loop, rendering, recording and the
web server share one runtime. It serves HTTP `:8099` and HTTPS `:8443`.

## Prerequisites

- Linux server (x86_64 or aarch64).
- `ffmpeg` on `PATH` for the visible MJPEG fallback. Thermal does not need it.
- A camera reachable from the server:
  - Qianli: TCP 3001 control, TCP 3000 media.
  - P3/P1: USB.
  - UVC: Linux V4L2.

## Install the binary

```bash
tar -xzf thermolink-x86_64-unknown-linux-gnu.tar.gz
sudo install -d -o thermolink -g thermolink /opt/thermolink /var/lib/thermolink
sudo install -m 0755 thermolink /opt/thermolink/thermolink
```

Create the service user:

```bash
sudo useradd -r -s /usr/sbin/nologin thermolink
```

## systemd

```ini
[Unit]
Description=ThermoLink thermal camera relay
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=thermolink
Group=thermolink
WorkingDirectory=/opt/thermolink
ExecStart=/opt/thermolink/thermolink serve \
  --driver qianli --host 192.168.1.64 \
  --data-dir /var/lib/thermolink \
  --bind 0.0.0.0:8099
Restart=always
RestartSec=3
Environment=RUST_LOG=thermolink=info

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now thermolink
journalctl -u thermolink -f
```

The in-app restart re-executes the same binary and arguments. systemd still
restarts on crashes.

## Ports and TLS

| Port | Protocol | Purpose |
|---|---|---|
| 8099 | HTTP | UI/API; use only on a trusted network |
| 8443 | HTTPS | Self-signed TLS, generated on first start |

The certificate/key live in the data directory as `tls-cert.pem`/`tls-key.pem`.
The generated certificate covers `127.0.0.1`, `localhost` and common LAN
addresses; replace it or terminate TLS at a trusted reverse proxy for anything
public.

For WebCodecs, use an HTTPS origin (or `localhost`). Browsers treat plain LAN
HTTP as an insecure context and the UI falls back to MJPEG.

## Reverse proxy

Terminate trusted TLS at Caddy/nginx and proxy WebSockets/HTTP to `:8099`.
Example Caddy:

```caddyfile
thermolink.example.com {
    reverse_proxy 127.0.0.1:8099
}
```

Do not expose `:8099` directly to the internet. See [Security](Security).

## Camera network

- Give the camera a static DHCP reservation.
- Qianli uses control `:3001` and media `:3000`.
- Discovery probes the local `/24` and verifies the vendor handshake; it is not
  a port scan.
- Use **Camera → Driver** or `camera.json` to persist the host.
- Camera network settings can be read/written from the UI when the driver
  advertises `network_settings`.

## USB P3/P1

Add a udev rule for the camera:

```ini
# /etc/udev/rules.d/70-thermolink-p3.rules
SUBSYSTEM=="usb", ATTR{idVendor}=="3474", ATTR{idProduct}=="45a2", MODE="0666"
SUBSYSTEM=="usb", ATTR{idVendor}=="3474", ATTR{idProduct}=="45c2", MODE="0666"
```

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Replug the camera. Use a powered hub if it browns out. P3/P1 are thermal-only;
the UI hides video modes.

## UVC

The UVC driver uses V4L2 through FFmpeg. Ensure the user can read
`/dev/video*` (usually the `video` group) and that the kernel exposes the device:

```bash
v4l2-ctl --list-devices
ffmpeg -f v4l2 -list_formats all -i /dev/video0
```

Profiles and validation states are in [Drivers](Drivers).

## Backups

Back up the data directory:

```bash
sudo tar -C /var/lib -czf thermolink-backup-$(date +%F).tgz thermolink
```

It contains `auth.json`, `sessions.json`, camera/display/calibration state,
snapshots, captures and the TLS private key. Protect it as a credential store.

## Updates

- CLI/server: **Camera → Relay → Check for updates / Install / Restart**, or
  `GET /api/update`, `POST /api/update`, `POST /api/restart`.
- Installing replaces the binary; the running process keeps serving until a
  restart.
- Desktop builds hide the updater where it is unsupported; install the new
  release package instead.

## Troubleshooting

See [Troubleshooting](Troubleshooting), especially camera-network, USB and
visible-feed sections.
