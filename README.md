# Greenwich Village Happy Hours

A small map experiment for finding happy-hour spots around Greenwich Village. The point is not to build a universal nightlife database; it is to explore how a focused neighborhood dataset can become useful when it is paired with location and timing.

## What this explores

- Leaflet maps and CARTO tiles
- GeoJSON as a simple content/data layer
- Browser geolocation and distance sorting
- A mobile-friendly list/map relationship
- Presenting deals as inspectable data instead of a vague recommendation feed

The current dataset lives in `data/happy-hours.json`. It is curated demo data, so check a venue directly before relying on hours or deals.

## Run it

No build step is required:

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Next experiment

The useful next step would be freshness: an update workflow for hours and deals, plus clear labels when a listing has not been checked recently.
