# Local Development Guide

## Overview and scope

This guide explains how to install dependencies, configure environment variables, run Safety For You locally in Expo Go, execute automated tests, and export JS bundles for both iOS and Android.

## Prerequisites

- **Node.js 22+** and `npm`.
- **Expo Go matching SDK 58** installed on a physical iOS/Android device or simulator/emulator.
- Internet access on the test device for live P2PQuake feeds, JMA GeoJSON boundaries, GSI evacuation tiles, and OSM Japan raster tiles.

## Setup and launch

1. Install dependencies (this automatically runs `postinstall` → `node scripts/bundle-leaflet.cjs` to generate `src/generated/leafletAssets.js`):

   ```bash
   npm install
   ```

2. Create a local environment file from the template:

   ```bash
   cp .env.example .env
   ```

   All variables in `.env.example` are optional for basic earthquake, tsunami, and shelter functionality. See [Configuration and Environment Variables](../04-reference/configuration-and-env.md) for details.

3. Start the Metro bundler in Expo Go mode with a clean cache:

   ```bash
   npx expo start --go -c
   ```

4. Open the project in Expo Go (SDK 58) on iOS or Android.
   - **iOS**: Renders native Apple Maps (MapKit) via `react-native-maps` (`1.29.11`).
   - **Android**: Renders `react-native-webview` (`14.0.1`) with locally bundled Leaflet `1.9.4`.
   - No Google Maps API key or custom development client is required for Expo Go testing.

## Verification commands

Run the standard repository verification suite before opening a pull request:

```bash
npm test
npx expo install --check
npx expo export --platform android --output-dir dist-android
npx expo export --platform ios --output-dir dist-ios
```

### Verification boundaries

A passing `npm test` and successful `npx expo export` verify JavaScript logic, configuration invariants, and bundle compilation only. They do **not** validate:

- Native Apple Maps (MapKit) rendering on physical iOS hardware.
- Android WebView/Leaflet rendering, gestures, or tile loading.
- Location permission denial flows, alarm vibration/sound, Dark Mode contrast, or screen readers.
- Code signing, store compliance, or emergency-data latency.

Perform physical-device QA on both iOS and Android before any store submission.

## Useful npm scripts

| Command | Action |
| --- | --- |
| `npm start` | Start Expo development server |
| `npm run android` | Start Expo targeting Android |
| `npm run ios` | Start Expo targeting iOS |
| `npm test` | Run Node built-in test runner on `tests/*.test.cjs` |
| `npm run check` | Verify Expo SDK dependency compatibility (`expo install --check`) |
| `npm run bundle:maps` | Regenerate `src/generated/leafletAssets.js` from installed Leaflet `1.9.4` |
| `npm run check:screenshots` | Validate store screenshots under `store/screenshots/` |

## Troubleshooting

- **Metro cannot resolve `src/generated/leafletAssets.js`**: Run `npm run bundle:maps` (or `npm install`) and restart Metro with `-c`.
- **Expo Go refuses to open the project**: Verify that the installed Expo Go binary supports **SDK 58**. An SDK mismatch is not caused by MapLibre (MapLibre has been removed).
- **Weather categories show "Not configured"**: Expected behavior when `EXPO_PUBLIC_JMA_PROXY_URL` is empty. See [Optional Services Guide](optional-services.md).
- **Dynamic Kanji place names have no Romaji**: Expected behavior when a name is not in `src/placeReadings.cjs` and `EXPO_PUBLIC_ROMAJI_API_URL` is unset.

## References

- [package.json](../../../package.json)
- [.env.example](../../../.env.example)
- [Localized deployment guide (English)](../../deploy/DEPLOY.en.md)
