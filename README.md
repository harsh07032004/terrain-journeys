# Terrain journeys

Two 3D journeys over real land, drawn live in the browser with three.js.

**Live: https://harsh07032004.github.io/terrain-journeys/**

| | |
|---|---|
| [![Sardinia and Corsica](docs/islands.jpg)](https://harsh07032004.github.io/terrain-journeys/islands/) | [![Jharkhand by car](docs/jharkhand.jpg)](https://harsh07032004.github.io/terrain-journeys/jharkhand/) |
| [Sardinia and Corsica](https://harsh07032004.github.io/terrain-journeys/islands/): scroll to fly the length of both islands, and lower the sea by 120 meters until they join. | [Jharkhand by car](https://harsh07032004.github.io/terrain-journeys/jharkhand/): pick a place, watch the car leave Ranchi, and see the fare. In English and Hindi. |

## How it works

- **Real terrain.** `tools/land.mjs` downloads open elevation tiles and packs them into one small PNG: land height in the red channel, sea depth in the green. The page decodes it in a canvas and builds the mesh from it.
- **One scroll position, one camera.** Each text card on the islands page has a camera view. The scroll position between two cards becomes a blend between two views, so scrolling back plays the flight backwards.
- **A sea that moves.** The sea is a separate surface. Dropping it shows the real sea floor from the same height map, which is why the land bridge appears where it does.
- **Works on phones.** Smaller shadow maps and a lower pixel ratio on small or low-memory devices, no work while the page is hidden, and a still version for people who prefer reduced motion. The Jharkhand page falls back to a flat SVG map when WebGL is missing.

## Run it

```
npm install
npm run build
python -m http.server 8080
```

Then open http://localhost:8080.

## Layout

```
src/islands-scene.js     islands, monuments, coach, sea level
src/jharkhand-scene.js   hills, forest, roads, car, office
tools/land.mjs           elevation and colour download (needs ffmpeg)
islands/ jharkhand/      the two pages and their land data
js/                      built bundles
```

## Notes and credits

The monuments are simplified and the routes are drawn, not surveyed. Hill heights are raised so they read at this scale. The travel agency, cars and rates on the Jharkhand page are made up.

Elevation: Mapzen terrain tiles on AWS (SRTM, ETOPO1 and other public sources). Land colours: NASA Blue Marble. 3D: [three.js](https://threejs.org), MIT licence.
