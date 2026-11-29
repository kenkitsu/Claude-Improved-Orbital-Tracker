# ASTRA-TRACK — live 3D satellite & space-debris tracker

A single-file web app (`index.html`) that shows every tracked object from CelesTrak on a 3D globe, propagated in real time with SGP4.

## Features

- **Live catalog**: active satellites plus the Fengyun-1C, Cosmos-2251, Iridium-33 and Cosmos-1408 debris clouds. Feeds for Starlink, GNSS, GEO, weather and recent launches. Data is cached for 2 h to respect CelesTrak's update cadence, with a mirror and a clearly labelled offline fallback.
- **Smooth at scale**: propagation for 20k+ objects runs in a Web Worker; the GPU draws them with a custom point shader.
- **Realistic Earth**: real sun position, day/night terminator, city lights, ocean glint and clouds.
- **Inspector**: altitude, speed, ground position, sunlit/eclipse state, TLE age, orbit, ground track (past and future), footprint and de-orbit Δv estimate.
- **Your location**: passes over you for the next 3 days (rise/set times, direction, max elevation, naked-eye visibility), live azimuth/elevation, and a list of what's overhead right now.
- **Close-approach screening**: screens the selected object against everything in its altitude band and lists miss distance, time and relative speed.
- **Breakup simulation**: generates fragments from the selected object's real state vector with random Δv; speed up time to watch the cloud spread.
- **Time control**: rewind/fast-forward up to 1 h/s, jump to any date, back to now.
- Search with keyboard navigation, shareable links (`#25544`), keyboard shortcuts (`?`), mobile layout.

## Running

Open `index.html` via any static host (GitHub Pages works). Some browsers block network requests from `file://`, so prefer `python3 -m http.server` for local use.

## Accuracy

TLE/SGP4 positions are good to roughly a kilometre near epoch and drift by kilometres per day. Screening results are indicative only; masses and coverage beams are illustrative.

Credits: [CelesTrak](https://celestrak.org) (element sets), [satellite.js](https://github.com/shashwatak/satellite-js) (SGP4), [three.js](https://threejs.org), NASA Blue/Black Marble imagery via [three-globe](https://github.com/vasturiano/three-globe).
