# Whatnot Scraper: Listings, Live Shows & Sellers ($2/1k)

`wulfcare/whatnot-scraper`: Scrape Whatnot marketplace listings, live auction shows (with live viewer counts, category & tags) and seller profiles (rating, reviews, total sold, followers, avg ship time). Plain HTTP, no login, $0.002 per item, no start fee.

**Use it for:**
- Whatnot marketplace listings (price, currency, seller, images), live auction shows (viewer counts, tags, category) and seller profiles (rating, total sold, followers, avg ship time)

- Store page: https://apify.com/wulfcare/whatnot-scraper
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~whatnot-scraper/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/whatnot-scraper`

**Price:**
- $0.002 per whatnot item (listing, live show, or seller) (item): One scraped Whatnot marketplace listing, live show, or seller profile. Errors and not-found inputs are never charged. No start fee.

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~whatnot-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "search", "searchQueries": ["pokemon"], "maxItemsPerInput": 20}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/whatnot-scraper").call(run_input={"mode": "search", "searchQueries": ["pokemon"], "maxItemsPerInput": 20})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `mode` | string |  | "search" | `search` (Search listings & live shows), `category` (Category / tag live shows & listings), `sellers` (Seller profiles & metrics), `listings` (Direct listing URLs) | Mode: Choose what to scrape from Whatnot: keyword searches, category tag pages, seller profiles, or direct listing URLs. |
| `searchQueries` | array |  |  |  | Search keywords: Keywords to search on Whatnot (used in search mode, e.g. pokemon, jordan 1, graded comic, rolex). |
| `resultType` | string |  | "all" | `all` (Both listings & live shows), `listings` (Marketplace listings only), `livestreams` (Live shows only) | Result types (search & category): Filter whether to return marketplace listings, live shows, or both. |
| `categories` | array |  |  |  | Category slugs or tag URLs: Whatnot category slugs or URLs for category mode (e.g. pokemon_cards, sports_cards, sneakers_and_streetwear, comics, vintage_clothing, funko, watches, video_games, toys_and_hobbies, coins_and_money). |
| `sellers` | array |  |  |  | Seller usernames or profile URLs: Whatnot seller usernames or URLs for sellers mode (e.g. imanicards, https://www.whatnot.com/user/imanicards). |
| `listingUrls` | array |  |  |  | Direct listing URLs: Direct Whatnot listing URLs (https://www.whatnot.com/listing/...) for listings mode. |
| `maxItemsPerInput` | integer |  | 50 | 1–500 | Max items per input: Maximum items to return per search query or category. |
| `maxConcurrency` | integer |  | 4 | 1–12 | Concurrency: Parallel requests. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "itemType": "seller",
  "id": "imanicards",
  "url": "https://www.whatnot.com/user/imanicards",
  "title": "@imanicards's Seller profile on Whatnot",
  "description": null,
  "seller": "imanicards",
  "sellerUrl": "https://www.whatnot.com/user/imanicards",
  "priceText": null,
  "price": null,
  "currency": null,
  "status": null,
  "viewers": null,
  "category": null,
  "tags": null,
  "rating": 5,
  "reviewCount": 1251,
  "soldCount": 55300,
  "followers": 6400,
  "following": 119,
  "avgShipTime": "<1d",
  "badges": [
    "Premier Shop",
    "Business"
  ],
  "imageUrl": "https://images.whatnot.com/eyJidWNrZXQiOiAid2hhdG5vdC1pbWFnZXMiLCAia2V5IjogInVzZXJzLzMxMjE5NjcxL2Q5NDg0OTI2LWM3YTUtNDkxMS04MmRhLTc4MWQ3Mzg0MTQ2Zi5wbmciLCAiZWRpdHMiOiB7InJlc2l6ZSI6IHsid2lkdGgiOiAyNTAsICJoZWlnaHQiOiBudWxsLCAiZml0IjogImNvbnRha…",
  "sourceInput": "imanicards",
  "scrapedAt": "2026-12-11T23:53:26Z",
  "error": null
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
