# Safety and Data Integrity Policy

## Overview and scope

Disaster-information software carries direct user-safety risks if unverified, stale, or inferred data is presented as an official warning. This policy defines the non-negotiable data, presentation, and privacy rules enforced across Safety For You.

## Source-of-truth rules

1. **Earthquake and tsunami measurements**: Use only source-verified fields from P2PQuake v2 (`codes=551,552,556`, originating from JMA). Never invent magnitude, Shindo, depth, epicenter coordinates, tsunami wave heights, or arrival times.
2. **Official geographic boundaries**: Match earthquake intensity areas strictly on P2PQuake `points[].isArea === true` against JMA `earthquake.json`. Individual observation stations lack coordinates in P2PQuake payloads and must never be geocoded or used to color entire municipalities. Match tsunami coastal zones strictly against JMA `tsunami.json`.
3. **Weather headlines are not active warnings**: The optional Cloudflare Worker (`server/worker.js`) parses recent JMA Atom feed titles only and tags responses with `kind: "RECENT_JMA_BULLETINS_NOT_ACTIVE_WARNINGS"`. Weather cards must remain visually neutral unless a future structured official adapter supplies `severityVerified: true` and a validated `warningGrade` (`advisory`, `warning`, or `emergency`).
4. **No fabricated translations or readings**: Never guess Kanji pronunciation using WanaKana alone. If a name is not in the reviewed dictionary (`src/placeReadings.cjs`) and the optional Kuroshiro/Kuromoji service is unconfigured or unreachable, display the original Japanese text without a placeholder.
5. **Cancelled bulletins**: Cancelled earthquake or tsunami reports must be displayed in neutral gray, never green or as an "all-clear" indicator.

## Required user-facing disclaimers

Every release must preserve:

- Explicit statement that Safety For You is an independent, unofficial aid and does **not** replace JMA, J-Alert, municipal orders, or emergency broadcasts.
- Visible data-source attribution (`P2PQuake / JMA`, `JMA`, `GSI`, `OpenStreetMap Japan`) and official issue timestamps (`Asia/Tokyo`).
- Clear notice that GSI designated emergency evacuation sites do not indicate live open/closed status or capacity.
- Clear notice that colored map zones show issued warning or observed-intensity areas, not wave propagation or inundation forecasts.
- Explicit error or not-configured states when network requests fail or optional services are unset.

## Location and notification consent

- **Foreground location only**: `app.config.js` disables background location on both platforms (`isAndroidBackgroundLocationEnabled: false`, `isIosBackgroundLocationEnabled: false`). Location is requested only for an explained, consent-based foreground purpose (showing the user on hazard maps and locating nearby evacuation sites). Denial must be handled gracefully without blocking access to bulletins.
- **Local notifications only**: `src/alarmNotify.js` requests notification permission only when the user enables the alarm toggle. No remote push token is registered.
- **Minimal data disclosure**: Device coordinates are used on-device for map display, local impact evaluation, and tile-coordinate queries to GSI/OSM Japan servers. Coordinates are not sent to any developer-operated server, and the optional Romaji service receives place/bulletin text only, never GPS coordinates.

## Secrets and repository hygiene

- Never commit signing certificates, Android upload keystores, Google Play service-account JSON keys, Apple `.p8`/`.p12` credentials, or API tokens to Git.
- Values prefixed with `EXPO_PUBLIC_` are embedded in shipped client bundles and must contain only non-secret public configuration.

## References

- [Repository contributor rules](../../../AGENTS.md)
- [Documentation style guide](../../STYLE_GUIDE.md)
- [Privacy policy](../../privacy/index.md)
- [Privacy declarations](../../PRIVACY-DECLARATIONS.md)
