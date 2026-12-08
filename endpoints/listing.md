<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from app/docs/_data/endpoints.ts (the endpoint SSOT). Edit the config + re-run. -->

# Listing — `GET /v1/listing/{platform}/{id}`

Full listing detail — amenities, photos, host, and optional live price.

Full normalized detail for one listing: amenities (canonical taxonomy), photos, host, geo, ratings, and — when you pass dates — an embedded live price. The detail body is cached 24 h; any embedded live price is cached at the 1 h price TTL and composed at read time, so a stale price never rides on fresh detail.

## Example — airbnb

```bash
curl -s "https://api.stayingapi.com/v1/v1/listing/airbnb/12345678" \
  -G \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
```

## Parameters

| Parameter | In | Type | Required | Notes |
|---|---|---|---|---|
| `platform` | path | enum | Yes | vrbo | booking | airbnb | google. |
| `id` | path | string | Yes | Platform-native listing id (case-sensitive, verbatim from source). A bare booking.com slug needs a country — without one it returns 400 needs_country (booking slugs are not globally unique). For Airbnb, a pasted room URL (any Airbnb domain) is also accepted and reduced to the numeric id; anything else non-numeric returns 400 invalid_parameter. |
| `country` | query | string | No | ISO-3166 alpha-2 (booking). Disambiguates a bare booking slug without the %2F-encoded /hotel/{cc}/{slug} id — e.g. ?country=co. |
| `checkIn` | query | date | No | Pairs with checkOut; presence embeds a best-effort live price (may be null; the call still bills). |
| `checkOut` | query | date | No | Must be after checkIn. |
| `adults` | query | integer | No | ≥ 1 (only used with dates). |
| `children` | query | integer | No | ≥ 0. |
| `childAges[]` | query | integer[] | No | Length must equal children. |
| `currency` | query | string | No | ISO-4217. |

## Response

```jsonc
{
  "data": {
    "id": "stays_booking_abramovic2",
    "platform": "booking",
    "platformListingId": "abramovic2",
    "name": "Apartments Abramović",
    "propertyType": "apartment",
    "location": { "lat": 43.51, "lng": 16.44, "city": "Split", "country": "HR" },
    "guestRating": 9.1, "ratingScale": 10, "reviewCount": 142,
    "maxOccupancy": 4, "bedrooms": 2, "bathrooms": 1,
    "amenities": ["pool", "kitchen", "air_conditioning", "wifi"],
    "images": ["https://…"],
    "host": { "name": "Marko", "isSuperhost": false },
    "price": { "currency": "USD", "nightlyPrice": 303, "totalPrice": 2122, "nights": 7 },
    "identity": {
      "requestedId": "abramovic2",
      "resolvedId": "abramovic2",
      "canonicalUrl": "https://www.booking.com/hotel/hr/abramovic2.html"
    }
  },
  "meta": {
    "requestId": "req_li…",
    "platforms": ["booking"],
    "cached": false, "partial": false,
    "creditsCharged": 3, "currency": "USD", "pagination": null,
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

Back to the [airbnb-api README](../README.md) · [Docs](https://stayingapi.com/docs/endpoints/listing)
