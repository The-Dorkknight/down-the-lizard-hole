# Research notes: where is Creality's Lizard calibration?

Written 2026-12-05. Part of the Lizard Scanner project.

## What's known

- Creality's Lizard manual tells you to choose "Network Download", enter the device serial number (SN), then click "Apply" and "Import". So each scanner's calibration is fetched from Creality's servers by serial, and CR Studio needs it before scanning. ([Lizard manual](https://wiki.creality.com/en/3d-scanner/cr-scan-lizard/manual))
- The manual doesn't name the file, its format or where it lands on disk. The Creality Scan calibration wiki page has no details either.
- The scanner reports a serial (`CRSL…`) through UVC extension unit 4, selector 10/11, as found in Lizard Scanner. Windows also usually records a USB device's serial in `HKLM\SYSTEM\CurrentControlSet\Enum\USB\VID_BCDC&PID_000A\<serial>`. The hunter uses both to spot files tied to this scanner.

## Why it matters

Lizard Scanner currently builds depth from my own wall calibrations: a fitted K map and offset c, 39,000–52,000 px·mm across the picture. A factory calibration would probably hold camera intrinsics (fx, fy, cx, cy, distortion), the camera–projector baseline and rotation, and maybe a reference pattern image. With those, depth could be computed properly instead of fitted.

## Guesses the scoring is built on (unconfirmed)

- The file is likely a small text file (OpenCV YAML/XML or JSON) or a binary blob. It may sit in `%APPDATA%`, `%LOCALAPPDATA%`, `%ProgramData%` or the CR Studio install folder.
- It may be named after the serial or contain it.
- It may be a zip or encrypted. The hunter still reports zip/gzip/SQLite/NumPy headers and the newest files in Creality folders.
- The CR Studio logs may show the download URL and where the file was saved, so the 30 newest logs are copied.

## Next

Run the hunter on the Windows laptop after CR Studio has imported the calibration, send the zip, and decode whatever turns up.
