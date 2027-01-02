# SUBCon - Connecting People

A personal idea of what a good Surabaya could look like, drawn as a metro map: https://5017231052.github.io/surabaya-metro-map/

SUB is Surabaya's airport code, and Con is short for connection. This is not an official plan. No government office, operator or developer is behind it.

## The idea

- **KRL** runs on the railway that exists today: Red, Green, Brown, Harbour and Gresik.
- **MRT** is new high-capacity metro: Blue (East to West, underground) and Yellow (Madura to Juanda Airport: over the Suramadu bridge, under Jalan Kedung Cowek, elevated along the MERR road).
- **LRT** is new light rail: Orange (Joyoboyo to Pasar Turi, underground from Pasar Kembang north) and Silver (Waru to Juanda Airport, nonstop).
- Lines of different systems share a station where they meet, or a covered bridge or underground passage joins them.
- Stations close to a mall, market, school, campus, hospital, office or government building get their own covered bridge or underground passage.

## Using the map

The site is for looking and clicking. There is nothing to edit.

- Switch between the street map and the metro map.
- Choose a system or a line at the bottom, then a station.
- Click a station, a connected building or a bus route for details.
- **Layers** shows bridges, buses, planned BRT, 800 m circles, population, walkability and buildings near the tracks.
- The menu holds the purpose of the map, the lists of lines and connections, bus information and sources.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | The whole site |
| `network.geojson` | Lines, stations, bridges, passages and connected buildings |
| `transit.geojson` | Current bus routes and stops, planned BRT |
| `cells.json` | Residents, walkability and distance to a bus stop, per 250 m cell |
| `rail.json` | Buildings near the tracks and closed halts |
| `city.json` | Streets, tracks, rivers and place names |

Open it through a web server (`python3 -m http.server`), because browsers block data files on `file://` pages.

## Sources and limits

- Streets, tracks and buildings: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) and [Overture Maps](https://docs.overturemaps.org/attribution/).
- Bus routes and hours: [Klacak](https://klacak.id/), December 2026.
- The west to east corridor and the airport line start from published ideas, linked in the site menu. Stops, tunnels and connectors are suggestions. No building owner has been asked.
- Costs are rough: Rp0.86 trillion per km elevated and Rp4.36 trillion per km underground, without trains, land or walkways.
