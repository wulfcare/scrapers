# Google Trends Scraper & API: from $0.19/1k Keywords

`wulfcare/google-trends-scraper`: Google Trends scraper & API, a pytrends alternative. $0.95 per 1k reports, up to 5 keywords in each. Interest over time, by region and city, related queries, Trending Now. Daily data since 2004, 100 keywords on one scale. For keyword research, SEO, market research and trend analysis.

**Use it for:**
- Google Trends interest over time, interest by region, related queries for keywords
- compare more than 5 keywords on one 0-100 scale (up to 100)
- daily Google Trends data for long ranges (12 months, 5 years, 2004-now)
- what is trending on Google right now in a country (Trending Now)
- replacement for pytrends when it fails with 429 TooManyRequestsError

- Store page: https://apify.com/wulfcare/google-trends-scraper
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~google-trends-scraper/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/google-trends-scraper`

**Price:**
- $0.00095 per trends report (trends-report): One Explore report: interest over time, interest by region and related queries for up to 5 compared terms.
- $0.0005 per trending search (trending-item): One trending search from Trending Now, with volume, growth, related searches and category.

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~google-trends-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchTerms": ["coffee, tea"], "geo": "US", "timeRange": "today 12-m"}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/google-trends-scraper").call(run_input={"searchTerms": ["coffee, tea"], "geo": "US", "timeRange": "today 12-m"})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `mode` | string |  | "explore" | `explore` (Explore: search terms (interest over time, by region, related queries)), `trendingNow` (Trending Now: what's trending in a country right now) | What to scrape: Explore gives interest over time, by region and related queries for your search terms. Trending Now lists every search trending in the countries you pick. |
| `searchTerms` | array |  |  |  | Search terms: One report per line. Compare terms by separating them with commas, e.g. coffee, tea. No 5-term limit: put up to 100 terms on one line and they all come back on one 0-100 scale (Google itself compares only 5; we chain overlapping groups, charged per Google query used). You can also paste a Google Trends explore URL, and its terms, country, time range and category are used as-is. |
| `startUrls` | array |  |  |  | Google Trends URLs: Explore pages copied from Google Trends, one report each. The URL decides the place, dates, category and search type; the settings below do not apply to it. If it names several places, only the first is used. |
| `spreadsheetId` | string |  |  |  | Google Sheet with search terms: ID of a Google Sheet shared with "Anyone with the link". Search terms are read from the first column; the first row is the title and is skipped. Added to the search terms above. |
| `maxItems` | integer |  | 0 | 0– | Max results (0 = no limit): Stop after this many rows, in input order. Nothing beyond it is fetched or charged. |
| `geo` | string |  | "" |  | Country or region: ISO country code like US, AU, GB, or a region like US-CA. Leave empty for worldwide. |
| `timeRange` | string |  | "today 12-m" | `now 1-H` (Past hour), `now 4-H` (Past 4 hours), `now 1-d` (Past day), `now 7-d` (Past 7 days), `today 1-m` (Past 30 days), `today 3-m` (Past 90 days), `today 12-m` (Past 12 months), `today 5-y` (Past 5 years), `all` (2004 - present), `` (Past 12 months (same as above)) | Time range: Period to analyse. Google picks the resolution: minutes for the past hour or 4 hours, hours for 7 days, days up to 90 days, weeks up to 5 years, and months since 2004. |
| `customTimeRange` | string |  |  |  | Custom time range (optional): Overrides the time range above. Format YYYY-MM-DD YYYY-MM-DD, e.g. 2024-01-01 2024-06-30. |
| `dailyData` | boolean |  | false |  | Daily data for any time range: Google only gives daily points for ranges under ~9 months, then weekly or monthly. Turn this on to get daily points for the whole range (12 months, 5 years, even 2004 to now): we fetch ~8-month daily windows and scale each one to Google's full-range series. Each window is one more Google query, charged as a report (5 years ≈ 10 reports). Up to 5 terms per line. |
| `category` | ['integer', 'string'] |  | 0 |  | Category ID: Google Trends category number, e.g. 0 = all, 71 = Food & Drink, 7 = Finance. A number (71) or text ("71"). Default 0. |
| `searchProperty` | string |  | "" | `` (Web search), `images` (Image search), `news` (News search), `froogle` (Google Shopping), `youtube` (YouTube search) | Search type: Which Google search to measure: web (default), images, news, Google Shopping or YouTube. |
| `interestOverTime` | boolean |  | true |  | Interest over time: Relative search interest (0-100) over the chosen time range. |
| `interestByRegion` | boolean |  | true |  | Interest by region: Relative search interest (0-100) by country, region, city or US metro area. |
| `relatedQueries` | boolean |  | true |  | Related queries (top + rising): The top and rising searches related to each term, including "Breakout" queries (growth over 5,000%). |
| `regionResolution` | string |  | "" | `` (Google default), `COUNTRY` (Countries), `REGION` (Regions / states), `CITY` (Cities), `DMA` (US metro areas (DMA)) | Region resolution: Level of detail for interest by region. "Google default" uses countries for worldwide and regions within a country. |
| `includeLowVolumeRegions` | boolean |  | false |  | Include low search volume regions: Include regions with too little search volume for Google to rate reliably (they usually show 0). |
| `saveCsv` | boolean |  | true |  | Also save spreadsheet-friendly CSVs: Saves interest_over_time.csv, interest_by_region.csv and related_queries.csv (one row per value) to the run's key-value store for Excel or Google Sheets. Free. |
| `outputFormat` | string |  | "auto" | `auto` (Automatic), `original` (This Actor's own fields), `compatible` (The apify/google-trends-scraper field names), `both` (Both (JSON only)) | Fields in each row: Automatic uses this Actor's own fields, or the field names of apify/google-trends-scraper when the input has an option only that Actor's users send (such as isMultiple, startUrls or a text category). Switching from that Actor? Choose its field names here to be sure. For spreadsheets use this Actor's own fields, or the CSV files saved with each run: Apify exports at most 2,000 columns, and the other two layouts are usually wider, so a CSV or Excel export of them is missing values. |
| `trendingGeos` | array |  |  |  | Countries or regions: ISO codes like US, GB, AU, or regions like US-CA. One set of trends per entry. |
| `trendingHours` | string |  | "24" | `4` (Past 4 hours), `24` (Past 24 hours), `48` (Past 48 hours), `168` (Past 7 days) | Time window: How far back to look for trending searches. |
| `trendingCategories` | array |  |  |  | Only these categories (optional): Leave empty for all categories. |
| `trendingActiveOnly` | boolean |  | false |  | Only trends that are still active: Skip trends that have already ended. |
| `maxTrendsPerGeo` | integer |  | 0 | 0– | Max trends per country (0 = all): Trends are sorted by search volume, highest first. |
| `language` | string |  | "en-US" |  | Interface language: Language of Google's labels and related queries, e.g. en-US, en-GB, de, ja. |
| `timezoneOffsetMinutes` | integer |  | 0 |  | Timezone offset (minutes): Google's tz parameter: minutes WEST of UTC (Sydney = -600, New York = 300). |
| `maxConcurrency` | integer |  | 3 | 1– | Parallel reports: How many reports run at once, each on its own IP. At most 10; a higher number counts as 10. Only applies when using a proxy. |
| `maxRequestRetries` | integer |  |  | 1– | Max retries per report: How many more times a report is tried, each time on a new IP, when Google refuses it. Leave empty for 11. |
| `viewedFrom` | string |  |  |  | Proxy country: Two-letter code, e.g. us, of the country to load Google Trends from. It does not change the place you get data for. Leave empty for any country. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "searchTerms": [
    "weather"
  ],
  "geo": "US",
  "timeRange": "today 12-m",
  "category": 0,
  "property": "web",
  "trendsUrl": "https://trends.google.com/trends/explore?q=weather&date=today+12-m&hl=en-US&geo=US",
  "interestOverTime": [
    {
      "date": "2025-12-14T00:00:00+00:00",
      "label": "Dec 14 – 20, 2025",
      "values": {
        "weather": 62
      },
      "isPartial": false
    },
    {
      "date": "2025-12-21T00:00:00+00:00",
      "label": "Dec 21 – 27, 2025",
      "values": {
        "weather": 63
      },
      "isPartial": false
    },
    {
      "date": "2025-12-28T00:00:00+00:00",
      "label": "Dec 28, 2025 – Jan 3, 2026",
      "values": {
        "weather": 64
      },
      "isPartial": false
    },
    "… 50 more"
  ],
  "averages": null,
  "interestByRegion": [
    {
      "geoCode": "US-WI",
      "geoName": "Wisconsin",
      "values": {
        "weather": 100
      },
      "hasData": true
    },
    {
      "geoCode": "US-MT",
      "geoName": "Montana",
      "values": {
        "weather": 98
      },
      "hasData": true
    },
    {
      "geoCode": "US-WV",
      "geoName": "West Virginia",
      "values": {
        "weather": 95
      },
      "hasData": true
    },
    "… 48 more"
  ],
  "relatedQueries": {
    "weather": {
      "top": [
        {
          "query": "weather tomorrow",
          "value": 100,
          "formattedValue": "100",
          "link": "https://trends.google.com/trends/explore?q=weather+tomorrow&date=today+12-m&geo=US"
        },
        {
          "query": "the weather",
          "value": 44,
          "formattedValue": "44",
          "link": "https://trends.google.com/trends/explore?q=the+weather&date=today+12-m&geo=US"
        },
        {
          "query": "weather forecast",
          "value": 19,
          "formattedValue": "19",
          "link": "https://trends.google.com/trends/explore?q=weather+forecast&date=today+12-m&geo=US"
        },
        "… 22 more"
      ],
      "rising": [
        {
          "query": "winter weather advisory",
          "value": 800,
          "formattedValue": "+800%",
          "link": "https://trends.google.com/trends/explore?q=winter+weather+advisory&date=today+12-m&geo=US",
          "isBreakout": false
        },
        {
          "query": "fire weather watch",
          "value": 700,
          "formattedValue": "+700%",
          "link": "https://trends.google.com/trends/explore?q=fire+weather+watch&date=today+12-m&geo=US",
          "isBreakout": false
        },
        {
          "query": "weather today near me",
          "value": 250,
          "formattedValue": "+250%",
          "link": "https://trends.google.com/trends/explore?q=weather+today+near+me&date=today+12-m&geo=US",
          "isBreakout": false
        },
        "… 2 more"
      ]
    }
  },
  "scrapedAt": "2026-12-15T22:00:38+00:00"
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
