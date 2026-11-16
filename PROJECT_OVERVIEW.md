# Project Overview: Digital Diwali

Celebrate Diwali with digital firecrackers: no smoke, no noise complaints. Pick a cracker, light its fuse with the sparkler cursor, and watch the AQI and noise meters react.
**Live:** https://dhruvb-cloud.github.io/Digital-Diwali/

## Languages and tools
| Tool | Version | Used for |
|---|---|---|
| HTML, CSS, JavaScript | plain, no framework, no build step | The whole site, in one `index.html` |
| Canvas 2D API | built into browsers | Sky, sparks, smoke, paper scraps, glows |
| SVG | built into browsers | Cracker pictures, with shared shading and paper-grain definitions |
| Web Audio API | built into browsers | Every sound is generated in code (no audio files) |
| Open-Meteo Air Quality API | free, no key | The real AQI for the visitor's location (falls back to Delhi) |
| GitHub Pages | n/a | Hosting |

## Architecture and design
- **One file, many sections.** `index.html` holds the page, styles and script. The script is split into numbered sections: 1 cracker list, 2 helpers, 3 sound, 4 sky, 5 tray, 6 game state and pointer, 7 particles, 8 firework shells, 9 behaviour presets, then the frame loop, AQI, noise and sharing.
- **Data-driven crackers.** `CRACKERS` is a list of plain objects (name, type, pollution, options, SVG art). A **preset** per `type` (`fountain`, `rocket`, `bomb`, `spinner`, `string`, `candle`, `pyro`, `custom`) decides its behaviour, so a new cracker is one new list entry.
- **Particle system.** One array holds every spark, smoke puff and paper scrap. Each frame moves them with gravity and air drag (and the breeze, for smoke and paper). Sparks bounce off the floor, then everything is drawn. Additive blending makes sparks glow. A `lite` mode drops about half the sparks on slow devices.
- **Realism details (v1.2).** The cracker art gets a shading copy blended with `soft-light`, plus a paper-grain filter. Hot sparks cool from white to orange, sparks streak in proportion to their speed (never further back than where they were born), sparks landing on a standing cracker go out on it, and paper scraps tumble with flutter and land on the floor.
- **Accessibility and safety.** Calm mode (and `prefers-reduced-motion`) dims flashes and switches off screen shake. Flashes are capped in brightness and rate.

## Folder structure
```
Digital-Diwali/
├── index.html          The whole app: page, styles and script
├── og-image.png        1200x630 preview picture for link sharing
├── robots.txt          Instructions for search engines
├── sitemap.xml         Page list for search engines
├── README.md           Short readme (how to add your own cracker)
├── CHANGELOG.md        Version history
└── PROJECT_OVERVIEW.md This file
```

## How to run
Open `index.html` in a browser, or serve the folder so the AQI lookup works:
```bash
cd /run/media/tipsy/DATA/Projects/github-repos/Digital-Diwali
python3 -m http.server 8000   # then open http://localhost:8000
```
Going live = commit and push to `main`. GitHub Pages publishes it.
