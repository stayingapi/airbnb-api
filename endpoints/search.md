<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from app/docs/_data/endpoints.ts (the endpoint SSOT). Edit the config + re-run. -->

# Search — `GET /v1/search`

Cross-platform property discovery, merged into one schema.

Discover properties matching a location, dates, occupancy and filters across one or more platforms. Results from every requested platform are normalized to the same Property shape and merged into a single list: up to `limit` (max 40) results per platform per call. Search does not paginate; there are no further pages. This is the breadth / funnel endpoint — and the clearest demonstration of "one schema, every platform".

## Example — airbnb

```bash
curl -s "https://api.stayingapi.com/v1/v1/search" \
  -G \
  --data-urlencode "location=Split, Croatia" \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
```

## Parameters

| Parameter | In | Type | Required | Notes |
|---|---|---|---|---|
| `location` | query | string | Yes | A destination: a city or area ("Split, Croatia"). Required. Not a property name or street address: to look up a specific property, use /v1/listing or /v1/price with its URL or id. Coordinates are not accepted (free 400). |
| `checkIn` | query | date | No | YYYY-MM-DD; required if checkOut given; not in the past. |
| `checkOut` | query | date | No | YYYY-MM-DD; required if checkIn given; must be after checkIn. |
| `adults` | query | integer | No | ≥ 1. |
| `children` | query | integer | No | ≥ 0. |
| `childAges[]` | query | integer[] | No | Length must equal children. Coarsened for Vrbo/Airbnb. |
| `rooms` | query | integer | No | ≥ 1. Meaningful for hotel platforms. |
| `propertyType[]` | query | enum[] | No | hotel | apartment | house | villa | cottage | other. Airbnb: applied by us to the results read, on the type each listing shows ("Apartment", "Villa"), with a property_type_post_filtered warning; fewer than limit results can come back. |
| `amenities[]` | query | enum[] | No | Canonical amenity tokens (e.g. pool). Airbnb search results carry no amenities, so on Airbnb the results are NOT filtered by amenities and carry an amenities_unsupported warning; use /v1/listing for a listing's amenities. Booking.com: checked against each result's amenities. |
| `minBedrooms` | query | integer | No | ≥ 0. A result whose bedroom count the platform does not give is kept, not verified, and counted in a bedrooms_unknown warning. |
| `priceMin` | query | number | No | ≥ 0. Filters the NIGHTLY price, in the request currency. |
| `priceMax` | query | number | No | ≥ priceMin. Filters the NIGHTLY price, in the request currency. |
| `minGuestRating` | query | number | No | On a 10-point scale for every platform (a 4.5 / 5 listing counts as 9 / 10, the same scale sort=rating_desc uses). A value of 5 or less is read as out of 5 and doubled (4.5 → 9 / 10), with a min_guest_rating_scaled warning. Results without a rating are removed. Vrbo search currently sends no ratings, so minGuestRating removes every Vrbo result (not charged), with a ratings_unavailable warning. |
| `platforms[]` | query | enum[] | No | Drives fan-out + per-platform billing. Omit to query every enabled platform. |
| `platform` | query | enum | No | Alias for platforms=<value> when you want exactly one platform. |
| `limit` | query | integer | No | 1–40 per platform. A 3-platform search with limit=5 can return up to 15 results. One call returns one page; a cursor is a free 400. |
| `sort` | query | enum | No | recommended | price_asc | price_desc | rating_desc. |
| `currency` | query | string | No | ISO-4217; pass-through + echo. |

## Response

```jsonc
{
  "data": [
    {
      "id": "stays_booking_abramovic2",
      "platform": "booking",
      "platformListingId": "abramovic2",
      "url": "https://www.booking.com/hotel/hr/abramovic2.html",
      "name": "Apartments Abramović",
      "propertyType": "apartment",
      "location": { "lat": 43.51, "lng": 16.44, "city": "Split", "country": "HR" },
      "starRating": null,
      "guestRating": 9.1, "ratingScale": 10, "reviewCount": 142,
      "maxOccupancy": 4, "bedrooms": 2, "bathrooms": 1,
      "amenities": ["pool", "kitchen", "air_conditioning", "wifi"],
      "host": { "name": "Marko", "isSuperhost": false },
      "price": { "currency": "USD", "nightlyPrice": 303, "totalPrice": 2122, "nights": 7 }
    }
    // … more Property objects
  ],
  "meta": {
    "requestId": "req_8sf…",
    "platforms": ["airbnb", "booking"],
    "cached": false, "partial": false,
    "creditsCharged": 56, "currency": "USD",
    "pagination": { "limit": 20, "cursor": null, "nextCursor": null, "hasMore": false },
    "platformResults": [
      { "platform": "airbnb", "status": "ok", "creditsCharged": 36, "cached": false, "count": 18 },
      { "platform": "booking", "status": "ok", "creditsCharged": 20, "cached": true, "count": 20 }
    ],
    "warnings": []
  }
}
```

> This endpoint is cross-platform — pass `airbnb` (this repo's focus) or any of `airbnb,booking,vrbo,google`; the response is the same unified schema.

## Credits

Billed only on success; failed/empty calls are free; sandbox calls cost 0. Current costs: [https://stayingapi.com/pricing](https://stayingapi.com/pricing) · full contract: [openapi.json](https://api.stayingapi.com/openapi.json).

---

Back to the [airbnb-api README](../README.md) · [Docs](https://stayingapi.com/docs/endpoints/search)
