# 02 — Architecture & Design

This section documents the technical architecture, map rendering strategy, hazard-zone matching pipeline, UI/localization design, and core architecture decisions of **Safety For You**.

## Documents

| Document | Scope |
| --- | --- |
| [system-architecture.md](system-architecture.md) | High-level system topology, client layers, data ingestion, foreground alarm pipeline, and optional backend services |
| [map-and-hazard-zones.md](map-and-hazard-zones.md) | Platform map split (Apple Maps vs. Leaflet/WebView), JMA GeoJSON zone matching, GSI shelter tiling, and viewport framing |
| [ui-and-localization.md](ui-and-localization.md) | Native iOS/Android UI conventions, theme tokens, severity color encoding, 13-locale i18n, and Romaji normalization |
| [adr-0001-platform-and-maps.md](adr-0001-platform-and-maps.md) | Architecture Decision Record summary for Expo SDK 58, platform-specific maps, and data boundaries (with links to all 13 localized ADRs) |

## Legacy and localized architecture references

- [ARCHITECTURE.md](../../ARCHITECTURE.md) — Concise repository-root architecture overview
- [UI_DESIGN.md](../../UI_DESIGN.md) — Detailed iOS/Android visual and interaction guidelines
- [ADR-0001 (English)](../../adr/ADR-0001.en.md) — Canonical English ADR synchronized across 13 locales
