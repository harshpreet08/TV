# Doing the same on another TV

This is the context file for repeating this project on another TV: what was built, the rules we work by, the exact
commands, and the traps found on the first TV. Give it to the assistant at the start of a new session.

## Start a new session with this

> Read `C:\TV\qm6k-home\docs\10-another-tv.md` and follow it. We are putting the same home screen on another TV.
> Its IP is `<tv ip>`; developer options, USB debugging and wireless debugging are on. Show me drafts and wait for my
> approval.

## What the first TV has now

- **The TV:** TCL 55" QM6K (2025), Google TV on Android 14, firmware AU14 (`tcl9618-user 14 UTT2.250416.001 AU14`,
  software `V8-T653T02-LF1V321`, board G08), at `10.0.0.18`, in Toronto. 4K panel; the UI is drawn at 1920×1080,
  density 320.
- **The approach:** the open-source CleanYourTV launcher (`com.gathin.tvhome`) with our changes, in **redirect mode**.
  Google TV stays installed, enabled and Android's Home. The launcher's Home helper (an accessibility service called
  "Home button") opens the new screen whenever Google TV's home appears or Home is pressed. Nothing is rooted or
  flashed, and only 15 reviewed bloatware packages are disabled (`tools\debloat-qm6k.txt`, step 4b below).
- **The look (theme `qm6k-luxury-photo`):**
  - **Photos:** 168 graded, 4K-sourced landscape photos (CC BY / BY-SA, credited in the theme's `CREDITS.md`):
    69 morning, 65 evening and 34 night. They're shuffled every 30 minutes and grouped by time of day: morning from
    sunrise to noon, evening until half an hour after sunset, night the rest, with sunrise and sunset worked out for
    the TV's location. The launcher offers up to 200 (`WallpaperRotation.MAX_IMAGES`; it was 100, trap 18).
  - **Dock:** one row of six banner tiles in a frosted-glass dock: Netflix, YouTube, Prime Video, Disney+, Crave and
    Apple TV. Every other app is in the App Library, opened from a top button. The focused tile takes Apple TV's focus
    (`tvos_focus`): it lifts with a deep shadow, a glare sweeps across it, and it tilts gently for a while.
  - **Top buttons:** quiet, icon-only, drawn as Apple-style line icons, at size 34.
  - **Clock:** the iPhone Lock Screen clock. Tall, medium-weight figures (a Roboto Flex cut) at size 200, centred. Each
    figure is filled pixel by pixel with a pastel of the photo behind it. Over bright photos, a graduated shade (at most
    45%) sits behind the clock.
  - **Depth effect:** the iPhone's depth effect on the 5 photos whose scenery reaches into the clock. That scenery is
    drawn in front of the figures.
  - **Other:** holding OK on a tile opens a small menu (Move, Remove from Home, App info), and OK opens any app in the
    library.
  - **Wake:** turning the TV on brings the new home back without a key press, even after a long standby (trap 13).
- **Bloatware:** 15 reviewed packages are disabled (`tools\debloat-qm6k.txt`); restart-tested.
- **Drafts:** `concepts\apple-drafts\screensaver.html` (built: the Aerial photos screen saver),
  `concepts\apple-drafts\screensaver-sizes.html` (built: its clock settles, "Refined") and
  `concepts\apple-drafts\focus.html` (built: `tvos_focus`). All were approved from these drafts.
- **Screen saver:** Aerial photos (the launcher's `AerialDream`). Home's photos drift and cross-fade every 20 s under
  Home's own iPhone clock and the place name, opening seamlessly from Home: the same photo, shade, clock and date to
  the pixel. After 1.8 s the clock settles to about half its size (the date to 0.8) and stays there for every photo.
  Set with `tools\screensaver.ps1`.
- **State at hand-off (27 Oct):** the health check ends `OVERALL PASS`. Home comes back about 0.3 s after power-on.
  Along the dock with `tvos_focus`: 0.40% janky frames, p50 17 ms. The screen saver: 0% janky, p50 5 ms, p99 8 ms;
  its opening and settle run at 60 fps with every frame about 6 ms. The full history is in
  [06-deployment-log.md](06-deployment-log.md).

## Ground rules

**Safety: never brick the TV.**

1. Use redirect mode only. Never uninstall a system package, never root or flash, and never use upstream's "direct"
   install (Stage 3). [04-deployment-and-recovery.md](04-deployment-and-recovery.md) explains why.
2. Never run upstream's debloat lists as they are. On TCL AU14, disabling TCL packages lost Wi-Fi, and the QM6K list
   includes the firmware updater. Disable only the reviewed list (`tools\debloat-qm6k.txt`) with `tools\debloat.ps1`
   (it records first and refuses protected packages), then restart the TV and run the health check.
3. Work read-only first (`recon.py`). Rehearse launcher changes on the emulator, and only then touch the TV. Every
   change needs an undo that works with the remote alone.
4. Don't revoke runtime permissions on the live TV: `pm revoke` kills the launcher's process.
5. Ask before any change on the TV beyond installing the launcher, its theme and its Home helper.

**Working with the user.**

1. Show a draft first and **wait for a real approval** before anything goes on the TV. A draft is the effect rendered
   on the PC (composited from the real photos, or emulator screenshots), shown in the browser and labelled as a draft.
2. If a question gets an automatic reply that the user is not available, **don't believe it**. Stop, ask in the chat,
   and wait.
3. Be fast and brief. Say up front what takes time: a launcher build takes a few minutes, the emulator several minutes
   to boot, and a push with photos 2–4 minutes.
4. Ask one question at a time, with choices.

## What the user liked and disliked

| Liked | Disliked |
|---|---|
| Banner tiles in one row, inside a frosted-glass dock | The Liquid Glass layout: small squircle icons, the glass covering only 6 apps with the other apps beside it on the same screen, and widgets ("looks worse… so odd… go back") |
| The tall clock at **medium** weight, in the photo's colours | The semibold clock ("too fat") |
| The depth effect ("yes yes I like this depth") | Long iterations, and changes shown without a draft |
| Line icons on the top buttons, **at the same size** as before | |
| Apple TV's focus on the dock ("i like the new one", over today's glow) | |
| Quiet top buttons, and the photos rotating by time of day (48 at first; "tons of photos so they don't feel repetitive" made it 168) | |

## Where everything is (on this PC)

| What | Where |
|---|---|
| Our studio repo (themes, art pipelines, tools, docs) | `C:\TV\qm6k-home`, branch `main`. **Local only, no remote** |
| The launcher | `C:\TV\cleanyourtv`, a clone of github.com/Gathin23/cleanyourtv. Our changes are on branch `qm6k/lockscreen-clock` (`1c667029` at hand-off) and **not pushed**; `main` is untouched upstream |
| Theme key reference | `C:\TV\cleanyourtv\themes\README.md` |
| Toolchain (outside git) | `C:\TV\toolchain`: JDK 17 (`jdk\jdk-17.0.21.0.2+1`), Android SDK 34 (`android-sdk`, with Google's `adb` in `platform-tools`), the emulator, and its AVD `avd\qm6k_tv14` |
| Signing key | `C:\TV\toolchain\android-user-home\debug.keystore` signs the release APK. Keep it: updating an installed launcher needs the same key |
| Python | `C:\TV\qm6k-home\.venv` (`requirements.txt`: Pillow, NumPy, fontTools, onnxruntime) runs `tools\*.py` and `art\*.py`. `C:\TV\cleanyourtv\tools\venv` (`tools\requirements.txt`: adb-shell) runs `tv.py` |
| Depth model | `C:\TV\qm6k-home\art\cache\models\segformer-b2-finetuned-ade-512-512.onnx` (105 MB, git-ignored), from huggingface.co/Xenova/segformer-b2-finetuned-ade-512-512, file `onnx/model.onnx`. NVIDIA's licence allows non-commercial use only |
| Photos and masks | `C:\TV\qm6k-home\art\out\photos4k\` (graded wallpapers; masks in `depth\`). `build_themes.py` copies them into the theme |
| First TV's baseline | `C:\TV\qm6k-home\backup\20261026-110422\` (git-ignored: it holds device identifiers) |

To work from another PC, copy the whole `C:\TV` folder to the same path. If Python is installed elsewhere there,
rebuild the two venvs:

```powershell
cd C:\TV\qm6k-home;  python -m venv .venv;        .\.venv\Scripts\pip install -r requirements.txt
cd C:\TV\cleanyourtv; python -m venv tools\venv;  .\tools\venv\Scripts\pip install -r tools\requirements.txt
```

## What changes per TV

| Setting | First TV | Where to change it |
|---|---|---|
| IP address | `10.0.0.18` | `-TvHost` / `--host` on every script, and `$env:TV_HOST` for `tv.py` |
| Brand and firmware | TCL, AU14 | Read them from the recon. On another brand, review `PROTECTED` in `tools\recon.py` (the health check uses it). Don't assume the TCL traps below apply, or that they're the only ones |
| Google TV's launcher | `com.google.android.apps.tv.launcherx` | `PROFILES` in `tools\build_themes.py` (`stock_home_redirect`), and `stage2.ps1 -StockLauncher` |
| Live TV app | `com.tcl.tv` | `PROFILES` in `tools\build_themes.py` (`live_tv_package`) |
| Dock apps | the six above | `DOCK` in `tools\build_themes.py`, using package names from the new TV's recon. A slot whose app isn't installed gets the first other app (`fill_dock`) |
| Location (sunrise and sunset) | Toronto, `43.65`, `-79.38` | `latitude` and `longitude` in `C:\TV\cleanyourtv\launcher\app\src\main\res\values\config.xml`. They're built into the APK, so rebuild it after changing them. In the same city, nothing changes |
| Screen | 16:9, UI 1920×1080 | On any 16:9 TV, the masks and the clock fit as they are. If `clock_size` or the clock's position ever changes, re-run `art\depth_masks.py`: its `BOX` is the clock's area on a 1920×1080 photo |

Keep the first TV reproducible: put a second TV's changes on their own branch in each repo (for example `tv2`), or in
a second profile.

## Playbook

### 0. On the TV (the user, with the remote)

1. Go to Settings › System › About, highlight **Android TV OS build** and press OK seven times. The TV says "You are
   now a developer".
2. In Settings › System › Developer options, turn on **USB debugging** and **Wireless debugging**. On the TCL, USB
   debugging also opens network ADB on port 5555.
3. Note the TV's IP address (Settings › Network & Internet › your Wi-Fi network). The PC must be on the same network.
4. On the first connection, the TV asks **"Allow USB debugging?"**. Tick "Always allow from this computer" and choose
   Allow.

### 1. Connect and record (read-only)

```powershell
$env:TV_HOST = '<tv ip>'
C:\TV\cleanyourtv\tools\venv\Scripts\python.exe -I C:\TV\cleanyourtv\tools\tv.py --probe
C:\TV\qm6k-home\.venv\Scripts\python.exe C:\TV\qm6k-home\tools\recon.py --host <tv ip>
```

`recon.py` refuses any state-changing command. It writes `backup\<time>\` with a `summary.md`: model, firmware,
packages, disabled packages (there should be none yet), and display. Fill in the table above from it, and write a
baseline doc for the new TV like [03-device-baseline.md](03-device-baseline.md).

If port 5555 isn't open on the new TV (only Wireless debugging answers), pair with Google's `adb` first, then open
5555 until the next reboot:

```powershell
$adb = 'C:\TV\toolchain\android-sdk\platform-tools\adb.exe'
& $adb pair <tv ip>:<pairing port>    # the code is under Developer options › Wireless debugging › Pair device
& $adb connect <tv ip>:<port>
& $adb -s <tv ip>:<port> tcpip 5555
```

### 2. Prepare on the PC

1. Set the per-TV values from the table above.
2. If the launcher changed (location or code), build it (commands below) and rehearse on the emulator.
3. Build and validate the theme:

   ```powershell
   cd C:\TV\qm6k-home
   .\.venv\Scripts\python.exe tools\build_themes.py --profile redirect
   .\.venv\Scripts\python.exe tools\validate_theme.py themes\qm6k-luxury-photo
   ```

### 3. Stage 1: install as an app (Google TV stays Home)

```powershell
powershell -ExecutionPolicy Bypass -File C:\TV\qm6k-home\tools\stage1.ps1 -TvHost <tv ip> -Theme C:\TV\qm6k-home\themes\qm6k-luxury-photo
```

The script:
- installs the APK;
- opens the launcher in the foreground (trap 1 below);
- has the launcher create its own wallpapers folder (trap 2 below);
- pushes the theme with all 168 photos and 5 masks, and checks that every file arrived (173 of 173; about 15 min).

Then check it on the TV with the user. To undo: `tv.py "pm uninstall com.gathin.tvhome"`.

### 4. Stage 2: redirect mode

```powershell
powershell -ExecutionPolicy Bypass -File C:\TV\qm6k-home\tools\stage2.ps1 -TvHost <tv ip>
```

The script:
- records the before-state in `backup\stage2-before-<time>.txt`;
- allows AUTO_START and saves it with `appops write-settings`;
- allows usage access (`GET_USAGE_STATS`) the same way, for the wake redirect (trap 13 below);
- turns on the Home helper.

To undo, run `tools\stage2-undo.ps1 -TvHost <tv ip>`, or on the TV go to Settings › System › Accessibility ›
"Home button" › Off.

### 4b. Bloatware

```powershell
powershell -ExecutionPolicy Bypass -File C:\TV\qm6k-home\tools\debloat.ps1 -TvHost <tv ip>
```

It records the packages disabled before, refuses anything `recon.py` protects, and disables the 15 packages in
`tools\debloat-qm6k.txt`. On another model, first check each one exists and isn't needed there (recon's package
list), and keep the "left alone on purpose" notes at the top of the list. Then **restart the TV** (`tv.py --reboot`)
and check Wi-Fi, the new home in front and the health check. To undo, run `tools\debloat-undo.ps1 -TvHost <tv ip>`,
or with the remote go to Settings › Apps › See all apps › Show system apps › the app › Enable.

### 4c. Screen saver

```powershell
powershell -ExecutionPolicy Bypass -File C:\TV\qm6k-home\tools\screensaver.ps1 -TvHost <tv ip>
```

It records the TV's screen saver (Google's Ambient mode), then sets Aerial photos. `-Undo` puts it back. To see it
straight away, set the screen-off timeout to 15 s, wait, and put it back (trap 16).

### 5. Verify

1. `health.py --host <tv ip>` must end with `OVERALL PASS`, including "Wake redirect (usage access)".
2. Smoothness (test below): about 1–3% janky frames, and p50 around 15 ms or less.
3. Wake: let the screensaver start, turn the TV off, and turn it on again. The new home should come up without a key
   press. The helper logs each wake (`logcat -d -s TvHome.Wake`).
4. The user checks these on the real remote:
   - Home, Back, Settings, the app buttons, Input, held volume (it must ramp), and the mic;
   - HDMI inputs (for example a PS5) and Live TV;
   - AirPlay from an iPhone, Cast from a phone, and a stream in each dock app;
   - standby and wake;
   - a reboot (Home must still open the new screen);
   - Settings › System › About › System update.

### 6. Hand-off

The user turns off USB debugging and Wireless debugging; the Home helper works without them. Turn them back on for
any later change: the PC stays approved.

## Commands

Build the launcher. The gates are: tests pass, lint 0 errors, and the APK under 589,824 bytes.

```powershell
$env:JAVA_HOME = 'C:\TV\toolchain\jdk\jdk-17.0.21.0.2+1'
$env:ANDROID_HOME = 'C:\TV\toolchain\android-sdk'
$env:ANDROID_USER_HOME = 'C:\TV\toolchain\android-user-home'
$env:TMP = $env:TEMP = 'C:\Users\harssingh\AppData\Local\Temp'
cd C:\TV\cleanyourtv\launcher
.\gradlew.bat --no-daemon testReleaseUnitTest lintRelease assembleRelease
```

| Task | Command | Time |
|---|---|---|
| Update the launcher (keeps the theme; writes the Home helper back) | `powershell -ExecutionPolicy Bypass -File C:\TV\qm6k-home\tools\update_launcher.ps1 -TvHost <tv ip>`. Add `-KeepFront` while the user is watching something: an app on screen stays there | about 12 s |
| Push only the theme's settings | `powershell -ExecutionPolicy Bypass -File C:\TV\qm6k-home\tools\push_config.ps1 -TvHost <tv ip> C:\TV\qm6k-home\themes\qm6k-luxury-photo` | about 10 s |
| Push the theme with photos and masks | The same, with `-Wallpapers` (empties the TV's collection, then sends all 173 files) | about 15 min |
| Add only new photos, without interrupting | `C:\TV\qm6k-home\.venv\Scripts\python.exe C:\TV\qm6k-home\tools\add_photos.py --host <tv ip> C:\TV\qm6k-home\themes\qm6k-luxury-photo`, then `update_launcher.ps1 -KeepFront` so Home reads the new list when it next opens | about 4 min for 120 |
| Health check (read-only) | `C:\TV\qm6k-home\.venv\Scripts\python.exe C:\TV\qm6k-home\tools\health.py --host <tv ip>` | seconds |
| Run a shell command on the TV | `$env:TV_HOST='<tv ip>'; C:\TV\cleanyourtv\tools\venv\Scripts\python.exe -I C:\TV\cleanyourtv\tools\tv.py "<command>"`. `--batch` reads commands from stdin | |
| Take a screenshot | `tv.py --screenshot C:\path\shot.png --wait 3` | |
| Read a theme file on the TV | `content read --uri content://com.gathin.tvhome.theme/wallpapers/<file>` | |

To test smoothness, run on the TV:

```text
dumpsys gfxinfo com.gathin.tvhome reset
input keyevent 22        (five times, 0.7 s apart), then input keyevent 21 five times
dumpsys gfxinfo com.gathin.tvhome        -> "Janky frames", "50th percentile", "90th percentile"
```

The emulator is the test TV: Android TV 14, with the launcher and the six dock apps installed.

```powershell
$env:ANDROID_AVD_HOME = 'C:\TV\toolchain\avd'
$env:ANDROID_HOME = 'C:\TV\toolchain\android-sdk'
$env:ANDROID_USER_HOME = 'C:\TV\toolchain\android-user-home'
C:\TV\toolchain\android-sdk\emulator\emulator.exe -avd qm6k_tv14 -port 5600 -gpu swiftshader_indirect -no-window -no-audio -no-boot-anim -no-snapshot-save
```

Scripts reach it with `-TvHost 127.0.0.1:5601`. Stop it with
`C:\TV\toolchain\android-sdk\platform-tools\adb.exe -s emulator-5600 emu kill`.

## Changing the look (on either TV)

| Change | How |
|---|---|
| Theme settings | Edit the look in `tools\build_themes.py`, rebuild the themes, and push the settings only |
| Launcher code | Work on branch `qm6k/lockscreen-clock`: build, rehearse on the emulator, then run `update_launcher.ps1`. New features go behind a theme key that is off by default |
| Photos | `art\photos4k*.py` collect, rank and grade licence-checked Wikimedia Featured Pictures (add picks to `PICKS` in `art\photos4k_grade.py`, run it, then `build_themes.py`). See [07-photo-collection.md](07-photo-collection.md) |
| Clock font | `art\clock_font.py` writes `res\font\clock_tall.ttf` into the launcher (Roboto Flex at wght 440, wdth 28, opsz 144, YTFI 788) |
| Top-button icons | `art\line_icons.py` writes the `ic_*_line.xml` drawables into the launcher |
| Depth masks | Run `art\depth_masks.py` (`--preview` makes a draft sheet; `--only <photo>` does one photo). The masks land in `art\out\photos4k\depth\`. Then run `build_themes.py` and push with `-Wallpapers` |

To turn a feature off, set its key to `False` in `tools\build_themes.py` and push the settings:
- `clock_depth` (the depth effect);
- `line_icons` (back to filled icons);
- for the thin white clock, remove `clock_font` and `clock_gradient` and set `clock_size` to 120.

The rolled-back Liquid Glass look is kept as `themes\qm6k-liquid-glass`.

The live settings of `qm6k-luxury-photo` (without its photo groups):

```json
{
  "dock_apps": ["com.netflix.ninja", "com.google.android.youtube.tv", "com.amazon.amazonvideo.livingroom",
                "com.disney.disneyplus", "ca.bellmedia.cravetv", "com.apple.atve.androidtv.appletv"],
  "fill_dock": true, "single_row": true, "rows_below_dock": 0, "columns": 6,
  "dock_title": false, "dock_glass": true, "dock_frost": true, "dock_even_padding": true, "glass_style": "glass",
  "wallpaper": true, "wallpaper_true_color": true, "wallpaper_rotation_minutes": 30, "wallpaper_order": "shuffle",
  "background_color": "#05070C", "fade_rows": true, "ambient_glow": false, "app_glow": false,
  "icon_only_buttons": true, "icon_only_inputs": true, "quiet_top_buttons": true, "top_button_size": 34,
  "line_icons": true, "header_white": true, "show_greeting": false,
  "app_library": true, "library_button": true, "show_library_pill": false, "library_ok_opens": true, "tile_menu": true,
  "focus_overshoot": false, "focus_stiffness": 700, "advanced_effects": true,
  "clock_style": "lockscreen", "clock_align": "center", "clock_size": 200, "clock_font": "tall",
  "clock_gradient": true, "clock_depth": true, "keep_home_loaded": true, "tvos_focus": true,
  "stock_home_redirect": "com.google.android.apps.tv.launcherx", "key_filter": false, "live_tv_package": "com.tcl.tv"
}
```

## Traps found on the TCL QM6K (AU14)

1. **TclAppBoot** stops a third-party app's process from starting in the background (provider calls, binding at boot)
   unless the app has the AUTO_START app-op ("callee_does't_have_OP_AUTO_START_permission"). So:
   - Stage 1 opens the launcher in the foreground before the first theme push;
   - Stage 2 allows AUTO_START and saves it with `appops write-settings`. Without that, the Home helper is unbound
     after a reboot.
2. On a fresh install, upstream `theme.ps1` creates `wallpapers/` as the shell user, and then no wallpaper arrives.
   Stage 1 has the launcher create the folder first.
3. `com.tcl.ttvs` is the firmware updater on this build. Never disable it, even though the community's QM6K list
   includes it as "analytics". Also keep `com.tcl.useragreement` (the updater may check it), `com.tcl.partnercustomizer`
   (it handles the remote's T key) and `com.tcl.gamebar` (the game bar for consoles).
4. `com.google.android.tungsten.setupwraith` owns the saved Wi-Fi networks, and disabling it deletes them. That, plus
   the blank Home left by a failed launcher, is why direct mode is off the table.
5. Upstream's QM6K debloat list is unsafe on AU14: disabling `com.tcl.providers.config`, `com.tcl.initsetup`,
   `com.tcl.factory.view` or `com.tcl.autopair` lost Wi-Fi (upstream PR #23). Use `tools\debloat-qm6k.txt` instead.
6. `key_filter` must stay `false`, or held volume stops repeating.
7. Google TV can flash for about 0.3 s when Home is pressed: it draws its home and pauses it before ours may resume.
   This is accepted: only direct mode would remove it. The Home button's system broadcast (`CLOSE_SYSTEM_DIALOGS`,
   reason `homekey`) was tried as an earlier trigger: Android delivers it to the helper 500 ms late.
8. After a firmware update the Home helper may be off. Turn it back on (Settings › System › Accessibility ›
   "Home button" › On), then run the health check.
9. ADB: `ro.adb.secure=1`, so the TV approves each PC once. Port 5555 is open while USB debugging is on.
10. `READ_TV_LISTINGS` was granted on the first TV for Continue Watching, but its Watch Next rows were empty, so the
    widget is off. The permission is harmless; leave it, because revoking it kills the process.
11. The wallpaper on screen is a hardware bitmap, and its pixels can't be read. Effects that need the photo's pixels
    (the clock fill, the depth effect) decode the file instead, off the main thread.
12. Smoothness: bake effects into bitmaps or cached layers, never per frame, and measure with `gfxinfo` before
    deploying. The first Liquid Glass build was at 5.3% janky frames until its glass layers were cached.
13. After a long standby (for example the screensaver, then the automatic switch-off 10 minutes later), Google TV's
    wake dispatcher opens Google TV's own home. That home sends no window event until a key is pressed, so the
    redirect never fired and Google TV stayed on screen. The helper now reads the usage events for 8 s after each
    screen-on, which needs usage access (Stage 2 allows it). Android 14 doesn't show an app the home task, so
    `getRunningTasks` can't do this. The diagnosis is in [06-deployment-log.md](06-deployment-log.md).
14. Installing a launcher build closes it, and Android shows Google TV's home in its place. `update_launcher.ps1` opens
    the new home again afterwards, unless `-KeepFront` and an app was on screen.
15. Upstream's memory-trim policy (for 1 GB sticks) made Home drop its tiles and photo whenever Android said memory
    was low, which is constant on a 2.4 GB TV, so every return rebuilt them (0.5–1.8 s, Google TV on screen meanwhile).
    Keep `keep_home_loaded: true` on TVs where the Home helper keeps the process running. The wake pre-warm then
    reads Home back from swap while Google's dispatcher runs. To find such delays, read the events log:
    `wm_on_resume_called … MainActivity,RESUME_ACTIVITY,<ms>`.
16. The shell can't start a screen saver on this TV or the emulator ("Must be root to call Dream shell commands"), and
    SystemUI's Somnambulator does nothing. To show one on demand: `settings put system screen_off_timeout 15000`,
    wait 15 s without a key, then **put it back to 600000** (in a `finally`). On the emulator, also set
    `stay_on_while_plugged_in` to 0, or it never idles. Measure with `dumpsys gfxinfo com.gathin.tvhome`. The screen
    saver's first build was GPU-bound at p50 44 ms because of two full-screen layers; keep its layers small.
    Run this trick **once**, then leave a few minutes: waking the screen soon after it went idle twice within 5 minutes
    makes Android's undim detector hold the screen on for 10 minutes (`UndimDetectorWakeLock` in `dumpsys power`), and
    no screen saver starts until it lets go. For per-frame timing, use `dumpsys gfxinfo <pkg> framestats` (the last
    120 frames); the summary's percentiles can read about 18 ms while every frame takes 6.
17. While the user is on an input (`com.tcl.tv/.TVActivity`), D-pad presses go to the HDMI device. Check
    `mCurrentFocus` is the new home before any key test, and run timing tests only then.
18. The launcher offered only the first 100 pictures of a collection, in name order (`WallpaperRotation.images`). With
    168 named `am-`, `nt-`, `pm-`, every evening photo fell off the end, silently. It's now 200 (`MAX_IMAGES`), and
    `tools\validate_theme.py` refuses a theme over it. Raise both together if the collection grows past 200.

## Recovery

| Problem | Way back |
|---|---|
| The new Home misbehaves | Settings › System › Accessibility › "Home button" › Off. Google TV is Home again at once; no computer needed |
| Home bounces between Google TV and the new home | RedirectGuard stops redirecting after 3 failures in a row. Or turn the helper off as above |
| Remove everything | `tools\revert-all.ps1 -TvHost <tv ip>`: bloatware back on, helper and its permissions back as recorded, launcher uninstalled, then a check (rehearsed on the test TV). By hand: the helper off, each package in `tools\debloat-qm6k.txt` re-enabled in Settings › Apps › See all apps › Show system apps, and the "Home" app uninstalled |
| No Wi-Fi or ADB | Re-join Wi-Fi in Settings, turn debugging back on, and reconnect |
| Last resort | Factory reset, and only with the user's agreement. Nothing in this project needs it: everything above is undone without one |

The full plan is in [04-deployment-and-recovery.md](04-deployment-and-recovery.md).

## Notes for the assistant

- This PC runs Windows PowerShell 5, which has no `&&`: chain commands with `;` and `if ($?)`.
- Write commit messages to a file as UTF-8 without BOM, using full paths, and add the Co-authored-by trailer.
- Show drafts as a page of before/after images opened in the browser. With the browser tool, `navigatePage` to a new
  `file://` page failed (ERR_UNEXPECTED); `openBrowserPage` with `forceNew` works.
- One emulator screenshot showed the dock band empty during a reload. Take it again before worrying.


## Human notes
1. Please read this repo first: https://github.com/Gathin23/cleanyourtv
2. After that you will need to give instructions on how to enable dev mode by confirming the tv model and other specs.
3. Only after these 2 steps should the context be utilized to get the same results on the new tv.
