# Signal Sleuth

Investigate and track the Bluetooth and other signals around you. Bluetooth LE, classic Bluetooth and Wi-Fi on one radar-style screen, plus NFC tag reading. No internet permission.

**Download it from [quietsignalsoftware.com/apps/signal-sleuth](https://quietsignalsoftware.com/apps/signal-sleuth)**, or
from [Releases](https://github.com/quietsignalsoftware/signal-sleuth/releases) here.

## What this repository is

Release binaries only. The source is not published here. This repo exists so the download files
have a permanent address that does not change when the website does.

## Checking what you downloaded

Every release file is listed with its SHA-256 checksum, so you can confirm the file you got is the
file that was published.

| File | SHA-256 |
|---|---|
| `SignalSleuth-1.0-android.apk` | `da70bfa0490359705d089607351cdbf347f4450aceda0d394da2e0e28e98ee3d` |

On Windows:

```powershell
Get-FileHash .\SignalSleuth-1.0-android.apk -Algorithm SHA256
```

On macOS or Linux:

```sh
shasum -a 256 SignalSleuth-1.0-android.apk
```

## Installing on Android

Android warns that it does not install apps from this source. That is normal for any app that did
not come from the Play Store, and it is not a judgement about this one. Tap Settings, turn on
"Allow from this source", go back, and tap Install.

## Reporting a problem

Open an issue here, or use the form at
[quietsignalsoftware.com/support](https://quietsignalsoftware.com/support). Support is best-effort.

---

Published by Quiet Signal Software. Provided as is, with no warranty of any kind.