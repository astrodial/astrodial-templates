# AstroDial Privacy Policy

**Effective Date:** December 24, 2026  
**Contact:** `astrodial.hq@gmail.com`

## 1. Zero PII Retention Architecture

AstroDial (including the AstroDial Remote MCP Server on Apify Store and the AstroDial REST API on RapidAPI Hub) is built as a **100% stateless astronomical calculation engine**.

- **No Birth Data Storage:** Birth dates, birth times, birth locations (cities or coordinates), timezones, and gender parameters submitted to calculate natal charts, synastry reports, or transit forecasts are processed **solely in transient memory** to generate the response and are immediately discarded.
- **No PII in Application Logs:** Application logs record only anonymous operational telemetry (`channel`, `endpoint`, `duration_ms`, and `status` code). AstroDial never writes request payloads, birth data, or user identities to logs or persistent databases.
- **Public Ephemeris Caching Only:** Edge caching is strictly limited to non-personal, date-range-only `/v1/calendar` astronomical ephemeris outputs (which contain zero personal inputs).

## 2. Third-Party Infrastructure & Marketplaces

AstroDial is delivered via managed developer platforms that handle authentication, billing, and transport:

- **Apify Store (Remote MCP Server):** API token authentication and Pay-Per-Event billing are managed by Apify under [Apify's Privacy Policy](https://apify.com/privacy-policy).
- **RapidAPI Hub & Cloudflare Workers (REST API):** API key routing, subscriptions, and edge transport are managed by RapidAPI and Cloudflare under their respective privacy policies.

AstroDial does not sell, share, or use user inputs for model training, profiling, or advertising.

## 3. Data Subject Requests & Contact

Because AstroDial retains zero personal data, we hold no stored user profiles or birth records to export or delete. For any privacy or security inquiries, contact `astrodial.hq@gmail.com`.
