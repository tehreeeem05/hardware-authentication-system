# USB Shield v2 - Endpoint Protection System

Windows USB access-control tool with a live security dashboard.
Only whitelisted USB drives are allowed. Any other drive is inspected,
risk-scored, removed, logged and photographed (screenshot evidence).

## Features
- **Complete device information** for every inserted USB: vendor, model, firmware,
  serial number, USB VID:PID, capacity, interface, partitions, drive letters,
  file system, volume label, free space, health status and a unique device fingerprint
- **Risk score (0-100)**: unknown device, generic/cloned serial, autorun.inf,
  executables in the drive root, hidden items
- **Drive scan** of trusted drives (autorun / executables / hidden files)
- **Device Inspector tab**: click "Scan connected USB" to inspect drives already plugged in
- **Charts**: threat gauge, authorized-vs-blocked donut, 10-minute activity bars
- **Admin PIN lock**: needed to stop protection, change settings or edit the whitelist
- **Reports**: CSV export and printable HTML security report
- Auto-block, screenshot evidence, sound alarm, screen flash alert
- Every event is saved to `usb_events.csv`; screenshots go in `evidence/`

## Setup
```
py -m pip install -r requirements.txt
```

## Run (as Administrator, otherwise blocking will not work)
```
py app.py
```
Click **START PROTECTION**, then plug in a USB drive.

## Files
| File | Purpose |
|------|---------|
| app.py | Dashboard UI (tabs, charts, inspector) |
| monitor.py | Background WMI USB watcher |
| devinfo.py | USB detail collection, drive scan, risk scoring |
| security.py | Admin PIN (salted PBKDF2 hash) |
| report.py | CSV rows + HTML report |
| config.py | Settings and paths (saved to config.json) |

## Demo tips
- Use a second USB drive to show a red BLOCKED row with its full details.
- Put an `autorun.inf` or a `.bat` file on a trusted drive to show the risk score rise.
- Set a PIN, then try to press STOP to show the lock.
