<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from app/docs/_data/endpoints.ts (the endpoint SSOT). Edit the config + re-run. -->

# Price compare — `GET /v1/price-compare`

Cross-OTA price comparison for one property — the flagship endpoint.

Rate-shop one property in a single call. TWO MODES, one response shape. GOOGLE MODE (name / location / googleHotelId) resolves the property through the Google Hotels backbone — you need no ids, but coverage varies: some properties resolve to several OTA offers, others to a single aggregated-lowest offer (then offers has one entry, min equals median, and the entry may be a direct-supplier rate rather than an OTA). Read offers.length before presenting a google-mode result as a multi-platform comparison — the schema does not guarantee more than one. DIRECT MODE (listings=) removes that uncertainty: you supply 2-6 platform:listingId pairs you already know are the same property, and we run a real price call on each one in parallel, so you get exactly the platforms you asked for, each a live quote for your dates and occupancy. Both modes carry StayingAPI-computed min and median as first-class fields.

## Example — airbnb

```bash
curl -s "https://api.stayingapi.com/v1/v1/price-compare" \
  -G \
  --data-urlencode "location=Split, Croatia" \
  --data-urlencode "name=Villa Dalmatia Split" \
  -H "Authorization: Bearer $STAYINGAPI_KEY"
```

## Parameters

| Parameter | In | Type | Required | Notes |
|---|---|---|---|---|
| `listings` | query | string[] | One of | DIRECT MODE. 2-6 comma-separated (or repeated) platform:listingId pairs for the SAME property, e.g. airbnb:12345,booking:co/casa-de-alba. Split on the FIRST colon, so a full listing URL works as the id. Mutually exclusive with name / location / googleHotelId. |
| `name` | query | string | One of | GOOGLE MODE. Property name to resolve. |
| `googleHotelId` | query | string | One of | GOOGLE MODE. Precise Google Hotels id. |
| `location` | query | string | One of | GOOGLE MODE. Disambiguating place / "lat,lng". |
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
    "property": "D-Resort Sibenik, an SLH Hotel",
    "checkIn": "2027-07-13",
    "checkOut": "2027-07-20",
    "currency": "EUR",
    "min": 2335,
    "median": 2477.5,
    "offers": [
      { "ota": "Booking.com", "totalPrice": 2335, "currency": "EUR", "url": "https://…" },
      { "ota": "mrandmrssmith.com", "totalPrice": 2454, "currency": "EUR", "url": "https://…" },
      { "ota": "Stayforlong", "totalPrice": 2501, "currency": "EUR", "url": "https://…" },
      { "ota": "Reserving", "totalPrice": 2591, "currency": "EUR", "url": "https://…" }
    ]
  },
  "meta": {
    "requestId": "req_pc…",
    "platforms": ["google"],
    "cached": false, "partial": false,
    "creditsCharged": 30, "currency": "EUR", "pagination": null,
    "platformResults": [
      { "platform": "google", "status": "ok", "creditsCharged": 30, "cached": false, "count": 1 }
    ],
    "warnings": []
  }
}
```


## Credits

Billed only on success; failed/empty calls are free; sandbox calls cost 0. Current costs: [https://stayingapi.com/pricing](https://stayingapi.com/pricing) · full contract: [openapi.json](https://api.stayingapi.com/openapi.json).

---

Back to the [airbnb-api README](../README.md) · [Docs](https://stayingapi.com/docs/endpoints/price-compare)
