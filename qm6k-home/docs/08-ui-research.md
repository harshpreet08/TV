# 08 — UI research, and what was applied

You asked for a deep search on how to make the UI great. A research pass read platform guidelines (Apple's Human
Interface Guidelines, Android TV and Compose for TV, Material 3, WCAG, NN/g, Microsoft Fluent) and the launcher's
own source, and produced 27 recommendations. This page lists each one with what was done, how it was checked on the
emulator and then on the TV, and why some were declined.

Every change follows the same rules as the rest of the project:
- **No system change.** These are app-level settings and wallpapers only; no package is disabled and nothing new is granted.
- **Off by default in the launcher.** The new keys are opt-in. A theme turns them on, and removing them from the theme reverts the change.
- **Rehearsed first.** Each change ran on the Android TV 14 emulator before the TV, including the update path with the Home helper on.

## Summary

| # | Recommendation | Status | How |
|---|---|---|---|
| 1 | Smaller top buttons: 32–36 dp circles, glyph about half the button, ≥ 12 dp gaps (tvOS 66 pt controls, Compose for TV icon buttons 28/40/56 dp) | **Done** | `top_button_size: 34` (68 px instead of 84 px), icons and gaps scaled |
| 2 | Top buttons quiet at rest: glyph about 80% white, white pill only on focus | **Done** | New key `quiet_top_buttons` |
| 3 | Fewer buttons (`top_menu`: one gear) | Declined | It would put HDMI/Inputs one press deeper; you use the PS5 on HDMI 1 |
| 5 | Clock 112–120 sp | **Done** (earlier) | `clock_size: 120` |
| 6 | Fixed-width clock digits (`tnum`) and a raised colon (about 0.14 em) | **Colon done; tnum declined** | See [Clock](#clock) |
| 7 | Clock ExtraLight, 90–94% white | Kept | Already 94% white (`0xF0FFFFFF`) |
| 8 | Clock letter-spacing −0.02 em | **Done** | Was −0.025 em |
| 9 | Date 15–16 sp, Medium, 0.12–0.16 em tracking | **Done** | 16 sp, 0.14 em (was 14 sp, 0.22 em) |
| 10 | Date at 4.5:1 contrast | **Done** (earlier) | The grader adds a soft shade behind the date where a photo needs it; every picture is now ≥ 4.7:1 ([07-photo-collection.md](07-photo-collection.md)) |
| 11 | No greeting, as on a lock screen | **Done** (earlier) | `show_greeting: false` |
| 12–13 | Frosted dock: a baked blur (σ 24–32 px) plus 1–2% grain, or more opacity without one | **Done, live** | New key `dock_frost`: the launcher blurs the picture behind the band itself, so it follows the row. See [Frosted glass](#frosted-glass) |
| 14 | Concentric dock corners | **Done** (earlier) | `dock_even_padding: true` |
| 15 | One calm row; label only on focus | **Done** | `single_row`, `dock_title: false` |
| 16 | Focus scale 1.1, no overshoot, glass style | Kept | Already so (`focus_overshoot: false`, `glass_style: glass`) |
| 17 | Restrained colour glows | Kept | `app_glow` and `ambient_glow` off |
| 18 | Focus-in 200–250 ms, fades 150–250 ms | Kept | Current timings already fit |
| 19 | Focus glide stiffness 600–700, critically damped | **Done** | New key `focus_stiffness: 700` (was 440) |
| 20 | Follow the system "remove animations" setting | Deferred | Your TV's animation scale is 0.5, not 0, so it would change nothing here |
| 21 | Keep the grader's scrims; no extra wallpaper dim | Kept | No double darkening |
| 22 | Lift the darkest wallpaper tones to 10–16 of 255 against Mini LED blooming | Deferred | Risks a washed-out look; needs a photo of the screen from 3 m to justify it |
| 23 | Dither runtime gradients | **Done** | `Paint.DITHER_FLAG` on the glass fill and sheen and on the dock band |
| 24 | Focus rim at least about 2 dp | Kept | The glass style's fill and sheen enlarge the focus area |
| 25 | Six dock tiles, ≥ 12 dp gaps | Kept | 229 px tiles with 47 px gaps (measured) |
| 26 | Clock tinted 10–15% from the wallpaper | Declined | Optional; risks muddy clocks on warm photos |
| 27 | Idle dim | Declined | Optional; more motion and code for little gain |

Recommendation 4 (side margins of at least 48 dp, 27 dp at the bottom) was already met: the dock band sits 57 dp from
each side and 26.5 dp from the bottom edge (measured).

## What changed on the TV

Launcher builds `ecc47e7b` and its follow-up on branch `qm6k/lockscreen-clock` (all new keys off by default):

| Key or change | What it does | Verified |
|---|---|---|
| `quiet_top_buttons` | The top-bar icons and labels sit at 80% white until focused. The focused button is unchanged: a white pill with a dark #111 icon. The VPN pill, `top_bar_apps` logos and festive icons keep their own colours, and `wifi_status_color` still colours the network icon by its state. | Icon peak brightness 255 → 227 (80% white over the pill); the focused pill still shows a #111 icon on white |
| `focus_stiffness` | The highlight's spring stiffness when `focus_overshoot` is off, from 100 to 1500 (0 keeps 440, or 520 with `advanced_effects`). `reduced_motion` still wins. | Unit tests; smoothness on the TV (below) |
| `dock_frost` | The dock band blurs the picture behind it, wherever the row scrolls it. See [Frosted glass](#frosted-glass). | Emulator checkerboard test; TV screenshots at rest and scrolled |
| `tile_menu` (existing key, now on) | Hold OK on an app: Replace with another app, Move, Remove from Home, App info. Move: left/right slides it, OK drops it, Back finishes and saves the order. | Emulator: YouTube moved and stayed moved. TV: the menu opens (closed again with Back, nothing changed) |
| `library_ok_opens` (existing key, now on) | OK in the library opens the app; holding OK still offers Add to Home | TV: OK on CBC Gem opened it |
| `home_dock_only` | Home holds only the `dock_apps` (plus apps added from the library); ignored when none of them is installed, so Home is never empty. **Not used by the themes:** on the TV it hid the apps you keep to the right of the dock, so it was taken out the same afternoon. The key stays in the launcher, off. | Emulator: dock-only, missing dock apps and an empty dock all render with no crash |
| Clock colon | Raised to the middle of the digits by a baseline shift. The shift is measured from the font at the clock's size and carried as a span in the clock's own `h:mm` and `HH:mm` formats, so every minute keeps it. | Emulator and TV screenshots |
| Clock and the App library | While the library is open, the big clock and its date fade out (180 ms) and come back when it closes, as a phone's App Library does, instead of the panel cutting through the clock | Emulator screenshots, open and closed |
| Date | The locale's own long form: "Monday, October 26" in US English (the TV's setting), "Monday 26 October" in British English. 16 sp at 0.14 em; clock −0.02 em | TV screenshot |
| Dithered gradients | The glass and dock-band gradient paints are dithered | Build |

To undo one change, remove its key from `tools/build_themes.py`, rebuild the themes and run
`tools\push_config.ps1 -TvHost 10.0.0.18 themes\qm6k-luxury-photo`.

### Clock

- **Raised colon.** Outfit centres its colon on the lowercase height, which sits 34 px below the middle of the digits at 120 sp. Phone lock screens centre it on the digits.
- **Tabular digits (`tnum`) declined.** `tnum` was built and looked at on the emulator. Outfit's tabular 1 (`one.tf`: three contours, 88–512 units) has a flag and a foot serif, which reads like a typewriter rather than a lock screen, and no stylistic set offers a plain tabular 1 (`ss01` and `salt` only swap the proportional one).
- **Why proportional is fine here.** A centred clock that changes once a minute only re-centres at the moment its digits change, so nothing visibly jumps.

### Performance

The same kind of 36-key D-pad run as Stage 1, measured with `dumpsys gfxinfo`:

| | Stage 1 build | This build, run 1 | This build, run 2 |
|---|---|---|---|
| Frames rendered | 751 | 617 | 616 |
| Janky frames | 0.27% | 0.49% | 0.16% |
| Frame time p50 / p90 / p99 | 8 / 13 / 19 ms | 10 / 13 / 20 ms | 8 / 13 / 19 ms |
| Memory (PSS) | 48.0 MB | 36.7 MB | 40.3 MB |

- **Fewer frames per run.** The stiffer focus spring settles sooner: 74% of the way in the first 100 ms instead of 62% (the report's simulation).
- **Less memory.** That build's Home held six tiles instead of every app.
- **With every app back and the live frost** (a run that scrolls the whole row, twice): 1.14% and 0.86% janky frames
  (0 by the legacy count), p50 12 ms, p90 16–18 ms, p99 19 ms, 42–44 MB. Scrolling binds new tiles, so this run is
  heavier than the six-tile one, and it is still far smoother than Google TV (5.67% janky, p99 42 ms).

## Frosted glass

The launcher draws the dock band as light glass: a white tint fading from 14% to 5%, with a 1 dp edge line. On its
own it does not blur what is behind it, because a live blur of the screen would cost the TV's GPU on every frame.

**First version: baked into the photos.** The research's first choice was to bake the blur into the wallpapers at the
band's exact place. That worked to the pixel while Home held only the six dock apps. When the other apps came back,
the row scrolls again, the band moves with it, and a baked frost would stay behind. So it was replaced the same day.

**Now: blurred by the launcher, once per picture** (`dock_frost`, in `Frost.java`, `WallpaperPlayer` and
`DockDecoration`):
- **Once per picture.** When a picture is decoded, a second copy is decoded at a quarter of its size and blurred:
  three box passes of radius 6, close to a Gaussian of about 26 px on screen. Saturation is then raised 1.2×, because
  a blur greys colours. This runs once, in the background.
- **No cost per frame.** The band draws that small copy behind its glass tint, scaled back up and lined up with the
  picture on screen through the wallpaper view's own matrix, so it stays aligned wherever the row scrolls it. A fine
  neutral grain (about 1%, as Fluent's Acrylic does) is drawn over it, so the smooth glass cannot band.
- **Small.** The blurred copy is 480×270, about 0.5 MB.
- **Safe failures.** If the copy cannot be made, or Android takes the wallpaper's memory back while Home is hidden,
  the band simply draws as it did before. Pictures with `wallpaper_dim` get the same dim in their copy.

**Verified.**
- **Unit tests.** 5 tests check the blur and saturation on plain pixels: a flat picture stays flat, a point spreads
  evenly and keeps its light, and the edges repeat instead of darkening.
- **Alignment.** On the emulator, a 160 px checkerboard as the wallpaper puts every blurred square under its sharp
  neighbour: 0 px off horizontally and 1–2 px vertically, at rest and with the row scrolled.
- **On the TV.** Screenshots at rest and scrolled show the frost moving with the band. The smoothness and memory
  figures are above.

The baking script (`art/frost.py`) and its frosted copy of the photos were removed, so the TV again holds the plain
graded set, and any picture added later gets the frost too.

## Offered, not applied: a matching screensaver

After 10 minutes idle the TV shows Google's Ambient mode. The launcher's own screensaver (`ClockDream`) can show the
same photos instead, dimmed, following the time of day, with the thin clock and date drifting once a minute. It is
safe on TCL sets: the firmware blocks screensavers whose app is not running, and Home always is.

It was left off because this Google TV has no screensaver menu (`android.settings.DREAM_SETTINGS` resolves to
nothing), so switching back would need the computer. If you want it, rehearse it on the emulator first, then:

```powershell
# 1. Let the screensaver use the photos: add 'clock_wallpaper': True to Luxury Photo in tools/build_themes.py, then
.\.venv\Scripts\python.exe tools\build_themes.py
powershell -ExecutionPolicy Bypass -File tools\push_config.ps1 -TvHost 10.0.0.18 themes\qm6k-luxury-photo
# 2. Switch the screensaver (one secure setting)
$env:TV_HOST='10.0.0.18'
'settings put secure screensaver_components com.gathin.tvhome/.ClockDream' | C:\TV\cleanyourtv\tools\venv\Scripts\python.exe -I C:\TV\cleanyourtv\tools\tv.py --batch
# Undo: back to Google's Ambient mode, as recorded on 26 Oct 2026
'settings put secure screensaver_components com.google.android.apps.tv.dreamx/.service.Backdrop' | C:\TV\cleanyourtv\tools\venv\Scripts\python.exe -I C:\TV\cleanyourtv\tools\tv.py --batch
```

## A deploy-time finding, and its fix

During the emulator rehearsal, one theme push left the stock home in front:

1. **Force-stop.** The project's restart step force-stops the launcher, which takes its Home helper down with it.
2. **Stock home on top.** The stock home started itself on top within about 120 ms, while the helper was still reconnecting.
3. **Nothing to redirect.** No window change was left for the helper to redirect. Pressing Home then changed nothing either, because the stock home was already in front.

This is the safe way round, since the stock home simply stays, and it can only happen during a push from a computer.
`tools/push_config.ps1` now ends every push by checking what is in front and, if needed, opening the new home the way
an app is opened. It also gained `-Wallpapers` for full pushes through the project's own `theme.ps1`. After a restart
of the TV, upstream's own `probeAtBoot()` covers the same race (#1116).

## Sources

The research pass's sources, for the items applied here:
- **Top buttons:** [HIG Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility) (tvOS controls 66 pt), [HIG Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars), [Compose for TV IconButtonDefaults](https://github.com/androidx/androidx/blob/androidx-main/tv/tv-material/src/main/java/androidx/tv/material3/IconButtonDefaults.kt#L34-L49), [Android TV buttons](https://developer.android.com/design/ui/tv/guides/components/buttons)
- **Clock and date:** [HIG Widgets](https://developer.apple.com/design/human-interface-guidelines/widgets), [Apple Fonts](https://developer.apple.com/fonts/), [WCAG 1.4.3 contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [MDC text emphasis](https://github.com/material-components/material-components-android/blob/master/lib/java/com/google/android/material/color/res/values/dimens.xml#L18-L25)
- **Motion:** [Material 3 tokens](https://github.com/androidx/androidx/tree/androidx-main/compose/material3/material3/src/commonMain/kotlin/androidx/compose/material3/tokens) (springs 1400/700/300 at 0.9), [NN/g response times](https://www.nngroup.com/articles/response-times-3-important-limits/), [Android rendering](https://developer.android.com/topic/performance/issues/render), [WCAG 2.3.3](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html)
- **Frosted glass and banding:** [NN/g glassmorphism](https://www.nngroup.com/articles/glassmorphism/), [Fluent Acrylic](https://learn.microsoft.com/en-us/windows/apps/design/style/acrylic), [Projectivy Launcher](https://play.google.com/store/apps/details?id=com.spocky.projengmenu), [Paint dithering](https://github.com/aosp-mirror/platform_frameworks_base/blob/main/graphics/java/android/graphics/Paint.java#L947-L957), [Drawable.setDither](https://github.com/aosp-mirror/platform_frameworks_base/blob/main/graphics/java/android/graphics/drawable/Drawable.java#L362-L370)
- **Concentric corners:** [WWDC25 session 356](https://developer.apple.com/videos/play/wwdc2025/356/)
- **Mini LED:** [Apple, mini-LED blooming](https://support.apple.com/en-us/102255)

**Gaps the research reported.** It found no public numbers for:
- Google TV's top-bar icon sizes;
- Netflix's focus timings;
- the size of the iPhone lock-screen time.

It could not verify the QM6K's dimming zones. That is why recommendation 22 waits for a photo of the screen from 3 m.
