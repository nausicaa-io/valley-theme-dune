# Dune

Dune is a Valley theme: a desert at dusk, made by hand. Its craft is analog (ink, engraving, ruled paper), never digital. Dark is night-desert umber with spice orange; Light is the same spice on sand paper. The design specification lives in the development realm at `research/dune/theme-spec.md`, with `research/dune/showcase.md` as the synthetic test note.

## Decisions

- Palette (18 Dec): Dark editor `#1b1611`, chrome `#14100c`, text `#e6d9c0`; Light paper `#f5ecdc`, chrome `#e9dcc3`, ink `#2e2115`. Surfaces are warm umber and sand, never neutral grey.
- One spice hue in both modes (18 Dec): fills (buttons, switches, checkboxes, Light active rows) are `#ec8f4a` with dark ink (7.0:1 or more). Where the accent is text, Dark uses the spice itself and Light uses burnt sienna `#9a3f0c`, because spice is only 2:1 on sand.
- Active file, Icon Rail item, inspector tab and selected Settings row are solid fills: Dark deep rust `#7a3812` with `#fff4e2`, Light spice with ink.
- External links are desert sky (`#8fb3cf` Dark, `#2f5f82` Light); inline code is dune gold (`#d8b26e`, `#74500f`); internal links and tags take the accent.
- Type (18 Dec): Michroma, a wide monumental face, for the note title (uppercase, tracked), h1–h3, panel titles (small uppercase, wide tracking) and Settings titles, at weight 400 only (never synthesized bold). Jost for interface, reading and editing text and for h4–h6. IBM Plex Mono for code. All SIL OFL 1.1 with licence texts in `assets/fonts/`; Jost is instanced from its variable font at 400, 500 and 700 plus italics.
- Every corner is square, radius 0 (18 Dec): all radius tokens 0, one `border-radius: 0 !important` rule, and the active tab's corner-curve pseudo-elements hidden.
- No accent edge bars: active states are fills, pane rules are 1px structural hairlines (`#3d3024` Dark, `#cbb68f` Light).
- The horizontal rule is a sun on the horizon: a spice line fading in from both ends, broken in the middle by a small spice disc.
- Analog print details (18 Dec): quotes are italic with a narrow engraved strip of spice hatching at the left and no tint; tables are ruled like a ledger (ink rule above and below, a double rule under the uppercase header, no vertical rules); tags are stamped (transparent with a spice outline). Callouts stay tinted.
- The fonts stay Michroma, Jost and IBM Plex Mono (18 Dec): analog serif faces (carved capitals, calligraphic book serif) were tried and rejected. The analog feel comes from the icons and the print details, not the type.
- Selection is spice at 30% (Dark) / 36% (Light); the `==highlight==` colour is deep rust in Dark and pale wheat in Light, distinct from selection.
- Tooltips: a near-black chip with a spice keycap in both modes (`--tooltip-*` set in both appearance blocks).
- The theme ships its own icon for every system icon id, registered in `config.json`; `-active` variants only for bookmarks, home, data-hub and panels-menu. Icon language (18 Dec, hand-inked): 24px grid, 1.6 stroke, round caps and joins like a pen nib, straight strokes drawn with a slight hand-made bow, square containers, one band of settled sand under a single dune curve in each main body rendered as engraved 45° hatching (cross-hatched when active), circles kept as sun discs, a horizon (dune curve and sun) for places and appearance. Plugin rail icons belong to their plugins and are not themed. The icons are generated: square-cut sources and the ink converter live outside this repository; never hand-edit the inked files, redraw the source and reconvert. Icons with digits or detail must stay legible at 16px (no circle around `15`, no detail inside the reset-zoom lens).
- Every Light and Dark text pair stays at least 4.5:1 and every control border at least 3:1; recheck both modes after any colour change (`contrast.py` in the lane).
- Everything bundled is redistributable: theme code and artwork are MIT; fonts are OFL.
- Public files name no film, book, studio, character, other application, theme or author: describe the look, never its origin.
- Nothing copyrighted enters the repository: CSS written from scratch in Valley tokens, icons drawn new, no film artwork, logo, typeface or wording; gallery screenshots show only synthetic content.
