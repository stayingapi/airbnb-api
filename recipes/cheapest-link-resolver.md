<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from content/workflows/cheapest-link-resolver.ts. Edit the config + re-run. -->

# Booking-ready cheapest-link resolver

Sometimes you do not want a report; you want the answer: the one cheapest booking link for this property on these dates, as a clean object a bot or a button can act on. This workflow calls the flagship price-compare endpoint, keeps only offers that carry a booking URL, sorts by total price, and returns the single cheapest: OTA, price, currency, booking link (usually through Google Hotels), and the savings versus the median. It is the "resolve to a deal link" primitive behind a concierge assistant, a checkout CTA, or an internal booking tool.

## How it works

1. **Provide the property and dates** — Give the workflow a property name (plus an optional location to disambiguate), check-in / check-out, occupancy and a currency.
2. **Compare the OTA offers** — It calls GET /v1/price-compare, which resolves the property and returns the OTA offers it finds for the dates, each with a booking url, plus computed min and median.
3. **Resolve to the single cheapest link** — The transform keeps only offers that carry a booking URL, sorts by total price, and returns the single cheapest as a clean object: OTA, price, booking link (usually through Google Hotels), and savings vs. median.
4. **Return / deliver the deal link** — The compact JSON is returned to a webhook (for a bot or a "book now" button) or posted to Slack/Telegram — a one-call primitive you can drop into any surface.

## Get it

- **AI-agent skill + n8n workflow:** [cheapest-link-resolver in travel-workflows](https://github.com/stayingapi/travel-workflows) · rendered detail page: [https://stayingapi.com/workflows/cheapest-link-resolver](https://stayingapi.com/workflows/cheapest-link-resolver)
- **Endpoints used:** `price-compare`

Failed/empty calls are free; sandbox calls cost 0. Costs: [https://stayingapi.com/pricing](https://stayingapi.com/pricing).

---

Back to the [airbnb-api README](../README.md)
