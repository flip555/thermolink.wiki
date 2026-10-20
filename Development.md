# Development

## Prerequisites

- Rust **1.82+** (workspace `rust-version`)
- Node.js/npm for the Tauri desktop shell
- Linux desktop: WebKitGTK 4.1, GTK 3, libsoup 3, `patchelf`
- `ffmpeg` for CLI visible MJPEG (desktop bundles it)
- Git

## Build and test

```bash
cargo fmt --all -- --check
cargo test --all-targets
cargo build --release
```

The suite covers the Qianli protocol/thermal extraction, render paths, auth,
persistence, update logic, UVC profiles and server helpers.

Web UI syntax check without a browser:

```bash
python3 - <<'PY'
import re
html=open('web/index.html').read()
s=max(re.findall(r'<script>(.*?)</script>', html, re.S), key=len)
open('/tmp/thermolink-ui.js','w').write(s)
PY
node --check /tmp/thermolink-ui.js
```

Desktop:

```bash
cd desktop
npm install
npm run tauri dev
npm run tauri build
```

Linux bundles: `.deb`/`.AppImage`; macOS: `.app` (zip for release); Windows:
NSIS/MSI.

## Branch and PR policy

- **`main` is release. `dev` is integration.** Do not push feature work to
  either directly.
- Work on a feature branch, open a PR into `dev`, and merge it there. CI,
  CodeQL and the security audit run on pushes to `dev`, not on individual
  feature branches or PRs into `dev`.
- Keep `dev` green. If a merge breaks it, fix forward on `dev`; `main` is
  unaffected.
- Open a release PR from `dev` into `main` with the version bump. Checks run on
  that PR before merge.
- Docs-only changes (README, docs, screenshots, Markdown, issue templates) go
  directly to `main` and are path-ignored by CI.
- `desktop-package.yml` is a manual helper; release artifacts are built only
  from `v*` tags.

## Releases

1. Bump all version fields:
   - `Cargo.toml`
   - `desktop/src-tauri/Cargo.toml`
   - `desktop/package.json`
   - `desktop/src-tauri/tauri.conf.json`
   - `Cargo.lock` (`thermolink`, `thermolink-desktop`)
2. Add the changelog section.
3. Open a PR from `dev` into `main`, merge it, then tag `vX.Y.Z` and push the tag.
4. `release.yml` builds:
   - Linux CLI x86_64/aarch64
   - Linux `.deb`/`.AppImage`
   - Windows NSIS/MSI
   - macOS Apple Silicon `.app.zip`
   - `SHA256SUMS-*.txt`
5. Verify the assets and checksums before announcing.

`desktop-package.yml` is the manual helper for testing installers without a tag.
It does not run on pushes.

## Signing status

Release builds are unsigned:

- macOS ad-hoc signed, not notarized (Apple Developer Program needed).
- Windows unsigned (OV/EV certificate needed).
- Linux checksum only.

Do not claim the downloads are signed until certificates/notarization are in
place.

## Code scanning and audit

- RustSec audit runs in CI; currently 0 vulnerabilities. `glib 0.18.5` remains
  an upstream unsound warning, risk-accepted.
- CodeQL runs for Rust and JavaScript. Keep `safe_name`-style path validation and
  runtime-generated test passwords.
- Dismiss only documented false positives; include the reason.

## Docs and wiki

- Repo docs live in `docs/`; the wiki is in `wiki/` and the
  `thermolink.wiki.git` remote.
- Update `docs/INSTALL.md`, README and wiki when install steps or driver status
  change.
- Screenshots live in `wiki/images/`; keep paths valid.
