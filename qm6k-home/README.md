# QM6K Home

A premium home screen for a TCL 55" QM6K (2025, Google TV), built on the open-source
[CleanYourTV](https://github.com/Gathin23/cleanyourtv) launcher. This folder holds our own work. The upstream
checkout in `C:\TV\cleanyourtv` stays unmodified on `main`; the only launcher change lives on its branch
`qm6k/lockscreen-clock`.

## Status

| Phase | State |
|---|---|
| 1 Repository analysis | Done: [docs/01-engineering-assessment.md](docs/01-engineering-assessment.md) |
| 2 Device reconnaissance | Done, read-only: [docs/03-device-baseline.md](docs/03-device-baseline.md) (raw backup in `backup/20261026-110422/`, checksums verified) |
| 3 Design concepts | Done for review: [docs/02-design-concepts.md](docs/02-design-concepts.md) |
| 4 Themes and launcher change | Done: four validated themes in [themes/](themes/); `clock_style` branch built and tested. Rehearsed on an Android TV 14 emulator: [docs/05-emulator-rehearsal.md](docs/05-emulator-rehearsal.md) |
| 5 Deployment | **Done.** Stage 1 (the new home installed as an app) and **Stage 2 (redirect mode: Home opens the new screen, no package disabled)** are live and verified: [docs/06-deployment-log.md](docs/06-deployment-log.md). 4K-sourced photo collection: [docs/07-photo-collection.md](docs/07-photo-collection.md). UI research, polish and the frosted dock: [docs/08-ui-research.md](docs/08-ui-research.md). Liquid Glass (Apple's Lock Screen look) was tried and rolled back at your request: [docs/09-liquid-glass.md](docs/09-liquid-glass.md). **Live now (Luxury Photo):** Apple-style line icons on the top buttons, the iPhone Lock Screen clock (tall, medium-weight figures in the photo's own colours) and the iPhone's depth effect on 5 photos, each approved from a draft first. **27 Oct:** Home back in about 0.3 s after power-on (Home now keeps itself loaded), and 15 bloatware packages off, verified with a restart. Safety and recovery: [docs/04-deployment-and-recovery.md](docs/04-deployment-and-recovery.md). Stage 3 is dropped: it is the only route with bricking risk. |
| 6 Functional testing | Automated checks done; the real-remote and phone tests listed in the deployment log are for you |
| 7–8 Tuning, handoff | Done. To do the same on another TV: [docs/10-another-tv.md](docs/10-another-tv.md) |

## Layout

| Path | What it is |
|---|---|
| `docs/` | Assessment, design concepts, and later the deployment log, restore plan and test results |
| `concepts/` | Mockups, rendered in a browser and labelled as such; `mockup.py` regenerates them. `concepts/apple-drafts/`: the screensaver draft (not built yet) and the approved Apple TV focus draft; `_build/make_assets.py` regenerates their assets |
| `art/` | Wallpaper generators: `silk.py` (Luxury Glass), `midnight.py` (Cinematic Midnight), `commons_fetch.py` and `nature.py` (licensed Canadian photos, graded); `common.py` holds the shared tone mapping and dithering |
| `themes/` | Pushable theme folders: `qm6k-luxury-photo` (**the live look**), `qm6k-liquid-glass` (rolled back, kept), `qm6k-luxury-glass`, `qm6k-cinematic-midnight`, `qm6k-immersive-nature`, `qm6k-immersive-nature-editorial` |
| `tools/build_themes.py` | Builds `themes/` from the looks plus a device profile (`redirect`, the default, or `direct`) |
| `tools/validate_theme.py` | Checks a theme against the launcher's own parser (`Config.java`) and its wallpaper limits |
| `tools/recon.py` | Read-only baseline of the TV into `backup/<timestamp>/`; refuses any state-changing command (`--self-test`) |
| `tools/stage1.ps1` | Stage 1 trial install: the launcher as an ordinary app plus one theme, Google TV stays Home; verifies every wallpaper arrived |
| `tools/stage2.ps1`, `tools/stage2-undo.ps1` | Stage 2 redirect mode: turns on the launcher's Home helper (no package disabled), with a recorded before-state and an undo; rehearsed on the emulator, applied on the TV |
| `tools/debloat.ps1`, `tools/debloat-undo.ps1`, `tools/debloat-qm6k.txt` | The bloatware: disables the 15 reviewed packages in the list (records first, refuses protected ones), and turns them back on |
| `tools/revert-all.ps1` | Puts the TV back as it was before this project, without a factory reset: bloatware on, Home helper off with its permissions as recorded, the screen saver back to Google's, launcher uninstalled, then a check. Rehearsed on the test TV |
| `tools/screensaver.ps1` | Sets the TV's screen saver to Aerial photos (the launcher's Apple TV-style photo screen saver), recording Google's first; `-Undo` puts it back |
| `tools/health.py` | Read-only health check: only the listed bloatware disabled, protected packages enabled, the Home helper's state and usage access, AirPlay/Cast listening, update screens, crashes. Run it any time, and after every firmware update |
| `tools/update_launcher.ps1` | Install a new launcher build over the old one, keeping its theme and on-TV choices and writing the Home helper back if it was on |
| `tools/push_config.ps1` | Push a theme: only its `config.json` by default (layout tweaks in seconds), or every wallpaper too with `-Wallpapers` (through the project's own `theme.ps1`); validates first and ends with the new home in front |
| `tools/add_photos.py` | Send only the photos the TV doesn't have yet, plus captions and config, in one connection (about 4 min for 120), without restarting anything; then `update_launcher.ps1 -KeepFront` |
| `art/photos4k*.py` | The 4K photo pipeline: collect licence-checked Featured Pictures, rank them, grade 3840×2160 masters and 1080p TV wallpapers |
| `art/clock_font.py` | Builds the tall clock font (`clock_tall.ttf`, a 3 KB digits-only Roboto Flex cut at medium weight) into the launcher |
| `art/line_icons.py` | Draws the Apple-style line icons for the top buttons into the launcher (`ic_*_line.xml`) |
| `art/depth_masks.py` | Finds the sky in each photo (SegFormer via onnxruntime; model in `art/cache/models/`) and writes depth masks for the photos that suit the depth effect |
| `C:\TV\toolchain` | Local build kit, outside git: JDK 17 (Microsoft), Android SDK 34, Google's signed `adb`, Android TV 14 emulator |
| `backup/`, `shots/` | Device data and screenshots, git-ignored (they contain identifiers) |

## Rebuild everything (local, no TV)

```powershell
cd C:\TV\qm6k-home
.\.venv\Scripts\python.exe art\silk.py art\out
.\.venv\Scripts\python.exe art\midnight.py art\out
.\.venv\Scripts\python.exe art\commons_fetch.py art\cache\canada "Category:Featured pictures of Alberta" "Category:Featured pictures of British Columbia" "Category:Featured pictures of Yukon"
.\.venv\Scripts\python.exe art\nature.py art\cache\canada art\out\nature
.\.venv\Scripts\python.exe tools\build_themes.py --profile redirect
Get-ChildItem themes -Directory | ForEach-Object { .\.venv\Scripts\python.exe tools\validate_theme.py $_.FullName }
.\.venv\Scripts\python.exe concepts\mockup.py
```

## Licences

- **Code and procedural art in this folder:** our own.
- **Nature photos:** CC BY or CC BY-SA, as listed in each theme's `CREDITS.md`.
- **Outfit font:** OFL, from the launcher.
- **Clock font (`clock_tall.ttf`):** a digits-only cut of Roboto Flex, OFL (`launcher/FONT-LICENSE-RobotoFlex-OFL.txt`).
- **Depth masks:** made on the PC with SegFormer. The model is under NVIDIA's source code licence, which allows
  non-commercial use only ("research or evaluation"). It stays on the PC (git-ignored); only the masks it made go to
  the TV. Keep this a private, non-commercial project.
- **Launcher and tools:** MIT, from upstream.
