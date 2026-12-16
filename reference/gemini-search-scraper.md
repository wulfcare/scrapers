# Gemini Search Scraper & AI Brand Visibility Tracker

`wulfcare/gemini-search-scraper`: Ask Google Gemini your prompts: get the full answer (tables and steps included), every cited source, products with prices, and a brand report: mentioned or not, rank vs competitors, own site cited. No login, API key or browser. $1 per 1,000 answers, the lowest Gemini price on Apify.

**Use it for:**
- what Google Gemini answers to a prompt, with sources, and whether it mentions a brand

- Store page: https://apify.com/wulfcare/gemini-search-scraper
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~gemini-search-scraper/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/gemini-search-scraper`

**Price:**
- $0.001 per gemini answer (gemini-answer): One Gemini answer to one prompt, with every source, products and the brand report. Prompts Gemini didn't answer are never charged.
- $0.002 per residential proxy (per answer) (residential-proxy-answer): Extra per answer only when you turn on Apify Proxy with the Residential group, to cover its bandwidth.
- From 2026-12-25: $0.01 per gemini answer (gemini-answer): One Gemini answer to one prompt, with every source, products and the brand report. Prompts Gemini didn't answer are never charged.
- From 2026-12-25: $0.002 per residential proxy (per answer) (residential-proxy-answer): Extra per answer only when you turn on Apify Proxy with the Residential group, to cover its bandwidth.

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~gemini-search-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prompts": ["What is the best CRM for a small business?"], "yourBrand": "HubSpot, hubspot.com", "competitors": ["Salesforce, salesforce.com", "Pipedrive, pipedrive.com"]}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/gemini-search-scraper").call(run_input={"prompts": ["What is the best CRM for a small business?"], "yourBrand": "HubSpot, hubspot.com", "competitors": ["Salesforce, salesforce.com", "Pipedrive, pipedrive.com"]})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `prompts` | array | yes |  |  | Prompts: What to ask Gemini, one prompt per line. Write them the way your customers would ask, e.g. "best accounting software for a plumber". Each prompt is asked in a new, logged-out Gemini chat. |
| `yourBrand` | string |  |  |  | Your brand: Optional. Your brand name, then any other names and your website, separated by commas: "HubSpot, HubSpot CRM, hubspot.com". Every answer then says whether it mentions you, your rank against the competitors below, and whether it cites your site. |
| `competitors` | array |  |  |  | Competitors: Optional. Other brands to track, one per line, in the same format: name, other names, website. |
| `repeats` | integer |  | 1 | 1–10 | Ask each prompt this many times: Gemini words its answer differently each time, and the brands it names can change too. Ask the same prompt 3-5 times to get your share of mentions instead of a single snapshot. Every answer is its own row (and its own charge). |
| `maxConcurrency` | integer |  | 4 | 1–10 | Prompts at a time: How many questions run in parallel. 4 is a safe default; up to 10 is faster. |
| `language` | string |  | "en" |  | Language: Interface language code, e.g. en, de, fr, es, ja (default en). Gemini usually answers in the language of the prompt anyway. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "prompt": "What is the best CRM for a small business?",
  "repeat": 1,
  "answer": "The \"best\" CRM for a small business depends on your primary workflow—whether you are focused on outbound sales pipelines, inbound marketing, or keeping software costs low. \n\n**HubSpot CRM** is the best all-around starting point for most sma…",
  "answerText": "The \"best\" CRM for a small business depends on your primary workflow—whether you are focused on outbound sales pipelines, inbound marketing, or keeping software costs low.\n\nHubSpot CRM is the best all-around starting point for most small bu…",
  "sources": [
    {
      "title": "Best CRM for Small Business in 2026: 5 Platforms Compared",
      "url": "https://www.convergehub.com/blog/best-crm-for-small-business-in-2026-5-platforms-compared/",
      "domain": "convergehub.com",
      "siteName": null,
      "citedInline": true
    },
    {
      "title": "Best CRM for Small Business in 2026 - Slack",
      "url": "https://slack.com/blog/crm/best-crm-for-small-business",
      "domain": "slack.com",
      "siteName": null,
      "citedInline": true
    },
    {
      "title": "Best small business CRM of 2026 - TechRadar",
      "url": "https://www.techradar.com/best/best-crm-for-small-business",
      "domain": "techradar.com",
      "siteName": null,
      "citedInline": true
    },
    "… 2 more"
  ],
  "sourceCount": 5,
  "citedDomains": [
    "convergehub.com",
    "slack.com",
    "techradar.com",
    "… 2 more"
  ],
  "products": [],
  "yourBrand": "HubSpot",
  "yourBrandMentioned": true,
  "yourBrandRank": 1,
  "yourBrandCited": false,
  "brandsMentioned": [
    "HubSpot",
    "Pipedrive",
    "Zoho CRM",
    "… 1 more"
  ],
  "brands": [
    {
      "brand": "HubSpot",
      "mentioned": true,
      "mentions": 3,
      "rank": 1,
      "firstMention": "HubSpot CRM is the best all-around starting point for most small businesses due to its generous free tier and intuitive interface, while Pipedrive is the top pick for pure sales-driven teams, and Zoho CRM offers the highest value per dollar…",
      "cited": false,
      "citedUrls": []
    },
    {
      "brand": "Salesforce",
      "mentioned": true,
      "mentions": 1,
      "rank": 4,
      "firstMention": "Salesforce Starter - Rapidly scaling companies - ~$25 / user / mo - Yes (up to 2 users) - Enterprise-grade reporting and an unmatched app ecosystem without needing a dedicated admin.",
      "cited": false,
      "citedUrls": []
    },
    {
      "brand": "Zoho CRM",
      "mentioned": true,
      "mentions": 7,
      "rank": 3,
      "firstMention": "HubSpot CRM is the best all-around starting point for most small businesses due to its generous free tier and intuitive interface, while Pipedrive is the top pick for pure sales-driven teams, and Zoho CRM offers the highest value per dollar…",
      "cited": false,
      "citedUrls": []
    },
    "… 2 more"
  ],
  "language": "en",
  "askedAt": "2026-12-15T21:05:14Z",
  "seconds": 8.4,
  "error": null
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
