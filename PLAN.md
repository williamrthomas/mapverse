# MapVerse Build Plan

A structured plan for growing MapVerse from its initial seed into a comprehensive, community-useful knowledge base for the map-building ecosystem.

---

## Current State (Phase 2 Complete)

| Entity Type | Phase 1 | Phase 2 | Target | Gap |
|---|---|---|---|---|
| Sources (geospatial data) | 30 | 100 | 200+ | 100+ |
| Tools & Libraries | 30 | 100 | 250+ | 150+ |
| Concepts & Techniques | 20 | 70 | 150+ | 80+ |
| Inspiration Gallery | 15 | 50 | 100+ | 50+ |
| Relationships | 0 | 150 | 500+ | 350+ |
| **Total** | **95** | **320 + 150 rels** | **700+** | **380+** |

---

## Architecture

### Entity Types & Schemas

**Sources** — Geospatial datasets, tile providers, API services, and specialty map data. Schema captures access model, data formats, geographic coverage, visual potential, and content angles.

**Tools** — Software for building, rendering, analyzing, and publishing maps. Schema captures category, license, maturity, composability, and integration relationships.

**Concepts** — The knowledge layer: projections, data formats, map types, design principles, interaction patterns, algorithms, and standards. Schema captures difficulty level, learning resources, and concept relationships.

**Inspiration** — Real-world notable map projects that demonstrate what's possible. Schema captures creator, year, tools used, sources used, and why the project is notable.

### Entity Relationships

The four entity types form a relationship graph:

- `source` → **pairs with** → `tool` (e.g., OpenStreetMap data is best rendered with MapLibre GL JS)
- `tool` → **implements** → `concept` (e.g., tippecanoe implements the Tile Pyramid concept)
- `inspiration` → **built with** → `tool` (e.g., Strava Heatmap was built with custom WebGL)
- `inspiration` → **uses** → `source` (e.g., Windy.com uses ECMWF model data)
- `concept` → **related to** → `concept` (e.g., Vector Tiles → Tile Pyramid → PMTiles)

Phase 2 will add a `relationships.json` file encoding these connections explicitly.

---

## Phase 1: Seed Catalog
*Status: Complete (2026-03-27)*

Initial seed of verified, high-confidence entries to establish schema quality and coverage breadth.

- [x] 30 geospatial data sources (global basemaps, satellite, terrain, climate, historical, maritime)
- [x] 30 mapping tools (libraries, GIS, Python stack, game map tools, storytelling tools)
- [x] 20 mapping concepts (data formats, projections, map types, design principles, algorithms)
- [x] 15 inspiration entries (data journalism, real-time tracking, art/creative, community maps)
- [x] CSV flat exports for all 4 entity types
- [x] README and PLAN documentation

---

## Phase 2: Deep Enrichment
*Status: Complete (2026-03-27)*
*Delivered: +70 sources, +70 tools, +50 concepts, +35 inspiration entries, +150 relationships*

### 2a. Sources Expansion

Priority additions for sources catalog:

**Terrain & Elevation (target: 15 total)**
- ALOS World 3D (AW3D30) — JAXA 30m global DEM
- Copernicus GLO-30 DEM — global 30m Copernicus DEM
- REMA (Reference Elevation Model of Antarctica)
- EU-DEM (European 25m DEM from Copernicus)
- LidarCSP / OpenLidar community datasets
- FABDEM (Forest and Buildings removed Copernicus DEM)

**Satellite & Imagery (target: 12 total)**
- Planet Labs — commercial high-resolution imagery
- Maxar Open Data Program — crisis response imagery
- Google Earth Engine (Data Catalog)
- USGS EarthExplorer — Landsat archive
- Microsoft Planetary Computer
- ESA WorldCover — global land cover 10m

**Administrative & Political (target: 12 total)**
- OSM Boundaries — extracted OSM boundary relations
- Geoboundaries (William & Mary) — politically independent boundaries
- UN Clear Map — UN cartography division
- World Bank Open Data Spatial
- OpenCelliD — radio cell tower database

**Climate & Environment (target: 15 total)**
- ERA5 (ECMWF Reanalysis) — global climate reanalysis
- Global Surface Water (JRC/Google)
- OpenWeatherMap historical
- eBird (Cornell Lab) — bird sighting geodata
- GBIF (Global Biodiversity Information Facility)
- Global Human Settlement Layer (GHSL)

**Transportation (target: 15 total)**
- OpenRailwayMap
- Transitland (transit data aggregator)
- GTFS public transit feeds
- AIS data providers (exactEarth, Spire Maritime)
- HERE Open Geocoder / Valhalla data

**Cultural & Historical (target: 15 total)**
- Old Maps Online (aggregator)
- NYPL Map Division digitized collection
- British Library Cartographic Items
- Perry-Castañeda Library Map Collection (UT Austin)
- Rumsey Historical Maps — georeference layer

**Real-Time & Live Feeds (target: 12 total)**
- USGS Earthquake Hazards Program (real-time)
- NOAA Weather API (real-time)
- OpenAQ (air quality sensors)
- Windy API (weather data)
- Global volcanism feeds

### 2b. Tools Expansion

Priority additions for tools catalog:

**Mapping Libraries (target: 25 total)**
- Google Maps JavaScript API
- Mapbox Maps SDK (mobile: iOS/Android)
- ArcGIS Maps SDK for JavaScript
- Tangram (WebGL renderer by Nextzen)
- Protomaps (serverless tile stack)
- HERE Maps API
- TomTom Maps SDK
- OpenLayers (already listed; deepen entry)

**GIS & Analysis (target: 20 total)**
- ArcGIS Pro
- GRASS GIS
- SAGA GIS
- ENVI (remote sensing)
- FME (Feature Manipulation Engine)
- MapInfo Pro
- Maptitude

**Python Geospatial (target: 25 total)**
- pyproj (coordinate transformations)
- Fiona (vector I/O)
- Cartopy (matplotlib map projections)
- xarray + rioxarray (N-D arrays + raster)
- contextily (basemap tile fetching)
- geoplot (high-level seaborn-like maps)
- pydeck (Python deck.gl wrapper)
- h3-py (Uber hexagonal index Python)
- osmnx (OpenStreetMap network analysis)
- rio-cogeo (cloud-optimized GeoTIFF tools)
- pyrosm (fast OSM data reader)

**R Geospatial (target: 15 total)**
- sf (simple features for R)
- tmap (thematic maps in R)
- terra (raster analysis)
- leaflet (R) (interactive maps)
- ggmap (ggplot2 basemap tiles)
- stars (spatiotemporal arrays)
- mapsf (cartographic maps)

**Geocoding & Routing (target: 15 total)**
- Pelias (open-source geocoder)
- Photon (OpenStreetMap geocoder)
- GraphHopper (routing engine)
- Valhalla (routing engine, multimodal)
- OpenRouteService
- Radar (geocoding API)
- What3Words (alternative location)

**Tile Infrastructure (target: 12 total)**
- Martin (Rust tile server)
- tegola (Go vector tile server)
- MapTiler (cloud + on-prem tiles)
- t-rex (Rust vector tile server)
- MapProxy (tile cache/proxy)
- OpenFreeMap (free vector tile hosting)

**3D & Globe (target: 12 total)**
- Resium (React wrapper for CesiumJS)
- iTowns (3D geospatial web framework)
- Google Maps 3D Tiles API
- Mapbox 3D terrain layers
- wrld3d (3D indoor mapping)

**Fantasy & Game Maps (target: 20 total)**
- Dungeon Fog (tactical maps)
- Campaign Cartographer 3+ (veteran tool)
- World Anvil (worldbuilding platform)
- Nortantis (procedural hand-drawn style)
- Dungeon Alchemist (AI-assisted dungeon maps)
- FlowScape (3D world-building)
- MapTool (VTT with mapping)
- Foundry VTT mapping modules

**Procedural Generation (target: 15 total)**
- Wave Function Collapse algorithm implementations
- libnoise (coherent noise)
- Perlin/Simplex noise libraries
- FastNoiseLite
- Voronoi diagram implementations
- Mapgen4 (terrain generation by Amit Patel)

### 2c. Concepts Expansion

Priority additions for concepts catalog:

**Projections (10 total)**
- Mercator Projection (original)
- Robinson Projection
- Winkel Tripel Projection
- Mollweide (Equal Area)
- Equal Earth Projection
- Albers Equal Area Conic
- Lambert Conformal Conic
- Azimuthal Equidistant
- Interrupted Goode's Homolosine

**Data Formats (15 total)**
- TopoJSON (topological GeoJSON)
- Shapefile (legacy but ubiquitous)
- GeoPackage (SQLite-based open standard)
- Cloud-Optimized GeoTIFF (COG)
- FlatGeobuf (binary streaming format)
- MBTiles (SQLite tile archive)
- KML/KMZ (Google/keyhole format)
- WKT/WKB (Well-Known Text/Binary)
- Parquet/GeoParquet (columnar, Overture)

**Map Types (15 total)**
- Proportional Symbol Map
- Flow Map
- Cartogram
- Bivariate Choropleth
- 3D Extrusion Map
- Globe Map
- Terrain/Hillshade Map
- Topographic Map
- Sanborn Fire Insurance Map style

**Algorithms (10 total)**
- A* Pathfinding
- Dijkstra's Algorithm
- Delaunay Triangulation
- Voronoi Diagrams
- Bresenham's Line Algorithm
- Perlin Noise
- Marching Squares (contour generation)
- Flood Fill

**Standards (10 total)**
- OGC WFS (Web Feature Service)
- OGC WMTS (Web Map Tile Service)
- GeoPackage Standard
- SLD (Styled Layer Descriptor)
- Mapbox Vector Tile Specification
- Mapbox Style Specification
- STAC (SpatioTemporal Asset Catalog)
- OGC 3D Tiles

**Game Map Concepts (10 total)**
- Minimap
- Waypoint Systems
- Fast Travel
- Level Streaming
- Procedural Terrain Generation
- Biome Distribution (Whittaker diagram)
- Navigation Mesh (NavMesh)
- Spatial Partitioning (BSP trees, quadtrees)

### 2d. Inspiration Expansion

Priority additions for inspiration gallery:

**Data Journalism (target: 25 total)**
- NYT Covid tracker maps (2020–2022)
- Reuters Graphics climate change maps
- Washington Post "2°C: Beyond the Limit"
- FT climate maps
- Bloomberg City Lab maps
- ProPublica environmental maps
- Guardian migration/border maps
- Axios local maps
- NYT Inequality maps

**Award Winners (target: 15 total)**
- CaGIS competition winners
- ICA Map Award recipients
- NACIS map gallery
- Esri Map Gallery standouts
- Tapestry Conference map projects

**Game Interfaces (target: 15 total)**
- Elden Ring map system
- Hollow Knight (detailed underground world map)
- The Witcher 3 (dynamic map exploration)
- Red Dead Redemption 2
- Zelda: Breath of the Wild / Tears of the Kingdom
- Disco Elysium (painted map interface)
- Hades (procedural map generation)

**Real-Time Systems (target: 15 total)**
- Windy.com (already listed; deepen)
- Ventusky (competitor weather)
- ADS-B Exchange (unfiltered flight tracking)
- VesselFinder
- GlobalFishingWatch
- OpenSeaMap (nautical crowdsourced)
- Quake3D.com (earthquake visualization)

---

## Phase 3: Domain Gap Fill
*Target: reach 200+ sources, 250+ tools, 150+ concepts, 100+ inspiration*

### Identified Gap Areas

**Under-represented source domains:**
- Biodiversity & Ecology (GBIF, eBird, IUCN Red List spatial data)
- Urban & Built Environment (Global Human Settlement Layer, MS Building Footprints)
- Hydrology (Global Flood Database, HydroSHEDS, OpenStreetMap waterways)
- Soil & Agriculture (ISRIC World Soil Information, USDA Web Soil Survey, GAEZ)
- Conflict & Security (ACLED, UNOSAT, REACH crisis mapping)
- Socioeconomic (World Bank spatial indicators, IMF geographic data, Nighttime lights GDP proxies)

**Under-represented tool domains:**
- Mobile mapping SDKs (iOS, Android, React Native)
- Unity/Unreal geospatial plugins (Cesium for Unreal, MapboxSDK for Unity)
- Server-side rendering (Puppeteer + MapLibre, headless Chromium tile generation)
- AI/ML geospatial (Segment Geospatial, SAM for satellite imagery, Hugging Face geo models)
- Spreadsheet-to-map tools (Datawrapper, Flourish, Infogram geographic charts)

**Under-represented concept areas:**
- Privacy in mapping (differential privacy for GPS, anonymous routing)
- Accessibility in maps (color blindness palettes, WCAG compliance, screen reader maps)
- Performance optimization (tile caching strategies, COG streaming, lazy loading)
- Map evaluation criteria (legibility testing, map critique frameworks)

### Research Strategies for New Entries

**GitHub sources:**
- Search `awesome-gis`, `awesome-maps`, `awesome-cartography` lists
- GitHub topic: `geospatial`, `mapping`, `cartography`, `gis`
- Trending repos in geospatial Python, JavaScript mapping

**Academic discovery:**
- IJGIS (International Journal of Geographic Information Science)
- Cartography and Geographic Information Science journal
- ISPRS publications
- GIScience conference proceedings
- FOSS4G conference talks (Talks → papers → tools → sources)

**Community sources:**
- r/mapmaking — creative cartography community (monthly map threads)
- r/gis — technical GIS questions (frequently surfacing new tools)
- r/dataisbeautiful — data visualization with mapping examples
- r/worldbuilding — fantasy/sci-fi map inspiration and tools
- Twitter/X: @kennethfield, @ajturner, @mourner, @steveattewell cartography community
- MapLibre Slack workspace (#tools, #projects channels)
- OSGeo mailing lists and forums
- NACIS (North American Cartographic Information Society) member projects

**Conference proceedings:**
- NACIS annual conference proceedings
- FOSS4G (Free and Open Source Software for Geospatial) conference
- ICC (International Cartographic Conference) proceedings
- State of the Map (OpenStreetMap annual conference)
- Tapestry Conference (narrative + data visualization)

**Map competition galleries:**
- ESRI Map Gallery (esri.com/en-us/about/events/uc/agenda/map-gallery)
- NACIS Map Gallery
- CaGIS Map Design Competition
- ICA Map Awards
- Kenneth Field's Map of the Month

---

## Phase 4: Community & Editorial Layer

### Editorial Scoring Model

Every entry should carry an editorial scoring layer to help users navigate by their specific goals:

```json
{
  "editorial_scores": {
    "visual_potential": "High|Medium|Low",
    "content_value": "High|Medium|Low",
    "accessibility": "High|Medium|Low",
    "complexity": "High|Medium|Low",
    "community_interest": "High|Medium|Low"
  }
}
```

**visual_potential** — How visually compelling could maps made from this source/tool be?
**content_value** — How valuable is this for a content production context (interesting stories, hooks, angles)?
**accessibility** — How easy is this to start using (low barrier = high accessibility)?
**complexity** — Technical depth required to unlock full value?
**community_interest** — How well-known and searched is this in the mapping community?

### Community Contribution Infrastructure

- PR template with validation checklist (schema fields required, confidence reasoning)
- JSON Schema validation (`validate_entries.py`) to catch structural errors on PR
- Duplicate detection script against existing entries
- Tag taxonomy standardization (domain tags, tool categories, concept categories)
- Versioned release cycles (quarterly major releases, continuous minor additions)

---

## Ingestion Pipeline Design

For systematic expansion, new entries should follow this pipeline:

```
[Candidate Discovery]
    ↓ (GitHub awesome lists, conference talks, community threads, Reddit)
[Candidate Queue]
    ↓ (candidates.md or candidates.json)
[Deduplication Check]
    ↓ (check against existing entries by name + URL)
[Research & Fill]
    ↓ (fill all schema fields; verify URL, access model, description accuracy)
[Confidence Scoring]
    ↓ (High = personally verified; Medium = secondary source; Low = needs verification)
[Validation]
    ↓ (json schema check + human review)
[Sync to CSV]
    ↓ (regenerate CSV exports from JSON)
[Commit & Release]
```

### Confidence Levels

- **High** — URL verified active, description confirmed against official documentation, access model verified
- **Medium** — Source is well-known but specific metadata (year established, scale) is estimated from secondary sources
- **Low** — Entry added from community suggestion or aggregator list; needs direct verification

---

## Relationship Graph Design

Phase 2 will add `data/relationships.json` encoding cross-entity connections:

```json
[
  {
    "from_type": "source",
    "from_name": "OpenStreetMap",
    "relationship": "pairs_with",
    "to_type": "tool",
    "to_name": "MapLibre GL JS",
    "notes": "OSM data served as vector tiles is the most common MapLibre deployment"
  },
  {
    "from_type": "tool",
    "from_name": "tippecanoe",
    "relationship": "implements",
    "to_type": "concept",
    "to_name": "Tile Pyramid",
    "notes": "tippecanoe generates the tile pyramid from flat GeoJSON input"
  },
  {
    "from_type": "inspiration",
    "from_name": "Strava Global Heatmap",
    "relationship": "built_with",
    "to_type": "tool",
    "to_name": "deck.gl",
    "notes": "Custom WebGL rendering built on GPU aggregation similar to deck.gl HeatmapLayer"
  }
]
```

This graph enables future features:
- "Tools that work with this source"
- "Sources appropriate for this map type"
- "Concepts this tool teaches"
- "Similar inspiration projects"

---

## Target State Summary

| Entity Type | Current | Phase 2 | Phase 3 | Final Target |
|---|---|---|---|---|
| Sources | 30 | 100 | 150 | 200+ |
| Tools | 30 | 100 | 175 | 250+ |
| Concepts | 20 | 70 | 110 | 150+ |
| Inspiration | 15 | 50 | 75 | 100+ |
| **Total** | **95** | **320** | **510** | **700+** |

---

*Last updated: 2026-03-27 (Phase 2 complete)*
