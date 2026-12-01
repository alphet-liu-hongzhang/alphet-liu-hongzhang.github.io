# alphet-liu-hongzhang.github.io

Bright daylight paper-notebook personal homepage blended with original plush stationery character stickers and saturated flat color blocks, hosted on GitHub Pages at <https://alphet-liu-hongzhang.github.io>.

Currently set to a clean `Draft` template with placeholder content ready to fill in.

## Structure

Plain HTML and CSS — zero build step, single flat page, anchor-only index tabs, zero JavaScript, and all visual assets stored locally under `assets/`:

- `index.html` — Single-page layout (`Draft` title, sticker guide bar, Pinned Notes, About & Checklist, Timeline, Notable Projects, Selected Publications, Contact & Links).
- `styles.css` — Bright daylight paper-notebook system combined with saturated cobalt blue / clover green / marigold / lavender / coral color blocks and chunky rounded display type (`Fredoka`). Interactions stay CSS-only: sticky index tabs that highlight the current section (`scroll-target-group` + `:target-current`, falling back to a static first tab), a highlighter swipe on the section you jump to, whole-card click targets, pressed states, and a gentle scroll-driven reveal that is skipped when reduced motion is requested.
- `assets/` — Original self-contained local assets:
  - Original plush stationery character stickers: `char-eraser.svg` (cobalt), `char-pencil.svg` (clover), `char-sticky.svg` (marigold), `char-clip.svg` (lavender)
  - Color-block draft placeholders: `portrait-placeholder-plush.svg`, `card-placeholder-blue.svg`, `card-placeholder-green.svg`, `card-placeholder-amber.svg`, `card-placeholder-lavender.svg`
  - Notebook paper motifs: `monogram-hl.svg`, `scribble-underline.svg`, `circled-accent.svg`, `doodle-arrow.svg`, `paper-fiber.svg`, `coffee-ring.svg`
  - Preserved earlier assets: `avatar.jpg`, `portrait-placeholder.svg`, `sketch-*.svg`
- `.nojekyll` — Serves static files directly on GitHub Pages.
