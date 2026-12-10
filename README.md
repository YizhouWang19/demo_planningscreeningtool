# Site / Screening — San Francisco Transportation Planning Lab

**[Launch the latest interactive demo (v0.14)](https://yizhouwang19.github.io/demo_planningscreeningtool/demo.html?v=0.14)** · [Project introduction](https://yizhouwang19.github.io/demo_planningscreeningtool/)

Current release: **0.14 — visible basemap gallery and stroke-free project marker**. Choose Liberty (default), Bright, Positron, Dark, Fiord, light or standard OpenStreetMap, or overlays only. OpenFreeMap vector styles use MapLibre GL Leaflet and require no API key. OpenStreetMap remains the fallback; external services and WebGL availability may affect rendering.

Independent research prototype; not an official City or Caltrans product.

## Run
Download demo.html and open in a browser with internet access. Leaflet and OpenStreetMap tiles are externally hosted. Alternatively serve the directory using `python -m http.server 8000`. The public Pages links above are the intended deployment URLs; deployment was not independently verified for this release.

## Workflow
Select a hypothetical project or click the map. Enter project type, stage and optional dimensions. Review BART proximity, optionally load DataSF layers or import WGS84 GeoJSON, review relevant government sources, and export a JSON assessment or print.

## Sources
- OpenStreetMap contributors: https://www.openstreetmap.org/copyright
- Approximate embedded BART station coordinates; validate against official station data before operational use.
- DataSF Muni stops: https://data.sf.gov/d/i28k-bkz6
- DataSF zoning: https://data.sf.gov/d/3i4a-hu95
- SF Planning official resources are linked individually in the application, including zoning, general plan, TDM, transportation impact analysis and environmental review.

## Methods and limitations
BART and Muni screening uses straight-line geographic distances, not walking times. Zoning uses point-in-polygon including polygon holes; parcel boundaries and boundary ambiguity require separate review. Document selection is a manually curated project-type rule set, not full-text retrieval or legal interpretation. Selected project dimensions are screened using limited preliminary TDM thresholds; applicability and exemptions require official verification. API requests are capped at 50,000 features, with no completeness guarantee. Live API connections and browser behavior have not been tested in the development environment. No data is fabricated to replace missing layers. No official compliance finding, cost estimate or ridership forecast is generated. Verify source currency, dataset coverage and applicable rules before use.

## Next steps
Add parcel identification, network walking accessibility, official document version and section metadata, validated applicability rules, and independent practitioner testing.

## Version 0.3 — December 9, 2026
Added point-based parcel lookup using https://services9.arcgis.com/0M1OTzpxaw9V41Ix/ArcGIS/rest/services/Parcels_SF/FeatureServer/0, candidate parcel geometry and identifiers, preliminary TDM threshold flags from https://sfplanning.org/resource/transportation-demand-management-faqs and https://sfplanning.org/resource/tdm-supplemental, and an agency/data-gap checklist in the report. These flags are not binding applicability findings; exemptions, project definitions, and other conditions require manual verification. Live services have not been browser-tested. JavaScript syntax was checked. GitHub Pages must be enabled by a repository administrator; no Pages settings were changed.

## Website structure
- `index.html`: research introduction and methodology landing page.
- `demo.html`: interactive screening application.
- [Project website](https://yizhouwang19.github.io/demo_planningscreeningtool/) (requires GitHub Pages deployment).

## Version 0.4 — impact-first assessment
The default hypothetical project is 120 new homes in the Mission District. Selecting the Downtown or Balboa Park presets also changes the project inputs. The assessment now separates potential transportation impacts, possible development restrictions, prioritized document review and outstanding agency coordination. Impact descriptions are qualitative, not modeled changes in trips or VMT. The existing GIS functions remain available. JSON export includes the new assessment sections. JavaScript syntax checked; live browser and service testing remain outstanding.

## Version 0.5 — conditional findings and source locators
Main assessment displays only triggered topics; unassessed and unmatched topics remain in collapsed details and report JSON. Transit proximity uses the user-selected radius, not a legal threshold. Positive development size triggers a travel demand review topic, not a finding of significant impact. Zoning requires loaded polygon intersection. TDM threshold flags cite Planning Code §169.3 and §169.4, including exemptions; residential/group housing flags also cover change of use. Transportation references cite the official October 2019 TIA Guidelines appendix index (archived guidance; confirm current applicability). Exact page numbers are not asserted. No additional hazard or height overlay analysis was implemented. Syntax checked; live browser and service testing pending.

## Version 0.6 — Apple-inspired interface
Redesigned the introduction and screening pages with system typography, neutral surfaces, restrained blue actions, subtle shadows, translucent sticky navigation, responsive layout, press feedback, focus outlines, safe-area padding and reduced-motion/transparency preferences. Based on [Emil Kowalski's design skills](https://github.com/emilkowalski/skills), particularly Apple Design, Design Engineering and Mobile Native. No new runtime framework or animation package is required. Existing screening rules and source locators are preserved. JavaScript syntax checked; visual browser, real-device and external-service testing remain outstanding.

## Version 0.7 — editorial map-first visual identity
Site / Screening uses an ivory and forest-green palette, compact map controls, numbered editorial sections, system typography and monospaced annotations. The map marker can be dragged to update the selected site. Existing conditional screening logic and source references remain intact. Design references: Replica, Cargo and Emil Kowalski's design skills. JavaScript syntax checked; browser rendering, deployment and device testing are not verified.

## Version 0.8 — cartography and analytical presentation
CARTO light tiles with attribution and optional OSM basemap; toggleable BART stations, Muni nodes, candidate parcel geometry, 400/800 m walking-distance proxies, 400 m transit-node catchments (up to 250 nearest nodes within the screening radius), screening radius and zoning. These circles are not network isochrones or modeled travel times. Parcel queries are attempted automatically after selecting a site; Muni/zoning loading is attempted at startup. External service success is not guaranteed. Manrope, DM Sans and IBM Plex Mono are loaded from Google Fonts with local system fallbacks. Numerical indicators, expandable document references with highlighted section locators and paraphrased review summaries (not verified verbatim excerpts), in-session A/B scenario comparison and print CSS were added. Scenario comparison is descriptive, not a forecast. JavaScript syntax checked; browser, print rendering, live data and deployment remain unverified.

## Version 0.8.1 — basemap fix
CARTO now requires an API key. Removed CARTO tile requests and switched the default to official OpenStreetMap raster tiles with a local grayscale/light CSS treatment, preserving readable attribution. Standard OpenStreetMap and an overlays-only mode are selectable. Repeated tile errors trigger an overlays-only fallback; choose a street basemap again to retry. No API key is required for the configured OSM endpoint; normal usage is subject to https://operations.osmfoundation.org/policies/tiles/ . JavaScript syntax checked; live browser and deployment verification pending.

## Version 0.9 — dissolved transit proximity
Turf 7.2.0 unions 400 m geodesic buffers around up to 250 unique nearby transit locations into one Polygon/MultiPolygon layer; no internal overlap outlines. Disconnected areas are retained. A missing geometry library or union error is reported rather than drawing misleading coverage. This is not a timed/network isochrone. The public `basemap-config.js` optionally accepts an HTTPS server-side CARTO tile proxy base URL, never a credential. OpenStreetMap remains the default. A proxy must be separately deployed and authorized under CARTO terms; keep the upstream key in a server-side secret, validate tile coordinates, and apply rate limiting. GitHub Actions secrets cannot keep a key private if injected into browser code. No CARTO key is stored in this repository. Syntax checked; browser/CDN/geometry runtime and deployment not verified.

## Version 0.10 — readable transit cartography
Pale sage dissolved transit coverage, neutral optional zoning, stroke-free teal Muni stop dots, dark blue BART markers, and orange selected/hovered parcel outlines. Separate map panes keep routes and nodes above coverage. Muni route geometries are requested from DataSF 9exe-acju and BART line geometries from Oakland GIS Transit_Layers_AGOL FeatureServer/2. Route data currency, live service responses and browser rendering are not independently verified. Parcel hover queries are debounced and canceled on pointer movement, enabled at zoom 16 or closer; selected parcel and hover overlays are separately toggleable. No credentials added. Syntax checked.

## Version 0.12 — basemap selection
Added key-free OpenFreeMap Liberty, Bright, Positron, Dark and Fiord styles via MapLibre GL Leaflet. Raster OpenStreetMap options and overlays-only mode remain available. A dedicated basemap selector preserves screening inputs and analytical layers; a startup timeout attempts raster fallback if vector loading fails. Dark-style overlay contrast is adjusted via map pane styling. Sources: https://openfreemap.org/quick_start/ and https://github.com/maplibre/maplibre-gl-leaflet . No credentials added. JavaScript syntax checked; WebGL rendering, CDN loading and live Pages deployment remain unverified.

## Version 0.13 — refined map controls
Increased opacity of walking, dissolved transit proximity and screening radius fills. Replaced the stock marker with a draggable terracotta SVG marker. Replaced Leaflet's stock layer menu with a grouped, keyboard-accessible popover with semantic map swatches, switches, active-layer count and reduced-motion support. Basemap selection remains above the map. Transit coverage is still a dissolved proximity union; overlapping walking buffers darken through compositing, but transit overlap counts are not modeled by this release. No credentials added. JavaScript syntax checked; browser rendering and Pages deployment remain unverified.

## Version 0.14 — basemap gallery
Added a persistent basemap selection panel with schematic color thumbnails, native dropdown, and synchronized selected-style indicators. The project pin remains draggable and now uses a solid terracotta silhouette and dark center without a white stroke. Syntax checked; live browser rendering and deployment remain unverified.
