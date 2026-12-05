# TREEMAP

Foraging map of street and park trees, plain HTML and JavaScript, used mostly on a phone.
Live: https://pascalconsultingltd-cell.github.io/TREEMAP/

Three cities, switched with the London / Barcelone / Nice toggle (or `?city=bcn`, `?city=nice`):

| City | Centre | Radius | Trees |
|---|---|---|---|
| London | NW5 2TE (51.548553, -0.130711) | 2 km | 23,456 |
| Barcelona | Carrer del Comte Borrell 84 | 1 km | 9,172 |
| Nice | Place de la Libération | 1 km | 3,672 |

## Features
- Legend: species (EN / FR names), search, Adam's favourites, sorting, filters (edible, leaf, bees, sex, toxic), colour modes (height, trunk, any filter).
- Tree panel: photos by season, close-ups (leaf, flower, fruit, bark, plate), own photos, details, route from home, recipe ideas.
- Foraging walks (30 min / 1 h, with selection, in season), saved walks, share links, guided walk mode with voice.
- 🧭 Nearest tree of one species (arrow follows the compass), + for the next height up. 📏 Tallest of the trees shown.
- 🔊 Sound: says each tree within 10 m, once, and opens its photos full screen, leaf first.
- Phones: bottom sheet, 📍 location that follows you, long press on a tree or a legend row for one species.
- Offline: `sw.js` keeps the city you open and the photos of its trees on the device (London about 50 MB, Barcelona 35, Nice 16); another city is stored the first time you open it. Interface in FR or EN.

## Files
- `index.html`: the whole app. Leaflet draws our own basemap from `basemap*.js` (no tile servers) and the trees on canvas.
- `trees*.js`: `CENTRE`, `RADIUS_M`, `HOME`, `TREES` per city. `basemap*.js`: OSM streets, rail, parks, water, buildings.
- `photos/` + `photos.js`: Wikimedia Commons photos (500 px) per legend group, picked by hand; credits in `photos.js`. Empty seasons reuse the nearest one. Old public-domain botanical plates under `plate`; the credit names the plate's species, which can differ from the tree on the map.
- `mine/`: our own photos (1200 px, `<Group>_<n>_<date>.jpg`), in `photos.js` as `mine1`, `mine2`... with their date; shown under 📷 My photos on every tree of that kind.
- `recipes.js`: recipe names per plant from urbanivore.fr. Names only, no links, photos or recipe text.
- `sw.js`, `manifest.webmanifest`, `icon*`: installable, offline.

## Regenerating data
Python: `C:/Users/sebas/Anaconda3/python.exe <script>`. After regenerating any data file, bump `V` in `index.html` so browsers reload it.

- `fetch_trees.py` → `trees.js`. GLA Public Realm Trees API (`https://apps.london.gov.uk/api/tables/public-realm-trees-2026/trees`, PostgREST; answers curl, returns 403 to Python urllib). Boroughs Camden, Islington, Westminster; Haringey is fetched too but has none within 2 km.
- `fetch_trees_bcn.py` → `trees_bcn.js`. Open Data BCN street, zone and park trees (CC BY 4.0). No height, canopy or girth in this data.
- `fetch_trees_nice.py` → `trees_nice.js`. See Nice below.
- `fetch_basemap.py` → `basemap.js` (London, 2.3 km). Others, 1.3 km: `python fetch_basemap.py 41.3800475 2.1594943 basemap_bcn.js`, `python fetch_basemap.py 43.7104022 7.2621427 basemap_nice.js`. Overpass mirror maps.mail.ru (overpass-api.de returns 406 to curl).
- `fetch_recipes.py` → `recipes.js`.

## Data caveats
- London heights have typos (an 18 m apple with a 3 m crown): 📏 Tallest skips trees whose crown or trunk contradicts their height.
- Legend colours never change once given: new groups get fixed colours (`SPECIAL`, `COLOUR`), the palette ranks stay.

## Nice
Official open data (Licence Ouverte) has positions and tree or palm, no species; `CODE_REF` is a street or site code and `SOUS_TYPE` is undocumented. `fetch_trees_nice.py` shows those trees as unknown species, and takes species from GBIF sightings (iNaturalist and Pl@ntNet, CC BY and CC BY-NC) within 1 km of Place de la Libération: 30 m accuracy or better, trees and shrubs from any source, edible herbs only when confirmed by people. Not an inventory, and most identifications come from software: check before eating.
