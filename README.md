# Wulfcare Data scrapers: Google Trends, YouTube, App Store, Google Play, Amazon, Airbnb, Twitch, Whatnot, Shopify & AI search APIs

Ready-to-run scrapers for data that has no good official API, with Python examples, a pytrends replacement and one-line setup for AI agents (MCP). Each one runs on [Apify](https://apify.com/wulfcare), so you don't manage proxies, IP blocks or rate limits: you send JSON, you get JSON.

**AI agents:** start with [AGENTS.md](AGENTS.md) (which scraper for which request, one curl call each). Machine-readable: [catalog.json](catalog.json), [llms.txt](llms.txt), [llms-full.txt](llms-full.txt), full input reference per scraper in [reference/](reference), OpenAPI spec per scraper at `https://api.apify.com/v2/acts/wulfcare~<name>/builds/default/openapi.json`.

**Common problems these fix:**

- `pytrends` **429 Too Many Requests** / `TooManyRequestsError` → [google-trends](google-trends) (drop-in `TrendReq`, plus more than 5 keywords on one scale and daily data for any range)
- YouTube Data API **quotaExceeded** (about 100 searches a day) → [youtube](youtube)
- App Store reviews stuck at **500 per app** (RSS feed cap) → [app-store](app-store)
- Google Play Developer API only returns **your own apps' reviews from the last week** → [google-play](google-play)
- No API for what **ChatGPT search and Gemini** actually tell users about your brand → [ai-search](ai-search)
- No official **Shopify App Store reviews API** → [`wulfcare/shopify-app-store-reviews-scraper`](https://apify.com/wulfcare/shopify-app-store-reviews-scraper)
- **YouTube Shorts** views and likes from searches or channels → [`wulfcare/youtube-shorts-scraper`](https://apify.com/wulfcare/youtube-shorts-scraper) (and viral outlier finder + 5s hook/transcript analyzer → [`wulfcare/youtube-shorts-viral-outlier`](https://apify.com/wulfcare/youtube-shorts-viral-outlier))
- **App Store & Google Play ASO** keyword rank tracking, the keywords any app ranks for, popularity estimates, autocomplete hints, and cross-country IAP pricing → [`wulfcare/aso-keyword-tracker`](https://apify.com/wulfcare/aso-keyword-tracker)
- Every **Airbnb guest review** with no cap, plus 6 category sub-ratings and host-profile mode → [`wulfcare/airbnb-reviews-scraper`](https://apify.com/wulfcare/airbnb-reviews-scraper)
- **Twitch** live streams, channels with business emails/socials, clips, VODs & timestamped **VOD chat replay** with hype peaks → [`wulfcare/twitch-scraper`](https://apify.com/wulfcare/twitch-scraper)
- **Whatnot** marketplace listings, live auction shows & seller metrics → [`wulfcare/whatnot-scraper`](https://apify.com/wulfcare/whatnot-scraper)
- **Amazon.com** searches that stop at about 300 products → [`wulfcare/amazon-product-scraper`](https://apify.com/wulfcare/amazon-product-scraper)
- **Council minutes, agendas and tenders** from Australia, the UK and New Zealand in one format → [`wulfcare/au-council-meetings-scraper`](https://apify.com/wulfcare/au-council-meetings-scraper)
- Everything **trending on Google right now**, any country → [`wulfcare/google-trends-scraper`](https://apify.com/wulfcare/google-trends-scraper) with `"mode": "trendingNow"`

**Guides:** [pytrends 429](https://wulfcare.github.io/scrapers/pytrends-429-fix/) · [YouTube quotaExceeded](https://wulfcare.github.io/scrapers/youtube-api-quota-exceeded/)

**Free history:** [PastCharts](https://pastcharts.com/) saves App Store and Google Play top charts and Google trending searches every day, free to browse or download as JSON and CSV. AI agents can query it with no key through its MCP server at `https://pastcharts.com/mcp`. Use the scrapers here when you need today's data.

## All scrapers

| Scraper | Apify Actor | What you get | Price |
|---|---|---|---|
| Google Trends | [`wulfcare/google-trends-scraper`](https://apify.com/wulfcare/google-trends-scraper) | Interest over time, by region, related queries, Trending Now; up to 100 keywords on one scale; daily data for any range | $0.95 / 1,000 reports (up to 5 keywords each) |
| YouTube | [`wulfcare/youtube-scraper`](https://apify.com/wulfcare/youtube-scraper) | Videos, Shorts, streams from searches, channels, playlists, hashtags; views, likes, comments count, channel stats | $0.25 / 1,000 |
| App Store | [`wulfcare/app-store-scraper`](https://apify.com/wulfcare/app-store-scraper) | Reviews (no 500 cap), app details, privacy labels, search, charts | $0.10 / 1,000 reviews |
| App Store reviews | [`wulfcare/app-store-reviews-scraper`](https://apify.com/wulfcare/app-store-reviews-scraper) | Every review of any app, any country | $0.10 / 1,000 |
| Google Play | [`wulfcare/google-play-scraper`](https://apify.com/wulfcare/google-play-scraper) | Reviews, app details with data safety, search, charts | $0.10 / 1,000 reviews |
| Google Play reviews | [`wulfcare/google-play-reviews-scraper`](https://apify.com/wulfcare/google-play-reviews-scraper) | Every review of any app, any country and language | $0.10 / 1,000 |
| ChatGPT search | [`wulfcare/chatgpt-search-scraper`](https://apify.com/wulfcare/chatgpt-search-scraper) | Answer, cited sources, recommended products, brand rank | $0.05 / answer |
| Gemini | [`wulfcare/gemini-search-scraper`](https://apify.com/wulfcare/gemini-search-scraper) | Answer, sources, products, brand rank | $10 / 1,000 (+ proxy) |
| YouTube Shorts | [`wulfcare/youtube-shorts-scraper`](https://apify.com/wulfcare/youtube-shorts-scraper) | Shorts from searches and channels: views, likes, comment count, date, hashtags, channel subscribers, optional transcript & 5s hook | $0.50 / 1,000 |
| YouTube Shorts viral outliers | [`wulfcare/youtube-shorts-viral-outlier`](https://apify.com/wulfcare/youtube-shorts-viral-outlier) | Shorts that beat their own channel's normal views; 5s opening hook, full transcript & SRT for scores of 2 or more (Shorts that don't qualify are free) | $1.00 / 1,000 |
| ASO keyword tracker | [`wulfcare/aso-keyword-tracker`](https://apify.com/wulfcare/aso-keyword-tracker) | App Store keyword ranks in the real App Store order (175 countries) & Google Play ranks, the keywords any app ranks for, popularity estimates, difficulty scores, autocomplete suggestions (A–Z), rank diffs & IAP pricing | $0.29 / 1k ranks · $0.19 / 1k hints · $0.99 / 1k popularity · $2 / 1k IAP |
| Airbnb reviews | [`wulfcare/airbnb-reviews-scraper`](https://apify.com/wulfcare/airbnb-reviews-scraper) | Every guest review (no cap) from listings, host profiles or city searches; 6 category sub-ratings, topic tags, stay length & host replies | $0.40 / 1,000 |
| Twitch | [`wulfcare/twitch-scraper`](https://apify.com/wulfcare/twitch-scraper) | Live streams, channels (followers, business emails & socials), top games, clips, VODs & timestamped VOD chat replay + hype peaks | $0.40 / 1,000 ($0.05 / 1k chat msgs) |
| Whatnot | [`wulfcare/whatnot-scraper`](https://apify.com/wulfcare/whatnot-scraper) | Marketplace listings, live auction shows (viewer counts, category, tags) and seller profiles (rating, total sold, followers, ship time) | $2.00 / 1,000 |
| Amazon products | [`wulfcare/amazon-product-scraper`](https://apify.com/wulfcare/amazon-product-scraper) | Amazon.com products by search, category or ASIN, past the ~300 per search Amazon shows: price, rating, units bought; optional full details, specs and PDF manuals | $0.20 / 1,000 ($0.90 with full details) |
| Council minutes & tenders | [`wulfcare/au-council-meetings-scraper`](https://apify.com/wulfcare/au-council-meetings-scraper) | Minutes, agendas, tenders, planning applications and budgets from councils in Australia, the UK and New Zealand | $8.00 / 1,000 items (+ $0.01 per GB of memory at start) |
| Shopify App Store reviews | [`wulfcare/shopify-app-store-reviews-scraper`](https://apify.com/wulfcare/shopify-app-store-reviews-scraper) | Every review of any Shopify app: stars, text, date, merchant store and country, developer reply | $0.03 / 1,000 |

Failed requests and empty results are never charged. Apify's free plan includes $5 of credit every month.

## Quick start (Python, any scraper)

```bash
pip install apify-client
export APIFY_TOKEN=your_token   # free account: https://console.apify.com/sign-up → Settings → API & Integrations
```

```python
from wulfcare import run   # wulfcare.py in this repo

rows = run("wulfcare/google-trends-scraper", {"searchTerms": ["coffee, tea"], "geo": "US"})
```

Every folder has a working example. The full input of each Actor is on its Apify page (Input tab).

## Any language (HTTP)

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~google-trends-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchTerms": ["coffee, tea"], "geo": "US"}'
```

Swap the Actor name and the JSON input for any scraper above. For runs longer than 5 minutes, start the run with `POST /v2/acts/{actor}/runs` and read the dataset when it finishes ([API docs](https://docs.apify.com/api/v2)).

## Use them from AI agents (MCP)

Give Claude, Cursor, VS Code or any MCP client these scrapers as tools with [Apify's MCP server](https://mcp.apify.com).

**One-click bundles** (also listed in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.wulfcare/<name>`). Paste one URL into your MCP client; each scraper in it becomes one tool:

| Bundle | Registry name | MCP URL |
|---|---|---|
| Google Trends | `io.github.wulfcare/google-trends` | `https://mcp.apify.com/?tools=wulfcare/google-trends-scraper` |
| ChatGPT & Gemini answers | `io.github.wulfcare/chatgpt-gemini-copilot-search` | `https://mcp.apify.com/?tools=wulfcare/chatgpt-search-scraper,wulfcare/gemini-search-scraper` |
| Google Play & App Store reviews | `io.github.wulfcare/app-reviews` | `https://mcp.apify.com/?tools=wulfcare/google-play-reviews-scraper,wulfcare/app-store-reviews-scraper,wulfcare/google-play-scraper` |
| Shopify App Store Reviews | `io.github.wulfcare/shopify-app-reviews` | `https://mcp.apify.com/?tools=wulfcare/shopify-app-store-reviews-scraper` |
| YouTube videos & Shorts | `io.github.wulfcare/youtube-transcripts-comments` | `https://mcp.apify.com/?tools=wulfcare/youtube-shorts-scraper,wulfcare/youtube-scraper` |
| YouTube Shorts Viral Outliers | `io.github.wulfcare/youtube-shorts-outliers` | `https://mcp.apify.com/?tools=wulfcare/youtube-shorts-viral-outlier` |
| ASO Keyword Tracker & IAP | `io.github.wulfcare/aso-keyword-tracker` | `https://mcp.apify.com/?tools=wulfcare/aso-keyword-tracker` |
| Airbnb Reviews Scraper | `io.github.wulfcare/airbnb-reviews` | `https://mcp.apify.com/?tools=wulfcare/airbnb-reviews-scraper` |
| Twitch Streams, Channels & VOD Chat | `io.github.wulfcare/twitch-scraper` | `https://mcp.apify.com/?tools=wulfcare/twitch-scraper` |
| Whatnot Marketplace & Live Shows | `io.github.wulfcare/whatnot-scraper` | `https://mcp.apify.com/?tools=wulfcare/whatnot-scraper` |

All of them at once, or any mix you choose:

Hosted (sign in with OAuth, or send `Authorization: Bearer <APIFY_TOKEN>`):

```
https://mcp.apify.com?tools=wulfcare/google-trends-scraper,wulfcare/youtube-scraper,wulfcare/app-store-scraper,wulfcare/google-play-scraper,wulfcare/chatgpt-search-scraper,wulfcare/gemini-search-scraper
```

Local (`claude_desktop_config.json`, `.cursor/mcp.json`, ...):

```json
{
  "mcpServers": {
    "wulfcare": {
      "command": "npx",
      "args": ["-y", "@apify/actors-mcp-server", "--tools",
               "wulfcare/google-trends-scraper,wulfcare/youtube-scraper,wulfcare/app-store-scraper,wulfcare/google-play-scraper,wulfcare/chatgpt-search-scraper,wulfcare/gemini-search-scraper"],
      "env": { "APIFY_TOKEN": "your_token" }
    }
  }
}
```

Keep only the ones you need; each becomes one tool. Agents can also read [`llms.txt`](llms.txt) for a plain-text summary of every scraper.

## Notes

- Everything is collected from public pages as a logged-out visitor sees them. No accounts or logins are used.
- Results are what each source showed at run time and can contain errors; check anything important before you rely on it.
- Questions or a field you need: open an issue here or on the Actor's Issues tab on Apify.

MIT licensed (the examples and helpers in this repo).
