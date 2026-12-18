# Device baseline (Phase 2, read-only)

Captured on 26 Oct 2026 with `tools/recon.py`. All 72 commands were read-only and passed the safety guard. The raw files are in `backup/20261026-110422/` on this PC only: 74 files with SHA-256 sums, verified with 0 mismatches.

## Identity

| Field | Value | Meaning |
|---|---|---|
| Model / device / product | `Smart TV Pro` / `G08` / `G08_4K_US` | The same G08 board as the repo's "QM6K Pro" example (a US build) |
| Firmware | `tcl9618-user 14 UTT2.250416.001 AU14`, software `V8-T653T02-LF1V321` | **AU14**: older than the example's AU16, and the same build where disabling three TCL packages dropped Wi-Fi (PR #23) |
| Android / security patch | 14 (SDK 34) / 2025-12-05 | The launcher's targetSdk 34 satisfies Play Protect |
| SoC | MediaTek `mt5896` (platform `merak`), 4 cores, 32-bit user space (`armeabi-v7a`) | The launcher is pure Java, so it has no native-library issue |
| RAM | 2.34 GB; 112 MB free and 695 MB of 917 MB swap in use at capture | Memory is tight, so the Home screen must stay lean |
| Storage | 21 GB data, 18 GB free | Plenty of room |
| ADB | `ro.adb.secure=1`; port 5555 open while USB debugging is on; Wireless debugging also on | Every computer must be approved on the TV |

## Display and rendering

- The panel is 3840×2160. The UI is drawn at a **1920×1080 override, density 320**, so 1 dp = 2 px. The mockups and the 1920×1080 wallpapers match this exactly.
- **A single display mode, 3840×2160 at 60 Hz.** The Home screen runs at 60 Hz at most. The 144 Hz capability is for HDMI and game-mode input only.
- **System animation scales are 0.5×** (window, transition, animator). They are left unchanged; they make the stock launcher's animations snappier.

## Home and setup

- **Home:** `com.google.android.apps.tv.launcherx/.home.HomeActivity` (priority 2, default).
- **Other Home claimants:** `com.google.android.tungsten.setupwraith/.RecoveryActivity` (priority 1) and `com.android.tv.settings/.system.FallbackHome`.
- **The setup wizard owns all 4 saved Wi-Fi networks.** Disabling it would delete them and take the TV off Wi-Fi and ADB. This rules out the standard "disable launcherx and setupwraith" install until the networks are re-joined in Settings. Redirect mode avoids it entirely.
- **Accessibility:** no services enabled; `accessibility_enabled=0`.
- **Screensaver:** Google's ambient mode (`dreamx/.service.Backdrop`), screen off after 10 minutes.

## Updates, AirPlay and Cast (protected)

- **`com.tcl.ttvs` is the TCL firmware updater on this TV.** It contains `versionUpdateApp`: `SystemUpdateActivity`, `CheckoutVersionActivity`, `ServiceUpdateActivity` and the action `android.tcl.mtk.MaualUpdate`.
  - The community QM6K list disables `ttvs`, which would break firmware updates here. **It must stay enabled.**
  - `com.tcl.xian.StartandroidService` is not installed on this build.
- **AirPlay** (`com.tcl.airplay2`, `com.mediatek.AirplayAPK`, `com.mediatek.airplaydaemon`): enabled, listening on port 7000.
- **Chromecast** (`com.google.android.apps.mediashell`): enabled, listening on 8008, 8009 and 8443, with live sessions from devices on the network at capture time.

## Installed apps for the dock

- **Active:** Netflix, YouTube, Prime Video, Disney+, Crave (`ca.bellmedia.cravetv`), Apple TV, CBC Gem, Google TV (videos), YouTube Music.
- **Archived** (Android 14 keeps the icon; launching re-downloads the app): Paramount+ (`com.cbs.ca`), `com.quickplay.android.bellmediaplayer`, Tubi. They stay out of the dock.
- **TCL apps:** TCL TV (Live TV/HDMI), TCL TV+, browser, media center, e-manual, quick panel (`com.tcl.suspension`), T-Solo, Alexa, retail demo (`com.tcl.exhibit`).

## Stock launcher performance (the bar to beat)

| Metric | launcherx |
|---|---|
| Memory (PSS) | 100.8 MB (RSS 195 MB; 40.8 MB swapped) |
| Frames recorded | 244 |
| Janky frames | 13.5% |
| Frame time p50 / p90 / p95 / p99 | 29 / 46 / 81 / 450 ms (a 60 Hz frame takes 16.7 ms) |
| Missed vsync / slow UI thread / slow draw commands | 10 / 15 / 30 |

At capture the TV had been up 5 days, with a load average of about 16. Google Assistant's interactor process was using about 19% CPU.
