<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from app/docs/_data/endpoints.ts (the endpoint SSOT). Edit the config + re-run. -->

# Price — `GET /v1/price`

A real price quote for one listing, for your dates and occupancy.

Quote one listing for specific dates and occupancy. Pass the platform-native platformListingId returned by /v1/search — numeric on Airbnb and Vrbo, a slug string on Booking.com and Google (e.g. "abramovic2") — or a full listing URL. On a live key the response is always a real numeric price or a typed error — never a wrong property's price. Note this guarantee covers live calls: sandbox (stay_test_) responses are canned fixtures and may echo a different listing, dates or occupancy than you requested, so do not assert identity against a sandbox response.

## Example — airbnb

```bash
curl -s "https://api.stayingapi.com/v1/v1/price" \
  -G \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
```

## Parameters

| Parameter | In | Type | Required | Notes |
|---|---|---|---|---|
| `platform` | query | enum | Yes | vrbo | booking | airbnb | google. |
| `listingId` | query | string | Yes | Platform-native id from /v1/search platformListingId — numeric (Airbnb/Vrbo) or a slug string (Booking.com/Google). For Airbnb, a pasted room URL (any Airbnb domain) is also accepted and reduced to the numeric id; anything else non-numeric returns 400 invalid_parameter. For Vrbo, the /v1/search platformListingId (or the search result url) is the most reliable. A vrbo.com listing code or address (e.g. 4844721ha) also works, but our provider first has to translate it into a property id; that step can be rate limited (and some old codes never resolve), returning a retryable failure at no charge. |
| `country` | query | string | No | ISO-3166 alpha-2 country (e.g. gb). Booking.com: a bare slug (the platformListingId /v1/search returns) is ambiguous across countries, so pass the search result's location.country here — or a "{country}/{slug}" id / the full booking.com/hotel/{country}/{slug}.html URL. Without it a bare Booking slug returns 400 needs_country. Ignored by other platforms. |
| `checkIn` | query | date | Yes | YYYY-MM-DD; not in the past. |
| `checkOut` | query | date | Yes | Must be after checkIn. |
| `adults` | query | integer | No | ≥ 1. |
| `children` | query | integer | No | ≥ 0. |
| `childAges[]` | query | integer[] | No | Length must equal children. |
| `currency` | query | string | No | ISO-4217; pass-through + echo. |

## Response

```jsonc
{
  "data": {
    "platform": "booking",
    "listingId": "andrija",
    "currency": "EUR",
    "nightlyPrice": 397.32,
    "totalPrice": 2781.25,
    "priceBasis": "quoted_total",
    "fees": { "cleaning": null, "service": null, "taxes": 350.94 },
    "nights": 7,
    "occupancy": { "adults": 2, "children": 0, "childAges": [] },
    "source": "booking",
    "url": "https://www.booking.com/hotel/hr/andrija.en-gb.html?…"
  },
  "meta": {
    "requestId": "req_pr…",
    "platforms": ["booking"],
    "cached": false, "partial": false,
    "creditsCharged": 3, "currency": "EUR", "pagination": null,
    "platformResults": [
      { "platform": "booking", "status": "ok", "creditsCharged": 3, "cached": false, "count": 1 }
    ],
    "warnings": []
  }
}
```

> This endpoint is cross-platform — pass `airbnb` (this repo's focus) or any of `airbnb,booking,vrbo,google`; the response is the same unified schema.

## Credits

Billed only on success; failed/empty calls are free; sandbox calls cost 0. Current costs: [https://stayingapi.com/pricing](https://stayingapi.com/pricing) · full contract: [openapi.json](https://api.stayingapi.com/openapi.json).

---

Back to the [airbnb-api README](../README.md) · [Docs](https://stayingapi.com/docs/endpoints/price)
