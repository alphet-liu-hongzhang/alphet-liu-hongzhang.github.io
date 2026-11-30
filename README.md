# alphet-liu-hongzhang.github.io

Bright daylight paper-notebook personal homepage for **Hongzhang Liu** ([@Alphamasterliu](https://github.com/Alphamasterliu)), hosted on GitHub Pages at <https://alphet-liu-hongzhang.github.io>.

## Structure

Plain HTML and CSS — zero build step, single flat page, and all visual assets stored locally under `assets/`:

- `index.html` — Single-page notebook layout (Overview, Pinned Sticky Notes, About & Focus Checklist, Experience Timeline, Notable Projects, Selected Publications, Contact & Links). Search for `Placeholder` to fill in email, CV link, bio details, dates, and featured papers.
- `styles.css` — Bright daylight notebook design system (ruled blue lines, double red margin line, punched holes, pastel index tabs, washi tape, polaroid frame, ruled index cards, sticky notes, push-pin note, scissor-cutout coupon, rubber stamps).
- `assets/` — Self-contained local visual assets (no external image hotlinks):
  - `assets/avatar.jpg` — Hongzhang Liu's GitHub avatar
  - `assets/monogram-hl.svg` — Hand-drawn circular `HL` monogram
  - `assets/scribble-underline.svg` — Hand-drawn red-pen wavy underline
  - `assets/circled-accent.svg` — Hand-drawn red-pen circled stat oval
  - `assets/doodle-arrow.svg` — Hand-drawn curved margin arrow
  - `assets/paper-fiber.svg` — Subtle daylight paper grain pattern
  - `assets/coffee-ring.svg` — Delicate warm-latte watermark ring
  - `assets/sketch-chatdev.svg`, `assets/sketch-foundation-agents.svg`, `assets/sketch-self-evolving.svg`, `assets/sketch-stratlingo.svg` — Hand-drawn notebook diagrams for the four featured projects
- `.nojekyll` — Serves static files directly on GitHub Pages.

## Local Preview & Deploy

Open `index.html` directly or run `python3 -m http.server 8000`. Commit and push to `main` to publish via GitHub Pages.
