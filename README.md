# The Four Seasons at Crab Pixel Beach

An interactive 192×108 pixel-art beach drawn on a single `<canvas>`. The sun, palm tree, sand and crabs stay put while the year moves through them: spring petals, a bright summer, golden autumn leaves and a snowy winter.

**Live demo:** https://aeiouyok.github.io/The-Four-Seasons-at-Crab-Pixel-Beach/

Built with assistance from Claude and GitHub Copilot.

## Features

- **Four seasons, one scene.** Sky, sea, sand, palm colours, sun height, crab count and weather particles blend smoothly between seasons.
- **Day and night.** The sun and moon cross the sky, stars appear after dusk and the whole scene darkens. A full day takes 60 seconds.
- **Ambient sound (off by default).** Waves, seasonal wind and night crickets, all synthesized with the Web Audio API. No audio files.
- **Wandering crabs.** They pause, wave their claws and fade in or out with the season.
- **Accessible.** Keyboard-operable controls, live-region announcements, a descriptive canvas label and `prefers-reduced-motion` support (static scene, no auto-switching).
- **Light on resources.** Animation pauses when the tab is hidden or the canvas is off-screen.

## Controls

| Control | What it does |
| --- | --- |
| Spring / Summer / Autumn / Winter | Jump to a season (it eases there, taking the shorter way round the year) |
| Auto-switch | Move to the next season every 9 seconds |
| Day cycle | Start or stop the day and night cycle |
| Time slider | Set the time of day by hand (pauses the cycle) |
| Sound | Toggle ambient audio |

## Run locally

It is a single static file with no build step.

```bash
git clone https://github.com/AeiouyOK/The-Four-Seasons-at-Crab-Pixel-Beach.git
cd The-Four-Seasons-at-Crab-Pixel-Beach
python3 -m http.server 8000   # or just open index.html
```

## How it works

- The canvas is 192×108 and scaled up with `image-rendering: pixelated`, so every drawn rectangle becomes a crisp pixel block.
- `seasons[]` holds one keyframe per season (colours and numbers such as sun position, crab count, snow). `interpolateSeason()` blends two neighbours using a single eased amount.
- `seasonPhase` is the position in the year (0 spring, 1 summer, 2 autumn, 3 winter). It eases toward `destinationPhase`.
- `dayTime` (0 to 1, noon at 0.5) drives the sun and moon arcs, the stars and a dark overlay.
- Particles (petals, leaves, snow) come from a seeded random generator, so the scene looks the same on every load.

## Customising

- Change colours or behaviour per season by editing the objects in `seasons[]`.
- Change the auto-switch delay in `resetAutoTimer()` (9000 ms) and the day length in `animate()` (`elapsed / 60`).
- Add a new particle type by creating a seeded array like `petals` and drawing it at the end of `renderScene()`.

## Notes

- The pixel font (Press Start 2P) loads from Google Fonts. If it is blocked, the page falls back to a monospace font.
- Browsers only allow audio after a click, which is why Sound starts off.
