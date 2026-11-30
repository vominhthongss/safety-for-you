# System Architecture

## Overview

Safety For You is a JavaScript-only React Native client built on **Expo SDK 58** (`expo ~58.0.0`, `react-native 0.88.1`, `react 19.3.0`). The client consumes public disaster and geographic APIs directly over HTTPS/WSS and optionally integrates two lightweight self-hosted services for JMA weather headlines and Kanji-to-Romaji conversion.

```mermaid
flowchart LR
  subgraph Client["Mobile Client (Expo SDK 58 / React Native 0.88)"]
    App["App.js (Navigation & State)"]
    Data["src/data.js + hazardFacts.cjs"]
    Zones["src/hazardGeo.js + hazardZones.cjs"]
    Alert["src/userAlert.cjs + alarmNotify.js"]
    Map["src/SafetyMap.js"]
    IOSMap["src/AppleSafetyMap.js (MapKit)"]
    AndMap["WebView + Bundled Leaflet 1.9.4"]
    I18n["src/i18n.js + romanization.js"]

    App --> Data
    App --> Zones
    App --> Alert
    App --> Map
    App --> I18n
    Map -->|iOS| IOSMap
    Map -->|Android| AndMap
  end

  subgraph PublicAPIs["Public External Services"]
    P2P["P2PQuake v2 (REST + WSS)"]
    JMAGeo["JMA GeoJSON (earthquake.json / tsunami.json)"]
    GSI["GSI Evacuation Tiles (skhb01/02/04/05/08)"]
    OSM["OSM Japan Raster Tiles (maptiler-basic-en)"]
  end

  subgraph OptionalServices["Optional Self-Hosted Services"]
    Worker["Cloudflare Worker (server/worker.js)"]
    Romaji["Romaji Service (romaji-service/server.cjs)"]
    JMAAtom["JMA Atom Feeds (extra_l / regular_l / eqvol_l)"]
    Worker --> JMAAtom
  end

  Data --> P2P
  Data --> GSI
  Data -.->|EXPO_PUBLIC_JMA_PROXY_URL| Worker
  Zones --> JMAGeo
  AndMap --> OSM
  I18n -.->|EXPO_PUBLIC_ROMAJI_API_URL| Romaji
```

## Client layer breakdown

### 1. Application shell (`App.js`)

- Uses `@react-navigation/native` and `@react-navigation/native-stack` for screen navigation.
- Manages foreground polling (`EXPO_PUBLIC_REFRESH_SECONDS`, minimum 60 seconds), foreground P2PQuake WebSocket updates (`wss://api.p2pquake.net/v2/ws`), foreground GPS consent via `expo-location`, and local preferences (`AsyncStorage` for language, theme, and alarm opt-in).
- Enforces an optional short startup splash delay (`EXPO_PUBLIC_SPLASH_MIN_MS`, clamped to 0–600 ms).

### 2. Data ingestion and normalization (`src/data.js`, `src/hazardFacts.cjs`, `src/hazardView.cjs`)

- **P2PQuake v2**: Fetches recent reports (`/history?codes=551&codes=552&codes=556&limit=60`) with a 10-second `AbortController` timeout and deduplicates/sorts up to 100 reports by timestamp (`mergeReports`).
  - Code `551`: Earthquake observation information (`points[].isArea === true` extracted into `shakingAreas`).
  - Code `552`: Tsunami warning/advisory/cancellation (`areas[]` normalized into `tsunamiAreas`).
  - Code `556`: Earthquake Early Warning (EEW) forecast (`areas[]` extracted into `forecastAreas` for local user-impact checks).
- **GSI Evacuation Sites**: Converts user coordinates to Web Mercator zoom-10 tile indices (`tileCoordinates`, 3×3 neighborhood = 9 tiles) and queries `https://cyberjapandata.gsi.go.jp/xyz/{layer}/{z}/{x}/{y}.geojson`. Filters features by matching `disaster{N} === 1`, deduplicates, and sorts up to 100 nearest sites.
- **Optional JMA Weather Headlines**: Queries `{EXPO_PUBLIC_JMA_PROXY_URL}/hazards`. Throws `JMA_NOT_CONFIGURED` when unset so the UI renders an explicit unconfigured state.

### 3. Foreground user-impact alarm (`src/userAlert.cjs`, `src/alarmNotify.js`)

- `evaluateUserImpact(report, user, zones, now)` performs purely local geometric checks:
  - Rejects cancelled bulletins, invalid coordinates, or stale history (earthquakes > 10 min; tsunamis > 60 min).
  - For earthquakes: checks point-in-polygon against matched JMA Shindo 4+ (`MIN_ALARM_SHINDO = 40`) zones (including EEW forecast areas), with a 50 km epicenter proximity fallback when no zone matches.
  - For tsunamis: checks distance to matched JMA coastal line geometry (`NEAR_COAST_KM = 10`).
- When triggered and opted in, `src/alarmNotify.js` schedules an immediate local notification (Android `hazard-alarm` channel at `MAX` importance) and triggers a repeating vibration pattern until dismissed.

### 4. Optional backend services

- **Cloudflare JMA Worker (`server/worker.js`)**: Fetches JMA Atom XML feeds (`extra_l.xml`, `regular_l.xml`, `eqvol_l.xml`) with Cloudflare edge caching (`cacheTtl: 180`), classifies recent headlines by Japanese regex rules into 7 weather/volcano categories, and returns up to 160 deduplicated items at `GET /hazards`.
- **Romaji Service (`romaji-service/server.cjs`)**: Optional Node.js 22+ HTTP service using Kuroshiro + Kuromoji (`POST /romaji`) to convert dynamic Kanji place names to Hepburn Romaji when local dictionary lookup is insufficient.

## Key architectural boundaries and risks

- **No offline emergency guarantee**: Although Leaflet JS/CSS are bundled locally for Android, basemap tiles, P2PQuake feeds, JMA GeoJSON, and GSI shelter tiles all require Internet connectivity.
- **Foreground-only WebSocket and alarms**: Background location and push notifications are intentionally disabled. Users must rely on J-Alert and native OS Emergency Alerts when the app is closed.
- **Managed Expo workflow**: `ios/` and `android/` native directories are generated at build/prebuild time from `app.config.js` and are not committed to Git.

## References

- [Map and hazard zones](map-and-hazard-zones.md)
- [UI and localization](ui-and-localization.md)
- [Data sources and APIs](../04-reference/data-sources-and-apis.md)
