# AstroDial — Free Automation, MapLibre & AI Templates (`astrodial-templates`)

Ready-to-import MIT templates to connect **AstroDial v2.0** (Remote MCP on Apify Store & REST API on RapidAPI Hub) in under 5 minutes.

## Included Templates

1. **[`n8n-weekly-astro-digest.json`](./n8n-weekly-astro-digest.json)**: Weekly Sunday trigger fetching the 7-day cosmic calendar and splitting `sign_house_impacts` into 12 zodiac items for newsletters or social posts.
2. **[`n8n-voc-moon-calendar-sync.json`](./n8n-voc-moon-calendar-sync.json)**: Weekly Monday trigger syncing **Void-of-Course (VoC) Moon** periods, **VoC-free New Moon Ritual Windows**, and **Planetary Retrograde Stations** directly to Google Calendar.
3. **[`n8n-daily-moon-agent.json`](./n8n-daily-moon-agent.json)**: Daily morning AI Astrologer briefing calling `POST /v1/moon/daily` for Moon sign, phase & illumination %, next sign ingress, VoC alerts, sky-now retrogrades, and optional personal natal house transit.
4. **[`n8n-acg-relocation-agent.json`](./n8n-acg-relocation-agent.json)** *(Flagship 17-Node AI Workflow)*: AI Digital Nomad Astrocartography & Relocation Strategist — runs `POST /v1/astrocartography` (GeoJSON + Top 5 city ranking + Placidus Relocation Chart) and `POST /v1/natal/hybrid` (Western + English BaZi + Zi Wei) in parallel, routes by goal (`career` / `love` / `home & growth`) via `Switch` to dedicated planetary-line filters & LLM prompts, generates a **1-click interactive `geojson.io` world map link**, attaches the full `.geojson` file to a branded HTML Gmail report, and logs the Top 3 shortlist to Google Sheets.
5. **[`acg-maplibre-demo.html`](./acg-maplibre-demo.html)**: Lightweight MIT MapLibre GL JS visualization shell that renders AstroDial `/v1/astrocartography` GeoJSON planetary lines (MC/IC/ASC/DSC) and ranked city pins (zero calculation logic included).
6. **[`claude-desktop-config.json`](./claude-desktop-config.json)**: One-click Streamable HTTP Remote MCP configuration for Claude Desktop, Cursor, and Windsurf (7 read-only MCP tools).
7. **[`dify-http-tool-schema.yaml`](./dify-http-tool-schema.yaml)**: OpenAPI 3.1 tool schema (v2.0.0) covering all 7 AstroDial REST endpoints for Dify, Coze, and Make custom HTTP connectors.

## Free Public 90-Day Cosmic Calendar (.ics)

Subscribe directly in Google Calendar or Apple Calendar (zero API key required, edge-cached every 6 hours):

```text
https://api.astrodial.app/public/cosmic-calendar.ics
```

## 5-Minute Setup

- **Official Website & Playground**: [https://astrodial.app](https://astrodial.app)
- **For REST API (n8n / Dify / Make / MapLibre)**: Subscribe on [RapidAPI Hub](https://rapidapi.com/TeamAstroDial/api/astrodial) (Free Basic tier includes 100 calls/month), set `X-RapidAPI-Key`, and import the workflow JSON or YAML schema.
- **For Remote MCP (Claude / Cursor / Windsurf)**: Copy your Apify Standby Actor URL and Apify token into `claude-desktop-config.json`.

## Privacy & License

- **Privacy Policy**: Zero PII retention — see [PRIVACY.md](./PRIVACY.md).
- **License**: MIT — Need a self-hosted commercial source license? Contact `astrodial.hq@gmail.com` or open an inquiry via [GitHub Issues](https://github.com/astrodial/astrodial-templates/issues).
