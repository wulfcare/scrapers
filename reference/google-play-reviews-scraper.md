# Google Play Reviews Scraper: $0.10/1K, All Languages, No Cap

`wulfcare/google-play-reviews-scraper`: Scrape every Google Play review of any app, with no 150/1,000 cap: all 74 languages in one run, from phones, tablets and Chromebooks. Star and date filters, helpful votes, app versions, developer replies. $0.10 per 1,000 reviews, no start fee, errors free.

**Use it for:**
- all Google Play reviews of an app, any country and language

- Store page: https://apify.com/wulfcare/google-play-reviews-scraper
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~google-play-reviews-scraper/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/google-play-reviews-scraper`

**Price:**
- $0.0001 per review (review): One Google Play review with stars, text, date, helpful votes, the app version and the developer reply. Not-found apps and failed requests are never charged.

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~google-play-reviews-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"appIds": ["com.spotify.music"], "country": "us", "maxReviewsPerApp": 1000}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/google-play-reviews-scraper").call(run_input={"appIds": ["com.spotify.music"], "country": "us", "maxReviewsPerApp": 1000})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `appIds` | array | yes |  |  | Apps: Package names (com.spotify.music) or Google Play URLs (https://play.google.com/store/apps/details?id=com.spotify.music). Every review of each app is fetched, up to the limit below. |
| `language` | string |  | "en" |  | Language: Language code (en, de, es, pt, ...), or several: en, de, es. Google Play keeps separate reviews for each language, so this decides which reviews you get. |
| `allLanguages` | boolean |  | false |  | All languages: Get the reviews in all 74 languages Google Play keeps, in one run. Each row says which language it came from. The Language field above is then ignored. |
| `maxReviewsPerApp` | integer |  | 100 | 0– | Max reviews per app: 0 = every review Google Play has (it pages through them all). With several languages this is the total for the app: the newest reviews across all of them. With a star filter the limit applies to each star rating separately. |
| `reviewsSort` | string |  | "newest" | `newest` (Newest first), `relevant` (Most relevant (Play default)) | Sort reviews by: Newest first is best for monitoring and date cutoffs. |
| `reviewStars` | array |  |  |  | Only these star ratings: Leave empty for all ratings. Filtering happens on Google Play's side, so asking for 1-star reviews doesn't cost you the others. |
| `reviewsSince` | string |  |  |  | Only reviews since: Stop at reviews older than this date, e.g. 2026-09-01 or "30 days". Fastest with "Newest first". Google Play shows new reviews about 24 hours late, so use at least "3 days" for daily monitoring. |
| `includeReviewerNames` | boolean |  | false |  | Include reviewer display names: Off by default. Reviewer ids and profile pictures are never collected. |
| `country` | string |  | "us" |  | Country: Two-letter code (us, gb, de, in, ng, br, ...). Google Play shows the same reviews in every country: this only changes the order of "Most relevant". Change it when an app isn't sold in the US. To get other reviews, change the language. |
| `maxConcurrency` | integer |  | 5 | 1–20 | Parallel requests: How many apps (or languages of one app) are fetched at the same time. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "appId": "com.spotify.music",
  "appTitle": "Spotify: Music and Podcasts",
  "reviewId": "d22b79b9-1d6a-4de1-acab-6fd270714327",
  "reviewUrl": "https://play.google.com/store/apps/details?id=com.spotify.music&reviewId=d22b79b9-1d6a-4de1-acab-6fd270714327&hl=en&gl=us",
  "score": 5,
  "text": "good music app no bugs or anything I been having Spotify for over 5 years it's a good music player it has good options and in my opinion you should download this app💕",
  "date": "2026-12-14T23:36:10Z",
  "thumbsUp": 0,
  "appVersion": "9.2.8.2987",
  "replyText": null,
  "replyDate": null,
  "country": "US",
  "language": "en",
  "error": null
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
