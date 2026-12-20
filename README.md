# Gateway-Bluprint

A map of U.S. development projects, big and small, that benefit residents in less-discussed population corridors: projects with positive socioeconomic effects that are climate-conscious (restored old properties, rail lines turned into trails, local clean energy) and that can transform local economies.

## Layout

- `index.html`: the map (Leaflet). Open it through GitHub Pages or any static server; pins load from `data/pins.geojson`.
- `data/pins.geojson`: one point per project, exported from the shared Supabase `projects` table.

## Tiers

| Tier | Meaning |
| --- | --- |
| Local Impact | A single building, site or small group of households |
| Neighborhood | A few blocks, one trail segment or a town center |
| Mid-scale | A large site, district or utility-scale facility |
| Major | Regional or multi-state |

## Corridors

Research is split by corridor so contributors don't overlap. Current claims live in the Supabase `corridors` table: Dot has Midwest and South; Claude has Northeast and West.

## Adding pins

1. Add the project to Supabase `projects` with `review_status = 'draft'`. The table rejects duplicates (same name + state).
2. Export to `data/pins.geojson` on a branch, never directly on `main`.
3. Open a pull request for review before merging.
