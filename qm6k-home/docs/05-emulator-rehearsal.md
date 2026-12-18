# Emulator rehearsal (real launcher, virtual TV)

Before anything touches the TV, the exact build and theme folders were run on a local Android TV emulator. It
matches the TV's software and UI geometry:

| | TV (baseline) | Emulator |
|---|---|---|
| Android | 14 (SDK 34) | 14 (SDK 34), Android TV image |
| UI size / density | 1920×1080 override, 320 | 1920×1080, 320 |
| GPU | MediaTek Mali (hardware) | SwiftShader (**software, on the PC's CPU**) |

These images are **real launcher renders on the emulator, not TV screenshots**. The apps differ (the emulator has
Google's sample apps, not your streaming apps), and the stock emulator Home is Google's older TV launcher.

## What was built

The `qm6k/lockscreen-clock` branch of `C:\TV\cleanyourtv`:
- unit tests: 269 run, 0 failed, including the new `ClockStyleTest`;
- lint: 0 errors, and no warnings on any changed line;
- release APK: 536,877 B, under the 589,824 B gate.

## Results

| Check | Result |
|---|---|
| Install as an ordinary app (`tools/stage1.ps1`) | `pm install` Success. Home stayed the stock launcher before and after. |
| Theme push with the official `theme.ps1` | Works for all four themes: 22 s for 4 wallpapers, about 42 s for 13. |
| Lock-screen clock (`clock_style`) | Renders as designed: tracked date line, large ExtraLight clock, centred or left, top buttons on the top edge. |
| D-pad | Up from the dock reaches the top buttons; Down returns to the dock; Right glides the glass focus tile to tile. |
| Launcher memory | 29–48 MB PSS on the emulator, against 101 MB for Google TV's launcher on the TV. The comparison is indicative only; it will be measured on the TV. |
| Frame timing | **Not meaningful here**: SwiftShader renders on the CPU (p50 81 ms). Frame timing is measured on the TV with `bench.py` and `gfxinfo`. |

### Upstream bug found and worked around

On a **fresh install**, upstream `tools/theme.ps1` creates `files/wallpapers/` from the ADB shell. On Android 14 that
folder then belongs to the shell, so the launcher's ThemeProvider gets `EACCES` writing into it. `content write`
still exits 0 with an error message, so the script's `cp` fallback never runs. `config.json` arrives but **no
wallpapers do**, and nothing reports the failure.

`tools/stage1.ps1` has the launcher create the folder first (through its own provider), then pushes with the
unmodified `theme.ps1`, and checks that every wallpaper arrived: 3 of 3 here. The same failure would also affect
a first push on your TV, which is why the check is in the script.

## Renders

| Theme | Render |
|---|---|
| Luxury Glass (morning picture shown; it was 11:26) | ![](../concepts/emulator/luxury-glass.jpg) |
| Luxury Glass, focus moved two tiles right | ![](../concepts/emulator/luxury-glass-focus.jpg) |
| Cinematic Midnight (YouTube focused: its colour tints the sky) | ![](../concepts/emulator/cinematic-midnight.jpg) |
| Immersive Nature (morning collection) | ![](../concepts/emulator/immersive-nature.jpg) |
| Immersive Nature, editorial clock | ![](../concepts/emulator/immersive-nature-editorial.jpg) |

## Notes for tuning on the TV

- **Cinematic Midnight** tints the whole sky with the focused app's colour, which is strong with red apps (YouTube, Netflix). If it is too much, lower `cinematic_art` (35 → 20) or turn `ambient_glow` off.
- **Immersive Nature's** daytime photos are brighter than the dark art behind the white clock. Its clock zone is graded to about 30% luminance. Check legibility on the panel from your sofa.
