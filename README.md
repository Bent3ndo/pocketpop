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

Every layout comes in two screen styles, chosen by the prefix: **LCD** (handheld look) and **CRT** (flat 90s TV look). The layouts are otherwise identical. Variants starting with Carousel or Grid use a carousel or a grid of system tiles; the List variants use the carousel:

| Variant | Description |
| --- | --- |
| Carousel: Details (Blurb) | Carousel of system tiles; miximage window, info chips, description and a tall list |
| Carousel: Info (Console details) | Carousel of five system tiles (larger selected tile) with game and favourite counts and a hardware panel (maker, year, type, media); game screen as in Details (Blurb) |
| Carousel: Grid Icons | Carousel of system tiles; grid of square covers |
| Carousel: List | Carousel of system tiles; text list, box art window and screenshot window |
| Carousel: List + Video | As Carousel: List, with a video in the screen window |
| Grid: Info (Console details) | Grid of system tiles with the same console details; game screen as in Details (Blurb) |
| Grid: Details (Blurb) | Grid of system tiles; miximage window, info chips, description and a tall list |
| Grid: List + Video | Grid of system tiles; text list, box art window and a video window |
| Grid: Screenshot & Marquee | Grid of system tiles; list, metadata, screenshot or video and the marquee logo |
| List: Basic | Clean text list with a small box art window |
| List: Cover | List, metadata, description and 2D or 3D box art |
| List: MixImage | List, metadata, description and miximage |
| List: Screenshot | List, metadata, description and screenshot or video |
| List: Screenshot & Marquee | List, metadata, description, screenshot or video and the marquee logo |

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
