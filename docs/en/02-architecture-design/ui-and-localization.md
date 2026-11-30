# UI, Accessibility, and Localization Design

## Visual and navigation design

Safety For You follows platform-idiomatic conventions across iOS and Android (detailed further in [UI_DESIGN.md](../../UI_DESIGN.md)):

- **Navigation**: Native stack navigation (`@react-navigation/native-stack`) with iOS-style inset-grouped lists and Settings-style category icon tiles (`CATEGORY_SYMBOLS` and `CATEGORY_TINTS` in `src/config.js`).
- **Theming (`src/theme.js`)**: Semantic iOS system colors and explicit Android Light/Dark palettes. Users can toggle Light/Dark Mode from the Home header; preference is stored in `AsyncStorage` and defaults to system `Appearance`.
- **Touch targets and accessibility**: Maintain minimum 44pt touch targets on iOS, readable contrast in both themes, and screen-reader-friendly labels.

## Severity color encoding (`src/hazardSeverity.cjs`)

Severity is never communicated by color alone: report cards pair a colored left accent bar with an explicit text label (e.g., `Shindo 3`, `Tsunami Warning`) and an official timestamp.

### Earthquake (JMA Shindo)

Color is mapped strictly from **maximum published JMA Shindo**, independent of earthquake magnitude (M):

| JMA Shindo | Application visualization color |
| --- | --- |
| `1` | Light blue |
| `2` | Blue |
| `3` | Green |
| `4` | Yellow |
| `5-` | Orange |
| `5+` | Deep orange |
| `6-` | Red |
| `6+` | Magenta |
| `7` | Dark purple |

### Tsunami and weather reports

- **Tsunami**: Advisory (yellow), Warning (red), Major Warning (purple), Cancelled (neutral gray—never green).
- **Weather headlines**: Neutral styling by default. Color encoding is enabled only if a structured official adapter sets `severityVerified: true` and a valid `warningGrade` (`advisory`, `warning`, `emergency`).
- **Timestamps (`src/dateTime.cjs`)**: Formatted in `Asia/Tokyo` with localized same-day indicators. Timestamp tint uses semantic/system indigo, intentionally distinct from hazard severity colors.

## Localization (13 locales)

`src/i18n.js` supports 13 interface locales, detected via `expo-localization` and overridable by the user:

`en`, `ja`, `vi`, `zh-CN`, `zh-TW`, `ko`, `tl`, `ne`, `id`, `pt`, `my`, `th`, `hi`

- In the language picker, Japanese is always labeled **`日本語`** without Romaji.
- Core documentation (ADR, deployment, and store release guides) is maintained across all 13 locales under `docs/adr/`, `docs/deploy/`, and `docs/stores/`.

## Romaji normalization architecture

Japanese disaster bulletins and evacuation site names frequently contain Kanji whose readings are context-dependent. To prevent dangerous mispronunciations, Romaji conversion follows a strict layered fallback (`src/romanization.js`, `src/romajiLabel.cjs`, `src/placeReadings.cjs`, `src/romajiComposition.cjs`):

1. **Static UI strings (`src/jaRomaji.js`)**: Manually verified Romaji bundled offline.
2. **Reviewed place-name dictionary (`src/placeReadings.cjs`)**: Covers all 47 prefectures, frequent epicenters, coastal forecast regions, and common JMA fixed phrases. `src/romajiComposition.cjs` composes multi-region names (e.g., `宮城県 · 岩手県` → `Miyagi-ken · Iwate-ken`) without guessing unknown Kanji.
3. **Kana-only text**: Converted locally on-device using **WanaKana `5.3.1`**.
4. **Dynamic Kanji (optional)**: Sent to the self-hosted Kuroshiro/Kuromoji service (`EXPO_PUBLIC_ROMAJI_API_URL`) when configured.
5. **Fallback**: If no verified reading is available, the original Japanese text is shown without a guessed reading or placeholder.

Both native Apple Maps callouts (iOS) and Leaflet popups (Android) share `src/romajiLabel.cjs`.

## References

- [UI_DESIGN.md](../../UI_DESIGN.md)
- [src/theme.js](../../../src/theme.js)
- [src/hazardSeverity.cjs](../../../src/hazardSeverity.cjs)
- [src/i18n.js](../../../src/i18n.js)
- [src/romanization.js](../../../src/romanization.js)
- [src/romajiLabel.cjs](../../../src/romajiLabel.cjs)
