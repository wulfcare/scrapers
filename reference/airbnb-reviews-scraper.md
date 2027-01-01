# Airbnb Scraper: Prices $0.50/1k, Calendar & Reviews

`wulfcare/airbnb-reviews-scraper`: Airbnb prices for your dates by city or home ($0.50/1k), a full-year calendar with nightly prices for 1 cent per home, and all reviews ($0.40/1k). No start fee. Homes that cannot be booked for your dates and errors are free.

**Use it for:**
- every guest review of an Airbnb listing, or of up to about 270 listings from a host profile or city search, plus 6 category sub-ratings, topic tags, stay length and host replies

- Store page: https://apify.com/wulfcare/airbnb-reviews-scraper
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~airbnb-reviews-scraper/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/airbnb-reviews-scraper`

**Price:**
- $0.0005 per price of a home (price): One home with its price for your dates: total, per night, discounts and fees. Homes that cannot be booked for your dates and errors are free.
- $0.001 per calendar (calendar): One home with every day of up to 24 months: free or not, minimum stay, and totals per month. One price per home, however many months.
- $0.01 per calendar with nightly prices (calendar-with-prices): The calendar plus a price for the free nights, up to 24 months. One price per home. Charged instead of the plain calendar, not on top of it.
- $0.0004 per review (review): One Airbnb guest review with stars, text, date, stay length, host reply, 6 listing sub-ratings and topic tags. Not-found listings and errors are never charged.

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~airbnb-reviews-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"startUrls": ["https://www.airbnb.com/rooms/39389030"], "maxReviewsPerListing": 100}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/airbnb-reviews-scraper").call(run_input={"startUrls": ["https://www.airbnb.com/rooms/39389030"], "maxReviewsPerListing": 100})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `places` | array |  |  |  | Places: Cities, areas or countries, like "Lisbon, Portugal" or "Austin, TX". Add the country to avoid a mix-up. |
| `startUrls` | array |  |  |  | Airbnb links or listing IDs: Home links (https://www.airbnb.com/rooms/39389030) or their numbers (39389030), host profiles (https://www.airbnb.com/users/show/5158343: all homes of that host), or a search link with your own filters (https://www.airbnb.com/s/Austin--TX/homes?...). |
| `scrape` | array |  |  |  | What to get: Pick one or more. Left out = prices when you give a place or dates, otherwise reviews. |
| `maxListingsPerSource` | integer |  | 10 | 1–300 | Max listings per host or search: How many homes to take from each place, search link or host. Airbnb shows about 270 per search at most. |
| `checkIn` | string |  |  |  | Check-in: A date (2027-03-12), or a time from today like "30 days", which suits scheduled runs. Left out = 30 days from today. |
| `checkOut` | string |  |  |  | Check-out: Left out = check-in plus the number of nights below. |
| `nights` | integer |  |  | 1–365 | Nights: Length of the stay when no check-out date is given. Left out = 3. |
| `adults` | integer |  |  | 1–16 | Adults: Left out = 2. Some homes cost more with more guests. |
| `children` | integer |  |  | 0–15 | Children: Ages 2 to 12. Left out = 0. |
| `infants` | integer |  |  | 0–5 | Infants: Under 2. Left out = 0. |
| `pets` | integer |  |  | 0–5 | Pets: Left out = 0. Some homes charge a pet fee. |
| `currency` | string |  |  | `USD`, `EUR`, `GBP`, `AUD`, `CAD`, `NZD`, `JPY`, `CHF`, `SEK`, `NOK`, `DKK`, `PLN`, `CZK`, `HUF`, `RON`, `BGN`, `TRY`, `ILS`, `AED`, `SAR`, `QAR`, `ZAR`, `MAD`, `EGP`, `KES`, `INR`, `IDR`, `MYR`, `PHP`, `SGD`, `THB`, `VND`, `KRW`, `TWD`, `HKD`, `CNY`, `BRL`, `MXN`, `COP`, `CLP`, `PEN`, `ARS`, `UYU`, `CRC` | Currency: Left out = USD. |
| `calendarMonths` | integer |  | 12 | 1–24 | Months of calendar: How far ahead to look, counted from today. Most hosts open 12 months or less. |
| `maxReviewsPerListing` | integer |  |  | 0– | Max reviews per listing: 0 = every review the listing has (no cap). Left out = 100. When star or date filters are set, this counts matching reviews saved. |
| `sort` | string |  | "MOST_RECENT" | `MOST_RECENT` (Most recent (newest first)), `BEST_QUALITY` (Most relevant (Airbnb default)), `RATING_DESC` (Highest rated first), `RATING_ASC` (Lowest rated first) | Sort order: Newest first is best for date cutoffs (reviewsSince) and recurring monitoring. Lowest rated first pulls 1–3 star reviews immediately. |
| `reviewsSince` | string |  |  |  | Only reviews on or after: Optional date (e.g. 2025-01-01) or relative window (e.g. "30 days", "6 months", "1 year"). With Most recent sort, pagination stops as soon as older reviews are reached. |
| `minStars` | integer |  |  | 1–5 | Minimum star rating: Optional: keep only reviews with at least this many stars (1–5). |
| `maxStars` | integer |  |  | 1–5 | Maximum star rating: Optional: keep only reviews with at most this many stars (1–5). Set to 3 to pull only negative/mixed reviews. |
| `language` | string |  | "en" |  | Locale / translation language: Two-letter locale code for Airbnb's API (e.g. en, es, fr, de, ja). Non-matching reviews include both original text and localized text when Airbnb provides it. |
| `includeListingDetails` | boolean |  | true |  | Include home details: Name, type, rating and map position of each home, and for reviews also the 6 sub-ratings and topic tags. No extra charge. |
| `includeReviewerInfo` | boolean |  | true |  | Include guest first name & location: Turn off to omit reviewer first name, ID and location for privacy-minimized datasets. |
| `maxConcurrency` | integer |  |  | 1–15 | Listings at a time: How many homes to read at the same time. Left out = 15, or 5 for reviews and nightly prices. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "reviewId": "1837075147541784789",
  "listingId": "39389030",
  "listingUrl": "https://www.airbnb.com/rooms/39389030",
  "listingTitle": "Entire rental unit in Austin, Texas",
  "listingLocation": "Austin, Texas, United States",
  "listingOverallRating": 4.97,
  "listingReviewsCount": 372,
  "rating": 5,
  "text": "Fun place.",
  "localizedText": null,
  "language": "en",
  "createdAt": "2026-12-09T16:20:23Z",
  "localizedDate": "4 days ago",
  "stayHighlight": "Stayed a few nights",
  "hostResponse": null,
  "hostRespondedDate": null,
  "hostId": "5158343",
  "hostName": "(name removed)",
  "hostIsSuperhost": false,
  "reviewPhotoUrls": [],
  "subRatingCleanliness": 5,
  "subRatingAccuracy": 5,
  "subRatingCheckin": 5,
  "subRatingCommunication": 5,
  "subRatingLocation": 5,
  "subRatingValue": 4.9,
  "listingReviewTags": {
    "Location": 233,
    "Walkability": 110,
    "Hospitality": 182,
    "Comfort": 73,
    "Cleanliness": 87,
    "Amenities": 34,
    "Quiet": 65,
    "Checkout": 11,
    "Nearby": 51,
    "Accuracy": 28
  },
  "sourceInput": "https://www.airbnb.com/rooms/39389030",
  "error": null,
  "reviewerName": "(name removed)",
  "reviewerId": "(removed)",
  "reviewerLocation": "Lewisville, Texas"
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
