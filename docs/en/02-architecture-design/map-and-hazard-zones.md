# Map Rendering and Hazard Zones

## Platform map split

`src/SafetyMap.js` selects the map implementation by platform without requiring commercial map API keys or custom native map plugins (MapLibre was removed):

| Platform | Component / Engine | Basemap | Notes |
| --- | --- | --- | --- |
| **iOS** | `src/AppleSafetyMap.js` (`react-native-maps` `1.29.11`) | Native Apple Maps (MapKit) | Native polygons, polylines, markers, callouts, and `fitToCoordinates` |
| **Android** | `src/SafetyMap.js` (`react-native-webview` `14.0.1` + bundled Leaflet `1.9.4`) | OpenStreetMap Japan `maptiler-basic-en` HTTPS raster tiles | Self-contained HTML; Leaflet JS/CSS bundled at install time via `scripts/bundle-leaflet.cjs` |

### Bundled Leaflet asset pipeline (Android)

During `npm install` (via `postinstall`) or `npm run bundle:maps`, `scripts/bundle-leaflet.cjs` reads Leaflet `1.9.4` CSS and JS from `node_modules` and generates `src/generated/leafletAssets.js` (gitignored). This eliminates CDN dependencies for the Leaflet runtime while keeping the WebView self-contained.

### WebView security boundary (Android)

- Native-to-WebView updates pass serialized JSON into a restricted update function rather than evaluating API strings as code.
- Interactive marker and zone popups write labels with `textContent`, never `innerHTML`, preventing script injection from upstream feed strings.

## Official JMA hazard-zone matching

Hazard overlays are loaded on demand when a user selects a report (`src/hazardGeo.js`), not on every render frame. Official JMA GeoJSON boundary files are cached in memory for **24 hours**, while intensity and warning grades always come from the currently selected P2PQuake report.

### Earthquake intensity zones

1. Source geometry: `https://www.data.jma.go.jp/bosai/common/const/geojson/earthquake.json` (defined in `src/hazardZones.cjs`).
2. Matching rule: Only P2PQuake `points[]` entries with `isArea === true` are matched to JMA area polygons. Individual observation stations do not carry coordinates in P2PQuake payloads and are excluded from polygon coloring.
3. Rendering (`src/mapFeatures.cjs`):
   - Polygons are colored according to `src/hazardSeverity.cjs` (JMA Shindo scale, independent of magnitude).
   - Long polygon boundaries are simplified for mobile rendering performance.
   - Area-center Shindo badges (e.g., `1`, `3`, `5-`) are placed at representative coordinates derived from the official area geometry; they represent the **area**, not an individual seismic station.

### Tsunami coastal forecast zones

1. Source geometry: `https://www.data.jma.go.jp/bosai/common/const/geojson/tsunami.json`.
2. Matching rule: P2PQuake code `552` `areas[]` entries (`name`, `code`, `grade`) are matched to JMA coastal line geometry.
3. Rendering:
   - Colored by issued warning grade: advisory (yellow), warning (red), major warning (purple).
   - Cancelled tsunami reports do not paint active warning overlays and display in neutral gray.
   - **Limitation**: Coastal lines represent issued forecast regions only—never wave propagation, arrival contours, or inland inundation depth.

## GSI designated evacuation sites

- Shelter layers are mapped in `src/config.js` (`SHELTER_LAYERS`):
  - `earthquake` → `skhb04` (`disaster4`)
  - `tsunami` → `skhb05` (`disaster5`)
  - `flood` → `skhb01` (`disaster1`)
  - `landslide` → `skhb02` (`disaster2`)
  - `volcano` → `skhb08` (`disaster8`)
- Queries cover a 3×3 grid of zoom-10 GeoJSON tiles around the user's foreground position and return up to 100 nearest matching sites.
- GSI tile data is Japan-focused; users outside Japan may see areas without shelter or basemap detail.

## Viewport framing (`src/mapViewport.cjs`)

- Computes bounding coordinates combining verified user location (when granted), selected earthquake epicenter (when present), and loaded JMA zone geometries.
- Uses `fitToCoordinates` on iOS MapKit and `fitBounds` on Android Leaflet.
- If location permission is denied, the viewport frames the event and official zones only.
- Regional bulletins without verified coordinates never receive a synthetic map pin.

## Attribution and usage terms

- Visible attributions for **OpenStreetMap / OSM Japan**, **GSI (Geospatial Information Authority of Japan)**, **JMA**, and **P2PQuake** must be preserved.
- High-traffic forks or deployments using OSM Japan raster tiles must arrange appropriate tile hosting in accordance with OSM Japan tile server usage policies.

## References

- [src/SafetyMap.js](../../../src/SafetyMap.js)
- [src/AppleSafetyMap.js](../../../src/AppleSafetyMap.js)
- [src/hazardGeo.js](../../../src/hazardGeo.js)
- [src/hazardZones.cjs](../../../src/hazardZones.cjs)
- [src/mapFeatures.cjs](../../../src/mapFeatures.cjs)
- [src/mapViewport.cjs](../../../src/mapViewport.cjs)
