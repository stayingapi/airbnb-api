<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from app/docs/_data/endpoints.ts (the endpoint SSOT). Edit the config + re-run. -->

# Reviews — `GET /v1/reviews`

Normalized reviews for one listing.

Normalized reviews for one listing on one platform, one page per call (up to limit). Required params are platform plus either listingId or url. listingId should be the platform-native id from /v1/search platformListingId; a stays_<platform>_<platformListingId> object id is accepted, normalized, and may supply platform when platform is omitted. Native rating scales are preserved and echoed alongside each rating (Airbnb and Vrbo use 5; Booking.com uses 10), never silently rescaled. rating may be null when the platform shows none for a review (never 0 for "no rating").

## Example — airbnb

```bash
curl -s "https://api.stayingapi.com/v1/v1/reviews" \
  -G \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
```

## Parameters

| Parameter | In | Type | Required | Notes |
|---|---|---|---|---|
| `platform` | query | enum | Yes | vrbo | booking | airbnb. Note google is NOT enabled for reviews (400 platform_not_enabled). Use the API value, not the brand name — "booking", not "booking-com". |
| `listingId` | query | string | One of | Platform-native id from /v1/search platformListingId. A stays_<platform>_<platformListingId> id is accepted, normalized, and may supply platform when platform is omitted. For Airbnb, a pasted room URL (any Airbnb domain) is also accepted and reduced to the numeric id; anything else non-numeric returns 400 invalid_parameter. |
| `url` | query | string | One of | Full listing URL. |
| `country` | query | string | No | ISO-3166 alpha-2 country (e.g. gb). Booking.com: a bare slug (the platformListingId /v1/search returns) is ambiguous across countries, so pass the search result's location.country here — or a "{country}/{slug}" id, or the full URL. Without it a bare slug is refused with 400 needs_country (free). |
| `limit` | query | integer | No | 1–100. One call returns one page; reviews do not paginate (a cursor is a free 400). |
| `language` | query | string | No | ISO-639-1 filter. |
| `minRating` | query | number | No | On the response ratingScale. Reviews without a rating (rating: null) are left out when minRating is set. |
| `sort` | query | enum | No | recent | rating_desc | rating_asc. |

## Response

```jsonc
{
  "data": [
    {
      "platform": "booking",
      "listingId": "abramovic2",
      "reviewId": "r987",
      "rating": 9, "ratingScale": 10,
      "title": "Perfect family stay",
      "text": "Spotless apartment a short walk from the old town…",
      "author": "Jane D.", "date": "2026-05-10", "tripType": "family",
      "language": "en", "ownerResponse": "Thank you!",
      "liked": "Location and cleanliness", "disliked": null
    }
  ],
  "meta": {
    "requestId": "req_rv…",
    "platforms": ["booking"],
    "cached": false, "partial": false,
    "creditsCharged": 20, "currency": "USD",
    "pagination": { "limit": 20, "cursor": null, "nextCursor": null, "hasMore": false },
    "platformResults": [
      { "platform": "booking", "status": "ok", "creditsCharged": 20, "cached": false, "count": 20 }
    ],
    "warnings": []
  }
}
```

> This endpoint is cross-platform — pass `airbnb` (this repo's focus) or any of `airbnb,booking,vrbo,google`; the response is the same unified schema.

## Credits

Billed only on success; failed/empty calls are free; sandbox calls cost 0. Current costs: [https://stayingapi.com/pricing](https://stayingapi.com/pricing) · full contract: [openapi.json](https://api.stayingapi.com/openapi.json).

---

Back to the [airbnb-api README](../README.md) · [Docs](https://stayingapi.com/docs/endpoints/reviews)
