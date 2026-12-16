# YouTube Shorts Scraper: $0.50/1k, Views & Likes

`wulfcare/youtube-shorts-scraper`: Scrape YouTube Shorts from search terms and channels: views, likes, comments, publish date, hashtags, channel subscribers, free date filter, plus optional spoken transcripts & 5s hooks. No login or API key. $0.50 per 1,000 Shorts, no start fee.

**Use it for:**
- YouTube Shorts from search terms or channels with views, likes, comment count, publish date, hashtags, and optional spoken transcript & opening 5s hook

- Store page: https://apify.com/wulfcare/youtube-shorts-scraper
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~youtube-shorts-scraper/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/youtube-shorts-scraper`

**Price:**
- $0.0005 per short (video): One YouTube Short with all its details. Errors and not-found inputs are never charged. No start fee.
- From 2026-12-25: $0.0005 per short (video): One YouTube Short with all its details. Errors and not-found inputs are never charged. No start fee.
- From 2026-12-25: $0.004 per transcript & hook (opt-in) (transcript): Charged per Short only when Include transcript is turned on and captions are found. Shorts without captions are never charged.

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~youtube-shorts-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchQueries": ["cooking hacks"], "maxResultsShorts": 20}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/youtube-shorts-scraper").call(run_input={"searchQueries": ["cooking hacks"], "maxResultsShorts": 20})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `searchQueries` | array |  |  |  | Search terms: What you would type in YouTube's search box. Each term is searched with YouTube's Shorts filter and gets up to "Maximum Shorts" results. |
| `maxResultsShorts` | integer |  | 50 | 1–999999 | Maximum Shorts per search term or channel: Shorts to get from each search term and each channel (its Shorts tab). |
| `startUrls` | array |  | [] |  | Direct URLs: Channels (@handle, /channel/UC..., /@name/shorts) to get their Shorts tab, or Shorts URLs (youtube.com/shorts/ID) to get those Shorts. |
| `sortingOrder` | string |  |  | `relevance` (Relevance), `rating` (Rating), `date` (Upload date), `views` (View count) | Sorting order: How YouTube orders the search results. YouTube doesn't follow "Upload date" strictly. |
| `dateFilter` | string |  |  | `hour` (Last hour), `today` (Today), `week` (This week), `month` (This month), `year` (This year) | Upload date: Only videos uploaded within this time. |
| `oldestPostDate` | string |  |  |  | Only videos published on or after: A date (2026-01-31) or an age ("7 days", "2 weeks", "3 months", "1 year"). Works for every source. On a channel listed newest first the run stops at the first older video; elsewhere older videos are skipped. |
| `sortVideosBy` | string |  | "NEWEST" | `NEWEST` (Newest), `POPULAR` (Popular), `OLDEST` (Oldest) | Channel order: The order of a channel's videos, Shorts and streams (the channel page's Latest / Popular / Oldest buttons). |
| `includeVideoDetails` | boolean |  | true |  | Open every video (likes, comments, exact date, description, tags...): On: each video's likes, comment count, exact publish time, full description with its links, hashtags, category, tags and more. Off: only what the list shows (title, views, duration, "3 days ago"), several times faster. Video URLs are always opened. |
| `includeChannelInfo` | boolean |  | true |  | Add channel info to each video: The channel's subscribers, total views, video count, country, joined date, description, links, avatar and banner, on every row (one small request per channel). |
| `includeTranscript` | boolean |  | false |  | Include transcript & opening hook (opt-in add-on): Fetch the Short's full spoken transcript, SRT subtitles, and opening 5-second hook (`transcript`, `transcriptHook`, `subtitles`). Off by default; billed as an optional add-on only for Shorts where captions are found. |
| `transcriptLanguage` | string |  |  |  | Transcript language (optional): Preferred caption language code (e.g. en, es, fr, de) when Include transcript is on. Leave empty to get each Short's original spoken language. |
| `maxConcurrency` | integer |  | 10 | 1–30 | Videos at a time: How many videos are fetched in parallel. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "title": "5 Easy Food Tricks That Make a Big Difference! 🤯🥔",
  "id": "ZY06TGSGo_w",
  "url": "https://www.youtube.com/shorts/ZY06TGSGo_w",
  "type": "shorts",
  "thumbnailUrl": "https://i.ytimg.com/vi/ZY06TGSGo_w/hqdefault.jpg",
  "viewCount": 19422,
  "likes": 376,
  "commentsCount": 0,
  "date": "2026-09-04T05:38:41Z",
  "dateText": "Sep 3, 2026",
  "duration": "00:00:31",
  "durationSeconds": 31,
  "text": "📝 Description:\n\nThese simple kitchen tricks can help you get crispier, smoother, and more refreshing results! 👀✨\n\n🥔 Make Hash Browns Crispier\nSqueeze out as much moisture as possible from shredded potatoes before cooking.\n\n🧇 Keep Waffles Cr…",
  "descriptionLinks": [],
  "hashtags": [
    "#CookingHacks",
    "#CookingTips",
    "#KitchenTips",
    "… 9 more"
  ],
  "location": null,
  "category": "Education",
  "keywords": [
    "kitchen tips",
    "kitchen hacks",
    "life hacks",
    "… 5 more"
  ],
  "isLive": false,
  "commentsTurnedOff": false,
  "isMembersOnly": false,
  "isAgeRestricted": false,
  "isUnlisted": false,
  "isMonetized": null,
  "isPaidContent": null,
  "collaborators": null,
  "subtitles": null,
  "transcript": null,
  "transcriptHook": null,
  "translatedTitle": null,
  "translatedText": null,
  "channelName": "Fact fix english",
  "channelId": "UC28qcbscdig9oDuQcWR0X3g",
  "channelUrl": "https://www.youtube.com/@Factfixenglish-o1g",
  "channelUsername": "Factfixenglish-o1g",
  "numberOfSubscribers": 3980,
  "isChannelVerified": false,
  "channelAvatarUrl": "https://yt3.googleusercontent.com/EtJNrn7gpYis_GQIyiyN8-u1b4Dvo_pkZfxs54bx3KbVsi0g2ntcM-l5aRbI8mdCOHFyWzAk=s900-c-k-c0x00ffffff-no-rj",
  "channelBannerUrl": null,
  "channelDescription": "📚✨ Welcome to FACT FIX ENGLISH! ✨📚\n\nWant to improve your English in a simple, fun, and effective way? You're in the right place!\n\nAt FACT FIX ENGLISH, we help you learn English through easy lessons, daily practice, useful tips, and real-lif…",
  "channelDescriptionLinks": [],
  "channelLocation": null,
  "channelJoinedDate": "2026-08-03",
  "channelTotalVideos": 147,
  "channelTotalViews": 3901503,
  "input": "cooking hacks",
  "fromYTUrl": "https://www.youtube.com/results?search_query=cooking%20hacks&sp=EgIQCQ%3D%3D",
  "order": 9,
  "error": null
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
