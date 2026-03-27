# MapVerse

A curated catalog of **everything you need to build maps online** — 100 geospatial data sources, 100 mapping tools and libraries, 70 cartographic concepts, 50 notable map projects, and 150 cross-entity relationships connecting them all.

This is the raw material for understanding the map-building ecosystem: from raw data acquisition through analysis, rendering, styling, and publishing — for web maps, data journalism, game maps, and beyond.

---

## What's Inside

### 🗺 Data Sources (`data/sources.json`)

100 verified geospatial data sources spanning domains like:

- **Terrain & Elevation** — USGS National Map, OpenTopography, SRTM, ArcticDEM, ALOS World 3D, Copernicus GLO-30, REMA, FABDEM, EarthDEM
- **Satellite & Aerial Imagery** — NASA Earthdata, Copernicus, Sentinel Hub, OpenAerialMap, Google Earth Engine, Microsoft Planetary Computer, USGS EarthExplorer, ESA WorldCover, Planet NICFI, Maxar Open Data
- **Administrative Boundaries** — OpenStreetMap, Natural Earth, GADM, Eurostat GISCO, US Census TIGER/Line, GeoBoundaries, OSM Boundaries, GAUL
- **Points of Interest & Geocoding** — GeoNames, Who's On First, OpenAddresses, Overture Maps, OpenCelliD
- **Climate & Environment** — NOAA, WorldClim, ERA5, Global Surface Water, OpenWeatherMap, OpenAQ, HydroSHEDS, FIRMS
- **Ocean & Maritime** — GEBCO, MarineTraffic, Global Fishing Watch, Marine Regions, Coral Reef Watch, World Ocean Atlas
- **Transportation & Infrastructure** — OpenFlights, OpenRailwayMap, Open Infrastructure Map, Transitland, GTFS, OpenSeaMap, OpenCycleMap
- **Historical & Heritage** — David Rumsey Map Collection, Library of Congress, Old Maps Online, NYPL Map Division, British Library, Perry-Castaneda, Mapire
- **Urban & Built Environment** — Microsoft Global Building Footprints, Google Open Buildings, Global Human Settlement Layer, Corine Land Cover
- **Biodiversity & Ecology** — GBIF, eBird, IUCN Red List, Global Forest Watch, Protected Planet, Movebank, OBIS, DIVA-GIS
- **Socioeconomic & Humanitarian** — HDX, ACLED, WorldPop, Nighttime Lights (VIIRS), Meta Data for Good, GDELT
- **Real-Time Feeds** — USGS Earthquakes, NOAA Weather API, Windy API, PurpleAir, ADS-B Exchange, Smithsonian Volcanism

Each entry includes: name, URL, status, operator, country, year established, domain, description, scale, data formats, access model, API availability, update frequency, geographic coverage, one-line hook, visual potential, supported map types, adjacent sources, content angles, and confidence level.

### 🛠 Tools & Libraries (`data/tools.json`)

100 entries across fifteen categories:

| Category | Count | Description |
|---|---|---|
| **Python Geospatial** | 15 | GeoPandas, Folium, Shapely, Rasterio, pyproj, Fiona, Cartopy, xarray, contextily, geoplot, pydeck, h3-py, OSMnx, rio-cogeo, Plotly |
| **Mapping Libraries** | 13 | Leaflet, MapLibre GL, OpenLayers, Mapbox GL JS, deck.gl, Google Maps API, ArcGIS SDK, Tangram, Protomaps, HERE, TomTom |
| **Fantasy & Game Maps** | 11 | Azgaar, Wonderdraft, Inkarnate, Dungeon Fog, Campaign Cartographer, World Anvil, Nortantis, Dungeon Alchemist, FlowScape, Foundry VTT, Dungeon Scrawl |
| **GIS & Analysis** | 9 | QGIS, PostGIS, ArcGIS Pro, GRASS GIS, SAGA GIS, gvSIG, FME, MapInfo Pro, Maptitude |
| **Geocoding & Routing** | 9 | Nominatim, OSRM, Pelias, Photon, GraphHopper, Valhalla, OpenRouteService, Radar, What3Words |
| **R Geospatial** | 7 | sf, tmap, terra, leaflet (R), ggmap, stars, mapsf |
| **Tile Servers & Infrastructure** | 7 | TileServer GL, Martin, tegola, MapTiler, t-rex, MapProxy, OpenFreeMap |
| **3D & Globe** | 6 | CesiumJS, Kepler.gl, Resium, iTowns, Google 3D Tiles, Cesium for Unreal |
| **Procedural Generation** | 6 | Mapgen4, FastNoiseLite, libnoise, Wave Function Collapse, Houdini, Gaea |
| **No-Code & Spreadsheet Maps** | 5 | Datawrapper, Flourish, Atlist, BatchGeo, Maptive |
| **Map Design & Styling** | 4 | Mapbox Studio, CARTO, Felt, Maputnik |
| **Data Processing** | 3 | GDAL/OGR, tippecanoe, Mapshaper |
| **Storytelling & Narrative** | 3 | Mapbox Storytelling, StoryMapJS, ArcGIS StoryMaps |
| **Publishing & Distribution** | 1 | Observable |
| **AI/ML Geospatial** | 1 | Segment Geospatial (samgeo) |

Each entry includes: name, URL, category, type, language/platform, license, status, maturity, description, best-for use case, limitations, learning curve, composability, API/CLI availability, notable integrations, supported map types, visual quality, customization depth, example gallery URL, and confidence level.

### 📚 Concepts & Techniques (`data/concepts.json`)

70 entries covering the knowledge layer of map-making:

| Category | Count | Concepts |
|---|---|---|
| **Data Formats** | 12 | GeoJSON, Vector Tiles, PMTiles, TopoJSON, Shapefile, GeoPackage, COG, FlatGeobuf, MBTiles, KML/KMZ, WKT/WKB, GeoParquet |
| **Map Types** | 12 | Choropleth, Heat Maps, Dot Density, Isochrone, Hexbin, Proportional Symbol, Flow Map, Cartogram, Bivariate Choropleth, 3D Extrusion, Terrain/Hillshade, Topographic |
| **Algorithms** | 12 | Tile Pyramid, Spatial Indexing, Douglas-Peucker, Geocoding, A* Pathfinding, Dijkstra's, Delaunay Triangulation, Voronoi Diagrams, Perlin Noise, Marching Squares, Flood Fill, Bresenham's Line |
| **Projections** | 10 | Web Mercator, Mercator, Robinson, Winkel Tripel, Mollweide, Equal Earth, Albers, Lambert Conformal, Azimuthal Equidistant, Interrupted Goode's Homolosine |
| **Game Map Concepts** | 10 | Fog of War, Minimap, Waypoint Systems, Fast Travel, Level Streaming, Procedural Terrain Generation, Biome Distribution, NavMesh, Spatial Partitioning, Hex Grid Maps |
| **Standards** | 10 | WMS, CRS, WFS, WMTS, SLD, MVT Spec, Style JSON Spec, STAC, OGC 3D Tiles, GeoPackage Standard |
| **Design Principles** | 2 | Map Generalization, Label Placement |
| **Interaction Patterns** | 2 | Scrollytelling, Progressive Disclosure |

Each entry includes: name, category, description, why it matters, key tools, learning resources, related concepts, difficulty, and confidence level.

### ✨ Inspiration Gallery (`data/inspiration.json`)

50 notable map projects across seven categories:

| Category | Count | Examples |
|---|---|---|
| **Data Journalism** | 14 | NYT COVID Tracker, Washington Post "2°C", Reuters Climate, ProPublica "Losing Ground", Bloomberg CityLab, Guardian Migration Maps, FiveThirtyEight Elections, LA Times Earthquakes |
| **Real-Time Tracking** | 9 | Strava Heatmap, FlightRadar24, Windy.com, Ventusky, ADS-B Exchange, VesselFinder, Global Fishing Watch, USGS Earthquakes, OpenSeaMap |
| **Art & Creative** | 7 | Radio Garden, 8-Bit Cities, Light Pollution Map, Map Stack, Wind Map, Earth (nullschool), Racial Dot Map |
| **Game Interface** | 7 | Elden Ring, Hollow Knight, The Witcher 3, Red Dead Redemption 2, Zelda: Breath of the Wild, Disco Elysium, Civilization VI |
| **Community/Crowd** | 5 | McBroken, OpenPianosMap, Hoodmaps, Wheelmap.org, iNaturalist |
| **Award Winner** | 5 | Kenneth Field, National Geographic Atlas, NACIS Atlas of Design, The True Size Of, Esri "Redlining Makes Us Sick" |
| **Scientific** | 3 | Google Earth Timelapse, NUKEMAP, Submarine Cable Map |

Each entry includes: name, URL, creator, year, category, description, tools used, data sources used, why notable, visual potential, and confidence level.

### 🔗 Relationship Graph (`data/relationships.json`)

150 cross-entity connections linking sources, tools, concepts, and inspiration:

| Relationship Type | Count | Example |
|---|---|---|
| **tool → implements → concept** | 43 | tippecanoe → implements → Tile Pyramid |
| **concept → related_to → concept** | 39 | Vector Tiles → related_to → PMTiles |
| **source → pairs_with → tool** | 37 | OpenStreetMap → pairs_with → MapLibre GL JS |
| **inspiration → built_with → tool** | 17 | NYT COVID Tracker → built_with → Mapbox GL JS |
| **inspiration → uses → source** | 14 | Windy.com → uses → ERA5 (ECMWF Reanalysis) |

---

## Data Format

All datasets are available as JSON (primary) and CSV (flat export).

### Source Schema

```json
{
  "name": "OpenStreetMap",
  "url": "https://www.openstreetmap.org",
  "status": "Active",
  "operator": "OpenStreetMap Foundation",
  "country": "Global",
  "year_established": "2004",
  "domain": "Points of Interest, Transportation & Infrastructure, Administrative Boundaries",
  "description": "The Wikipedia of maps — a collaborative, freely editable world map built by over 10 million registered contributors...",
  "scale": "8+ billion nodes, 900M+ ways, planet dump ~70GB compressed",
  "data_formats": ["PBF", "OSM XML", "GeoJSON (via Overpass API)", "Shapefile (via extracts)"],
  "access_model": "Free, open access (ODbL license)",
  "api_available": "Yes — Overpass API, Nominatim, OSM API",
  "update_frequency": "Continuous (community edits in real time)",
  "geographic_coverage": "Global",
  "one_line_hook": "The world's largest collaborative map — 10 million contributors, one planet",
  "visual_potential": "High",
  "map_types_supported": ["Street maps", "Routing maps", "Custom styled maps"],
  "adjacent_sources": ["Overture Maps Foundation", "Who's On First", "OpenAddresses"],
  "content_angles": ["OSM edit wars on disputed territories", "How OpenStreetMap was used in disaster response"],
  "confidence": "High"
}
```

### Tool Schema

```json
{
  "name": "MapLibre GL JS",
  "url": "https://maplibre.org/maplibre-gl-js/docs",
  "category": "Mapping Libraries",
  "type": "Library",
  "language_platform": "JavaScript (WebGL/Web)",
  "license": "BSD-3-Clause",
  "status": "Active",
  "maturity": "Established",
  "description": "The open-source fork of Mapbox GL JS, rendering vector tiles with WebGL at 60fps with 3D terrain and custom styling...",
  "best_for": "WebGL-rendered vector tile maps with smooth 60fps performance and no per-request pricing",
  "limitations": "Requires WebGL support; Style JSON learning curve",
  "learning_curve": "Medium",
  "composability": "High",
  "api_cli_available": "Yes (JavaScript API)",
  "notable_integrations": "Maputnik, TileServer GL, PMTiles, Protomaps",
  "map_types": ["Vector tile maps", "3D terrain maps", "Custom styled maps"],
  "visual_quality": "Excellent (hardware-accelerated)",
  "customization_depth": "High",
  "example_gallery_url": "https://maplibre.org/maplibre-gl-js/docs/examples",
  "confidence": "High"
}
```

### Concept Schema

```json
{
  "name": "GeoJSON",
  "category": "Data Formats",
  "description": "An open standard format for encoding geographic data structures using JSON, supporting Point, LineString, Polygon, and collection types...",
  "why_it_matters": "GeoJSON is the primary interchange format for web mapping — virtually every web mapping library reads and writes it natively",
  "key_tools": ["GeoPandas", "Mapshaper", "GDAL/OGR", "Leaflet", "MapLibre GL JS"],
  "learning_resources": ["https://geojson.org", "https://datatracker.ietf.org/doc/html/rfc7946"],
  "related_concepts": ["Vector Tiles", "PMTiles", "Coordinate Reference Systems"],
  "difficulty": "Beginner",
  "confidence": "High"
}
```

### Inspiration Schema

```json
{
  "name": "Strava Global Heatmap",
  "url": "https://www.strava.com/heatmap",
  "creator": "Strava",
  "year": "2017",
  "category": "Real-Time Tracking",
  "description": "A luminance visualization of 1+ trillion GPS data points from Strava athletes worldwide...",
  "tools_used": ["Custom WebGL rendering", "Vector tiles"],
  "data_sources_used": ["Strava Metro (aggregated GPS tracks)"],
  "why_notable": "Went viral for unintentionally revealing classified military bases. Visually stunning.",
  "visual_potential": "High",
  "confidence": "High"
}
```

### Relationship Schema

```json
{
  "from_type": "source",
  "from_name": "OpenStreetMap",
  "relationship": "pairs_with",
  "to_type": "tool",
  "to_name": "MapLibre GL JS",
  "notes": "OSM vector tiles are the most common deployment target for MapLibre GL JS"
}
```

---

## Google Sheets

Live versions maintained in Google Sheets for browsing and filtering:

- [MapVerse Sources Catalog](#) — 100 entries, 20 columns *(link pending)*
- [MapVerse Tools Catalog](#) — 100 entries, 20 columns *(link pending)*
- [MapVerse Concepts Catalog](#) — 70 entries, 9 columns *(link pending)*
- [MapVerse Inspiration Gallery](#) — 50 entries, 11 columns *(link pending)*

---

## Stats

| Metric | Value |
|---|---|
| Total sources cataloged | 100 |
| Total tools cataloged | 100 |
| Total concepts cataloged | 70 |
| Total inspiration entries | 50 |
| Total relationships | 150 |
| Combined entities | 320 |
| Source domains covered | 19 |
| Tool categories covered | 15 |
| Tools that are open source | 65 (65%) |
| Tools actively maintained | 99 (99%) |
| Concept categories | 8 |
| Inspiration categories | 7 |
| Relationship types | 5 |

---

## Use Cases

- **Content creation** — Use geospatial sources as raw material for visual stories, interactive explorations, and data journalism
- **Tool selection** — Find the right library, application, or service for a specific data format, map type, or publishing workflow
- **Pipeline design** — Identify tool chains (e.g., GDAL → tippecanoe → TileServer GL → MapLibre GL JS → Observable) for automated map content pipelines
- **Education** — Explore the mapping ecosystem with structured entries covering difficulty levels, learning resources, and concept relationships
- **Game development** — Discover fantasy map tools, procedural generation concepts, and game map interaction patterns
- **Data journalism** — Find the right combination of sources, tools, and narrative formats for location-based stories
- **Relationship discovery** — Follow the graph to find "tools that work with this source" or "concepts this tool teaches"

---

## Project Context

This repository is part of a research series by [Gumdrop Media](https://github.com/williamrthomas):

1. **Dataverse** — A catalog of 220+ rare and obscure databases and archives with 313 tools for data work (`database-of-databases`)
2. **MapVerse** — A catalog of geospatial sources, mapping tools, concepts, and inspiration for building maps (this repo)

---

## License

The catalog data in this repository is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The sources, tools, and projects referenced retain their own respective licenses.

---

## Contributing

Found a geospatial source we missed? Know a mapping tool that belongs here? Open an issue or submit a PR with new entries following the existing schema. Check the `PLAN.md` for the target state and domain gap areas we're actively trying to fill.
