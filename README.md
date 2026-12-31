# Surabaya metro map

An editable map of a possible metro network for Surabaya. It runs in the browser with no server code and no API key.

## Put it online
1. Upload all the files to the root of a public GitHub repository.
2. Open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.

To run it on a computer: `python3 -m http.server`, then open http://localhost:8000. Opening `index.html` directly as a file will not load the data.

## Edit the network
Tap a stop to rename it, or to make the next section elevated or underground. Edits are saved in your own browser. To make them the public version, press **Export** and replace `network.geojson` in the repository.

**Metro view** draws the same network as a clean diagram, with every section at 0, 45 or 90 degrees. It redraws itself from your edits. Drop a stop on another line's stop to make one shared interchange, like Gubeng.

**Existing track:** five suggested services use the freight, depot and main lines, so every running line in the city has a stop. Yellow stops are closed halts or stations without passenger trains today.

**Buildings near the tracks** is a layer with buildings up to 6 m and up to 15 m from the centre of a running track. Outlines come from OpenStreetMap, Google Open Buildings and Microsoft through Overture Maps. They do not show ownership, legality or use.

| File | Content |
|---|---|
| `index.html` | The whole app |
| `network.geojson` | Lines and stops. Opens in QGIS |
| `transit.geojson` | 20 current bus routes, about 1,180 stops and terminals, planned BRT, ideas for the next line |
| `cells.json` | 250 m cells: people per km², walkability, distance to a current bus stop |
| `rail.json` | Buildings near the tracks and halts left closed |
| `city.json` | Every mapped street, railway track, river and park (about 4 MB) |
| `build.json` | Room between buildings and chance of underground, every 50 m along the lines |

## What is real and what is assumed
- **SRRL phase 1:** real track and stations from OpenStreetMap. Pasar Turi to Sidoarjo measures 27.2 km. Phase 1A is Gubeng to Sidoarjo, about 22 km of that.
- **URTS Unesa-ITS:** a suggestion. The line follows existing roads. The 15 stops were placed by residents within a real 800 m walk, places people visit, and spacing by density. The published option is 18.8 km, elevated, with 14 stations. This one is about 20 km. Its Gubeng stop shares the SRRL station point.
- **Residents near a stop:** an estimate that updates as you drag. It was within about 13% (median) of a full street-network count.
- **Bus routes and stops:** the 18 city routes, their hours and which stops they serve follow Klacak (klacak.id) as of December 2026. The lines are traced again on OSM streets, so they can differ slightly from the real route. Most stop positions are from OSM. About 125 stops missing there are placed on the nearest street of their route. The two Trans Jatim routes are from OSM.
- **Far from a bus stop:** walking distance along streets to a stop on a current route. It is an estimate.
- **Planned BRT:** drawn along the streets named in the news. The route, stations and cost are not final. Phase 2 to Tanjung Perak has no published route, so it is not drawn.
- **Google Maps:** links only, which open Google Maps at a stop or for a trip. No Google data is stored here.
- **Existing railway:** real tracks from OSM. Black and white is the main line, thin grey is sidings and yards, dotted is unused track.
- **Elevated or underground:** a rough estimate, not a real probability. Each point starts at 5%, because the published plan is fully elevated. It gains 45 points if buildings stand less than 18 m apart, 25 points under 25 m, 10 points under 32 m, and 20 points on Raya Darmo for its historic street view. Values are then averaged over about 300 m. Buildings missing from OSM make a street look wider than it is.
- **Cost:** Rp0.86 trillion per km elevated (published URTS average) and Rp4.36 trillion per km underground (MRT Jakarta phase 2A).
- **800 m circles:** straight-line distance. The real walking area is smaller.
- Gaps are flagged by density: 0.8 to 1.3 km above 18,000 people per km², 1.1 to 1.8 km above 10,000, and 1.6 to 2.7 km below that.

## Sources
- Map data © OpenStreetMap contributors, ODbL: https://www.openstreetmap.org/copyright
- Population: city civil registry 2023 (Disdukcapil Surabaya) spread with WorldPop 2025, CC BY 4.0: https://www.worldpop.org
- City bus routes: Klacak by DoubleA4, https://klacak.id/ and https://github.com/DoubleA4/busmapsby
- Bus stops: OpenStreetMap through Overture Maps, release 2026-12-16
- BRT plan: https://regional.bisnis.com/read/20261023/532/2015188/proyek-bus-rapid-transit-surabaya-raya-akan-melintasi-jalur-khusus and https://www.mediasuararakyatindonesia.id/2026/10/brt-surabaya-raya-dirancang-miliki.html
- Bus network: https://www.detik.com/jatim/berita/d-8605756/integrasi-angkutan-umum-surabaya-dari-ketinggalan-menuju-transformasi/amp, https://en.wikipedia.org/wiki/Trans_Jatim
- URTS options: https://regional.bisnis.com/read/20261211/532/2028684/adu-cepat-dua-proyek-transportasi-rel-surabaya-raya
- SRRL phases: https://www.cnbcindonesia.com/news/20260227194614-4-714693/surabaya-bakal-punya-krl-ini-bocoran-rute-dan-proyeknya
- Underground cost: https://ekonomi.bisnis.com/read/20251113/98/1928468/begini-progres-mrt-bundaran-hi-kota-telan-biaya-rp436-triliunkm/2
- Libraries: Leaflet 1.9.4, Leaflet-Geoman Free 2.20.9
