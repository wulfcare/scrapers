# App Store & Google Play ASO Keyword Rank Tracker

`wulfcare/aso-keyword-tracker`: Track Apple App Store (top 200) & Google Play keyword rankings across 100+ countries, mine autocomplete search suggestions (with A-Z expansion), score keyword difficulty (0–100), diff rank changes on scheduled runs, audit ASO, and compare In-App Purchase (IAP) pricing tables. No login or API key.

**Use it for:**
- Apple App Store & Google Play ASO keyword rank tracking across 100+ countries, keyword difficulty scores, scheduled rank-change diffs
- live App Store & Google Play autocomplete keyword suggestions (with optional A-Z expansion)
- cross-country In-App Purchase (IAP) & subscription pricing tables for iOS and Android apps

- Store page: https://apify.com/wulfcare/aso-keyword-tracker
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~aso-keyword-tracker/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/aso-keyword-tracker`

**Price:**
- $0.0012 per keyword ranking row (ranking-row): One keyword ranking row (tracked app rank or top-N competing app) with ASO difficulty score and scheduled rank-change diff. Errors never charged.
- $0.0006 per autocomplete suggestion (suggestion-row): One live autocomplete search hint from Apple App Store or Google Play.
- $0.002 per in-app purchase tier (iap-row): One In-App Purchase or subscription tier (name, localized price, numeric price, currency) for an app in a country.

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
| `mode` | string |  | "rankings" | `rankings` (Keyword rankings & difficulty), `suggestions` (Autocomplete keyword suggestions), `iap` (In-App Purchase (IAP) pricing by country), `audit` (Full ASO audit (rankings + suggestions)) | Mode: Choose what to collect: keyword search rankings with difficulty scores and rank-change diffing, autocomplete search hints, country-by-country In-App Purchase pricing, or a combined audit. |
| `stores` | array |  | ["ios", "android"] |  | App stores: Which app store(s) to query. Pick iOS, Android, or both. |
| `keywords` | array |  |  |  | Keywords: Keywords to check rankings or autocomplete suggestions for (used in rankings, suggestions and audit modes). |
| `countries` | array |  | ["us"] |  | Countries: Two-letter country codes (us, gb, de, fr, jp, au, br, ca...). Each country is queried in its own storefront. |
| `language` | string |  | "en" |  | Language (Google Play): Two-letter language code for Google Play queries (e.g. en, de, es, ja). Defaults to en. |
| `trackApps` | array |  |  |  | Tracked apps (optional): App IDs, bundle/package IDs, or store URLs to track exact ranks for (e.g. 6443918070, com.duolingo, https://apps.apple.com/us/app/id570060128). Marked tracked=true; reported even if ranked outside topN or unranked. |
| `topN` | integer |  | 10 | 0–200 | Top N apps per keyword: How many top-ranking apps to return per (store, country, keyword). Set to 0 when trackApps is set to return only your tracked apps' exact ranks. Apple returns up to 200; Google Play web search returns about 30. |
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
