# Deployment log

## 26 Oct 2026 — Stage 1 (trial), approved

The new home was installed as an **ordinary app**: Google TV is still Home, no package was disabled, no permission
was granted, and no system setting was changed. To undo it, uninstall the app; that also removes the theme.

| Step | Result |
|---|---|
| Install `com.gathin.tvhome` 3.0 (branch `qm6k/lockscreen-clock`, 536,877 B) with `pm install -r` | Success; no Play Protect prompt (targetSdk 34) |
| Ahead-of-time compile (`cmd package compile -m speed`) | Done |
| First theme push | **Blocked by TCL**, so the script stopped before changing anything else. The TV log shows `[TclAppBoot]: forbid start Provider … callee doesn't have OP_AUTO_START permission`: TCL refuses to start a new app's process in the background. |
| Fix (in `tools/stage1.ps1`) | Open the launcher in the foreground first, which TCL allows, so its theme receiver is already running. No `AUTO_START` grant is needed for this stage. Stage 2 will need that grant for the Home helper to survive reboots. |
| Theme `qm6k-luxury-photo` | 13 of 13 wallpapers on the TV (the fresh-install wallpaper fix worked) |
| Home owner before and after | `com.google.android.apps.tv.launcherx/.home.HomeActivity`, unchanged |
| Layout tweak | `single_row: true`, so the next row of apps no longer peeks in under the dock. Pushed with the config-only `tools/push_config.ps1`. |

### Performance on the TV (same 36-key D-pad sequence on each, measured with `dumpsys gfxinfo`)

| | New home (luxury-photo) | Google TV (launcherx) |
|---|---|---|
| Frames rendered | 751 | 794 |
| Janky frames | **2 (0.27%)** | 45 (5.67%) |
| Frame time p50 / p90 / p95 / p99 | **8 / 13 / 15 / 19 ms** | 14 / 24 / 31 / 42 ms |
| Missed vsync / slow UI thread / slow draw | **1 / 1 / 1** | 4 / 22 / 26 |
| Memory (PSS) | **48.0 MB** | 129.8 MB |

This was with every effect on: the large clock, a 32-bit 1080p wallpaper, the glass dock and focus, and advanced
effects. No fallback is needed.

## 26 Oct 2026 — the 4K-sourced photo collection

| Step | Result |
|---|---|
| Sourcing | 878 Wikimedia Commons Featured Pictures that can fill a 3840×2160 crop, licence-checked; 24 chosen by eye (see [07-photo-collection.md](07-photo-collection.md)) |
| Grading | 3840×2160 masters, then 1920×1080 for the TV (the TV's UI layer is 1080p). White clock contrast is at least 3.2:1 on every picture. |
| Push | `theme.ps1`: 24 of 24 wallpapers on the TV in 129 s; morning, evening and night groups of 8 |
| Launcher memory with the collection | 41.9 MB PSS |
| Netflix from the dock | Opened (`com.netflix.ninja/.MainActivity` in front) |
| Inputs menu | Lists HDMI 1–4 and Live TV, with the connected PS5 on HDMI 1 marked *Connected*. Closed again with Back. |
| Home owner | Still Google TV: Stage 1 only, as approved |

## 26 Oct 2026 — smaller top buttons and a Home-loop circuit breaker (launcher build, branch `qm6k/lockscreen-clock`)

| Change | Detail | Verified |
|---|---|---|
| `top_button_size` (new theme key, 28–48 dp, default 42) | The four round top buttons are now 34 dp (68 px) instead of 42 dp, with icons, gaps and any labels scaled to match | On the TV (screenshot) |
| `RedirectGuard` (new) | If the new home fails to open 3 times in a row (it never reaches the screen, or dies on it), each within 60 s of the last, automatic redirects stop for the rest of that boot and Google TV stays Home. The record is saved to storage before each redirect, so a crash cannot erase it. If the guard itself fails, it does not redirect. Opening the new home normally clears it. | 7 unit tests. On the emulator: 5 rapid normal redirects never tripped it, induced crashes left the TV on its stock home, and the redirect came back after one normal opening. |
| `openHome()` | A failed activity start is caught instead of crashing the helper | Code review |
| Build gates | 278 unit tests pass, lint 0 errors, APK 537,961 B (limit 589,824) | Gradle |

The emulator crash test also showed that Android itself prevents a fast loop: after a crash, the helper's process restarts only after a growing delay (Android's own back-off). The redirect also fires only when Google TV's home screen appears, so a crash leaves the TV on Google TV, usable, rather than looping.

## 26 Oct 2026 — Stage 2 (redirect mode), approved

Before-state recorded in `backup/stage2-before-10_0_0_18-20261026-124736.txt`: no accessibility services enabled,
`accessibility_enabled=0`, `AUTO_START: ignore`, Home `com.google.android.apps.tv.launcherx/.home.HomeActivity`.

| Check | Result |
|---|---|
| Helper | `com.gathin.tvhome/.HomeKeyService` bound; listens only for window changes; **no keyboard interceptor**, so no remote key is filtered (this keeps volume hold-to-ramp working on TCL) |
| Auto-start | `AUTO_START: allow`, saved with `appops write-settings` |
| Home from TV Settings | Google TV for 229 ms, then the new home |
| Home from Netflix | Google TV for 434 ms, then the new home |
| Home from YouTube | Google TV for 187 ms, then the new home |
| Android's Home | Still Google TV (by design: it keeps Accounts & profiles, the remote's app buttons and Google's panels working) |
| Disabled packages on the TV | **0** |
| AirPlay / Chromecast | Port 7000 listening; 8008, 8009 and 8443 listening, with live Cast sessions |
| Firmware updates | TCL `ttvs` updater activity and Google's System update screen both resolve |
| Memory | New home 64 MB; Google TV 150 MB, which stays loaded in redirect mode |
| Crashes | None (`logcat -b crash`) |

**Undo:** Settings → System → Accessibility → "Home button" → Off (no computer needed), or
`tools\stage2-undo.ps1 -TvHost 10.0.0.18`. Uninstalling the "Home" app removes everything.

### Still to test with the real remote and your devices (an injected key is not proof)

1. **Home** from several apps lands on the new home. A short glimpse of Google TV first is expected.
2. **Hold Volume up** for 2 seconds: the volume must keep rising, not step once.
3. The remote's **Settings (gear)**, **YouTube**, **Netflix**, **Prime Video** and **Input** buttons do what they did before.
4. The **microphone** button opens Google Assistant.
5. **AirPlay** from an iPhone (Control Centre → Screen Mirroring → the TV) and **Cast** from a phone app.
6. Play something in Netflix, Prime Video, Disney+ and Crave.
7. **Standby**: power off with the remote, power on. You land on the new home, or briefly on Google TV and then the new home.
8. **Restart** when convenient (Settings → System → Restart). Once the TV is up, press Home. If Home stays on Google TV after a
   restart, the TV did not start the helper at boot; it is harmless, and the redirect resumes after the next Home press or after toggling the service.

### Screens from the TV

The screenshots stay in `shots/` locally; they show the TV's real apps.

## 26 Oct 2026 — research-driven polish and frosted glass

Details, sources and the declined items: [08-ui-research.md](08-ui-research.md).

| Step | Result |
|---|---|
| Launcher build `ecc47e7b` (`quiet_top_buttons`, `focus_stiffness`, `home_dock_only`, raised clock colon, date 16 sp, dithered glass) | 280 unit tests pass, lint 0 errors, APK 538,985 B |
| Emulator rehearsal, with the Home helper on | `update_launcher.ps1` ran twice; the helper was written back and stayed bound both times. Library, OK-opens and the Home redirect worked; a dock with no installed app and an empty dock both fell back to every app; 0 crashes |
| TV update (`tools\update_launcher.ps1 -TvHost 10.0.0.18 -Theme themes\qm6k-luxury-photo`) | 26 s. Helper written back, `AUTO_START` still allow, health check all PASS |
| Home on the TV | The six dock apps only; the library lists 28 apps; OK on CBC Gem opened it, and Home came back to the new home |
| Smoothness (36-key D-pad run, twice) | 0.49% and 0.16% janky frames, p50 10/8 ms, p90 13 ms; 37–40 MB, down from 48 MB |
| Frosted glass behind the dock, baked into the 24 wallpapers (`art/frost.py`) | Pushed with `tools\push_config.ps1 … -Wallpapers`: 24 of 24, checksums matched, 110 s. Aligned to the pixel with the band's edge on the TV. Health check all PASS. *Replaced the same afternoon: see below.* |
| Crashes | 0 (`logcat -b crash`) |

## 26 Oct 2026 — after your restart: every app back, reordering, live frost

Your feedback: the other apps were gone from the right of the bar, and the six apps could not be reordered. Both came
from the polish above: `home_dock_only` hid every other app, and holding OK still opened App info. Details:
[08-ui-research.md](08-ui-research.md).

| Change | Result |
|---|---|
| `home_dock_only` taken out of the themes | Every app is back to the right of the dock, as before (BrowseHere, CBC Gem and the rest) |
| `tile_menu: true` | Hold OK on an app: **Replace with another app**, **Move**, **Remove from Home**, **App info**. Move: slide with left/right, OK to drop it, Back to finish (saves the order) |
| Frosted glass made live (launcher key `dock_frost`; `art/frost.py` and the baked set removed) | The launcher blurs the picture behind the band itself, so the frost follows the band when the row scrolls, for every picture. Checkerboard test on the emulator: 0 px off horizontally, at most 2 px vertically, also after scrolling |
| The big clock steps aside while the App library is open | The library panel no longer cuts through the clock |
| Date in your locale's order | "Monday, October 26" (US English, as the TV is set) |
| Launcher build | 285 unit tests pass (5 new for the blur), lint 0 errors, APK 540,789 B. Rehearsed on the emulator with the Home helper on, then installed on the TV in 16 s; helper written back; theme pushed (24 of 24) |
| Smoothness, scrolling the whole row (36-key run, twice) | 1.14% and 0.86% janky frames (legacy count 0), p50 12 ms, p99 19 ms, 42–44 MB. Google TV: 5.67%, p99 42 ms |
| Health check | All PASS; 0 crashes; `AUTO_START` still allow |

## 26 Oct 2026 — 24 more photos, and sunrise-based switching

| Change | Result |
|---|---|
| 24 more photos (8 per time of day), picked by eye from the existing 4K candidates and graded with the same pipeline | 48 in all, 16 per group, 22 MB. The first 24 files came out byte-identical. One pick (a coral tree) was swapped for a misty river after a preview with the clock on it |
| Contrast check of all 48, as the launcher draws its text | Clock ≥ 3.0:1 on every picture. Date: 8 pictures under 4.5:1 at 85% white, so `header_white` is now on: worst 4.75:1 |
| Morning, evening and night follow the real sun in Toronto (launcher `config.xml` latitude/longitude 43.65, −79.38) | New unit test: Toronto's winter and summer sunrise and sunset in EST and EDT. 286 tests pass, lint 0 errors, APK 540,817 B |
| TV update and push | Launcher 11 s, helper written back; 48 of 48 photos in 168 s; the TV's theme lists all 48; your own dock order was kept |
| Health check | All PASS; `AUTO_START` still allow |

## 26 Oct 2026 — Liquid Glass (Apple's Lock Screen on the TV)

Details, preview and measurements: [09-liquid-glass.md](09-liquid-glass.md).

| Change | Result |
|---|---|
| Preview before deploying | Six scenes on the emulator with your six dock apps and live weather: `concepts/ios26/preview/CONTACT-SHEET.jpg` |
| Launcher update (tall clock, adaptive colours, Liquid Glass, iOS icons, widgets) | Installed in 12 s, helper written back. `READ_TV_LISTINGS` granted with `pm grant`, so the TV shows no permission prompt; `INTERNET` is used only by the weather card |
| Theme `qm6k-liquid-glass` | Pushed config only: same 48 photos as Luxury Photo, which stays as it was to go back to |
| Smoothness (10 presses along the dock, three runs) | First build 5.3% janky frames, p50 21 ms; after caching the glass layers and putting the clock in a layer: **0–0.5%, p50 9 ms** (Luxury Photo: 2.0–2.5%, 15 ms) |
| Continue Watching | Hidden on the TV for now: the launcher (which has the permission, for the active user 0) found no recent row to resume. A row appears once an app that publishes to Android TV's Continue watching list adds one after you watch something; apps that report only to Google's own service are not readable by any launcher. Checked end to end on the emulator with a sample row |
| Health check | All PASS: 0 packages disabled, 21 of 21 protected packages, AirPlay/Cast listening, firmware update screens resolve, 0 crashes |

## 26 Oct 2026 — back to Luxury Photo

You found the Liquid Glass layout worse than before: the glass band held only the six dock apps, and the other
apps' small icons sat beside it on the same screen. It was rolled back the same evening.

| Change | Result |
|---|---|
| Theme `qm6k-luxury-photo` pushed (config only; identical to the version you had) | The previous look is back: thin clock, the date above it, banner tiles in the glass dock, your own dock order (TV screenshot checked) |
| Launcher | The updated launcher stays installed with every new key off, so it draws Luxury Photo as before and makes no network requests. The previous build (`45542f8e`) can go back on if wanted |
| Health check | All PASS: 0 packages disabled, Home helper bound, AirPlay/Cast listening, firmware update screens resolve, 0 crashes |

## 26 Oct 2026 — Apple-style line icons on the top buttons

| Change | Result |
|---|---|
| Draft first | Before/after of the four buttons shown in the browser and approved ("looks good, keep the size"). The new Wi-Fi fan was then drawn as wide as the old one, so every icon keeps its current size; the line weight is the one you approved |
| Launcher key `line_icons` (off by default), on in Luxury Photo | Inputs, Wi-Fi, App library and Settings as thin, rounded line icons (original drawings, `art/line_icons.py`), on the same 34dp round buttons; a focused button still turns white with a dark icon. Rendered on the emulator first, then on the TV |
| Launcher build | Tests pass, lint 0 errors, APK 570,609 B; installed, helper written back; theme pushed (config only) |
| Health check | All PASS: 0 packages disabled, Home helper bound, AirPlay/Cast listening, firmware update screens resolve, 0 crashes |

To go back to the filled icons: set `'line_icons': False` in `tools/build_themes.py`, rebuild the themes and push
`themes\qm6k-luxury-photo` with `tools\push_config.ps1`.

## 26 Oct 2026 — the iPhone Lock Screen clock

| Change | Result |
|---|---|
| Draft first | Before/after of the clock on three photos shown in the browser (`clock-draft/draft.html` in the session folder) and approved ("okay lets do it, make sure it looks good") |
| Launcher key `clock_gradient` (off by default), on in Luxury Photo with `clock_font: tall` and `clock_size: 200` | Tall, stretched figures, as iOS's Lock Screen clock, filled with the photo behind them: its frosted copy in pastel, pixel by pixel (same hue, a little more colourful, lifted only as far as 3:1 over the photo there needs, never plain white). The date above it in the iPhone's style, in the colour behind the figures' top. Dock, apps, top icons and photos unchanged |
| Checked on 22 more photos (all 16 night ones and the 6 brightest or most colourful day ones) | Most were right as they were. On the brightest (a sunset, snowy peaks, ice, the ISS view) the figures turned almost white, so over a bright photo the top of the screen is now darkened a little first, as iOS darkens a bright Lock Screen wallpaper behind its clock (at most 45%, none over a dark photo), and the figures keep their colour |
| "Is the time too fat?" | Yes: the semibold figures read chunky on the 55-inch screen. Shown at three weights over the TV's own photo; you chose **medium** (Roboto Flex weight 440 instead of 560, `art/clock_font.py`), slimmer and closer to the iPhone's |
| Launcher build | Tests pass, lint 0 errors, APK 573,261 B; installed, helper written back. Theme pushed (config only) |
| On the TV | El Capitan on screen: the slim figures run from the rock's pink into the sky's lavender, the date in soft pink |
| Health check | All PASS: 0 packages disabled, Home helper bound, AirPlay/Cast listening, firmware update screens resolve, 0 crashes |

To go back to the thin white clock: remove `clock_font` and `clock_gradient` and set `clock_size` back to 120 in
`tools/build_themes.py`, rebuild the themes and push `themes\qm6k-luxury-photo`.

## 26 Oct 2026 — the iPhone's depth effect

| Change | Result |
|---|---|
| Draft first | The effect on the test TV with five of your photos, shown in the browser and approved ("yes yes i like this depth") |
| Masks: `art/depth_masks.py` | Finds the sky in each photo with a segmentation model (SegFormer B2, ADE20K, run on the PC with onnxruntime) and refines its edge to the photo's own (guided filter). As on the iPhone, a photo gets the effect only when its scenery covers a little of the clock, not too much: 5 of the 48 (Canadian Rockies, Desna river, Estonia northern lights, Grand Canyon, Kreuzberg chapel). The other 43 keep the clock as it was |
| Launcher key `clock_depth` (off by default), on in Luxury Photo | A photo with `<name>.depth.png` beside it draws its scenery again in front of the clock's figures: the photo's own pixels around the clock, cut out by the mask, darkened exactly as the screen darkens the photo there. Built on a worker thread when the photo changes; one small bitmap on screen, nothing per frame |
| Launcher build | Tests pass, lint 0 errors, APK 575,857 B; installed, helper written back |
| Theme push (photos and masks) | 48 photos and 5 masks in 255 s; the 5 masks read back from the TV at their exact sizes |
| On the TV | The Estonia northern-lights photo was on screen: the bare branches cross in front of the 8 and the 5 |
| Smoothness (10 presses along the dock, three runs) | 1.0–3.0% janky frames, p50 10–15 ms: as before the clock work |
| Health check | All PASS: 0 packages disabled, Home helper bound, AirPlay/Cast listening, firmware update screens resolve, 0 crashes |

To turn the effect off: set `'clock_depth': False` in `tools/build_themes.py`, rebuild the themes and push
`themes\qm6k-luxury-photo` (config only, about 10 s).

## 26 Oct 2026 — waking from standby straight to the new home

You saw Google TV's own home for a few seconds after turning the TV on. The TV's own logs (21:33) showed why:

| Time | What happened |
|---|---|
| 32.7 | Power button: the TV wakes, and Google TV's wake dispatcher (`DispatchActivity`) comes up |
| 34.3 | The dispatcher opens Google TV's home; it is on screen from 34.9 |
| 38.6 | You press Down. Only now does Google TV's home send the window event the helper redirects on |
| 39.9 | The new home is on screen |

So after a wake, the helper waited for an event that Google TV sends only after a key press. This happens after a long standby, such as the screensaver followed by the automatic switch-off 10 minutes later. After a short one, the dispatcher returns straight to the new home.

| Change | Result |
|---|---|
| Launcher: `WakeWatch` in the Home helper | For 8 s after the screen comes on, every 0.1 s, the helper reads Android's usage events, which record each screen that comes to the front as it does. Google TV's home in front means Home opens the new screen at once. Its dispatcher, an app, Cast or an HDMI input are left alone. The usual safeguard (RedirectGuard) still applies. (Android 14 no longer shows an app the home task, so the task list could not be used; tried on the test TV first) |
| Usage access for the launcher (app-op `GET_USAGE_STATS`) | Allowed and saved with `appops write-settings`; now part of `tools\stage2.ps1`, recorded first and undone by `tools\stage2-undo.ps1`. Shown, and revocable, under Settings › Apps › Special app access › Usage access. Without it the helper behaves as before |
| Launcher build | 6 new tests pass, lint 0 errors, APK 576,849 B; rehearsed on the test TV (three wake cases), then installed without leaving the screen you were on (`update_launcher.ps1 -KeepFront`) |
| On the TV: Google TV's home brought up right after a wake, as its dispatcher did at 21:33 | The helper saw it **0.16 s** later and called the new home back before Google TV's home had even finished drawing (before: until a key was pressed) |
| On the TV: screensaver, standby, wake | The new home was on screen 1.6 s after the power button, about 1.2 s of it the panel itself turning on |
| Health check | All PASS, with a new line: "Wake redirect (usage access)" |

After a long standby, if the TV had to free memory, the new home can take up to about a second to redraw. You may
then still glimpse Google TV for a moment.

To turn it off: Settings › Apps › Special app access › Usage access › Home › Off. The helper then waits for a key
press again, as before.

## 26 Oct 2026 — is the TV fast? (read-only check, 7 h after a restart)

| What | Measured | Meaning |
|---|---|---|
| The new home in real use (since 20:47) | 1.9% janky frames, p50 14 ms, p90 19 ms | Google TV's own home at the baseline: **13.5%**, p50 **29 ms**. Home is about twice as fast per frame |
| Memory of the new home | 31–32 MB (+21 MB swapped) | Google TV's home at the baseline: 101 MB. Redirect mode keeps Google TV's home loaded too (79 + 23 MB), as planned |
| The TV as a whole | 2.4 GB RAM, about 750–815 MB of 917 MB swap in use | Opening a big app makes Android close the background ones (9 at once at 21:15). This is the hardware's limit, and the same before this project (baseline: 695 MB swap in use) |
| Biggest steady CPU user | Google Assistant's "Hey Google" listening on the TV's **built-in microphones**: about 27% of a core, all the time (108 min of CPU in 7 h 21 min). Confirmed: it records from `BUILTIN_MIC` with source `HOTWORD` | The one real saving available. Turning the TV's built-in microphone off stops it. The remote's voice button is separate and keeps working |
| TCL's own extras | Barely visible: the updater (18 MB), Live TV (25 MB) and TV inputs (13 MB) are all needed | The memory goes to the streaming apps Android keeps for quick switching (YouTube 180 MB, Prime 93 MB, Apple TV 82 MB) and to Google's own services |

Conclusion: there is no bloatware worth disabling. Nothing TCL-made is using real memory or CPU. Disabling packages
on this firmware has cost Wi-Fi before, and redirect mode exists so that nothing has to be disabled.

## 27 Oct 2026 — Google TV for 2–3 s at power-on: the real cause, fixed; bloatware off

This morning (09:44) Google TV's home stayed on screen for 2–3 s after power-on. The TV's own event log had the
timings to the millisecond:

| Time | What happened |
|---|---|
| 35.435 | Screen on; Google TV's wake dispatcher |
| 36.598 | Google TV's home comes up |
| 36.963 | The wake redirect sends it back (0.37 s: working) |
| 37.475 → **39.333** | **Our own home took 1.85 s to resume** (`wm_on_resume_called … 1847`), Google TV on screen all along |

Every slow resume since yesterday came right after a wake from standby that followed Google's screensaver (921,
1251, 1628, 1847 ms). Normal returns took 1–11 ms. Two causes, both measured on the TV:

1. **Upstream's memory-trim policy.** While Home is hidden, Android's "memory running low" signal (constant on this
   2.4 GB TV, worst while the screensaver runs) made Home let go of its tiles and photo and rebuild them on its
   return. Test: Settings, a trim signal, Home: **532 ms** to resume; without the signal: 1 ms.
2. **Swap.** At this morning's wake 28.5 MB of Home's 33 MB sat in swap and had to be read back while it drew.

| Change | Result |
|---|---|
| Launcher key `keep_home_loaded` (off by default), on in Luxury Photo | Home keeps its tiles and photo when Android asks for memory while it is hidden: our process stays running anyway (it hosts the Home helper), so the release freed little. The same trim test: **2 ms** (was 532 ms) |
| Pre-warm at screen-on | The helper reads Home's memory back from swap while Google's dispatcher still runs (about a second) |
| On the TV: screensaver, standby 12 s, wake | Our home was back **0.3 s after the screen came on**, resumed in 1 ms. Google TV's home never appeared. The same test before: 1251 ms |
| On the TV: power off and on | Resume 11 ms, home back 0.38 s after the screen came on |
| Tried and dropped: answering the Home button's system broadcast | Android hands it to the helper **500 ms late** (later than the existing redirect), and a late copy could have pulled Home back over an app just opened |
| Bloatware: `tools\debloat.ps1` (list: `tools\debloat-qm6k.txt`) | 15 packages disabled, recorded first: TCL account (`usercenter`, started 14 times in 12 h), calendar sync, TCL home-screen content, a silent app installer (`smartlink.core`), log upload, TCL promos and interactive ads, Google's silent partner installs, feedback, store demo, hotel mode, one-time setup, printing. Taken from the community lists for this TV, minus anything protected. **Kept on purpose:** `com.tcl.ttvs` (the firmware updater here; the community's QM6K list calls it analytics), `useragreement` (the updater may check it), `partnercustomizer` (the remote's T key), `gamebar` (PS5), and everything Wi-Fi, AirPlay, Cast, Google and inputs need |
| Restart test after the debloat | ADB back in 29 s, Wi-Fi connected (ping 0% loss), the new home in front after boot, health check all PASS |
| Health check | Its first line is now "Only bloatware disabled": PASS with exactly this list, FAIL for anything else |

What is left: pressing Home still shows Google TV's home for about 0.3 s. The time goes into Google TV drawing its
home and then pausing it before ours may resume. Only making the new home Android's real Home would remove that,
and on this TV that breaks the remote's app buttons or held volume.

Undo: `tools\debloat-undo.ps1 -TvHost 10.0.0.18` turns the 15 packages back on (or one at a time with the remote:
Settings › Apps › See all apps › Show system apps › the app › Enable). `keep_home_loaded: false` restores upstream's
memory behaviour.

## 27 Oct 2026 — Apple TV's focus on the dock

Two drafts were shown in the browser: an Apple TV-style screensaver, and Apple TV's focus on your real dock with a
Today / Apple TV style switch. You chose the focus ("i like the new one"). The screensaver stays a draft.

| Change | Result |
|---|---|
| Launcher key `tvos_focus` (off by default), on in Luxury Photo | The focused tile lifts on a spring (×1.12, 350 ms) with a deep shadow, a glare sweeps across it once (700 ms), a faint sheen rests at its top left, and it tilts gently (±2.5°) for 12 s, then rests. The other tiles sit 8% dimmer. The white glass highlight is off. Everything moves through view properties, and nothing is drawn while the dock sits still |
| A rendering detail found on the test TV | Under the tilt, Android clips a rounded tile flat on the screen, which cut a small step into its edge. Now the tile's content rounds itself inside a 1 px clear rim, and while it tilts it is drawn flat into a layer that turns as a whole: clean edges (zoomed screenshots) |
| Launcher build | 4 new tests pass, lint 0 errors, APK 579,653 B; rehearsed on the test TV, then installed |
| Health check | All PASS, 0 crashes |

Not measured yet: smoothness along the dock. The TV was in use on an input when I tried, and I sent no more presses.

To turn it off: set `'tvos_focus': False` in `tools/build_themes.py`, rebuild the themes and push
`themes\qm6k-luxury-photo` (config only).

Measured later the same day, with Home on screen (10 presses along the dock): **0.40% janky frames** (2 of 506),
p50 17 ms, p90 19 ms, p99 19 ms. Every frame was on the TV's 60 Hz beat while the tile lifted, swept and tilted.

## 27 Oct 2026 — the Apple TV-style photo screen saver

You approved the draft ("yes do it"). It replaces Google's Ambient mode as the TV's screen saver.

| Change | Result |
|---|---|
| Launcher: `AerialDream` and `AerialScene` (a screen saver; not a theme key) | Your 48 photos, by time of day and shuffled: each drifts slowly closer or further for 20 s (×1.08, around a point near the middle) and cross-fades into the next over 2.5 s. Over them, the same iPhone clock as Home, in each photo's own colours, the date above it, and the place at the bottom left ("Sunrise colours over Langtang, Nepal"). It opens on the photo Home is showing, with the clock exactly where Home has it: Home hands over its own clock and date, so the saver copies them to the pixel, and Home seems to come alive. Without photos it falls back to the clock screen saver |
| Speed, measured on the TV over 40 s | First build: 2.37% janky, p50 44 ms: each clock face was a full-screen layer, and the gradients a full-screen layer drawn every frame. Now the gradients are painted into each photo once when it is prepared, and the clock and date each have a layer only as big as their text. Result: **0% janky, p50 6 ms, p99 9 ms** |
| `tools\screensaver.ps1` | Records the screen saver first (it was `com.google.android.apps.tv.dreamx/.service.Backdrop`), then sets Aerial photos. `-Undo` puts Google's back; `revert-all.ps1` does too. The health check shows which is set |
| Memory | Google's Ambient mode no longer runs for 10 minutes before each standby. It was what squeezed Home out of memory before the slow wakes |
| Launcher build | 3 new tests pass, lint 0 errors, APK 584,465 B (limit 589,824). Rehearsed on the test TV, then installed. Health all PASS |

A testing note: neither the TV nor the emulator lets the shell start a screen saver ("Must be root to call Dream shell
commands"). To show it on demand, set `screen_off_timeout` to 15000 for a minute, then put it back to 600000. On the
emulator, also set `stay_on_while_plugged_in` to 0.

To go back to Google's screen saver: `tools\screensaver.ps1 -TvHost 10.0.0.18 -Undo`, or pick it in the TV's Settings ›
System › Ambient mode.

## 27 Oct 2026 — the screen saver's clock settles ("Refined")

You asked for a smaller clock on the screen saver and approved the "Refined" draft
(`concepts\apple-drafts\screensaver-sizes.html`, compared in `clock-sizes.jpg`).

| Change | Result |
|---|---|
| The settle (launcher `AerialScene`) | The saver opens with Home's own clock, exactly where Home has it. After 1.8 s the clock eases over 1.4 s to 0.47 of its size, the date to 0.8, both near the top, about where Apple's lock screens sit over their photos. Home's copy shrinks onto a twin drawn sharp at the small size, which fades in over it, so the small clock is crisp, not a scaled picture. Every later photo's clock is drawn at that size |
| A seamless hand-over | Text on Home and in the saver now uses unrounded letter positions, so the shrunk date lands exactly on the small one (before, it looked doubled for half a second). The small clock first wears the shrunk clock's colours, so nothing changes at the swap; the next photo brings its own |
| A seamless opening (it wasn't quite) | Measured against Home on the emulator, the saver's opening was up to 45% brighter at the top. Home darkens a bright photo's top for the clock (`LegibilityShade`, up to 0.45), the saver used its own lighter gradient. The opening photo now gets Home's exact shade, and its clock colours are worked out over it. The date also sat 2 px low (`setFirstBaselineToTopHeight` ignores a height below the font's top) and the clock 1 px right; both now land on Home's to the pixel. Later photos keep the saver's lighter gradient |
| Speed, measured on the TV | Opening, settle and swap: 60 fps, every frame about 6 ms (GPU about 5 ms), slowest 15.6 ms, 0 janky. Afterwards: 0% janky, p50 5 ms, p99 8 ms (before: p50 6 ms, p99 9 ms) |
| Launcher build | `c781bf79`. 3 new tests pass, lint 0 errors, APK 586,077 B (limit 589,824). Rehearsed on the emulator frame by frame, then installed on the TV with `-KeepFront` |

Two testing notes, both in trap 16 of the new-TV guide: run the 15 s timeout trick once, then leave a few minutes
(Android's undim detector otherwise holds the screen on for 10 minutes), and judge frame times with `framestats`, not
the summary's percentiles.

## 27 Oct 2026 — 168 photos ("tons of photos so they don't feel repetitive")

| Change | Result |
|---|---|
| 120 new photos | Picked by eye from the 878 licence-checked Wikimedia Featured Picture candidates (calm landscapes, room at the top for the clock, no people, text or near-duplicates), graded like the first 48 (`art/photos4k_grade.py` PICKS). Now 69 morning, 65 evening, 34 night: night is the scarcest kind of photo, and 34 still fill 11 minutes of the screen saver without a repeat. 84 MB in all, 1920×1080, each under 1.2 MB. Sheets: `new-photos-<mood>.jpg` in the session files |
| A silent limit found | The launcher offered only the first 100 pictures in name order (`WallpaperRotation.images`): with 168, every `pm-` (evening) photo would have been dropped. `tools/validate_theme.py` caught it. Now 200 (`MAX_IMAGES`, launcher `1c667029`, with a test of this collection), and the validator checks 200 |
| Sent without interrupting | You were watching YouTube, then Prime Video. `tools/add_photos.py` sent only the 120 new photos (65 MB in 20 s over one adb connection, then written through the launcher's ThemeProvider), the captions and the config: 175 of 175 files on the TV match. Then `update_launcher.ps1 -KeepFront`: Prime Video stayed on screen; the new list loads the next time Home opens or the screen saver starts |
| Speed | Unchanged: Home and the screen saver decode only the photo on screen and the next one; the list itself is 168 file names. Health: OVERALL PASS, 0 crashes |