# Tap Hero

A mobile-friendly rhythm game in the browser. Notes fall in four lanes; tap or hold in time with the track.

**Play:** [kennethteh90.github.io/guitar-hero](https://kennethteh90.github.io/guitar-hero/)

Built with [Phaser 3](https://phaser.io/) and Vite. Supports multi-touch, generated charts, and a song-select / results loop.

## Local development

```bash
npm ci
npm run dev
```

```bash
npm run build    # production build into dist/
npm run preview
```

Pushes to `main` deploy `dist/` to GitHub Pages.

## Layout

| Path | Purpose |
| --- | --- |
| `src/scenes/` | Boot, menu, song select, gameplay, results |
| `src/systems/` | Audio sync, beat detection, chart, input, score |
| `src/objects/` | Lanes, notes, hold notes, hit effects |
| `src/utils/` | Chart generation, difficulty filter, responsive layout |
