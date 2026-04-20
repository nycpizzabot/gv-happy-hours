# 🍸 GV Happy Hours — Greenwich Village, NYC

Map of the best happy hour spots in Greenwich Village, Manhattan with location-based proximity.

## Features

- **Interactive Map** — Leaflet.js map with dark CARTO tiles centered on Greenwich Village
- **15 Happy Hour Spots** — Curated from local NYC guides
- **Proximity Sorting** — Enable your device location to sort spots by distance
- **Spot Details** — Address, hours, deals, description, and distance for each spot
- **Live Location** — Shows your position on the map with a 300m radius indicator
- **Responsive** — Works on mobile and desktop

## Tech Stack

- **HTML5 + CSS3 + Vanilla JS** — No build step required
- **Leaflet.js** — Open-source map library (CDN)
- **GeoJSON data** — `data/happy-hours.json` powers all spots

## How to Run

Simply serve the project directory (any static server works):

```bash
# Python
python -m http.server 8080

# Node
npx serve .

# Then open http://localhost:8080
```

## Data

Each spot in `data/happy-hours.json` contains:
- `id`, `name`, `address`
- `lat`, `lng` (WGS84)
- `hours`, `deals[]`, `description`
- `phone`, `instagram`

## TODO

- [ ] Deploy to GitHub Pages
- [ ] Add OpenStreetMap tiles as fallback
- [ ] Directions link to each spot (Google Maps / Apple Maps)
- [ ] Filter by deal type / price range
- [ ] Add photos for each spot