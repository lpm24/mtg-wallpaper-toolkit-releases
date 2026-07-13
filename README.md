# MTG Wallpaper Toolkit — Downloads

A Windows desktop app that turns Magic: The Gathering card art into your
wallpaper slideshow — and tells you what's on screen.

**[⬇ Download the latest version](https://github.com/lpm24/mtg-wallpaper-toolkit-releases/releases/latest/download/mtg_wallpaper_toolkit_qt.exe)**

## What it does

- **Download card sets** — full-resolution card images straight from
  [Scryfall](https://scryfall.com), organized per set, with a folder ready
  to use as a Windows slideshow source
- **Identify your wallpaper** — one click (or automatically from the system
  tray as your slideshow rotates) tells you the card, set, artist, and price
- **Explore** — more art by the same artist, cards it's commonly played with
  (EDHREC), known combos (Commander Spellbook), collection charts, and
  custom filtered slideshows (colors, types, rarity, price, keywords…)

## Getting started

1. Download the exe above — it's a single file, no installer.
2. **Windows SmartScreen will warn you** ("Windows protected your PC").
   That's normal for small unsigned apps: click **More info → Run anyway**.
3. In the app: **Download Sets** → pick a set → Download.
4. Settings → **Build Hash Cache** (enables wallpaper identification).
5. Optional: enable **Developer Mode** (Windows Settings › Privacy & Security
   › For Developers) so the app can build the slideshow folder, then point
   Windows Personalization › Background at it.

## Updating

The app checks for new releases and shows a notification when one is
available. To update: **quit the app from the tray icon** (closing the
window only hides it), then re-download from the link above — same link,
always the newest version. Your settings, database, and images are kept
(they live in `%APPDATA%\MTGWallpaperScraper`).

## Requirements

- Windows 10 or 11
- ~60 MB for the app; card images take more depending on how many sets
  you download

## Notes

- This repository hosts **downloads only**.
- Card images and data come from Scryfall's public API. Card content is
  © Wizards of the Coast; this is unofficial Fan Content permitted under
  the [Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy),
  not approved or endorsed by Wizards.
- Prices via Scryfall; play data via EDHREC and Commander Spellbook.
