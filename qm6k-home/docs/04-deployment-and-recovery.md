# Deployment and recovery plan

**The overriding rule for this TV: never risk bricking it.** Every stage needs your approval first. Nothing is
uninstalled, nothing is rooted or flashed, and every step has an undo that works **without a computer**. The only
packages disabled are the 15 pieces of bloatware you asked to remove (27 Oct 2026, below), none of them needed by
Wi-Fi, updates, AirPlay, Cast, the remote or the inputs, and the TV was restarted to prove it still comes up fine.

Status, 27 Oct 2026: Stage 1 and Stage 2 are done and verified, and the bloatware is off
([06-deployment-log.md](06-deployment-log.md)). **Stage 3 is not part of this project** (see below). Commands run
from `C:\TV\cleanyourtv` with `$env:TV_HOST = '<tv ip>'`. The tools' Python is `tools\venv\Scripts\python.exe`,
shortened to `py` below.

## Why nothing here can brick the TV

- **The TV's own software is untouched, apart from bloatware.** Only the 15 packages in `tools\debloat-qm6k.txt` are
  disabled (demo, promo, analytics, silent installers, TCL account): Google TV, Android, TCL's services and the
  updater boot exactly as before. Each comes back with `tools\debloat-undo.ps1`, or with the remote: Settings › Apps ›
  See all apps › Show system apps › the app › Enable.
- **The new home is an ordinary app.** Android's Home is still Google TV, so even if the app vanished, the TV would boot
  to Google TV.
- **The only system changes are three things the TV keeps for that app:** one accessibility switch, its auto-start
  permission and its usage access (which lets it see Google TV's home come back after standby). All three can be
  turned off from TV Settings, and uninstalling the app removes them.
- **A failing new home cannot trap the TV:**
  - the redirect only fires when Google TV's home screen appears;
  - Android delays restarting a crashed helper a little longer each time;
  - the circuit breaker (`RedirectGuard`) stops redirecting after 3 failures in a row.

  Google TV, Settings and every app stay reachable throughout.

## Protected packages (never disabled in this project)

| Function | Packages |
|---|---|
| Firmware updates | `com.tcl.ttvs` (the system updater on this build), `com.tcl.UpdatePeripheral` |
| AirPlay / HomeKit | `com.tcl.airplay2`, `com.mediatek.AirplayAPK`, `com.mediatek.airplaydaemon` |
| Chromecast | `com.google.android.apps.mediashell`, `com.mediatek.android.tv.mdns.offload` |
| Google | `com.google.android.gms`, `com.android.vending`, `com.google.android.katniss` (Assistant), `com.google.android.tv.remote.service` |
| Google TV | `com.google.android.apps.tv.launcherx` and `com.google.android.tungsten.setupwraith` (redirect mode keeps both, because setupwraith owns the saved Wi-Fi) |
| TV, HDMI, TCL settings | `com.tcl.tv`, `com.tcl.tvinput`, `com.tcl.suspension`, `com.tcl.dashboard`, `com.tcl.systemserver`, `com.tcl.systemui.plugin`, `com.tcl.globalkeyoverlay`, `com.android.tv.settings` |
| Must stay enabled (Wi-Fi was lost on AU14 when disabled) | `com.tcl.providers.config`, `com.tcl.initsetup`, `com.tcl.factory.view`, `com.tcl.autopair` |
| Android core | Everything `PROMPT.md` lists: permission controller, package installer, providers, SystemUI, shell, Settings and the rest |

## Stage 1: trial (Google TV stays Home)

1. **Build** on branch `qm6k/lockscreen-clock`: unit tests, lint at zero errors, release APK under the 576 KB gate.
2. **Install** with the project's own tools, but **not** its Home takeover:
   ```powershell
   py tools\b64push.py launcher\app\build\outputs\apk\release\app-release.apk /data/local/tmp/tvhome.apk
   py tools\tv.py "pm install -r /data/local/tmp/tvhome.apk; rm -f /data/local/tmp/tvhome.apk"
   py tools\tv.py "cmd package compile -m speed -f com.gathin.tvhome"
   ```
   The location permission (used to show the Wi-Fi name) is **not** granted: the themes use icon-only buttons.
3. **Push a theme.** This opens the new Home in front, as an app:
   ```powershell
   powershell -ExecutionPolicy Bypass -File tools\theme.ps1 -TvHost <tv ip> C:\TV\qm6k-home\themes\qm6k-luxury-glass
   ```
4. **Check:**
   - screenshots with D-pad presses from every edge (`py tools\tv.py --screenshot shots\x.png DPAD_RIGHT`);
   - `tools\bench.py` against the baseline;
   - you try it on the real remote. It also appears in Google TV's app list.

**Undo:** `py tools\tv.py "pm uninstall com.gathin.tvhome"` (our own app; it removes the theme too).

## Stage 2: redirect mode (recommended daily setup; no package disabled)

1. Turn on only the launcher's `HomeKeyService` (an accessibility service), with:
   - `AUTO_START` allowed and saved with `appops write-settings` (TCL unbinds it after a reboot otherwise);
   - usage access (`GET_USAGE_STATS`) allowed the same way: after standby Google TV's home sends no window event
     until a key is pressed, so the helper reads the usage events for a few seconds after the screen comes on;
   - the theme's `stock_home_redirect` set to launcherx and `key_filter: false`, so it filters no keys.
2. **Verify:**
   - Home lands on the new launcher (`mFocusedApp`);
   - after a reboot, Home is ours and the helper is still bound;
   - on the real remote: Home, Back, gear/Settings, YouTube/Netflix/Prime buttons, Input, held volume (must ramp), mic/Assistant;
   - HDMI inputs, Live TV, AirPlay from an iPhone, Cast from a phone, a stream in Netflix/Prime/Disney+/Crave, standby and wake, Settings > System > About > System update.
3. **Expected cost:** Google TV can flash for a moment before the redirect, and it stays in memory. Both will be measured.

**Undo without a computer:** Settings > System > Accessibility > the launcher's Home service > Off. Google TV is
Home again at once. Or uninstall the app (Settings > Apps).

## Stage 3: direct mode — not part of this project

The upstream "direct" install disables Google TV's launcher and the setup wizard. **On this TV it is not done**,
because it is the only route here with a real risk of an unusable TV:
- the setup wizard owns all 4 saved Wi-Fi networks, and disabling it deletes them, taking the TV off Wi-Fi;
- with Google TV's launcher disabled, a failed launcher leaves a blank Home (the setup wizard's recovery screen),
  which can only be fixed over ADB.

All it would gain is removing the 0.2–0.4 s glimpse of Google TV before the new home appears. If you ever decide to
revisit it, it needs a fresh review, Wi-Fi re-joined in Settings first, and the official
`launcher\build-and-install.ps1` with its rollback guard.

## Recovery if something goes wrong

| Symptom | Way back |
|---|---|
| New Home misbehaves (stage 1) | Press Home: Google TV is still Home. Uninstall the app from Settings > Apps. |
| New Home misbehaves (stage 2) | Settings > System > Accessibility > "Home button" > Off: Google TV answers Home at once. Then uninstall the "Home" app if you like. No computer needed. |
| Home keeps bouncing between Google TV and the new home | The circuit breaker stops it after 3 failures. Or turn the service off as above. |
| No Wi-Fi / ADB lost | Re-join Wi-Fi in Settings (the remote still works). Re-enable debugging, then reconnect. |
| Something TCL-specific stopped working after the debloat | Turn its package back on: Settings › Apps › See all apps › Show system apps › the app › Enable (the list is in `tools\debloat-qm6k.txt`), or all at once with `tools\debloat-undo.ps1 -TvHost <tv ip>` |
| Last resort | Factory reset (Settings > System > About > Reset) erases user data and apps. ADB backups are not a full image, so this is only used with your agreement. Nothing in this project should ever need it. |

## Putting the TV back exactly as it was (no factory reset needed)

Everything this project changed can be undone, because it changed only four kinds of things: one app (the launcher,
with its theme and photos), four settings that belong to that app (the Home helper switch, its auto-start, its usage
access, and two accessibility settings), the screen saver setting (Aerial photos instead of Google's Ambient mode),
and the on/off state of 15 bloatware packages. Nothing was rooted, flashed or uninstalled from the system, and none of
your apps, accounts, Wi-Fi networks or picture settings were touched.

| How far | What to do | Result |
|---|---|---|
| **Just switch back** (remote only, a few seconds) | Settings › System › Accessibility › "Home button" › Off | Google TV is the home screen again at once. The launcher stays installed, so turning the switch On brings it back |
| **Everything** (with the computer) | `powershell -ExecutionPolicy Bypass -File C:\TV\qm6k-home\tools\revert-all.ps1 -TvHost <tv ip>` with debugging on | It turns the 15 packages back on, turns the helper off, puts its auto-start and usage access back as recorded on 26 Oct, puts Google's screen saver back, uninstalls the launcher, then checks: nothing disabled, Google TV is Home, launcher gone. Rehearsed on the test TV. `-KeepLauncher` keeps the app installed |
| **Everything** (remote only) | 1. "Home button" › Off, as above. 2. Settings › System › Ambient mode: choose Google's again. 3. Settings › Apps › See all apps › Show system apps: open each app in `tools\debloat-qm6k.txt` and choose Enable. 4. Settings › Apps › See all apps › Home › Uninstall | The same, done by hand |
| Factory reset | Not needed, and not recommended | It would also erase your apps, accounts, Wi-Fi and settings, and you would set the TV up from scratch |

Afterwards turn off USB debugging and Wireless debugging (Settings › System › Developer options), or hide Developer
options again by turning their switch off at the top of that screen.

## After a firmware update

TCL updates can add preloads or reset the accessibility service. Nothing in this project blocks or bypasses
updates, and the bloatware that is off has nothing to do with them. An update may turn some of it back on: run
`tools\debloat.ps1` again if the health check lists it. Afterwards:
1. If Home now shows Google TV, turn the service back on: Settings → System → Accessibility → "Home button" → On.
   If the new home comes up only after a key press when the TV is turned on, check Settings → Apps → Special app
   access → Usage access → Home → On.
2. With a computer, run the read-only health check:
   `C:\TV\qm6k-home\.venv\Scripts\python.exe C:\TV\qm6k-home\tools\health.py --host <tv ip>`. It should end with `OVERALL PASS`.
3. Optionally, capture a new baseline with `tools\recon.py --host <tv ip>` and compare its `summary.md` with the first one.
