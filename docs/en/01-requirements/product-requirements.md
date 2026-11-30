# Product Requirements

## Overview and scope

**Safety For You** is a free, nonprofit, MIT-licensed, independent disaster-information mobile application for residents and visitors in Japan. It is built with Expo SDK 58, React Native (`0.88.1`), and JavaScript.

The application consolidates public earthquake, tsunami, weather-headline, and evacuation-site information into a multilingual, accessible mobile interface. It is strictly a **supplementary information aid** and does not replace the Japan Meteorological Agency (JMA), J-Alert, municipal announcements, or emergency broadcasts.

## Target users

- Foreign residents, students, workers, and travelers in Japan who need disaster information in their own language alongside original Japanese place names and optional Romaji readings.
- Japanese-speaking residents who want a lightweight, ad-free viewer for P2PQuake bulletins, official JMA hazard boundaries, and Geospatial Information Authority of Japan (GSI) designated emergency evacuation sites.

## Functional requirements

### 1. Hazard categories and live/recent feeds

The Home screen presents 10 categories defined in `src/config.js`:

| Category ID | Source | Required behavior |
| --- | --- | --- |
| `earthquake` | P2PQuake v2 REST (`codes=551,552,556`) and foreground WebSocket | Display magnitude (M), JMA Shindo (measured or predicted), hypocenter depth, issue timestamp (`Asia/Tokyo`), and source attribution when reported |
| `tsunami` | P2PQuake v2 (`code=552`) | Display affected coastal regions, warning grade (advisory, warning, major warning), forecast wave heights, arrival estimates, and cancellation state |
| `typhoon`, `rain`, `flood`, `landslide`, `volcano`, `snow`, `heat` | Optional Cloudflare Worker (`EXPO_PUBLIC_JMA_PROXY_URL`) reading JMA Atom feeds | Display categorized recent JMA bulletin headlines with source link and timestamp, or an explicit "Not configured" state when unset |
| `shelter` | GSI designated emergency evacuation place GeoJSON tiles (`skhb01`, `skhb02`, `skhb04`, `skhb05`, `skhb08`) | Filter nearby designated emergency evacuation sites by hazard type around the user's foreground GPS location |

### 2. Interactive hazard maps

- **iOS**: Render native Apple Maps (MapKit) through `react-native-maps` (`src/AppleSafetyMap.js`).
- **Android**: Render `react-native-webview` with locally bundled Leaflet `1.9.4` and OpenStreetMap Japan `maptiler-basic-en` raster tiles (`src/SafetyMap.js`).
- Display the user's foreground position (when granted), verified earthquake epicenters, matched JMA earthquake intensity polygons with area-center Shindo badges, matched JMA tsunami forecast coastal lines, and nearby GSI evacuation sites.
- Fit the map viewport (`src/mapViewport.cjs`) to include the user position, selected epicenter, and loaded official hazard zones. If location permission is denied, focus on the event only.
- Never place a synthetic pin for regional bulletins that lack verified coordinates.

### 3. Foreground user-impact alarm

- Evaluate incoming source-verified earthquake and tsunami bulletins against the user's foreground location (`src/userAlert.cjs`).
- Trigger an in-app alarm screen, vibration pattern, and local on-device notification (`src/alarmNotify.js`) only when the user opts in and the bulletin meets verified impact thresholds (e.g., inside a JMA area with Shindo 4 or higher, within 50 km of a Shindo 4+ epicenter when no area geometry matches, or within 10 km of a JMA tsunami forecast coastline).
- Ignore historical bulletins replayed at launch (earthquakes older than 10 minutes; tsunami bulletins older than 60 minutes) and cancelled bulletins.

### 4. Multilingual support and Romaji

- Support exactly 13 locales in `src/i18n.js`: `en`, `ja`, `vi`, `zh-CN`, `zh-TW`, `ko`, `tl`, `ne`, `id`, `pt`, `my`, `th`, `hi`.
- Display `日本語` without Romaji in the language picker.
- Provide reviewed local readings (`src/placeReadings.cjs`) and local Kana conversion via WanaKana (`5.3.1`), with optional Kanji-to-Romaji conversion via a self-hosted Kuroshiro/Kuromoji service (`EXPO_PUBLIC_ROMAJI_API_URL`).

### 5. Safety guidance and appearance

- Provide concise, hazard-specific safety and evacuation guidance (`src/SafetyGuide.js`, `src/safetyGuide.cjs`), including practical reminders for foreign residents (identification documents, residence card/passport if safely within reach, medication, water).
- Support Light and Dark Mode (`src/theme.js`) persisted in AsyncStorage, defaulting to system appearance.
- Provide a visible link to the public privacy policy (`EXPO_PUBLIC_PRIVACY_POLICY_URL`) from the Home screen.

## Non-functional requirements

| Area | Requirement |
| --- | --- |
| **Accessibility** | Preserve readable text, Dynamic Type / text scaling compatibility, clear non-color-only severity labels (colored bar + text), and minimum 44pt iOS touch targets |
| **Platform policy & privacy** | Zero ads, zero analytics/tracking SDKs, no user accounts, no push tokens, foreground-only location with explicit consent and graceful denial handling |
| **Security** | No secrets in Git or `EXPO_PUBLIC_*` variables; safe JSON message passing to Android WebView using `textContent` (never `innerHTML`) |
| **Reliability boundaries** | Handle network failures, missing optional services, and denied permissions with explicit UI states rather than silent fallbacks or fabricated data |
| **Licensing** | Repository source code is MIT-licensed ([LICENSE](../../../LICENSE)); third-party map tiles and official data retain their respective terms and required attributions |

## Explicit non-goals

The following capabilities are **out of scope** for the current architecture:

- Background location tracking or background push-notification alerting when the app is closed.
- Real-time seismic wave propagation, tsunami travel-time modeling, or street-level flood/inundation simulation.
- Live shelter occupancy or open/closed operational status.
- Offline map-tile caching or offline emergency-alert guarantees.
- Monetization, advertising, in-app purchases, or third-party behavioral analytics.

## References

- [App configuration](../../../app.config.js)
- [Runtime configuration](../../../src/config.js)
- [Safety and data policy](safety-and-data-policy.md)
- [System architecture](../02-architecture-design/system-architecture.md)
