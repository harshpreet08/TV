# The 4K photo collection

You asked for beautiful pictures, in 4K if possible. This is what was done, and why the TV shows them the way it does.

## Why the TV shows 1080p, and why 4K sources still matter

Your TV draws **everything except video** (Google TV, settings, apps' menus, this launcher) at **1920×1080**, then
scales it up to the 3840×2160 panel. The baseline shows it: `wm size` reports *Physical 3840x2160, Override
1920x1080*. Video from Netflix or HDMI goes on a separate 4K video plane. The menu and graphics layer stays at
1080p on this MediaTek chip.

The launcher decodes each wallpaper to the screen size it is given. A 4K file on the TV would therefore be scaled
down to 1080p again, costing more storage and decode time while looking the same. Forcing the whole UI to 4K
(`wm size 3840x2160`) would quadruple the graphics work for every app and is the kind of display override the
project warns against, so it was not done.

What *does* make a visible difference is how the 1080p picture is made:

1. **Only 4K-capable originals.** Every source photo can fill a 3840×2160 crop: 878 candidates qualified out of
   Wikimedia Commons' *Featured Pictures* (its highest quality tier, reviewed by the community).
2. **Graded at full 4K.** Crop, exposure, highlight roll-off and the dark zones for the clock and dock are applied
   to the 3840×2160 master.
3. **Supersampled to 1080p.** Lanczos downsampling from 4K, a light unsharp mask and dithering give a 1080p picture
   that is noticeably sharper and smoother than a native 1080p photo.

The 3840×2160 masters are kept on the PC in `art/out/photos4k/masters-3840x2160/` (48 files). They are
ready if a future TV or launcher draws its UI at 4K, and they make good desktop or phone wallpapers too.

## The collection (48 pictures, 16 per time of day)

![collection](../concepts/wallpapers-4k-collection.jpg)

| Time of day (`wallpaper_moods`) | Pictures |
|---|---|
| Morning (sunrise to noon) | Langtang sunrise, Pieniny sunrise, Canadian Rockies in winter, sunrise over lake ice, Orkjärve dawn, Baleia Franca coast, foggy sunrise in High Fläming, a misty lake. *Added 26 Oct:* a misty canal near Dülmen, sunrise on the Pärnu River, New Forest ponies, a lone tree in the mist, Bow Lake (Alberta), Marshfield Pond in October, morning mist on the Desna, morning fog at Holdamoos |
| Evening (noon to half an hour after sunset) | Isaac Lake BC, daffodils in Marmarosy, Barycz valley at dusk, Grand Canyon at sunset, Brofjorden ice at sunset, a valley of fog, Lake Vuoksa in autumn, Boundary Creek NZ. *Added 26 Oct:* layered hills at sunset, the cypress alley in Tuscany, Great Sand Dunes (Colorado), Kreuzberg chapel, spruce forest at sunset in Tok (Alaska), Kaikōura's black sand beach, Glacier Point (Yosemite), Sugarloaf Mountain (Rio) |
| Night | Northern lights over Maardu, Lofoten, Mývatn, Tuntorp and Estonia; the Milky Way over Bontecou Lake; El Capitan by night; Inahamne before dawn. *Added 26 Oct:* a faint aurora and a meteor over Tuntorp, northern lights in Estonia, an aurora with Perseid meteors, blue hour over the Tatras, Jägersee in winter, northern India from the International Space Station, dusk over the Mekong at Luang Prabang, the Pyrenees at blue hour |

The picture changes every 30 minutes, at random, within the current time of day: with 16 per group, a morning or an
evening rarely shows the same one twice. **The groups follow the real sun in Toronto** (the TV's time zone), worked
out on the TV without a network: on 26 October morning starts at about 07:44 and night at about 18:45, and in
December night starts before 17:15. The launcher computes this from `latitude`/`longitude` in its `config.xml`, now
set to Toronto (43.65, −79.38); before, it used fixed times (07:00 and 18:30 + 30 min).

**It is a fixed, curated set.** The launcher only shows the pictures stored on the TV; it never downloads new ones.
New pictures arrive only when the theme is pushed again from this PC. That needs the TV's debugging switched on for
the push, so there is no automatic feed. The pipeline still has more than 800 checked 4K candidates, so the set can
grow again at any time, with the same grading and credits. The 48 pictures take 22 MB on the TV.

## Legibility check

Every picture is graded so the white clock stays readable. The grader solves the exposure so that white text has at
least **3.2:1 contrast against the brightest 5% of pixels behind the clock** (WCAG asks for 3:1 for large text), and
the median picture is far above that. Exposure is only ever lowered, never raised, so the night skies stay as the
photographers shot them.

All 48 were then checked the way the launcher really draws its text: the clock at 94% white and the date as
semi-transparent white blended over each pixel, scoring the worst 5% of pixels behind them.
- **Clock:** at least 3.0:1 on every picture (WCAG's 3:1 for large text).
- **Date:** at its usual 85% white, 8 of the 48 fell between 3.95:1 and 4.43:1, under the 4.5:1 that small text
  needs. So Luxury Photo now draws the date in full white (`header_white`), and the worst is **4.75:1**.

## Licences

All 48 photos are public domain, CC0, CC BY or CC BY-SA, checked through the Commons API. Author, licence, source
page and the changes made are listed in the theme's `CREDITS.md`, as these licences require. Captions with credits
can be shown on screen by setting `"wallpaper_captions": true`.

## Adding your own pictures

Put a 1920×1080 (or larger, 16:9) JPEG into `art/out/photos4k/wallpapers/` with a name that starts with **`am-`**,
**`pm-`** or **`nt-`**. The prefix puts it in the morning, evening or night group. Use letters, digits, `-`, `_` and `.`
in the name. The frosted glass behind the dock is made on the TV from whatever picture is shown, so it needs nothing.
Then rebuild, check and push:

```powershell
cd C:\TV\qm6k-home
.\.venv\Scripts\python.exe tools\build_themes.py
.\.venv\Scripts\python.exe tools\validate_theme.py themes\qm6k-luxury-photo
powershell -ExecutionPolicy Bypass -File tools\push_config.ps1 -TvHost 10.0.0.18 themes\qm6k-luxury-photo -Wallpapers
```

`themes/` is regenerated by `build_themes.py`, so files added there by hand are replaced on the next build. For the
best result, add an entry to `PICKS` in `art/photos4k_grade.py` instead: it does the 4K grading and the legibility solve.
