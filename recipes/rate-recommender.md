<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from content/workflows/rate-recommender.ts. Edit the config + re-run. -->

# Nightly rate recommender

Hotels and holiday rentals set nightly rates against the places guests compare them with. This workflow reads your competitors and your current rates from a Google Sheet, gets each competitor’s price for the night with GET /v1/price, and works out the market for every night: the median, the cheapest, your rank and the share sold out. Clear rules turn that into a suggestion inside your floor and ceiling, with a limit on how far a rate moves in one day. OpenAI can add one plain sentence per night, but it never sets the number. Suggestions go to a sheet tab and one Slack message; nothing is changed on your booking channels.

## How it works

1. **Read your sheet and plan the day** — Reads your competitors and your current rates from Google Sheets, checks your StayingAPI credit balance (free) and plans the prices to fetch within your daily credit cap: the next 3 nights every day, later nights once a week.
2. **Price each competitor** — Calls GET /v1/price for one competitor and night at a time, so a retry never charges twice. Slow answers come back as a job and are polled at the pace the API asks (polling is free); a rate limit or brief outage is retried once.
3. **Work out the market for each night** — Keeps every answer in a History tab and computes, per night, the competitor median, the cheapest price, your rank and gap, and the share sold out. Only prices on the same price basis are compared.
4. **Suggest a rate with clear rules** — The suggestion is the median plus your chosen position, plus or minus a demand step when many competitors are sold out, moved at most a set percentage from your current rate per day, and never below your floor or above your ceiling. With too few comparable prices it gives no suggestion and says why.
5. **Save and post the digest** — Writes every night to a Suggested rates tab and posts one Slack message with the biggest changes. With approval on, Approve or Skip in Slack sets the status. Failed prices and crashes are reported in Slack too.

## Get it

- **AI-agent skill + n8n workflow:** [rate-recommender in travel-workflows](https://github.com/stayingapi/travel-workflows) · rendered detail page: [https://stayingapi.com/workflows/rate-recommender](https://stayingapi.com/workflows/rate-recommender)
- **Endpoints used:** `price`

Failed/empty calls are free; sandbox calls cost 0. Costs: [https://stayingapi.com/pricing](https://stayingapi.com/pricing).

---

Back to the [airbnb-api README](../README.md)
