<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from content/workflows/review-intelligence-digest.ts. Edit the config + re-run. -->

# Review-intelligence digest → weekly reputation report

Reputation is spread across platforms and scored on different scales, so problems surface late. This workflow pulls normalized reviews for a property (native rating scales preserved, never silently rescaled), summarizes the average, the recurring themes, and the most recent low ratings, and delivers a weekly reputation digest. On the AI-agent path the agent reads the reviews and writes the sentiment summary itself; on the n8n path the aggregation is plain JavaScript, so no LLM key is required — add an LLM node only if you want richer narrative.

## How it works

1. **Choose the property to monitor** — Give the workflow a platform and the platform-native listing id (from a prior /v1/search), how many reviews to pull, and a sort order (recent is the default for a reputation watch). For Booking.com, give the id as country/id (for example hr/abramovic2) or add the country: Booking.com ids are not unique across countries.
2. **Pull the normalized reviews** — It calls GET /v1/reviews, which returns reviews in one schema with each native rating scale preserved and echoed (5 for Airbnb, 10 for Booking.com). Vrbo reviews carry no rating, so a Vrbo digest has no average.
3. **Summarize sentiment and themes** — The agent reads the reviews and writes the summary; the n8n transform aggregates an average on the native scale, a theme-frequency table from the text, and the most recent low ratings — no LLM key needed.
4. **Deliver the weekly digest** — A reputation digest (average, top themes, recent complaints) is posted to Slack or email on your cadence — swap the last node or add an LLM node for a more narrative write-up.

## Get it

- **AI-agent skill + n8n workflow:** [review-intelligence-digest in travel-workflows](https://github.com/stayingapi/travel-workflows) · rendered detail page: [https://stayingapi.com/workflows/review-intelligence-digest](https://stayingapi.com/workflows/review-intelligence-digest)
- **Endpoints used:** `reviews`, `listing`

Failed/empty calls are free; sandbox calls cost 0. Costs: [https://stayingapi.com/pricing](https://stayingapi.com/pricing).

---

Back to the [airbnb-api README](../README.md)
