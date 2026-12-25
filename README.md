# AstroDial — Free Automation, MapLibre & AI Templates (`astrodial-templates`)

Ready-to-import MIT templates to connect **AstroDial v2.1** (9-tool Remote MCP on Apify Store & REST API on RapidAPI Hub / free API key) in under 5 minutes.

## Included Templates

1. **[`n8n-weekly-astro-digest.json`](./n8n-weekly-astro-digest.json)**: Weekly Sunday trigger (36 nodes) with theme routing, personal transits, error alerting and Slack/email delivery: fetches the 7-day cosmic calendar, splits `sign_house_impacts` into 12 zodiac items, and routes each sign's digest by theme for newsletters or social posts.
2. **[`n8n-voc-moon-calendar-sync.json`](./n8n-voc-moon-calendar-sync.json)**: Weekly Monday trigger (17 nodes) syncing **Void-of-Course (VoC) Moon** periods, **VoC-free New Moon Ritual Windows**, **Planetary Retrograde Stations** and **eclipses** to Google Calendar, with deduplication and failure alerts.
3. **[`n8n-daily-moon-agent.json`](./n8n-daily-moon-agent.json)**: Daily morning AI Astrologer briefing (28 nodes) with VoC alerting, week-ahead context and multi-channel delivery, calling `POST /v1/moon/daily` for Moon sign, phase & illumination %, next sign ingress, VoC alerts, sky-now retrogrades, and optional personal natal house transit.
4. **[`n8n-acg-relocation-agent.json`](./n8n-acg-relocation-agent.json)** *(Flagship 17-Node AI Workflow)*: AI Digital Nomad Astrocartography & Relocation Strategist — runs `POST /v1/astrocartography` (GeoJSON + Top 5 city ranking + Placidus Relocation Chart) and `POST /v1/natal/hybrid` (Western + English BaZi + Zi Wei) in parallel, routes by goal (`career` / `love` / `home & growth`) via `Switch` to dedicated planetary-line filters & LLM prompts, generates a **1-click interactive `geojson.io` world map link**, attaches the full `.geojson` file to a branded HTML Gmail report, and logs the Top 3 shortlist to Google Sheets.
5. **[`acg-maplibre-demo.html`](./acg-maplibre-demo.html)**: Lightweight MIT MapLibre GL JS visualization shell that renders AstroDial `/v1/astrocartography` GeoJSON planetary lines (MC/IC/ASC/DSC) and ranked city pins (zero calculation logic included).
6. **[`claude-desktop-config.json`](./claude-desktop-config.json)**: One-click Streamable HTTP Remote MCP configuration for Claude Desktop, Cursor, and Windsurf (9 read-only MCP tools, incl. Annual Report & Chart Timing).
7. **[`dify-http-tool-schema.yaml`](./dify-http-tool-schema.yaml)**: OpenAPI 3.1 tool schema (v2.1.0) covering all 12 AstroDial `POST /v1/*` REST endpoints (the 9 MCP tools, with chart timing split into returns + progressions, plus annual-report, chart SVG and eclipses; 9 house systems; free-key auth) for Dify, Coze, and Make custom HTTP connectors. Full reference: `GET https://api.astrodial.app/openapi.json`.

## Free Public 90-Day Cosmic Calendar (.ics)

Subscribe directly in Google Calendar or Apple Calendar (zero API key required, edge-cached every 6 hours):

```text
https://api.astrodial.app/public/cosmic-calendar.ics
```

## 5-Minute Setup

- **Official Website & Playground**: [https://astrodial.app](https://astrodial.app/?utm_source=github&utm_medium=readme&utm_campaign=v21_launch&utm_content=templates)
- **Free API Key (1,000 calls/month, no credit card)**: [https://astrodial.app/free-key/](https://astrodial.app/free-key/?utm_source=github&utm_medium=readme&utm_campaign=v21_launch&utm_content=templates_free_key) — send it as `Authorization: Bearer <key>` or `X-Api-Key: <key>` to `https://api.astrodial.app/v1/*` (summary-locked; flagship endpoints 10/month each).
- **For REST API (n8n / Dify / Make / MapLibre)**: Subscribe on [RapidAPI Hub](https://rapidapi.com/TeamAstroDial/api/astrodial?utm_source=github&utm_medium=readme&utm_campaign=v21_launch&utm_content=templates_rapidapi) (see [pricing](https://astrodial.app/pricing/?utm_source=github&utm_medium=readme&utm_campaign=v21_launch&utm_content=templates_pricing) and the [Apify Store MCP listing](https://apify.com/astrodial/astrodial-mcp?utm_source=github&utm_medium=readme&utm_campaign=v21_launch&utm_content=templates_apify)) (Basic $0/100 calls/month, Pro $6/10,000, Ultra $19/100,000, Mega $49/500,000; Annual Report from Pro up), set `X-RapidAPI-Key`, and import the workflow JSON or YAML schema.
- **For Remote MCP (Claude / Cursor / Windsurf)**: Copy your Apify Standby Actor URL and Apify token into `claude-desktop-config.json`.

## Privacy & License

- **Privacy Policy**: Zero PII retention — see [PRIVACY.md](./PRIVACY.md).
- **License**: MIT — Need a self-hosted commercial source license? Contact `astrodial.hq@gmail.com` or open an inquiry via [GitHub Issues](https://github.com/astrodial/astrodial-templates/issues).
