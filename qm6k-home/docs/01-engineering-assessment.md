# Engineering assessment: TCL 55" QM6K premium home screen

Phase 1 of the project brief, based on what was inspected; no change has been made to the TV.

## What was inspected

- **Repository.** A clone of `Gathin23/cleanyourtv` at `f592b6d`, 26 Oct 2026. I read:
  - `README.md`, `PROMPT.md`, `AGENTS.md` and `themes/README.md`;
  - every candidate theme (glass, aurora, scenes, nature-calm, sweden, ruska, retro);
  - the launcher source, especially `Config.java`, `MainActivity.java`, `GlassView.java`, `DockDecoration.java`, `WallpaperPlayer.java`, `HomeKeyService.java` and the manifest;
  - the install, theme and restore scripts (`build-and-install.ps1`, `theme.ps1`, `restore.ps1`, `tv.py`);
  - every TCL Google TV example;
  - the issues, pull requests and discussions about QM6K, QM7 and G08.
- **Upstream unit tests.** 1,707 tests ran on this PC. The only failures are Windows-environment ones (symlink privilege, no POSIX shell, Windows path wording), not tool defects.

## 1. What the current code supports, with no source change

The launcher (`com.gathin.tvhome`) is plain Java with no network permission, `minSdk 26` and `targetSdk 34`. Pushing a theme's `config.json` over ADB restyles it without rebuilding. The theme keys cover:

| Area | Supported |
|---|---|
| Wallpaper | A single image or a rotating collection. Collections can follow the time of day (`wallpaper_moods`: morning, evening, night). Also: 32-bit colour (`wallpaper_true_color`), a dim baked into the picture at decode, and captions. |
| Dock | 1–8 columns. A frosted band (`dock_glass`) or a dark band, adjustable opacity, even padding, or no band. An optional single sideways row. |
| Focus | One floating glass highlight with three styles: `glass`, `rim` or `halo`. Optional glow in the app's colour, a glide with no bounce, a reduced-motion mode, and "advanced" effects. |
| Header | A greeting with your name, the clock and date, and optional lunar or Shamsi dates. The Inputs, Wi-Fi and Settings buttons can be pills or round icons, or folded into one menu. |
| Cinematic shelf | The focused app's softened artwork, a large app name, "Last opened" and position dots. |
| Library | An App library for everything that isn't on Home, a top-bar button for it, and hidden apps. |
| Remote | Key helpers for the Settings, app and Input buttons. A **`stock_home_redirect`** mode that keeps Google TV installed and enabled. |
| Idle | A clock screensaver over the wallpaper. |

## 2. What needs a launcher source change

| Element you asked for | Theme only? | Notes |
|---|---|---|
| Wallpaper art, frosted dock, glass focus, restrained glow, smooth glide | **Yes** | Covered by existing keys. |
| Five or six apps in a clean dock, the rest in a library | **Yes** | `columns`, `dock_apps`, `app_library`, `library_button`. |
| Wallpaper that changes with the time of day | **Yes** | `wallpaper_moods` with original art. |
| **Large iPhone-style lock-screen clock** (huge thin clock, date above, centred or left) | **No** | The clock is hard-coded: 52 sp, Outfit Light, top-left, in `activity_main.xml`. No key changes its size, weight or position, and I found no upstream request for one. **A small, opt-in change** of about 3 new keys (`clock_style`, `clock_align`, `clock_size`) on a branch. |
| True backdrop blur behind the glass | **No** | Upstream rules out blur ("no blur … targets 1 GB TVs"). The glass is translucent, not blurred. A blur effect costs GPU time every frame, so we keep translucency. A zero-cost option is to pre-blur the strip of the wallpaper behind a fixed dock; it would need calibrating on your TV. |
| A different typeface | Source | Only Outfit (OFL) is bundled. Its variable weights (200–500) already give a refined thin clock. |

Because the stock launcher ignores unknown keys, a theme carrying the new clock keys still works on an unmodified build: it simply shows the standard clock.

## 3. The strongest foundation

**`glass`** is the closest in spirit: cinematic shelf, frosted dock, app-colour glow, glide without bounce, advanced effects. But its look is the cinematic "Apple TV" shelf you said is too plain. **`nature-calm` and `sweden`**, which already have real-TV screenshots from TCL G08 sets, prove the calmer wallpaper-first layout on this board: six small tiles in a frosted dock, round icon buttons, no hero name, fading rows.

The proposal combines the two. It keeps glass's motion and focus treatment and drops its hero shelf (`dock_title: false`), so the wallpaper and the clock carry the screen, as nature-calm and sweden do. That is the basis of all three concepts.

## 4. Technical limits on a TCL QM6K

What applies to your set comes from same-board reports. **None of it is verified on your unit yet**; reconnaissance confirms it.

- **No regular QM6K has been tested in the repo.** The `tcl-qm6k-google-tv` example is a US unit that reports itself as "Smart TV Pro":
  - G08 board, MediaTek `tcl9618`, Google TV 14, build `UTT2.250416.001 AU16`.
  - TCL's US and Canadian catalogues have no "QM6K Pro", so it may well be the same TV as yours. Your model, board and firmware must be read before anything is changed.
- **The screen is drawn at 1080p.** On G08 sets the UI renders at 1920×1080 and is upscaled to the 4K panel. The launcher decodes wallpapers to that size, so **1920×1080 is the useful maximum**: a 4K file costs more to decode and adds nothing. The 144 Hz panel does not mean the UI runs at 144 fps (it is normally 60 Hz); we will read the display modes from the TV.
- **RAM.** About 2.4 GB on other G08 sets (unverified for yours). That allows the 32-bit wallpaper decode (8 MB at 1080p, no banding in dark gradients).
- **Disabling Google TV (`launcherx`), as the standard install does, costs you:**
  - the remote's gear, YouTube, Netflix and Prime buttons (they reach only launcherx), unless a key helper maps them;
  - often, held-volume repeat, once a key-filtering helper is on;
  - **Settings > Accounts & profiles**, which goes blank;
  - the Google Home smart-home panel (reported on another TCL board).
- **The setup wizard (`setupwraith`) can own your saved Wi-Fi.** Disabling it deletes that network and takes the TV off Wi-Fi and ADB.
- **`com.tcl.ttvs` carries the firmware updater on some G08 builds** (`SystemUpdateActivity` and others). The community QM6K list disables it, which conflicts with your requirement, so **we keep it**. TCL's updater may also need `com.tcl.xian.StartandroidService`.
- **Play Protect blocks old apps.** The launcher already targets SDK 34, which avoids this.
- **The Cast receiver can hang.** One QM7 owner saw it hang after a debloat (fixed by restarting `mediashell`). AirPlay can fail on some routers' 5 GHz bands, which is a network issue rather than the launcher. Both must be tested on the TV, not assumed.
- **ADB access.**
  - Some G08 units open port 5555 only after Wireless-debugging pairing. The repo's Python client cannot pair, so Google's signed `adb` (v37.0.1) is downloaded and ready, local only.
  - A TCL whose Home broke after debugging was switched off needed a factory reset. **We keep a non-ADB way back** at every stage.
- **Mini LED.** A thin bright line or small bright object on black lights up local-dimming zones (blooming). The wallpapers avoid pure-black backgrounds behind white type and avoid small bright highlights.

## 5. Proposed architecture and direction

### Deployment: staged, least invasive first (each step needs your approval)

| Stage | What changes | How to undo |
|---|---|---|
| 0. Reconnaissance | Nothing (read-only, `tools/recon.py` refuses state-changing commands) | — |
| 1. Trial | Install the launcher APK and push a theme. Google TV **stays Home**; open the new Home from the Apps row to judge looks, navigation and speed. | Uninstall the app |
| 2. **Redirect mode (recommended)** | Turn on only the launcher's Home helper, with `stock_home_redirect` and `key_filter: false`. **No package is disabled:** Google TV, the setup wizard, `ttvs`, AirPlay and Cast all stay as they are. The remote's own buttons and volume repeat keep working. | Settings > Accessibility > turn the helper off, which needs no ADB; or uninstall |
| 3. Direct mode (dropped) | Would disable launcherx and the setup wizard. **Not done on this TV:** the setup wizard owns its Wi-Fi and a failed launcher would leave a blank Home, so it is the only route with real bricking risk ([04](04-deployment-and-recovery.md)) | — |

No debloating is needed for any of these. Privacy debloating (TCL tracking and ads) is a separate, later choice, per package, with your approval. It will keep `ttvs`, the updater, AirPlay, Cast, HDMI and TCL settings packages.

### Code

- **Our own folder.** `C:\TV\qm6k-home` (git) holds the art generators, theme builder, validator, mockups and docs.
- **Upstream untouched.** `C:\TV\cleanyourtv` stays unmodified on `main`.
- **Clock branch.** The lock-screen clock goes on the branch `qm6k/lockscreen-clock`: opt-in keys, off by default, documented against upstream.
- **Themes.** Each theme is generated from one look plus one device profile (`redirect` or `direct`). Each is checked against `Config.java`'s real parser and pushed with the official `theme.ps1`.

### Visual direction

An iPhone lock screen on a television:
- a large, thin Outfit clock with a tracked date line;
- original art that follows the time of day, kept dark where text and the dock sit;
- a frosted glass dock of six apps with a glass focus that glides without bouncing;
- round icon buttons and everything else in the App library.

See [02-design-concepts.md](02-design-concepts.md).

### Performance plan

- **Baseline the stock Home first:** memory, frame stats and screenshots during reconnaissance. Then compare with `tools/bench.py`, which measures cold start, Home return, key latency, jank, idle CPU and memory.
- **The look is cheap by design:**
  - one decoded wallpaper (no blur pass), plus a small time-of-day decode only when the picture changes;
  - the glass slab cached on the GPU;
  - no video, network or background service.
- **Fallbacks in order, if a measurement shows jank:**
  1. `advanced_effects: false`;
  2. `fade_rows: false`;
  3. `reduced_motion: true`;
  4. `wallpaper_true_color: false`.
