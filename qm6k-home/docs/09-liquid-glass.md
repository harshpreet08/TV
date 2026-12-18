# 09 — Liquid Glass: Apple's Lock Screen on the TV

**Rolled back the same evening at your request.** On the TV the layout looked worse than before, so Luxury Photo is
back ([06-deployment-log.md](06-deployment-log.md)). This doc and the theme are kept in case parts of it are wanted
later.

Your brief: refine the home screen after iOS 26's Lock Screen and Liquid Glass. That meant a tall clock, colours
taken from each wallpaper, glass surfaces, rounded-square icons in a floating dock, and date, weather and Continue
Watching widgets. It had to stay light on the QM6K's GPU, keep every TV function, and be shown as a preview before it
went to the TV. The reference screenshots you mentioned never arrived, so the work follows your written brief and
Apple's published design.

Theme: `themes/qm6k-liquid-glass` (built by `tools/build_themes.py`). **Luxury Photo is unchanged**, and it uses the
same 48 photos, so going back is one command (below). Launcher branch `qm6k/lockscreen-clock` in
`C:\TV\cleanyourtv`. Every new key is off by default, so other themes look exactly as before.

## What changed, and why

| Brief | What the launcher does now | Key |
|---|---|---|
| Tall iPhone clock | iOS 26's narrow, tall figures, 200 sp, semibold. They are a 3 KB digits-only cut of Roboto Flex, made by `art/clock_font.py` (OFL). The figures are tabular, so the centred clock never shifts, and the colon is lifted to the figures' middle. The date sits above in the system sans, semibold, sentence case | `clock_font: tall`, `clock_size: 200` |
| Adaptive colours | The clock, date, glass tint, focus glow and top icons take the photo's own hue. Every line is checked with the WCAG contrast formula against the brightest part of the picture behind it: 3:1 for the clock, 4.5:1 for the date and the widgets' small text. Where the photo is too light there, its top is darkened like a graduated ND filter over a sky, just enough. On a very light photo the text turns a deep tone of the photo's hue instead, as iOS does. Colours dissolve with the photo | `adaptive_colors` |
| Liquid Glass | The dock band and the widget cards share one material: the frosted photo magnified 3.5% like a lens, a light tint of its hue, a dimming layer over bright photos, a top sheen, a soft shadow and a rim lit from above. Nothing is blurred while drawing | `liquid_glass` |
| iOS-style dock | Each app's own icon is cut to Apple's superellipse (n = 5). Adaptive icons go full-bleed; round icons sit on their own colour; bare marks get a plate; low-resolution icons fall back to the TV banner. The band's corners follow the icons. The focused icon lifts with a lit edge, and its name appears in a small glass label above the dock | `dock_icons`, `dock_icon_size: 70` |
| Widgets | **Weather**: Open-Meteo for Toronto (temperature, condition, high/low), refreshed every 30 min while Home is on screen, and the only network request the launcher makes. **Continue Watching**: the newest row apps publish to the TV's Continue watching list, with title, episode, minutes left and a progress bar. It's hidden when there's nothing to resume. Up from the dock focuses it; OK opens the show in its app | `widgets` |
| Wallpapers | Photos dissolve over 1.2 s, with the glass and colours following | `wallpaper_crossfade` |

## Preview (before deploying)

`concepts/ios26/preview/CONTACT-SHEET.jpg`: six scenes on the Android TV 14 emulator, using your six dock apps
(installed there from the TV's own APKs, read-only) and live weather:
- a warm sunset;
- a night aurora;
- focus on Prime Video;
- a colourful morning;
- the brightest curated photo;
- a bright pastel sky as a stress test, with a sample Continue Watching row.

`TV-LIVE.jpg` is the TV itself after the update.

Problems found and fixed while previewing:
- The weather card was positioned from the clock's text box, which reaches about 100 px below the figures at 200 sp. It is now placed from the figures' ink.
- The first legibility shade, a dark oval behind the clock, read as a blob on bright photos. It became the graduated filter.
- A text halo was tried; it was clipped to the clock's box and cost a GPU blur, so it was dropped.
- The contrast maths first assumed linear blending. Android blends in gamma space, where a linear model asks for about twice the shade needed, so the maths now solves in sRGB.

## Smoothness on the TV

Measured with the same run each time: 10 presses along the dock, `dumpsys gfxinfo`.

| Build | Janky frames | p50 | p90 |
|---|---|---|---|
| Luxury Photo (before) | 2.0–2.5% | 15 ms | 19 ms |
| Liquid Glass, first build | 5.3% (one per press) | 21 ms | 21–27 ms |
| Liquid Glass, final build | **0–0.5%** | **9 ms** | 12–15 ms |

Switching the glass, widgets, colours, icons or clock size off one at a time changed nothing: every new layer, on its
own, pushed each press past the frame budget. Two changes fixed it:
- **Each glass panel now costs two draws a frame.** These are the frosted photo, which must follow the panel, and one cached bitmap holding the other eight layers. Source-over blending is associative, so the result looks the same as drawing the layers one by one.
- **The clock has its own GPU layer.** Figures this large are drawn as outlines; in the layer they're drawn once a minute.

## Going back

```powershell
powershell -ExecutionPolicy Bypass -File tools\push_config.ps1 -TvHost 10.0.0.18 themes\qm6k-luxury-photo
```

That restores Luxury Photo in about 10 seconds. The new launcher draws it as before, because the new keys are off
there. `docs/04-deployment-and-recovery.md` still covers everything else (RedirectGuard, the Home helper, the stock
home).

## Tests

New unit tests:
- `AdaptivePaletteTest`: WCAG maths, gamma-space blending, region statistics, deep-text switching, glass dimming through the tint and sheen.
- `SquircleTest`.
- `IconTilesTest`: how round icons and bare marks are told apart.
- `WeatherTest`: request, WMO codes, locale-safe decimals, freshness.
- `WatchNextTest`: which row is shown, and the detail line.
- `AppleStyleConfigTest`: the new keys' normalisers.

`Weather.parse` needs `org.json`, which is not on the JVM test path; it was checked live on the emulator and the TV.
