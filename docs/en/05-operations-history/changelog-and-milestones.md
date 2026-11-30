# Changelog and Milestones

This log records major repository milestones verified from Git history (`main` branch).

## Recent milestones

| PR / Commit | Area | Summary |
| --- | --- | --- |
| **PR #21** (`e293115`) | Documentation | Added English publisher working documents (`RELEASE.md`, `RELEASE-AUDIT.md`, `PRIVACY-DECLARATIONS.md`, `REVIEW-NOTES.md`, `ADS-A-Z.md`) and updated `docs/README.md` |
| **PR #20** (`3516cd9`) | Assets & Tooling | Added Android status-bar notification icon, iOS 18 dark/tinted icon variants, and store screenshot capture/validation scripts (`scripts/capture-store-screenshot.sh`, `scripts/check-store-screenshots.cjs`) |
| **PR #19** (`a78d152`) | Store Compliance | Added iOS `privacyManifests`, `usesNonExemptEncryption: false`, explicit foreground-only location strings, Android `blockedPermissions`, `allowBackup: false`, removed unused URL scheme, and added `docs/privacy/` (`en`, `ja`, `vi`) with Home screen link |
| **PR #17** (`d70f605`) | Documentation | Added store image checklist (`docs/store_image.md`) |
| **PR #16** (`e2f8310`) | Assets | Added original app icons, Android adaptive/monochrome icons, splash logo, and Google Play listing graphics (`assets/`, `store/google-play/`) |
| **PR #15** (`1cd0f56`) | UI | Adopted native iOS stack navigation (`@react-navigation/native-stack`) and inset-grouped lists |
| **PR #14** (`6f79957`) | Android Build | Disabled R8 minification and resource shrinking for Android release builds via `expo-build-properties` |
| **PR #12–#13** | Release Config | Linked EAS project (`c112d170-b9c9-46ee-9368-084cd57158b3`) and configured `eas.json` (`preview` APK and `production` AAB profiles) |

## Earlier architectural foundations

- **Platform map split**: Adopted native Apple Maps (`src/AppleSafetyMap.js` via `react-native-maps`) on iOS and bundled Leaflet `1.9.4` + OSM Japan `maptiler-basic-en` in `react-native-webview` on Android; removed the legacy MapLibre plugin (`MLRNCameraModule`).
- **Source-verified hazard zones & severity**: Implemented JMA `earthquake.json` / `tsunami.json` GeoJSON matching (`src/hazardZones.cjs`, `src/hazardGeo.js`), area-center Shindo badges (`src/mapFeatures.cjs`), and progressive Shindo/tsunami severity palette (`src/hazardSeverity.cjs`).
- **Foreground impact alarm**: Implemented local geometric evaluation (`src/userAlert.cjs`) and local-only `expo-notifications` + vibration (`src/alarmNotify.js`).
- **13-locale i18n & Romaji**: Added 13 interface locales (`src/i18n.js`), reviewed prefecture/region dictionary (`src/placeReadings.cjs`), WanaKana Kana conversion, optional Kuroshiro/Kuromoji service (`romaji-service/`), and 13-locale ADR/deploy/store guides under `docs/`.

## References

- [Release audit log](release-audit-log.md)
- [RELEASE-AUDIT.md](../../RELEASE-AUDIT.md)
