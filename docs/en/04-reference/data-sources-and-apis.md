# Data Sources and API Reference

## Public external endpoints

| Provider | Endpoint / URL | Usage in client | Caching / timeout |
| --- | --- | --- | --- |
| **P2PQuake v2 REST** | `https://api.p2pquake.net/v2/history?codes=551&codes=552&codes=556&limit=60` | Recent earthquakes (`551`), tsunamis (`552`), and EEW (`556`) (`src/data.js`) | 10 s `AbortController` timeout; polled at `EXPO_PUBLIC_REFRESH_SECONDS` (min 60 s) |
| **P2PQuake v2 WebSocket** | `wss://api.p2pquake.net/v2/ws` | Foreground real-time updates for codes `551`, `552`, `556` | Foreground only |
| **JMA Earthquake Areas GeoJSON** | `https://www.data.jma.go.jp/bosai/common/const/geojson/earthquake.json` | Official intensity-zone polygons matched on `points[].isArea === true` (`src/hazardGeo.js`, `src/hazardZones.cjs`) | 24-hour in-memory cache |
| **JMA Tsunami Coasts GeoJSON** | `https://www.data.jma.go.jp/bosai/common/const/geojson/tsunami.json` | Official coastal forecast-zone lines matched on code `552` `areas[]` | 24-hour in-memory cache |
| **GSI Evacuation Tiles** | `https://cyberjapandata.gsi.go.jp/xyz/{layer}/{z}/{x}/{y}.geojson` | Designated emergency evacuation sites in a 3×3 zoom-10 tile grid (`skhb01`, `skhb02`, `skhb04`, `skhb05`, `skhb08`) | 10 s timeout; top 100 nearest sites |
| **OSM Japan Raster Tiles** | `https://tile.openstreetmap.jp/styles/maptiler-basic-en/{z}/{x}/{y}.png` | English-label basemap tiles for Android Leaflet WebView (`src/SafetyMap.js`) | Browser/WebView HTTP cache |

### GSI shelter layer mapping (`src/config.js`)

| Hazard key | GSI tile layer | GeoJSON suitability property |
| --- | --- | --- |
| `flood` | `skhb01` | `disaster1` |
| `landslide` | `skhb02` | `disaster2` |
| `earthquake` | `skhb04` | `disaster4` |
| `tsunami` | `skhb05` | `disaster5` |
| `volcano` | `skhb08` | `disaster8` |

---

## Optional Cloudflare JMA Worker (`server/worker.js`)

### Endpoint

`GET /hazards`

- Upstream feeds:
  - `https://www.data.jma.go.jp/developer/xml/feed/extra_l.xml`
  - `https://www.data.jma.go.jp/developer/xml/feed/regular_l.xml`
  - `https://www.data.jma.go.jp/developer/xml/feed/eqvol_l.xml`
- Edge cache: `cf.cacheTtl: 180`; response header `Cache-Control: public, max-age=120`.
- Classification rules (`RULES`): `typhoon`, `flood`, `landslide`, `rain`, `volcano`, `snow`, `heat`.
- Link filter: Only entries whose `<link href>` matches `^https://www\.data\.jma\.go\.jp/developer/xml/` are accepted.

### Response payload (`200 OK`)

```json
{
  "updatedAt": "2026-11-30T00:00:00.000Z",
  "kind": "RECENT_JMA_BULLETINS_NOT_ACTIVE_WARNINGS",
  "items": [
    {
      "id": "jma-...",
      "category": "rain",
      "title": "...",
      "description": "...",
      "source": "JMA",
      "time": "2026-11-30T00:00:00Z",
      "url": "https://www.data.jma.go.jp/developer/xml/...",
      "coordinate": null
    }
  ],
  "degraded": false
}
```

- Returns `503` (`{"error":"JMA_UNAVAILABLE"}`) if all three upstream feeds fail.
- Returns `404` (`{"error":"not_found"}`) for unknown routes or methods other than `GET`/`OPTIONS`.

---

## Optional Romaji Service (`romaji-service/server.cjs`)

### Endpoint

`POST /romaji`

- **Request**:

  ```json
  {
    "texts": ["地震", "名古屋市"]
  }
  ```

- **Response**:

  ```json
  {
    "romaji": ["jishin", "nagoya-shi"]
  }
  ```

- Converts Kanji/Kana text to Hepburn Romaji using Kuroshiro + Kuromoji. Receives place/bulletin names only—never GPS coordinates.

## References

- [P2PQuake JSON API v2](https://www.p2pquake.net/develop/json_api_v2/)
- [GSI Map Tiles](https://maps.gsi.go.jp/development/ichiran.html)
- [OSMFJ Tileserver Wiki](https://wiki.openstreetmap.org/wiki/Japan/OSMFJ_Tileserver)
- [src/data.js](../../../src/data.js)
- [server/worker.js](../../../server/worker.js)
