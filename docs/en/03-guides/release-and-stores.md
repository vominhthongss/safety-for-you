# Release and App Store Submission Guide

## Overview and scope

This guide summarizes the end-to-end release workflow for Google Play (Android) and the Apple App Store (iOS) using **EAS Build**. For complete step-by-step console answers and checklists, follow the companion working documents linked below.

> **Important:** Build success (`npx expo export`, `eas build`, or `eas submit`) does **not** prove physical-device readiness, signing correctness on target hardware, or store review approval.

## Prerequisites

- **EAS CLI** `>= 16.0.0` (`eas.json`) and an Expo account linked to project `c112d170-b9c9-46ee-9368-084cd57158b3` (override with `EAS_PROJECT_ID` for forks).
- **Google Play Developer account** (Android package `com.vominhthongss.safetyforyou`, or `ANDROID_PACKAGE` override).
- **Apple Developer Program account** (iOS bundle ID `com.vominhthongss.safetyforyou`, or `IOS_BUNDLE_ID` override).
- **Published privacy policy**: Enable GitHub Pages from `main` / `/docs` so `https://vominhthongss.github.io/safety-for-you/privacy/` is publicly reachable (or set `EXPO_PUBLIC_PRIVACY_POLICY_URL`).
- **Store screenshots**: Captured via `scripts/capture-store-screenshot.sh` and validated with `npm run check:screenshots`.
- **Credentials discipline**: Keep upload keystores, Google Play service-account JSON files, and Apple certificates/API keys outside Git.

## Release procedure

1. **Run local verification**:

   ```bash
   npm install
   npm test
   npx expo install --check
   npx expo export --platform android --output-dir dist-android
   npx expo export --platform ios --output-dir dist-ios
   ```

2. **Run the pre-submission compliance audit on a scratch prebuild** (never leave generated `ios/` or `android/` directories committed in the repository):

   ```bash
   rm -rf ../sfy-audit && mkdir ../sfy-audit && git archive HEAD | tar -x -C ../sfy-audit
   cp -R node_modules ../sfy-audit/
   (cd ../sfy-audit && CI=1 npx expo prebuild --no-install)
   bash ../app-store-compliance/agent-os/hooks/app-store-compliance-guard.sh ../sfy-audit
   ```

   See [Release Audit Log](../05-operations-history/release-audit-log.md) for verified scanner verdicts and known false positives.

3. **Build internal test artifacts (`preview` profile)**:

   ```bash
   npx eas-cli build --platform android --profile preview
   npx eas-cli build --platform ios --profile preview
   ```

   Test on physical Android and iOS devices: Apple Maps vs. Leaflet rendering, GPS granted and denied, Dark Mode, alarm opt-in and denial, Android status-bar notification icon (white shield glyph), and offline/error states.

4. **Validate store screenshots**:

   ```bash
   npm run check:screenshots
   ```

5. **Build production store artifacts (`production` profile)**:

   ```bash
   npx eas-cli build --platform android --profile production
   npx eas-cli build --platform ios --profile production
   ```

   - `production` enables `autoIncrement: true` (`appVersionSource: "remote"`) and outputs an Android App Bundle (`.aab`) and iOS `.ipa`.

6. **Submit and complete store console disclosures**:
   - Complete Google Play Data Safety, App Access, and Target Audience forms using [PRIVACY-DECLARATIONS.md](../../PRIVACY-DECLARATIONS.md) and [REVIEW-NOTES.md](../../REVIEW-NOTES.md).
   - Complete App Store Connect App Privacy, Age Rating, and Review Notes using the same references.
   - Declare **no ads** per [ADS-A-Z.md](../../ADS-A-Z.md).

## Known release considerations

- **Android R8 minification**: Currently disabled in `app.config.js` (`enableMinifyInReleaseBuilds: false`, `enableShrinkResourcesInReleaseBuilds: false`). Re-evaluate before **February 2027**, when Google Play requires minimum R8 optimization coverage.
- **iPad support**: `ios.supportsTablet` is `true`, which requires a 13-inch iPad screenshot for App Store submission.

## Companion release documents

| Document | Purpose |
| --- | --- |
| [RELEASE.md](../../RELEASE.md) | Detailed ordered publisher runbook |
| [RELEASE-AUDIT.md](../../RELEASE-AUDIT.md) | Compliance audit findings and publisher checklist |
| [PRIVACY-DECLARATIONS.md](../../PRIVACY-DECLARATIONS.md) | Google Play Data Safety & App Store Privacy answers |
| [REVIEW-NOTES.md](../../REVIEW-NOTES.md) | Reviewer instructions for App Review and Play Console |
| [ADS-A-Z.md](../../ADS-A-Z.md) | No-ads declaration and policy guardrails |
| [store/README.md](../../../store/README.md) | Store icon, feature graphic, and screenshot inventory |
| [STORE_RELEASE.en.md](../../stores/STORE_RELEASE.en.md) | Canonical localized store release guide (13 locales) |
