# App Store ASO Keyword Rank Tracker from $0.24/1k + Popularity

`wulfcare/aso-keyword-tracker`: Real App Store keyword rankings (top 250, 175 countries) and Google Play ranks from $0.24 per 1,000 rows. See which keywords any app ranks for, get a popularity estimate and difficulty score, autocomplete keyword ideas, rank changes on a schedule, and In-App Purchase prices.

**Use it for:**
- App Store keyword ranks in the real App Store order (175 countries) and Google Play ranks, difficulty scores, scheduled rank changes
- the keywords any App Store app ranks for, and a popularity estimate per App Store keyword (our own estimate, not Apple's score)
- live App Store & Google Play autocomplete keyword suggestions (with optional A-Z expansion)
- cross-country In-App Purchase (IAP) & subscription pricing tables for iOS and Android apps

- Store page: https://apify.com/wulfcare/aso-keyword-tracker
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~aso-keyword-tracker/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/aso-keyword-tracker`

**Price:**
- $0.00029 per keyword ranking row (ranking-row): One keyword ranking row (tracked app rank or top-N competing app) with ASO difficulty score and scheduled rank-change diff. Errors never charged.
- $0.00019 per autocomplete suggestion (suggestion-row): One live autocomplete search hint from Apple App Store or Google Play.
- $0.002 per in-app purchase tier (iap-row): One In-App Purchase or subscription tier (name, localized price, numeric price, currency) for an app in a country.
- $0.00099 per keyword popularity estimate + difficulty (popularity-row): One App Store keyword in one country: our 5-100 popularity estimate (not Apple's own score), difficulty score and autocomplete position. Errors never charged.

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~aso-keyword-tracker/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "rankings", "stores": ["ios", "android"], "keywords": ["habit tracker"], "countries": ["us"], "topN": 10}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/aso-keyword-tracker").call(run_input={"mode": "rankings", "stores": ["ios", "android"], "keywords": ["habit tracker"], "countries": ["us"], "topN": 10})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `mode` | string |  | "rankings" | `rankings` (Keyword rankings & difficulty), `popularity` (Keyword popularity (estimate) & difficulty - App Store), `appKeywords` (Find the keywords an app ranks for - App Store), `suggestions` (Autocomplete keyword suggestions), `audit` (Full ASO audit (rankings + suggestions)), `iap` (In-App Purchase (IAP) pricing by country) | Mode: Choose what to collect: who ranks for your keywords, one popularity estimate + difficulty row per keyword, the keywords any app (yours or a rival's) already ranks for, keyword ideas from the store's own search box, or In-App Purchase prices by country. |
| `stores` | array |  | ["ios", "android"] |  | App stores: Which app store(s) to query. Pick iOS, Android, or both. |
| `keywords` | array |  |  |  | Keywords: Keywords to check. Not used for In-App Purchase pricing or for finding the keywords an app ranks for. |
| `countries` | array |  | ["us"] |  | Countries: Two-letter country codes (us, gb, de, fr, jp, au, br, ca...). All 175 App Store countries work, each with its own results. |
| `language` | string |  | "en" |  | Language (Google Play): Two-letter language code for Google Play queries (e.g. en, de, es, ja). Defaults to en. |
| `trackApps` | array |  |  |  | Tracked apps (optional): App IDs, bundle/package IDs, or store URLs (e.g. 6443918070, com.duolingo, https://apps.apple.com/us/app/id570060128). In rankings mode you get each app's exact rank even outside the top N. In popularity mode the rank is added to the keyword's row. In the app keywords mode these are the apps to look up. |
| `maxKeywordsPerApp` | integer |  | 100 | 1–500 | Keywords to check per app: Only for finding the keywords an app ranks for: how many likely keywords to check per app and country. You pay only for the ones the app ranks for. |
| `topN` | integer |  | 10 | 0–250 | Top N apps per keyword: How many top-ranking apps to return per keyword, country and store. Set to 0 with tracked apps filled in to get only your apps' ranks. Apple lists up to about 250 apps per keyword; Google Play returns about 30. |
| `includePopularity` | boolean |  | false |  | Add keyword popularity (App Store): Adds our 5-100 popularity estimate and the difficulty score, charged as one popularity row per App Store keyword. Rankings and audit: one extra row per keyword. Suggestions and app keywords: each keyword comes back as a popularity row instead of a plain one. This is our own estimate, not Apple's Search Popularity. |
| `stateStoreName` | string |  |  |  | Rank history store name (optional): Name of an Apify Key-Value Store (e.g. my-aso-ranks) to persist ranks between scheduled runs. When set, every ranking row includes previousRank and rankChange (positive = moved up). |
| `expandAlphabet` | boolean |  | false |  | Expand suggestions A-Z: In suggestions mode, also query ` a` through ` z` to discover 10x more long-tail keywords. |
| `appIds` | array |  |  |  | Apps for IAP pricing: App Store numeric IDs / URLs / bundle IDs and/or Google Play package IDs / URLs to extract In-App Purchase tiers & pricing for across all selected countries. |
| `maxConcurrency` | integer |  | 4 | 1–15 | Concurrency: Parallel requests. Keep at 3-5 for steady Apple/Google pacing. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "recordType": "iap",
  "store": "ios",
  "country": "US",
  "appId": "570060128",
  "appName": "Duolingo: Learn Languages",
  "developer": "Duolingo",
  "free": true,
  "appPrice": 0,
  "currency": "USD",
  "iapName": "Barrel of Gems (1200)",
  "iapPriceText": "$4.99",
  "iapPrice": 4.99,
  "iapRange": null,
  "adSupported": null,
  "appUrl": "https://apps.apple.com/us/app/id570060128",
  "checkedAt": "2026-12-11T16:02:12Z",
  "error": null
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
