# Changelog

All changes to Digital Diwali, newest first.

## 1.2.1 — 2026-11-16
### Fixed
- **Sparks no longer cover the cracker's base.** The longer motion streaks reached back past the point where each spark was born, so new sparks drew lines down into the cracker body. Each streak is now capped at the distance the spark has really flown (`bx`/`by` remember its birth point).
- Sparks that fall back onto a standing cracker now go out on its casing instead of being drawn in front of it.

## 1.2.0 — 2026-11-16
### Changed: more realistic firecrackers
- **Crackers look round, not flat.** Every cracker picture gets a shading layer: dark edges and a shine a third of the way across, like light on a paper tube. A faint paper-grain texture and a soft shadow on the ground are added too. This happens automatically in `svgFor()`, so crackers you add yourself get it as well.
- **Sparks behave like burning metal.** Gold and orange sparks start almost white-hot and cool to deep orange as they fly. Coloured sparks keep their colour.
- **Motion streaks.** Each spark draws a streak about 2.4 times its movement per frame, so fast sparks leave longer trails, the way the eye sees them.
- **Sparks bounce off the floor.** Heavy sparks from fountains, bombs and rocket launches hit the ground (the top of the tray), bounce a little, skitter sideways and burn out sooner.
- **Real paper scraps.** Atom Bomb, Sutli Bomb and Ladi bangs throw torn red, cream and charred paper. The scraps tumble and flip, flutter side to side, drift with the breeze and settle on the floor. Some keep a glowing ember for a moment. New function `paper()`.
- **A gentle breeze.** Smoke and paper drift with a slowly changing wind.

### Added
- `CHANGELOG.md` and `PROJECT_OVERVIEW.md`.

## 1.1.1 — 2026-11-05
- Added the Google Search Console verification tag.

## 1.1.0 — 2026-11-05
- Renamed from Diwali Dhamaka to **Digital Diwali**. Added share buttons (X, LinkedIn, Instagram) and SEO files (`og-image.png`, `robots.txt`, `sitemap.xml`, Open Graph and JSON-LD tags).

## 1.0.0 — 2026-11-05
- First version: digital firecrackers (Anar, Rainbow, Rocket, Roman Candle, Atom Bomb, Sutli Bomb, Chakri, Ladi, Pyro Stick) under a starry village sky, a live AQI card, a noise meter, generated sounds and a sparkler cursor.
