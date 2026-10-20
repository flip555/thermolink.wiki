# Alarms and recording

## Alarms

Open **Alarms** and add a rule:

- **Above** or **Below**
- threshold in °C
- dwell time in seconds
- optional name

The rule is evaluated against live thermal statistics. An event records the
rule, temperature and time; **Recent events** and **Last event** show it. Alarm
state and events persist in the data directory across restarts.

Use a dwell time longer than transient hot/cold spots; a zero dwell can fire on
a single frame.

## Notifications

Add one or more destinations under **Notifications**:

- Discord webhook
- Slack webhook
- Telegram bot token + chat ID
- generic webhook URL

Press **Save**. Blank fields are left unchanged; stored credentials are never
returned to the page. Notification settings are admin-only.

Test a destination before relying on it. The relay sends on alarm transitions,
not continuously while the condition remains true.

## Snapshots

**Snapshot** writes:

- `.jpg` — rendered thermal image
- `.raw` — raw 16-bit thermal frame
- `.json` — calibration, dimensions and metadata
- `.vis` — saved visible still, when the camera has visible video

Snapshots live under `<data-dir>/snapshots/`. The Capture list offers `jpg`,
`raw`, `json`, `vis` and re-analysis links. **re** opens a stored view in the
main window; **Exit** returns to live.

Use snapshots for still evidence. Use pre-record for the seconds around an
alarm.

## Pre-record and clips

**Pre-record** keeps a rolling in-memory ring. Set:

- **Before** seconds
- **After** seconds
- enabled/disabled

When an alarm fires or a capture is requested, the ring is written as an MJPEG
clip plus JSON metadata under `<data-dir>/captures/`.

**captures.zip** downloads the capture directory. Individual clips can be
downloaded as `.mjpg` or `.zip`.

The ring is memory-backed. Long before/after windows and many cameras increase
memory use; keep the window appropriate for the event.

## History and CSV

Temperature history is sampled once per second. The chart supports 5 minutes,
1 hour or all retained samples. **clear** removes the history file.

Region and history CSV endpoints are available for offline analysis; see
[HTTP API](API). CSV exports contain the current stored data, not a background
archive.

## Disk and retention

There is no automatic retention policy for snapshots or captures. Monitor the
data directory and prune old files according to your evidence requirements.
Back up the directory before pruning if the files matter.

Backups include accounts, calibration, regions, references, alarms, snapshots,
captures and TLS keys; protect the archive.
