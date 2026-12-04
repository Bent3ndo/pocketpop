# Pocket Pop

A Game Boy Advance inspired theme for ES-DE with Switch-style menus, 32-bit pixel system tiles, twenty colour schemes and LCD-style
screen effects.

## Installation

Copy the `pocketpop-es-de` folder into ES-DE's `themes` folder (do not add an extra folder level), then choose **Pocket Pop** under
*UI Settings > Theme set*. The colour scheme, layout (variant), aspect ratio and font size options appear in the same menu.

## Aspect ratios

1:1, 4:3, 5:4, 8:7, 16:10, 16:9, 19.5:9 and 21:9. The layouts are drawn at 8:7 and every other ratio gets its own background and a
rescaled layout, so pixel art is never stretched.

On wide screens (16:10 and wider) the extra width is used rather than left as background: the system carousel shows more
systems, grids gain columns, and the gamelist layouts get a wider list plus an extra column. List: Cover, Screenshot and
Screenshot & Marquee, and the details layouts, show the cover and back cover beside the media. The List + Video layouts
(Carousel and System Grid) move the cover, screen, description, chips, rating and badges into a right-hand column beside a wider
list. List: Basic gets a wider list.

## Game information

Ratings use star icons and badges mark favourites, completed, kid-friendly and broken games and folders, all drawn as pixel art.
The font size option (small, medium, large) changes the game list, its secondary text and descriptions. Transitions are instant
within the system and game lists and fade between them.

## Box art frames

Each system gets a frame shaped for its usual box art (tall for PSP, square for CD-based systems, landscape for SNES and N64).
The cover is shown slightly inset so covers that are a little off-shape still sit inside the frame.

## Screen frames

The screenshot and video window is a 16:9 handheld screen. Pictures that are wider or 4:3 leave side bars with speaker slits and a dial. Systems with a squarer or taller picture (Game Boy and Game Boy Color, Game Gear, NES, SNES, DS, 3DS, Vectrex and a few more) get a frame that hugs the picture instead, with matching LCD overlays. The systems for each shape are listed in `screens/`.

## Colour schemes

Indigo (default), Black, Grape, Kiwi, Dandelion, Teal, Berry, Atomic Purple, Glacier, Cobalt, Fuchsia, Flame Red, Orange, Onyx,
Arctic White, Pikachu Edition, Zelda Gold, Silver Star, Famicom and Classic NES. They follow the colours of Game Boy Color and
Game Boy Advance hardware, including limited editions.

## Layouts (variants)

There are 15 layouts, each in two screen styles shown in brackets at the end of its name: **(LCD)** (handheld look) and **(CRT)** (flat 90s TV look). The two are otherwise identical and sit next to each other in the list, 30 entries in all. A name reads **Systems screen - Games screen**: the first part is what you scroll through to pick a system, the second is how a system's games are shown. Every systems screen offers the same five games screens.

**Systems screens**

| Name | What it looks like |
| --- | --- |
| Carousel | A row of three system tiles (the middle one larger) with the system name and game count below |
| Grid | A grid of system tiles with the name and game count below |
| Hero Grid | A grid of tiles on the left; on the right a large picture of the selected system (`art/hero/`), its name, game and favourite counts and a hardware panel (maker, year, type, media). Wider screens get bigger tiles and more columns |

**Games screens**

| Name | What it looks like |
| --- | --- |
| Details | Miximage window, info chips, description and a tall list |
| Cover List | List, metadata, description and 2D or 3D box art |
| List & Video | Text list, box art window and a video window |
| Screenshot & Marquee | List, metadata, screenshot or video and the marquee logo |
| Basic List | Clean text list with a small box art window |

If a game has no miximage or screenshot, the Details screen falls back to the Basic List of the same systems screen. If it has no video, Carousel - List & Video falls back to a list without the video window.

## Screen shapes

ES-DE picks the aspect ratio itself and only shows ratios by name, so they can't be labelled in the menu. Roughly: 1:1 and 5:4 are square screens, 4:3 and 8:7 are classic handheld screens, 16:10 and 16:9 are widescreen handhelds, and 19.5:9 and 21:9 are phones and ultra-wide displays.

The box art window is as large as the artwork area, so covers of any shape fit inside it without touching the frame.

## Scraped artwork

The theme picks the artwork type for each place, so nothing has to be deleted after scraping:

- box art windows and covers: `cover`, then `3dbox` in the cover layout
- screenshot windows: `screenshot`, then `titlescreen`
- details and miximage windows: `miximage`, then `screenshot`
- marquee layouts: `marquee`, with the same LCD mesh as the other artwork

The types for the box art, grid and details views can be changed in `colors.xml`.

## Screen effects

**LCD variants.** An LCD mesh and light scanlines sit over screenshots, videos and box art, clipped to their windows so the frame stays clean.
Their strength (or `00` for off) is set by `scanlineColor`, `meshColor`, `coverMeshColor` and `gridMeshColor` in `colors.xml`.

**CRT variants.** The LCD mesh is replaced by a full-screen CRT effect: soft scanlines with a faint red/green/blue phosphor stripe, plus a vignette that darkens the edges. The overlays are `assets/overlays/crt_flat_tile.png` and `crt_flat_vignette.png`.

## Status icons, help bar and fonts

The Wi-Fi, Bluetooth, cellular and battery icons are pixel-art SVGs in `assets/status`. ES-DE has no slot for a separate
"critical battery" icon, so `battery_critical.svg` is included for completeness and the low battery icon covers the
lowest levels. The help bar shows the d-pad, A, B and Start prompts with original pixel-art button icons (`assets/help`) in SNES, Xbox, Xbox 360, PlayStation and Switch styles, following ES-DE's controller style setting.

## Languages

The theme's own words (the Maker / Year / Type / Media labels on the Info screens and the names of the All Games, Favorites, Last Played and Collections lists) follow ES-DE's language setting: English (US and UK), German, French, Spanish, Italian, Dutch, Portuguese (Portugal and Brazil), Catalan, Swedish, Polish, Czech, Romanian, Croatian, Bosnian, Serbian, Russian, Vietnamese, Arabic, Japanese, Korean and Chinese (simplified and traditional). The words are in `languages.xml`. The pixel font covers Western and Central European letters; other scripts use ES-DE's built-in fallback fonts. The console facts values (maker, type, media) stay in English.

The theme font, Pocket Pop Pixel, is an original design released under CC0 (see the font's licence field).

## Sounds

`sounds/` contains seven original chiptune navigation sounds.

## Licence

CC BY-NC-SA 4.0. See LICENSE.md and CREDITS.md.
