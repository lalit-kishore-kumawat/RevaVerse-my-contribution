# RevaVerse — My Contribution

This repository contains my part of **RevaVerse**, a campus route finder for REVA University built by our team. RevaVerse finds the shortest walking route between places on campus and shows the distance, walking time and step-by-step directions on a real map.

**Live app:** https://revaverse-blue.vercel.app
**Full team project:** https://github.com/jtr-0901/RevaVerse

## My role

Data & Utilities Developer — Lalit Kishore Kumawat (R25EA116)

I built the campus network data, TypeScript types and Haversine distance utilities that every route in the app is calculated from.

## Files in this repository

- `src/types/campus.ts` — TypeScript types for stations, lines and routes
- `src/data/campusNetwork.ts` — campus network data: stations, the 4 metro-style lines, walkway connections and coordinates
- `src/utils/distance.ts` — Haversine distance calculation between coordinates, including walkway bend points, and walking-time conversion at 1.3 m/s
- `src/utils/distance.test.ts` — unit tests for the distance and walking-time calculations

## How the distance works

Each station has real latitude and longitude coordinates. The Haversine formula converts the coordinates of two points into the actual distance between them on the Earth's surface, in metres. Where a walkway bends, the distance of each small section is calculated and added together, so the result is the real walking distance. Walking time is then distance divided by walking speed (1.3 m/s).

The team route finder uses these distances with Dijkstra's algorithm to find the fastest route between two stations.
