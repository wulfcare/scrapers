# Council Minutes & Tenders Scraper: Australia, UK & NZ

`wulfcare/au-council-meetings-scraper`: Scrape local council minutes, agendas, officer reports, tenders, DAs, UK planning permissions, rezonings & $100k+/£100k+ budgets across 230 verified Australia, UK & NZ councils (InfoCouncil, ModernGov, CMIS, CivicClerk + custom URLs). 7 topic tags, $/£ values, PDF links & weekly onlyNew alerts.

**Use it for:**
- local council minutes, agendas and officer reports from Australia, the UK and New Zealand
- council tenders, development and planning applications, rezonings and budgets, filtered by keyword, topic or dollar value
- scheduled alerts that return only new council items

- Store page: https://apify.com/wulfcare/au-council-meetings-scraper
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~au-council-meetings-scraper/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/au-council-meetings-scraper`

**Price:**
- $0.008 per scraped council item (item): One parsed council agenda or minutes item with topics, extracted dollar value, summary, and PDF/HTML links.
- $0.01 per actor start (apify-actor-start): Charged when the Actor starts running. Number of events charged depends on Actor memory (one event per GB, minimum one event).

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~au-council-meetings-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"countries": ["AU"], "maxCouncils": 10, "keywords": ["tender"], "maxResults": 100}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/au-council-meetings-scraper").call(run_input={"countries": ["AU"], "maxCouncils": 10, "keywords": ["tender"], "maxResults": 100})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `countries` | array |  |  |  | Countries: Countries to scrape (Australia, United Kingdom, New Zealand). Leave empty to include all built-in councils. |
| `states` | array |  |  |  | Australian states / regions (optional): Optionally narrow down to specific Australian states (NSW, QLD, VIC, WA, SA, TAS, NT) or UK / NZ. |
| `councils` | array |  |  |  | Specific councils (optional): Filter built-in councils by name or slug (e.g. "Sydney", "Leeds", "City of London", "Christchurch", "Wellington", "Townsville", "Brisbane"). Leave empty for all councils in the selected countries/states. |
| `customUrls` | array |  |  |  | Custom portal URLs (optional — AU, NZ, UK & US): Paste any InfoCouncil (*.infocouncil.biz — AU/NZ), ModernGov (UK/AU), CivicClerk (AU/US), or open council meetings page URL. If set with no states/councils selected, only these URLs are scraped. |
| `maxCouncils` | integer |  | 15 | 1–300 | Max built-in councils per run: Caps how many built-in councils are scanned in one run (fast InfoCouncil, ModernGov, and CivicClerk portals run first). Set to 250 to sweep an entire list. |
| `keywords` | array |  |  |  | Keywords: Only return items matching at least one keyword in the title or body (e.g. "tender", "solar", "rezoning", "bridge", "development application"). Leave empty for all items. |
| `topics` | array |  |  |  | Topics: Only return items tagged with at least one of these topics. Leave empty for all topics. |
| `docTypes` | array |  |  |  | Document types: Filter by Agenda (upcoming proposals) or Minutes (confirmed resolutions). Leave empty for both. |
| `minDollar` | integer |  | 0 | 0– | Minimum project/contract value ($): Only keep items with an extracted project, tender, or DA dollar figure at or above this amount (e.g. 100000 for $100k+). |
| `excludeRoutineAdmin` | boolean |  | false |  | Hide routine financial/admin reports: Excludes recurring admin items such as Monthly Payment Listings, Annual Reports, Delegations, and Audit Committees. |
| `sinceDate` | string |  |  |  | Since date (YYYY-MM-DD): Optional. Only keep items from meetings on or after this date (e.g. 2026-11-01). |
| `maxMeetingsPerCouncil` | integer |  | 2 | 1–10 | Meetings per council: How many recent meetings (or PDFs) to parse per council. |
| `docsPerMeeting` | integer |  | 1 | 1–2 | Documents per meeting: 1 = Minutes if available else Agenda (fastest, avoids duplicates). 2 = Both Minutes and Agenda. |
| `includeFullText` | boolean |  | false |  | Include full item text: Adds a fullText field (up to 15,000 chars) for AI/RAG pipelines. Keep off for smaller, cleaner Excel/CSV exports. |
| `onlyNew` | boolean |  | false |  | Only new items (for weekly schedules): Remembers previously returned item IDs so scheduled runs only return newly published council items once. |
| `monitorName` | string |  | "default" |  | Monitor name: Separate seen-item list name when Only new items is enabled (use a different name per watchlist). |
| `maxResults` | integer |  | 250 | 0–50000 | Maximum items to return: Maximum number of council items to output (0 = unlimited). |
| `engines` | array |  |  |  | Limit by portal platform (optional): Advanced: restrict to specific council portal platforms. Leave empty to use all. |

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
