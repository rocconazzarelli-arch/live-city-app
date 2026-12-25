<a href="https://rocconazzarelli-arch.github.io/live-city-app/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/cover-dark.webp"><img src="docs/cover-light.webp" alt="A 3D map of Milan over a whole day: the crowded areas glow and fade as the hours pass" width="100%"></picture></a>

# Live City, the web demo

A 3D map of Milan that shows where people gather, hour by hour.

**[Open the demo](https://rocconazzarelli-arch.github.io/live-city-app/)**, best on a phone. Nothing to install and no account: tap *Share*, then
*Add to Home Screen*, to use it like an app.

| The city at a glance | The busiest zones | One zone in 3D |
|---|---|---|
| ![Map of Milan with the crowded areas at 19:30](docs/map.webp) | ![Ranking of the busiest zones](docs/ranking.webp) | ![The Darsena in 3D, with its crowd over the day](docs/zone.webp) |

> **The crowd is simulated.** The demo does not use real people's positions, and it stores nothing about who opens it.

## What you can do

- Drag the slider to move through the day, or choose another day of the week.
- Filter by aperitivo, food or nightlife.
- Tap a zone to fly into it in 3D and read its day as a chart.
- Switch between crowded zones and places, and between the flat and the 3D view.

## How it works

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/how-dark.svg"><img src="docs/how-light.svg" alt="Four places of Milan with their crowd over the day; at 19:00 each spreads its crowd on a grid, the grid is smoothed and coloured, then the hours pass and the busy areas move across the city" width="100%"></picture>

- **The crowd comes from the real app.** The demo runs the same engine as [Live City](https://github.com/rocconazzarelli-arch/Live-City), the iPhone app,
  compiled for the browser. It runs in a Web Worker, so the map stays smooth while the next hour is computed.
- **The map** is drawn by [MapLibre GL JS](https://maplibre.org) with a style made for this demo, on
  [OpenFreeMap](https://openfreemap.org) tiles and © [OpenStreetMap](https://www.openstreetmap.org/copyright) data. The iPhone app
  uses Apple Maps instead, so the two look alike but are not identical.

## Build

The files in this folder are ready to be served as they are. To rebuild them, keep a copy of the Live City app next to
this folder:

```bash
npm install
LIVE_CITY_APP=../Live-City node build.mjs
```

| Path | Contents |
|---|---|
| `src/main.ts` | Interface, map and heat layer |
| `src/map-style.ts` | The map style |
| `src/worker.ts` | The crowd engine, off the main thread |
| `app.js`, `worker.js` | The built files |
| `vendor/` | MapLibre GL JS 6.22, with its licence |

## Author

Rocco Nazzarelli, MSc student in Computer Science and Engineering (Artificial Intelligence) at Politecnico di Milano.
