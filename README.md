<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from content/platforms/airbnb-api.ts. Edit the config + re-run. -->

# Airbnb API — search, availability & price data in one schema

StayingAPI is a hotel and vacation rental data API for apps and AI agents.

**[Get a free API key →](https://stayingapi.com/signup)** — free tier, no credit card.

Airbnb has no public API. StayingAPI gives you live Airbnb search, availability and pricing, in the same schema as Booking.com, Vrbo, Google Hotels and Expedia. One call, every platform you name.

`Public status page` · `Failed calls cost 0 credits` · `Native MCP for AI agents` · `One unified schema`

---

## Quick start

Search returns prices only for dates, so this command asks for the week that starts 30 days from today. [Sign up](https://stayingapi.com/signup) for a free key and set `STAYINGAPI_KEY` first.

```bash
day() { date -v+"$1"d +%F 2>/dev/null || date -d "+$1 days" +%F; }
curl -s "https://api.stayingapi.com/v1/search" \
  -G --data-urlencode "location=Split, Croatia" \
  --data-urlencode "platforms=airbnb" \
  --data-urlencode "checkIn=$(day 30)" \
  --data-urlencode "checkOut=$(day 37)" \
  --data-urlencode "limit=5" \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
```

One stay from the answer, shortened (sample data):

```json
{ "platform": "airbnb", "platformListingId": "42307961",
  "name": "Seafront villa near Sibenik with pool", "propertyType": "villa",
  "location": { "city": "Sibenik", "lat": 43.727, "lng": 15.905 },
  "guestRating": 4.92, "ratingScale": 5, "reviewCount": 86,
  "price": { "totalPrice": 2625, "nightlyPrice": 375, "nights": 7, "currency": "EUR" } }
```

A live call that needs more than about 8 seconds answers `202` with a `jobId` instead. Ask for that job, which is free, until its `status` is `completed`. The stays are then in `data.result`. It can take several minutes.

```bash
curl -s "https://api.stayingapi.com/v1/jobs/YOUR_JOB_ID" \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
```

A `stay_test_` key answers at once with sample stays and costs nothing. In TypeScript, [`@stayingapi/sdk`](https://stayingapi.com/docs/sdk) does the waiting.

## How to get Airbnb listing data, prices and availability in Python

This searches Airbnb, then reads the first stay's details, price and calendar, and waits for slow answers. Run `pip install requests` first.

```python
import os, time, requests
from datetime import date, timedelta

API = "https://api.stayingapi.com"
HEADERS = {"Authorization": f"Bearer {os.environ['STAYINGAPI_KEY']}"}
START, END = [(date.today() + timedelta(days=n)).isoformat() for n in (30, 37)]

def call(path, params=None):
    for _ in range(200):  # a slow answer is a job: ask for it until it is done (free)
        resp = requests.get(API + path, headers=HEADERS, params=params, timeout=60)
        if resp.status_code != 429:
            if not resp.ok:
                raise RuntimeError(f"HTTP {resp.status_code}: {resp.text}")
            body = resp.json()
            data = body["data"]
            if "jobId" not in data:
                return body
            if data["status"] == "completed":
                return {"data": data["result"], "meta": body["meta"]}
            if data["status"] == "failed":
                raise RuntimeError(data["error"]["message"])
            path, params = data["pollUrl"], None
        wait = resp.headers.get("Retry-After", "")
        time.sleep(int(wait) if wait.isdigit() and int(wait) else 5)
    raise TimeoutError("still running, try again later")

stays = call("/v1/search", {"location": "Split, Croatia", "platforms": "airbnb", "checkIn": START, "checkOut": END, "limit": 5})["data"]
for stay in stays:
    print(stay["platformListingId"], stay["name"], (stay.get("price") or {}).get("totalPrice"))

for stay in stays[:1]:  # one listing's details, price and calendar
    listing = {"platform": "airbnb", "listingId": stay["platformListingId"]}
    details = call(f"/v1/listing/airbnb/{stay['platformListingId']}")["data"]
    print(details["name"], "| bedrooms:", details["bedrooms"], "| rating:", details["guestRating"])
    price = call("/v1/price", {**listing, "checkIn": START, "checkOut": END, "adults": 2})
    print(price["data"]["totalPrice"], price["data"]["currency"], [w["code"] for w in price["meta"].get("warnings", [])])
    for calendar in call("/v1/availability", {**listing, "startDate": START, "endDate": END})["data"]:
        print("open nights:", [day["date"] for day in calendar["dates"] if day["available"]])
```

The brackets after the price hold any warnings. `price_may_exclude_taxes` means Airbnb showed that price before tax.

## Ways to get Airbnb data by API

| Route | What it's for |
|---|---|
| Airbnb's own API | Approved partners, such as property management systems |
| Historical analytics APIs | Past occupancy, average daily rate and revenue for a market |
| Scraping platforms | Raw page data, collected with scrapers you choose and run |
| StayingAPI | Live Airbnb listings, prices and availability on the dates you ask for, in one schema with Booking.com, Vrbo, Google Hotels and Expedia. Read-only, with no partner approval |

---

## What you can pull

The Airbnb data surface maps to these REST endpoints — each one HTTPS call, returning the unified schema, billed only on success:

- **Search** — `GET /v1/search` — Cross-platform property discovery, merged into one schema.
- **Price** — `GET /v1/price` — A real price quote for one listing, for your dates and occupancy.
- **Price compare** — `GET /v1/price-compare` — Cross-OTA price comparison for one property — the flagship endpoint.
- **Availability** — `GET /v1/availability` — Day-by-day availability for a known listing over a date window.
- **Listing** — `GET /v1/listing/{platform}/{id}` — Full listing detail — amenities, photos, host, and optional live price.
- **Reviews** — `GET /v1/reviews` — Normalized reviews for one listing.
- **Account** — `GET /v1/account` — Check your plan, credit balance and rate limit — programmatically.

Full machine contract: [openapi.json](https://api.stayingapi.com/openapi.json). Per-endpoint references: [`endpoints/`](endpoints/).

**Ready to try?** [Get a free StayingAPI key →](https://stayingapi.com/signup).

---

## What you can build

- **Investment & rental-arbitrage underwriting** — Pull live nightly rates and availability for a target market, combine with occupancy signals, and underwrite a deal in your own model — across Airbnb and the OTAs, not just one source.
- **Dynamic & competitive pricing** — Benchmark a host’s nightly price against comparable Airbnb, Vrbo, and hotel inventory for the same dates; feed a pricing engine that doesn’t guess.
- **Host & portfolio benchmarking** — Track a portfolio’s listings against the local competitive set — rating, amenities, price, availability — in one normalized feed.
- **Availability monitoring & price-drop alerts** — Poll /v1/availability for a property and date range; fire a Slack, email, or Telegram alert on a change or a price drop — shippable from /workflows in minutes.
- **Cross-platform price comparison** — Instead of checking availability by hand on five sites, run one /v1/search across Airbnb, Booking.com, Vrbo, Google Hotels and Expedia (add expedia to platforms) and compare the results in one schema. The [Vrbo API](https://stayingapi.com/vrbo-api), [Booking.com API](https://stayingapi.com/booking-com-api), [Google Hotels API](https://stayingapi.com/google-hotel-api) and [Expedia API](https://stayingapi.com/expedia-api) pages show what each of the other four returns.
- **Travel-planning & sourcing agents** — Give your AI agent a dependable accommodation tool: “villa with a pool near Šibenik, July 13–20, 2 adults + 2 kids” → real, normalized results via the native MCP server.

---

## Code examples by language

Six languages, each in its own folder under [`examples/`](examples/). Every snippet is one screen, uses the language's standard library or a single zero-friction dependency, and resolves to the same unified envelope.

- [curl](examples/curl/) · [Node.js](examples/node/) · [Python](examples/python/) · [Go](examples/go/) · [Ruby](examples/ruby/) · [PHP](examples/php/)

---

## Recipes

Ready-made automations built on Airbnb data — importable n8n workflows and portable AI-agent skills. See [`recipes/`](recipes/) and the full [travel-workflows](https://github.com/stayingapi/travel-workflows) repo, or browse them rendered at [https://stayingapi.com/workflows](https://stayingapi.com/workflows).

---

## Pricing & credits

You start with 300 free credits (one per person), with a fair-use limit on live calls. Verify your email to unlock live credits. Failed, empty and blocked calls cost 0 credits, and so do a `429` and checking a job. `stay_test_` sandbox calls are always free. Plans and the cost of each call are on the [pricing page](https://stayingapi.com/pricing).

---

## FAQ

### What is the best Airbnb API for developers?

It depends on the job. Airbnb has no public API, so every option is a third party. For live search, availability and prices on real dates, in one schema with Booking.com, Vrbo, Google Hotels and Expedia and usable by AI agents over MCP, StayingAPI is built for that. For historical market numbers (occupancy, ADR, RevPAR), an analytics tool such as AirDNA or AirROI fits better. For collecting raw page data with your own scrapers, a scraping platform such as Apify or Bright Data. Whichever you pick, check four things: can you get a key yourself today, what a failed call costs, whether the results come back normalized, and whether there is a public status page.

### Does Airbnb have a public API?

No. Airbnb does not offer a public API for developers or individual hosts — official access is restricted to approved enterprise partners (e.g. vetted Property Management Systems). StayingAPI is the self-serve alternative: live Airbnb search, availability, and pricing through one well-documented API, no partner application required.

### How do I get an Airbnb API key?

Sign up, verify your email, and your key (stay_live_… for production, stay_test_… for the sandbox) is in your dashboard immediately — no sales call, no approval queue. Add it as a Bearer token and make your first call in under five minutes.

### How do I get Airbnb data in Python?

Call GET /v1/search with requests. The [Python example](#how-to-get-airbnb-listing-data-prices-and-availability-in-python) above does it and also reads a listing's details, price and calendar. A shorter script is in [examples/python](examples/python/). Pass platforms=airbnb (or comma-separate platforms for one multi-platform call), your dates, and occupancy; you get back normalized JSON with price and rating. Airbnb search results may not include bedrooms, amenities or host; /v1/listing has the full details.

---

## Related repositories

Part of the StayingAPI open resource set: one accommodation-data API across Airbnb, Booking.com, Vrbo, Google Hotels and Expedia (a search only includes Expedia when platforms names it), with a REST API, a native MCP server and importable workflows.

- [booking-com-api](https://github.com/stayingapi/booking-com-api)
- [vrbo-api](https://github.com/stayingapi/vrbo-api)
- [google-hotels-api](https://github.com/stayingapi/google-hotels-api)
- [hotel-api](https://github.com/stayingapi/hotel-api)
- [travel-api](https://github.com/stayingapi/travel-api)
- [travel-skills](https://github.com/stayingapi/travel-skills)
- [hotel-mcp](https://github.com/stayingapi/hotel-mcp)
- [travel-workflows](https://github.com/stayingapi/travel-workflows)
- [airbnb-skills](https://github.com/stayingapi/airbnb-skills)
- [booking-com-skills](https://github.com/stayingapi/booking-com-skills)
- [vrbo-skills](https://github.com/stayingapi/vrbo-skills)
- [google-hotels-skills](https://github.com/stayingapi/google-hotels-skills)

- Website: <https://stayingapi.com> · Docs: <https://stayingapi.com/docs> · Status: <https://status.stayingapi.com>

---

**Get your free key — no card → <https://stayingapi.com/signup>** · [Docs](https://stayingapi.com/docs) · [Pricing](https://stayingapi.com/pricing) · [Status](https://status.stayingapi.com)

Built with [StayingAPI](https://stayingapi.com): live accommodation data across Airbnb, Booking.com, Vrbo, Google Hotels and Expedia, normalized to one schema. REST + a native MCP server.

> StayingAPI is an independent service and is not affiliated with or endorsed by Airbnb. Platform names are trademarks of their respective owners.
