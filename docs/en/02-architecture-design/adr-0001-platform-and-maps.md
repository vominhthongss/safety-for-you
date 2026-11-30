# ADR-0001 Summary — Platform, Maps, and Data Boundaries

> **Canonical 13-locale ADRs:** This document summarizes the core architecture decisions for English readers within the `docs/en/` hierarchy. The canonical ADR synchronized across all 13 supported locales lives at [docs/adr/ADR-0001.en.md](../../adr/ADR-0001.en.md) (see [docs/README.md](../../README.md) for all 13 languages).

## Context

Safety For You is a free, nonprofit disaster-information app for Japan targeting Expo Go compatibility during development and zero-cost, API-key-free map rendering in production, while maintaining strict factual accuracy for earthquake, tsunami, and evacuation data.

## Key decisions

| Decision area | Adopted choice | Rationale |
| --- | --- | --- |
| **Runtime & language** | Expo SDK 58, React Native `0.88.1`, JavaScript | Broad device compatibility, Expo Go support without custom native builds for day-to-day testing, and low contributor barrier |
| **iOS map provider** | Native Apple Maps (MapKit) via `react-native-maps` (`1.29.11`) | Native performance, familiar iOS UX, no commercial API key required |
| **Android map provider** | `react-native-webview` (`14.0.1`) + locally bundled Leaflet `1.9.4` + OSM Japan `maptiler-basic-en` tiles | Eliminates Google Maps API key billing/setup and removes the legacy MapLibre native plugin (`MLRNCameraModule`) |
| **Android release minification** | R8 code shrinking and resource shrinking disabled via `expo-build-properties` | Chosen in PR #14 for predictable release builds; produces larger APK/AAB artifacts and must be re-evaluated before Google Play's February 2027 R8 optimization requirement |
| **Weather headlines** | Optional Cloudflare Worker (`server/worker.js`) parsing JMA Atom feeds | Avoids CORS/XML overhead in the client while explicitly marking output as recent headlines rather than verified active warnings |
| **Kanji Romaji** | Reviewed local dictionary + WanaKana for Kana + optional Kuroshiro/Kuromoji HTTP service | Prevents hallucinated Kanji readings while keeping the mobile bundle free of large morphological dictionaries |
| **Notifications & location** | Foreground-only location and local on-device notifications | Zero backend user-data collection, no push-token infrastructure, and minimal privacy footprint |

## Consequences and trade-offs

- **Platform parity requires testing both OSes**: A successful JS export (`npx expo export`) or test on one OS does not validate the other platform's map implementation (MapKit vs. WebView/Leaflet).
- **No background emergency alerting**: Users must keep Japan's native OS Emergency Alerts / J-Alert enabled for background and lock-screen warnings.
- **External service dependencies**: P2PQuake, JMA GeoJSON, GSI shelter tiles, and OSM Japan tiles require Internet connectivity and remain subject to their respective upstream terms and availability.

## References

- [Canonical ADR-0001 (English)](../../adr/ADR-0001.en.md)
- [Documentation index (all 13 locales)](../../README.md)
- [Release audit log](../05-operations-history/release-audit-log.md)
