# Airbnb Reviews Scraper: $0.40/1k, All Reviews + Host Mode

`wulfcare/airbnb-reviews-scraper`: $0.40 per 1k Airbnb reviews, no start fee. Airbnb reviews scraper & API with no review cap. Takes listing URLs, host profiles or city searches, up to ~270 listings each. Review text, stars, dates, host replies, photos, 6 sub-ratings and topic tags. Errors and repeat reviews are free.

**Use it for:**
- every guest review of an Airbnb listing, or of up to about 270 listings from a host profile or city search, plus 6 category sub-ratings, topic tags, stay length and host replies

- Store page: https://apify.com/wulfcare/airbnb-reviews-scraper
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~airbnb-reviews-scraper/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/airbnb-reviews-scraper`

**Price:**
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
| `startUrls` | array |  |  |  | Airbnb URLs or listing IDs: Airbnb listing URLs (https://www.airbnb.com/rooms/39389030), numeric listing IDs (39389030), host profile URLs (https://www.airbnb.com/users/show/5158343 — pulls reviews across all of that host's listings), or city search URLs (https://www.airbnb.com/s/Austin--TX/homes). |
| `maxReviewsPerListing` | integer |  |  | 0– | Max reviews per listing: 0 = every review the listing has (no cap). Left out = 100. When star or date filters are set, this counts matching reviews saved. |
| `sort` | string |  | "MOST_RECENT" | `MOST_RECENT` (Most recent (newest first)), `BEST_QUALITY` (Most relevant (Airbnb default)), `RATING_DESC` (Highest rated first), `RATING_ASC` (Lowest rated first) | Sort order: Newest first is best for date cutoffs (reviewsSince) and recurring monitoring. Lowest rated first pulls 1–3 star reviews immediately. |
| `reviewsSince` | string |  |  |  | Only reviews on or after: Optional date (e.g. 2025-01-01) or relative window (e.g. "30 days", "6 months", "1 year"). With Most recent sort, pagination stops as soon as older reviews are reached. |
| `minStars` | integer |  |  | 1–5 | Minimum star rating: Optional: keep only reviews with at least this many stars (1–5). |
| `maxStars` | integer |  |  | 1–5 | Maximum star rating: Optional: keep only reviews with at most this many stars (1–5). Set to 3 to pull only negative/mixed reviews. |
| `language` | string |  | "en" |  | Locale / translation language: Two-letter locale code for Airbnb's API (e.g. en, es, fr, de, ja). Non-matching reviews include both original text and localized text when Airbnb provides it. |
| `maxListingsPerSource` | integer |  | 10 | 1–300 | Max listings per host or search URL: When you pass a host profile URL or city search URL, how many of its listings to get reviews from. The run log shows how many listings a host has. Airbnb shows about 270 listings per search or host at most. |
| `includeListingDetails` | boolean |  | true |  | Include listing title, 6 category sub-ratings & topic tags: Adds listing title, overall rating, cleanliness/accuracy/check-in/communication/location/value sub-ratings, and Airbnb's review topic tag counts (zero extra charge). |
| `includeReviewerInfo` | boolean |  | true |  | Include guest first name & location: Turn off to omit reviewer first name, ID and location for privacy-minimized datasets. |
| `maxConcurrency` | integer |  | 5 | 1–15 | Listings at a time: How many listings to scrape in parallel. |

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
