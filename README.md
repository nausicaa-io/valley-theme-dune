<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">Dune</h1>

<p align="center">
  A desert at dusk for your notes: warm orange on night umber or sand paper, wide monumental headings, hand-inked icons and square corners, in Light and Dark.
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://img.shields.io/badge/Valley-theme-4163e4" alt="Valley theme"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnausicaa-io%2Fvalley-theme-dune%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/nausicaa-io/valley-theme-dune?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://github.com/nausicaa-io.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A theme for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/nausicaa-io">nausicaa</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/note.png">
  <img src="gallery/light/note.png" alt="A Sahara expedition log from Merzouga in reading view with wide orange headings, a ruled table of readings and a sun-shaped divider, the trip's file tree open on the left.">
</picture>

## Headings with presence

The note title and h1 to h3 are set in a wide monumental face, the title in tracked capitals, while reading text stays in a clean geometric sans. Tables are ruled like a ledger, tags are stamped with an orange outline, external links are sky blue, inline code is gold, and a sun on the horizon divides sections.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/editing.png">
  <img src="gallery/light/editing.png" alt="The same expedition log in editing mode, with its Markdown marks, checklist and code block visible.">
</picture>

In the editor checkboxes are filled orange, the caret and list markers take the accent, callouts are tinted, and quotes are italic beside a narrow strip of engraved hatching. Highlights, deep rust in Dark and pale wheat in Light, stay distinct from the orange selection.

## Plugins in the same look

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/calendar.png">
  <img src="gallery/light/calendar.png" alt="A week in the Sahara in Calendar's hour grid, framed by warm sand-coloured panels with square corners.">
</picture>

Calendar and other plugin pages sit in the same umber or sand chrome, with square corners, orange buttons and switches, and panel titles in small tracked capitals.

## Night umber and sand paper

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/modes.png">
  <img src="gallery/light/modes.png" alt="The same note in Dark and Light, split diagonally: Dark on the left, Light on the right.">
</picture>

Dark is night-desert umber with a warm orange accent; Light is the same orange on sand paper, with burnt sienna wherever the accent is text. Choose Dune under **Settings → Themes** with **Apply theme**; it follows Valley's Light and Dark appearance, which you switch in the status bar. The active file, rail item and Settings row are solid fills, and the icons are hand-inked with engraved hatching.

## What the theme includes

- **Icons.** 331 system icons redrawn by hand in ink: 335 files in `assets/icons/`, with active variants for Bookmarks, Home, Data Hub and the panels menu. Icons added to Valley after this set show Valley's default glyph.
- **Corners and states.** Every corner square; active states are solid fills with no edge bars; pane rules are 1px hairlines.
- **Details.** A sun-on-the-horizon divider, ledger-ruled tables with a double rule under an uppercase header, stamped tags, italic quotes with an engraved hatching strip, tinted callouts, and a near-black tooltip with an orange keycap in both modes.

## Palette

| Colour | Light | Dark | Used for |
| --- | --- | --- | --- |
| Editor | `#f5ecdc` | `#1b1611` | Note background |
| Chrome | `#e9dcc3` | `#14100c` | Rail, sidebars, tab bar |
| Text | `#2e2115` | `#e6d9c0` | Body text |
| Titles | `#24190f` | `#f3e8d3` | Note title, bold text |
| Muted text | `#5e4a36` | `#b9a688` | Secondary text, table headers, h6 |
| Accent text | `#9a3f0c` | `#ec8f4a` | h1, internal links, tags, list markers |
| Orange fill | `#ec8f4a` | `#ec8f4a` | Buttons, switches, checkboxes |
| Active row | `#ec8f4a` | `#7a3812` | Active file, rail item, Settings row |
| External links | `#2f5f82` | `#8fb3cf` | Links to web pages |
| Inline code | `#74500f` | `#d8b26e` | Inline code |
| Highlight | `#f0cf9a` | `#5a2a14` | Highlighted text |
| Pane rules | `#cbb68f` | `#3d3024` | Structural hairlines |
| Control borders | `#8f7a5e` | `#8c7a62` | Inputs, checkboxes, table rules |

## Fonts

- **Michroma** (note title, h1 to h3, panel and sidebar titles) — SIL Open Font License 1.1, text in `assets/fonts/michroma-ofl.txt`.
- **Jost** (interface, reading and editing text, h4 to h6) — SIL Open Font License 1.1, text in `assets/fonts/jost-ofl.txt`.
- **IBM Plex Mono** (code) — SIL Open Font License 1.1, text in `assets/fonts/ibm-plex-mono-ofl.txt`.

## Contrast

| Pair | Light | Dark |
| --- | --- | --- |
| Body text on background | 13.32:1 | 12.86:1 |
| Muted text on background | 7.14:1 | 7.58:1 |
| Links on background | 5.81:1 | 8.13:1 |
| UI borders and controls | 3.50:1 | 4.33:1 |

Body text meets 4.5:1 in both modes.

---

## About this repository

`manifest.json` defines the theme identity. `config.json` declares the bundled fonts and the icon set in `assets/icons/`: one drawing for each of 331 system icon ids, with active variants for Bookmarks, Home, Data Hub and the panels menu. Plugin rail icons belong to their plugins and are not themed. The icons are generated: their square-cut sources and the ink converter live outside this repository, so redraw the source and reconvert rather than editing the inked files by hand. `theme.css` provides the appearance through Valley's design tokens and scoped element rules, with one block per appearance (Light and Dark).

Michroma is used at weight 400 only. Jost is instanced from its variable font at 400, 500 and 700, plus italics. Each family's licence text sits next to it in `assets/fonts/`.

`gallery/` holds the README and website pictures in `dark/` and `light/` and the header tile `icon.svg`; `tests/showcase/shots.json` lists the four shots. `SHOWCASE.md` contains the Community previews.

## Installation

Download this repository (or its release ZIP), copy the folder into `.valley/design/themes/local/` of your realm, open **Settings → Themes** and choose **Apply theme**. Once it is listed in the Valley Community, it can also be installed from **Settings → Themes → Community**. Themes are free.

## License

MIT — see [LICENSE](LICENSE). Fonts: SIL Open Font License 1.1, texts in `assets/fonts/`.
