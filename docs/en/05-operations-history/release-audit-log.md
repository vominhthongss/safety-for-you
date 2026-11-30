# Release Compliance Audit Log

## 2026-11-24 — App Store & Google Play Compliance Audit

- **Tooling**: `mjmirza/app-store-compliance` `v2.5.1` (112 dated source rules) executed against a scratch `npx expo prebuild --no-install` copy, combined with manual inspection of generated `Info.plist`, `AndroidManifest.xml`, and `PrivacyInfo.xcprivacy`.
- **Full source report**: [docs/RELEASE-AUDIT.md](../../RELEASE-AUDIT.md).

### Summary of results

| Scan stage | Result | Findings |
| --- | --- | --- |
| **Initial scan (before PR #19)** | `BLOCKED` | 1 critical, 12 high, 3 medium |
| **Post-fix scan (after PR #19 and PR #20)** | `CLEAR` | 0 critical, 7 high (1 intentional, 6 false positives/template defaults), 3 medium |

### Resolved compliance items

| Item | Resolution | Reference |
| --- | --- | --- |
| Missing app-level iOS `PrivacyInfo.xcprivacy` | Added `ios.privacyManifests` (required-reason APIs, unlinked coarse location, `NSPrivacyTracking: false`) | PR #19 (`app.config.js`) |
| Missing public privacy policy | Added `docs/privacy/` (`index.md`, `ja.md`, `vi.md`) and in-app Home link | PR #19 (`docs/privacy/`, `App.js`) |
| Missing iOS export-compliance flag | Set `ios.config.usesNonExemptEncryption: false` | PR #19 (`app.config.js`) |
| Generic `expo-location` "Always" / precise-location strings | Replaced with explicit foreground-only explanations | PR #19 (`app.config.js`) |
| Unused Android template permissions & cloud backup | Blocked `SYSTEM_ALERT_WINDOW`, `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`; set `allowBackup: false` | PR #19 (`app.config.js`) |
| Unused `safetyforyou://` URL scheme | Removed `expo.scheme` | PR #19 (`app.config.js`) |
| Android notification icon & iOS 18 icon variants | Added white-glyph notification icon and iOS 18 dark/tinted icons | PR #20 (`assets/`, `app.config.js`) |
| Store screenshot capture & validation | Added `scripts/capture-store-screenshot.sh` and `scripts/check-store-screenshots.cjs` | PR #20 (`scripts/`) |

### Accepted / intentional exceptions

- **`ANDROID-R8-OPTIMIZATION-MISSING`**: R8 minification and resource shrinking remain intentionally disabled (`enableMinifyInReleaseBuilds: false`, `enableShrinkResourcesInReleaseBuilds: false`, PR #14). **Action required before February 2027**: re-evaluate to meet Google Play's minimum R8 optimization coverage requirement.

### Remaining publisher blockers (external to code)

1. Publish GitHub Pages from `main` / `/docs` and verify `https://vominhthongss.github.io/safety-for-you/privacy/` loads publicly.
2. Confirm the repository is public so the support URL (`https://github.com/vominhthongss/safety-for-you/issues`) is accessible to anonymous users.
3. Run physical-device QA on both Android (`preview` APK) and iOS (TestFlight), including verifying the Android status-bar notification shield icon.
4. Capture and validate store screenshots with `npm run check:screenshots` (including a 13-inch iPad screenshot while `ios.supportsTablet: true`).
5. Complete Google Play Console and App Store Connect metadata, privacy disclosures, age ratings, and review notes.
