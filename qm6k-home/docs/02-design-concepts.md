# Design concepts

Three different directions, all built on the same launcher. Every image in `../concepts/` is a **concept
mockup rendered in a browser**, not a TV screenshot. Each one says so in its corner.

How the mockups were made:
- **Layout and type.** They use the launcher's real geometry at the TV's 1080p UI size (1 dp = 2 px), its own Outfit font and its own icons.
- **Glass.** It is drawn as the launcher draws it: translucent, **without blur**.
- **App tiles.** These are placeholders. On the TV every tile shows the app's own banner art.
- **Dock apps.** They will come from the apps actually installed on your TV; none are assumed.

## 1. Luxury Glass (iOS-inspired) — recommended

![Luxury Glass](../concepts/c1-luxury-glass.png)

Theme-only fallback (the same theme on an unmodified launcher):
![Luxury Glass, stock clock](../concepts/c1-luxury-glass-theme-only.png)

Wallpapers (original art, change with the time of day):
![silk wallpapers](../concepts/wallpapers-1-luxury-glass.jpg)

- **Visual design.**
  - The lock-screen layout: a tracked date line over a huge thin "9:41" (Outfit ExtraLight, 120 sp), centred.
  - The wallpaper is original "silk light" art. It shifts from rose-gold dawn to indigo dusk to deep-blue night, and keeps a calm, dark field behind the clock.
  - Six apps sit in a frosted-glass band at the bottom.
  - The focus is a glass slab with a sheen, a crisp rim and a faint white glow. It glides without bouncing.
  - There is no hero app name; the clock is the hero.
  - Round icon buttons sit top-right, with a library button for everything else.
- **Feasibility.** Wallpaper, dock, focus, buttons and library are **theme keys**. The large clock **needs the opt-in launcher change** (`clock_style`, `clock_align`, `clock_size`). Without it, the same theme shows the standard top-left clock, as in the fallback image.
- **Performance.**
  - One 1080p decode per wallpaper change (three pictures, one at a time).
  - 32-bit colour costs 8 MB of graphics memory and avoids banding in the gradients.
  - The glass slab is a cached GPU layer.
  - The larger clock is the same single text view, so it adds no rendering cost.
  - Advanced effects stay on unless measurements show jank.
- **Maintainability.**
  - High for the theme: it uses existing keys plus 3 new ones.
  - The clock change is small and isolated (header layout only). It needs rebasing when upstream changes `activity_main.xml` or `MainActivity`.

## 2. Cinematic Midnight

![Cinematic Midnight](../concepts/c2-cinematic-midnight.png)

![midnight wallpapers](../concepts/wallpapers-2-cinematic-midnight.jpg)

- **Visual design.**
  - Deep navy and black night landscapes: layered ranges with valley fog, a restrained aurora, a moonrise glow, blue hour, and a planet's limb seen from orbit.
  - The focused app takes the stage: its name in 68 sp light type, "Last opened", position dots.
  - Its colour tints the sky and its glow rings the focus.
  - Five larger tiles sit on a dark translucent band.
- **Feasibility.** **Theme only**: `cinematic_home`, `app_glow`, `glow_style: horizon`, art and scrim strengths. No source change.
- **Performance.**
  - The cinematic shelf is the heaviest look of the three.
  - It cross-fades the focused app's softened artwork, which is one small bitmap stretched over the screen, plus the glow, on every dock move.
  - It is designed for weak GPUs and is used on G08 sets already, but it is the first candidate for `reduced_motion` if measurements show jank.
- **Maintainability.** Highest of the three: nothing outside the documented keys.

## 3. Immersive Nature

![Immersive Nature](../concepts/c3-immersive-nature.png)

Editorial variant with the left-aligned large clock (launcher change):
![Immersive Nature editorial](../concepts/c3-immersive-nature-lockclock.png)

![nature wallpapers](../concepts/wallpapers-3-immersive-nature.jpg)

- **Visual design.**
  - Canadian landscape photography: Maligne, Herbert, Kinney and Vermilion lakes, Yamnuska, the Three Sisters, Isaac Lake, Kathleen Lake.
  - Morning pictures until noon and evening light until after sunset. At night it switches to the dark Midnight art, so the screen calms down after dark.
  - Every photo is graded for a TV UI: lower exposure solved automatically for a dark clock zone, and a darkened top and lower third.
  - A quiet light-glass dock with a rim-only focus and no colour glow, so the photo stays the star.
- **Feasibility.** **Theme only**: `wallpaper_moods` and existing dock keys. The editorial variant reuses the clock change, left-aligned.
- **Licensing.**
  - The photos are Wikimedia Commons Featured Pictures under CC BY or CC BY-SA. Each licence was checked through the Commons API.
  - `CREDITS.md` lists author, licence, source and the changes made. Adaptations of CC BY-SA photos stay CC BY-SA.
  - On-screen captions are off by default and can be turned on with `wallpaper_captions`.
- **Performance.**
  - Same decode cost as concept 1: one picture at a time, 1080p, 260–660 KB each.
  - 13 pictures take 4.8 MB on the TV.
- **Maintainability.** High: theme keys only. The photos come from a re-runnable script (`art/nature.py`).

## Side by side

| | 1 Luxury Glass | 2 Cinematic Midnight | 3 Immersive Nature |
|---|---|---|---|
| Feel | iPhone lock screen, calm, typographic | Dark cinema, app-led | Photographic, quiet |
| Distinct from the plain Apple TV layout | Strongly | Moderately (shelf is tvOS-like) | Strongly |
| Source change | Clock only (falls back gracefully) | None | None (optional clock) |
| GPU/animation cost | Low | Medium | Low |
| Mini-LED friendliness | Good (dark field behind type) | Very good (mostly dark) | Good (graded) |
| Upkeep | Theme plus a small branch | Theme only | Theme only |

**Recommendation: concept 1 for daily use**, possibly with concept 3's photography mixed into the morning and evening moods. All four theme folders are built and validated in `../themes/`, so after the trial stage on the TV the choice is a single command to switch between them.
