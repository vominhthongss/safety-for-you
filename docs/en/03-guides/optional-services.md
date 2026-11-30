# Optional Backend Services Guide

## Overview and scope

Safety For You works without any developer-operated backend for earthquakes, tsunamis, JMA hazard zones, and GSI evacuation shelters. Two **optional** self-hosted services extend the client:

1. **Cloudflare JMA Atom Worker (`server/worker.js`)** — Categorizes recent JMA weather and volcano bulletin headlines.
2. **Romaji Service (`romaji-service/server.cjs`)** — Converts dynamic Kanji place names to Hepburn Romaji using Kuroshiro and Kuromoji.

---

## 1. Cloudflare JMA Atom Worker

### Prerequisites

- A Cloudflare account and `wrangler` CLI (invocable via `npx wrangler`).
- Review [wrangler.toml](../../../wrangler.toml) (`name = "safety-for-you-jma"`, `main = "server/worker.js"`, `compatibility_date = "2026-11-01"`).

### Deployment procedure

1. Authenticate Wrangler with Cloudflare:

   ```bash
   npx wrangler login
   ```

2. Deploy the Worker:

   ```bash
   npx wrangler deploy
   ```

3. Verify the deployed endpoint:

   ```bash
   curl -s https://<your-worker-subdomain>.workers.dev/hazards
   ```

   Expected response shape:

   ```json
   {
     "updatedAt": "2026-11-30T00:00:00.000Z",
     "kind": "RECENT_JMA_BULLETINS_NOT_ACTIVE_WARNINGS",
     "items": [],
     "degraded": false
   }
   ```

4. Set `EXPO_PUBLIC_JMA_PROXY_URL=https://<your-worker-subdomain>.workers.dev` in `.env` (or EAS build environment) and restart Metro.

### Safety limitation

The Worker inspects JMA Atom feed titles only (`extra_l.xml`, `regular_l.xml`, `eqvol_l.xml`). It does **not** parse authoritative XML bodies, active warning state, affected municipalities, or numerical weather observations. Do not treat its output as a real-time active alert feed.

---

## 2. Optional Kuroshiro / Kuromoji Romaji Service

### Prerequisites

- **Node.js 22+** on a host you control.
- An HTTPS reverse proxy (TLS, rate limiting, and abuse protection) if exposed to mobile clients.

### Local / server startup procedure

1. Install service dependencies and start the HTTP server:

   ```bash
   cd romaji-service
   npm install
   PORT=3088 npm start
   ```

2. Test the endpoint:

   ```bash
   curl -s -X POST http://localhost:3088/romaji \
     -H "Content-Type: application/json" \
     -d '{"texts":["地震","名古屋市"]}'
   ```

   Example response (exact tokenizer output may vary):

   ```json
   {
     "romaji": ["jishin", "nagoya-shi"]
   }
   ```

3. Expose the service behind HTTPS, set `EXPO_PUBLIC_ROMAJI_API_URL=https://your-domain.example` in `.env`, and restart Metro.

### Privacy and safety notes

- The client sends bulletin and place-name strings only—never raw GPS coordinates.
- Morphological tokenization can misread rare Japanese place or facility names. Never rely on automatic Romaji alone to choose evacuation destinations.
- If the service is unconfigured or offline, the app falls back cleanly to the reviewed local dictionary (`src/placeReadings.cjs`), WanaKana for Kana, or the original Japanese text.

## References

- [server/worker.js](../../../server/worker.js)
- [wrangler.toml](../../../wrangler.toml)
- [romaji-service/README.md](../../../romaji-service/README.md)
- [Data sources and APIs](../04-reference/data-sources-and-apis.md)
