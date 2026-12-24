# AstroDial — Free Automation & AI Templates (`astrodial-templates`)

Ready-to-import MIT templates to connect **AstroDial** (Remote MCP on Apify Store & REST API on RapidAPI Hub) in under 5 minutes.

## Included Templates

1. **[`n8n-weekly-astro-digest.json`](./n8n-weekly-astro-digest.json)**: Weekly Sunday trigger fetching the 7-day cosmic calendar and splitting `sign_house_impacts` into 12 zodiac items for newsletters or social posts.
2. **[`n8n-voc-moon-calendar-sync.json`](./n8n-voc-moon-calendar-sync.json)**: Weekly Monday trigger syncing **Void-of-Course (VoC) Moon** periods, **VoC-free New Moon Ritual Windows**, and **Mercury/Planetary Retrograde Stations** directly to Google Calendar or Notion.
3. **[`claude-desktop-config.json`](./claude-desktop-config.json)**: One-click Streamable HTTP Remote MCP configuration for Claude Desktop, Cursor, and Windsurf.
4. **[`dify-http-tool-schema.yaml`](./dify-http-tool-schema.yaml)**: OpenAPI 3.1 tool schema for Dify, Coze, and Make custom HTTP connectors.

## 5-Minute Setup

- **For REST API (n8n / Dify / Make)**: Subscribe on RapidAPI Hub (Free Basic tier includes 100 calls/month), set `RAPIDAPI_KEY`, and import the workflow JSON or YAML schema.
- **For Remote MCP (Claude / Cursor / Windsurf)**: Copy your Apify Standby Actor URL and Apify token into `claude-desktop-config.json`.

## Privacy & License

- **Privacy Policy**: Zero PII retention — see [PRIVACY.md](./PRIVACY.md).
- **License**: MIT — Need a self-hosted commercial source license? Contact `astrodial.hq@gmail.com` or open an inquiry via [GitHub Issues](https://github.com/astrodial/astrodial-templates/issues).
