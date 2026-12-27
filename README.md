# Laminated Windshield & Ceramic Shatter Lab (Vanilla HTML5 Canvas + Web Audio)

Zero-dependency, MIT-licensed interactive HTML5 Canvas & Web Audio laboratory demonstrating **laminated auto safety-glass spiderweb cracking**, **concentric PVB fracture rings**, **gravity-driven porcelain shards**, and **zero-asset procedural impact SFX** — all in a single standalone file (~14 KB, 60 FPS on desktop & mobile).

- **Live Demo (GitHub Pages):** https://yhlzluo.github.io/laminated-windshield-shatter-demo/
- **Full 54-Toy Interactive Collection (VentNow):** https://ventnow.top/
- **Full Car Windshield Smasher (4 weapons + wipers + hazard lights):** https://ventnow.top/tools/windshield-smash/
- **Full Ceramic Vase & Mug Smasher (Ming porcelain / Terracotta / Coffee Mug):** https://ventnow.top/tools/ceramic-vase-smash/

## What This Lab Demonstrates

1. **Procedural Laminated Safety Glass Fracture**:
   - Generates irregular concentric impact rings plus randomized radial fracture lines with secondary angled crack branches and dual-pass white/cyan depth strokes.
   - Simulates windshield structural integrity with automatic cave-in at 0% integrity and 80+ tumbling glass shards.
2. **Ceramic Shard Gravity & Floor Accumulation**:
   - Interactive Ming porcelain mode spawns glazed shards with damped floor bounce (`e = 0.34`) that settle and pile up at 60 FPS (ring-buffered at 140 shards).
3. **Zero-Asset Procedural Web Audio SFX**:
   - Combines a low-frequency triangle thud oscillator (`175 Hz -> 38 Hz`), bandpass-filtered exponential white-noise crackle (`2400–4200 Hz`), and high-Q ceramic sine partials (`1420 / 2180 / 3290 Hz`) with zero external MP3/WAV files.

## Run Locally

Open `index.html` directly in any modern browser — no bundler, no `npm install`, no server required.

## Related Open-Source Demos

- [browser-physics-smash-demo](https://github.com/yhlzluo/browser-physics-smash-demo) — Matter.js wrecking ball & neon bottle shatter demo
- [canvas-screen-crack-and-clicker-demo](https://github.com/yhlzluo/canvas-screen-crack-and-clicker-demo) — OLED ink bleed, RGB dead-pixel glitch bars & CPS overdrive demo
- [VentNow Virtual Rage Room (54 zero-signup browser toys)](https://ventnow.top/)

## License

MIT
