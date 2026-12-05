TRISTAN SURAJBALI — HARDWARE PORTFOLIO

Open index.html in a browser to preview the site locally.

FILES
- index.html      Home page
- pdc.html        PDC Rev C case study
- lighting.html   Lighting board debugging case study
- fan.html        Temperature-Controlled Fan case study (photos pending — see below)
- styles.css      All styling (single stylesheet, CSS variables at the top)
- script.js       Image zoom/lightbox behavior (click any schematic/photo to enlarge)
- assets/         Photos, renders, and schematic exports

DESIGN NOTES
The layout borrows structural conventions from your actual Altium sheets —
title blocks, sheet numbers, revision tables, spec tables — instead of
generic startup-template cards. Fonts (Space Grotesk / IBM Plex Sans / IBM
Plex Mono) load from Google Fonts via <link> tags in each HTML file, so an
internet connection is needed for them to render as intended; otherwise the
page falls back gracefully to system fonts.

BEFORE PUBLISHING
1. The homepage and footer link to the included resume.pdf.
2. LinkedIn is already wired up to https://www.linkedin.com/in/tristan-surajbali/
   Contact email is tsurajbali@wisc.edu everywhere (swap it if you'd rather
   use a personal address).
3. GitHub isn't currently linked anywhere — say the word if you want a
   GitHub button added (e.g. in the nav or footer).
4. The PDC page uses Rev C renders and diagrams from the design reviews.
5. fan.html now shows your real Logic and Power schematic sheets (full
   sheets plus focused crops for each subsystem — input protection, buck/LDO
   regulation, I2C temp sensing, MOSFET drive, and SWD/debug). What's still
   pending is physical: PCB layout, assembled board photos, bench bring-up
   photos, and an oscilloscope capture (FIG. 09–12), shown as dashed
   "PENDING" placeholders. Once you have those, drop them in assets/ and
   replace each `<div class="pd-figure pending">...</div>` block with a
   normal `<div class="pd-figure"><img data-zoom src="assets/your-file.jpg"
   alt="..."/><div class="pd-caption">...</div></div>`, matching the pattern
   used everywhere else on that page.
6. Confirm Badger Solar Racing is fine with the schematic/layout images
   being public, and double check the FSGP 2026 / ASC stats are worded the
   way your team would want them represented publicly.
7. Personal address and phone number from your resume were intentionally
   left off the public site — only email and LinkedIn are exposed. Say the
   word if you'd like a phone number listed too.

DEPLOYMENT
Free and simple: GitHub Pages.
1. Create a GitHub repo (e.g. `tristan-portfolio`).
2. Push these files to the repo root (or a `/docs` folder).
3. In repo Settings → Pages, set the source to that branch/folder.
4. Your site will be live at https://<username>.github.io/<repo-name>/

Netlify and Vercel also work by just dragging this folder into their
dashboard — no build step needed since this is plain HTML/CSS/JS.
