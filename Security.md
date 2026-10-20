# Security

## Release integrity

Desktop builds are currently unsigned:

- macOS is ad-hoc signed and **not notarized**.
- Windows is **unsigned**; SmartScreen will warn.
- Linux has no OS-level signature.

Verify the release `SHA256SUMS-*.txt` before running. Notarization/signing is
pending on an Apple Developer Program membership and a Windows OV/EV certificate.

## Accounts and roles

- Passwords use Argon2.
- Roles: `admin` and `guest`.
- Admin-only: accounts, notifications, camera settings/reboot, driver selection,
  update/restart.
- Guest permissions are individual: measure, snapshot, display, reference,
  calibration, alarms, prerecord.
- Sessions expire after 7 days; they persist across restarts in
  `sessions.json`.

## Tokens

Login returns a cookie and a token. The page stores the token in
`localStorage` and sends it as `Authorization: Bearer`. `?token=` is accepted for
`<img>`/MJPEG URLs that cannot set headers.

Query tokens can leak through history, logs and `Referer`. Prefer the header or
cookie; use query tokens only for image/stream URLs.

## HTTPS

The app serves self-signed HTTPS on `:8443` and generates
`tls-cert.pem`/`tls-key.pem` in the data directory. The certificate covers
localhost and common LAN addresses.

While the certificate is self-signed, the session cookie is deliberately **not**
marked `Secure`: some browsers drop it on a certificate-error origin, causing a
login/401 loop. The Bearer token is the primary path.

For public exposure, terminate TLS at a trusted reverse proxy (Caddy/nginx) and
keep the app on a private interface. Do not expose `:8099` directly.

## Exposure checklist

- Bind to localhost or a trusted LAN; firewall `:8099`/`:8443`.
- Prefer VPN or a trusted reverse proxy over direct internet exposure.
- Replace the self-signed certificate at the proxy.
- Keep the data directory readable only by the service user.
- Back up `auth.json`, `sessions.json`, camera/calibration state and
  `tls-key.pem` as secrets.
- Rotate the admin password if a token or backup leaks.
- Keep the host and FFmpeg updated.

## Updates

CLI/server can install a release binary and re-exec; the running build keeps
serving until restart. Desktop builds hide the updater because it is not
implemented; install a newer signed/unsigned package from the release page.

Only install from the official repository and verify checksums.

## Dependency/security status

- RustSec audit: **0 vulnerabilities** in the current lockfile.
- Remaining upstream warning: `glib 0.18.5` is flagged unsound
  (`VariantStrIter`), transitive via Tauri/wry/GTK; that API is not used. It is
  upstream-blocked on a GTK-rs/Tauri upgrade and tracked as risk-accepted.
- CodeQL: 0 open alerts after the path-validation fixes and documented
  false-positive dismissals.

## Reporting

Open a private security advisory on GitHub if available, or contact the
maintainer privately. Do not publish exploit details before a fix.
