# Configuration and Environment Reference

## Runtime environment variables (`EXPO_PUBLIC_*`)

All `EXPO_PUBLIC_*` variables are inlined into shipped client bundles by Expo. **Never store secrets, private keys, or credentials in them.**

| Variable | Default (`src/config.js` / `.env.example`) | Required | Description |
| --- | --- | --- | --- |
| `EXPO_PUBLIC_SPLASH_MIN_MS` | `0` in code (`180` in `.env.example`), clamped to `0..600` | No | Optional minimum duration (ms) for the in-app startup splash |
| `EXPO_PUBLIC_REFRESH_SECONDS` | `120` (minimum `60` enforced) | No | Foreground polling interval in seconds |
| `EXPO_PUBLIC_JMA_PROXY_URL` | `""` | No | Base URL of the deployed Cloudflare JMA Atom Worker (`server/worker.js`); trailing slash stripped. When empty, weather categories show "Not configured" |
| `EXPO_PUBLIC_ROMAJI_API_URL` | `""` | No | Base URL of the optional Kuroshiro/Kuromoji Romaji service (`romaji-service/server.cjs`); trailing slash stripped |
| `EXPO_PUBLIC_PRIVACY_POLICY_URL` | `https://vominhthongss.github.io/safety-for-you/privacy/` | No | Public privacy policy URL linked from the Home screen |

## Build-time environment variables (`app.config.js`)

| Variable | Default | Required | Description |
| --- | --- | --- | --- |
| `EXPO_OWNER` | `vominhthongss` | No | Expo account owner slug |
| `EAS_PROJECT_ID` | `c112d170-b9c9-46ee-9368-084cd57158b3` | No | Linked EAS project UUID (override for forks) |
| `IOS_BUNDLE_ID` | `com.vominhthongss.safetyforyou` | No | iOS `bundleIdentifier` |
| `ANDROID_PACKAGE` | `com.vominhthongss.safetyforyou` | No | Android `package` name |

## `app.config.js` highlights

- **App identity**: `name: "Safety For You"`, `slug: "safety-for-you"`, `version: "0.1.0"`, `orientation: "portrait"`, `userInterfaceStyle: "automatic"`.
- **iOS**:
  - `supportsTablet: true`, `config.usesNonExemptEncryption: false`.
  - iOS 18 appearance icon variants: `light` (`assets/icon.png`), `dark` (`assets/icon-dark.png`), `tinted` (`assets/icon-tinted.png`).
  - `privacyManifests`: `NSPrivacyTracking: false`, required-reason API categories (`UserDefaults` `CA92.1`, `FileTimestamp` `C617.1`/`0A2A.1`/`3B52.1`, `SystemBootTime` `35F9.1`, `DiskSpace` `E174.1`/`85F4.1`), and unlinked coarse location for app functionality.
  - `expo-location` plugin disables background location (`isIosBackgroundLocationEnabled: false`) and supplies explicit foreground-only purpose strings.
- **Android**:
  - Permissions: `ACCESS_COARSE_LOCATION`, `ACCESS_FINE_LOCATION`, `VIBRATE`, `POST_NOTIFICATIONS`.
  - Blocked template permissions: `SYSTEM_ALERT_WINDOW`, `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`.
  - `allowBackup: false`, `isAndroidBackgroundLocationEnabled: false`.
  - `expo-build-properties`: `enableMinifyInReleaseBuilds: false`, `enableShrinkResourcesInReleaseBuilds: false`.
  - `expo-notifications`: status-bar icon `./assets/notification-icon.png`, tint `#0057D9`.

## `eas.json` profiles

| Profile | Distribution | Android buildType | Version auto-increment |
| --- | --- | --- | --- |
| `preview` | `internal` | `apk` | No |
| `production` | Store default | `app-bundle` (`.aab`) | Yes (`appVersionSource: "remote"`) |

## `wrangler.toml` (Cloudflare Worker)

- `name`: `safety-for-you-jma`
- `main`: `server/worker.js`
- `compatibility_date`: `2026-11-01`
- `[vars]`: `ALLOWED_ORIGIN = "*"` (restrict to specific origins if desired)

## References

- [.env.example](../../../.env.example)
- [app.config.js](../../../app.config.js)
- [eas.json](../../../eas.json)
- [wrangler.toml](../../../wrangler.toml)
- [src/config.js](../../../src/config.js)
