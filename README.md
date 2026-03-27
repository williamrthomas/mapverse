# MapVerse

A curated catalog of **everything you need to build maps online** — geospatial data sources, mapping tools and libraries, core cartographic concepts, and inspiration from the world's most notable map projects.

This is the raw material for understanding the map-building ecosystem: from raw data acquisition through analysis, rendering, styling, and publishing — for web maps, data journalism, game maps, and beyond.

---

## What's Inside

### 🗺 Data Sources (`data/sources.json`)

30 verified geospatial data sources spanning domains like:

- **Terrain & Elevation** — USGS National Map, OpenTopography, SRTM, ArcticDEM
- **Satellite & Aerial Imagery** — NASA Earthdata, Copernicus/Sentinel Hub, OpenAerialMap
- **Administrative Boundaries** — OpenStreetMap, Natural Earth, GADM, Eurostat GISCO, US Census TIGER/Line
- **Points of Interest & Geocoding** — GeoNames, Who's On First, OpenAddresses, Overture Maps Foundation
- **Climate & Weather** — NOAA Climate Data Online, WorldClim
- **Ocean & Maritime** — GEBCO bathymetry, MarineTraffic AIS
- **Transportation & Infrastructure** — OpenFlights, Open Infrastructure Map
- **Historical & Heritage** — David Rumsey Map Collection, Library of Congress Geography & Map Division
- **Humanitarian** — Humanitarian Data Exchange (HDX)
- **Energy & Ecology** — Global Power Plant Database, Global Forest Watch, Strava Metro

Each entry includes: name, URL, status, operator, country, year established, domain, description, scale, data formats, access model, API availability, update frequency, geographic coverage, one-line hook, visual potential, supported map types, adjacent sources, content angles, and confidence level.

### 🛠 Tools & Libraries (`data/tools.json`)

30 entries across twelve categories:

| Category | Count | Description |
|---|---|---|
| **Mapping Libraries** | 5 | JavaScript rendering engines for interactive web maps — Leaflet, MapLibre GL JS, OpenLayers, Mapbox GL JS, deck.gl |
| **GIS & Analysis** | 2 | Desktop and server-side spatial analysis — QGIS, PostGIS |
| **Data Processing** | 3 | Format conversion, tile generation, simplification — GDAL/OGR, tippecanoe, Mapshaper |
| **Python Geospatial** | 4 | Python GIS stack — GeoPandas, Folium, Shapely, Rasterio |
| **3D & Globe** | 2 | 3D visualization — CesiumJS, Kepler.gl |
| **Map Design & Styling** | 3 | Visual styling tools — Mapbox Studio, CARTO, Felt, Maputnik |
| **Geocoding & Routing** | 2 | Address lookup and routing — Nominatim, OSRM |
| **Tile Servers & Infrastructure** | 1 | Self-hosted tile delivery — TileServer GL |
| **Fantasy & Game Maps** | 3 | World-building tools — Azgaar Fantasy Map Generator, Wonderdraft, Inkarnate |
| **Storytelling & Narrative** | 3 | Narrative map formats — Mapbox Storytelling Template, StoryMapJS, ArcGIS StoryMaps |
| **Publishing & Distribution** | 1 | Notebooks and embedding — Observable |

Each entry includes: name, URL, category, type, language/platform, license, status, maturity, description, best-for use case, limitations, learning curve, composability, API/CLI availability, notable integrations, supported map types, visual quality, customization depth, example gallery URL, and confidence level.

### 📚 Concepts & Techniques (`data/concepts.json`)

20 entries covering the knowledge layer of map-making:

| Category | Concepts |
|---|---|
| **Data Formats** | GeoJSON, Vector Tiles, PMTiles |
| **Projections** | Web Mercator Projection |
| **Map Types** | Choropleth Map, Heat Maps, Dot Density Maps, Isochrone Maps, Hexbin Aggregation |
| **Design Principles** | Map Generalization, Label Placement |
| **Interaction Patterns** | Scrollytelling, Progressive Disclosure (zoom-based) |
| **Algorithms** | Tile Pyramid, Spatial Indexing (R-tree), Douglas-Peucker Simplification, Geocoding |
| **Standards** | OGC Web Map Service (WMS), Coordinate Reference Systems |
| **Game Map Concepts** | Fog of War |

Each entry includes: name, category, description, why it matters, key tools, learning resources, related concepts, difficulty, and confidence level.

### ✨ Inspiration Gallery (`data/inspiration.json`)

15 notable map projects across six categories:

| Category | Examples |
|---|---|
| **Real-Time Tracking** | Strava Global Heatmap, FlightRadar24 |
| **Art & Creative** | Radio Garden, 8-Bit Cities (Stamen) |
| **Scientific** | Google Earth Timelapse, Windy.com, Light Pollution Map |
| **Data Journalism** | NUKEMAP, The Pudding Maps, Submarine Cable Map, CARTO Gallery, Mapbox Storytelling Demos |
| **Community/Crowd** | McBroken, OpenPianosMap, Hoodmaps |

Each entry includes: name, URL, creator, year, category, description, tools used, data sources used, why notable, visual potential, and confidence level.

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

---

## Google Sheets

Live versions maintained in Google Sheets for browsing and filtering:

- [MapVerse Sources Catalog](#) — 30 entries, 20 columns *(link pending)*
- [MapVerse Tools Catalog](#) — 30 entries, 20 columns *(link pending)*
- [MapVerse Concepts Catalog](#) — 20 entries, 9 columns *(link pending)*
- [MapVerse Inspiration Gallery](#) — 15 entries, 10 columns *(link pending)*

---

## Stats

| Metric | Value |
|---|---|
| Total sources cataloged | 30 |
| Total tools cataloged | 30 |
| Total concepts cataloged | 20 |
| Total inspiration entries | 15 |
| Combined entries | 95 |
| Sources with free/open access | 28 (93%) |
| Tools that are open source | 22 (73%) |
| Tool categories covered | 12 |
| Geographic domains covered | 14+ |
| Source confidence: High | 28 (93%) |

---

## Use Cases

- **Content creation** — Use geospatial sources as raw material for visual stories, interactive explorations, and data journalism
- **Tool selection** — Find the right library, application, or service for a specific data format, map type, or publishing workflow
- **Pipeline design** — Identify tool chains (e.g., GDAL → tippecanoe → TileServer GL → MapLibre GL JS → Observable) for automated map content pipelines
- **Education** — Explore the mapping ecosystem with structured entries covering difficulty levels, learning resources, and concept relationships
- **Game development** — Discover fantasy map tools, procedural generation concepts, and game map interaction patterns
- **Data journalism** — Find the right combination of sources, tools, and narrative formats for location-based stories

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
