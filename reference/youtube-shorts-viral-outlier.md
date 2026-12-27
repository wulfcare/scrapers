# Viral YouTube Shorts Scraper: Outlier Finder & Transcripts

`wulfcare/youtube-shorts-viral-outlier`: Find viral breakout YouTube Shorts by niche keyword or channel: computes outlier score vs. channel baseline, views-to-subscribers ratio, views/day velocity, like/comment rates, and extracts each winning Short's 5-second opening hook, full transcript & SRT captions. Non-viral Shorts scanned free.

**Use it for:**
- find breakout viral YouTube Shorts outliers by views vs channel average/median and subscribers, with 5-second opening hooks and full transcripts

- Store page: https://apify.com/wulfcare/youtube-shorts-viral-outlier
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~youtube-shorts-viral-outlier/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/youtube-shorts-viral-outlier`

**Price:**
- $0.008 per qualified viral outlier short (viral-outlier): One breakout YouTube Short that passed all outlier gates, with outlier score, velocity, 5-second opening hook, full transcript and SRT. Non-viral Shorts are scanned free.

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~youtube-shorts-viral-outlier/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchQueries": ["cooking hacks"], "minViews": 25000, "minOutlierMultiplier": 2.0, "maxOutliersPerSource": 10}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/youtube-shorts-viral-outlier").call(run_input={"searchQueries": ["cooking hacks"], "minViews": 25000, "minOutlierMultiplier": 2.0, "maxOutliersPerSource": 10})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `searchQueries` | array |  |  |  | Niche keywords: Keywords or topics to scan on YouTube Shorts for breakout viral outliers (e.g. cooking hacks, ai tools, fitness tips). |
| `channels` | array |  | [] |  | Channels (optional): Competitor channels (@handle, /channel/UC..., or channel Shorts URL) to scan for outlier Shorts that outperformed the channel's own median views. |
| `minViews` | integer |  | 25000 | 0– | Minimum views: Only return Shorts with at least this many views. |
| `minOutlierMultiplier` | number |  | 2 | 0– | Minimum outlier multiplier (x): Minimum outlier score: the Short's views divided by the channel's normal views. Example: 2.0 means the Short got at least 2x the channel's normal views. |
| `maxChannelSubscribers` | integer |  | 0 | 0– | Max channel subscribers (0 = no limit): Optional ceiling to find smaller/mid-size creators going viral (e.g. 500000 to exclude mega-channels). Set 0 for no cap. |
| `maxOutliersPerSource` | integer |  | 15 | 1–200 | Max viral outliers per keyword / channel: Maximum qualified viral Shorts to return (sorted by highest outlier score) per keyword or channel. |
| `scanDepthPerSource` | integer |  | 60 | 10–300 | Shorts scanned per source: How many candidate Shorts to inspect per keyword or channel to find the strongest outliers. Non-qualifying Shorts are never billed. |
| `dateFilter` | string |  |  | `today` (Today), `week` (This week), `month` (This month), `year` (This year) | Upload date filter (searches): Optional YouTube upload date filter for niche keyword searches. |
| `oldestPostDate` | string |  |  |  | Only Shorts published on or after: Optional cutoff date (2026-01-31) or relative age ("7 days", "30 days", "3 months"). |
| `includeTranscript` | boolean |  | true |  | Extract 5-second opening hook & full transcript: Automatically extract each qualified viral Short's first-5-second spoken hook (`openingHook`), full spoken `transcript`, and SRT `subtitles`. Included in the outlier price. |
| `transcriptLanguage` | string |  |  |  | Preferred transcript language (optional): Language code (e.g. en, es, fr). Leave empty to keep each Short's original spoken language. |
| `maxConcurrency` | integer |  | 8 | 1–20 | Concurrency: Parallel video fetches. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "sourceType": "channel",
  "sourceInput": "@MrBeast",
  "outlierScore": 3.66,
  "outlierBaselineViews": 105000000,
  "outlierBaselineType": "channel_median",
  "viewsToSubsRatio": 0.72,
  "viewsPerDay": 2489319.8,
  "ageDays": 154.3,
  "likeRatePct": 1.5,
  "commentRatePct": 0.007,
  "openingHook": "DON'T POP THE BALLOON. >> THIS IS A LOT OF WATER.",
  "transcript": "DON'T POP THE BALLOON. >> THIS IS A LOT OF WATER. >> OH MY GOD. >> I SWEAR I FEEL LIKE IT'S GOING TO POP. >> THE BALLOON AND it might EXPLODE ON YOU. >> [laughter and screaming] >> OH MY GOD. >> YOU GOT THIS, JIMMY. >> WHOSE IDEA WAS THIS? …",
  "subtitles": [
    {
      "language": "en",
      "type": "auto_generated",
      "plaintext": "DON'T POP THE BALLOON. >> THIS IS A LOT OF WATER. >> OH MY GOD. >> I SWEAR I FEEL LIKE IT'S GOING TO POP. >> THE BALLOON AND it might EXPLODE ON YOU. >> [laughter and screaming] >> OH MY GOD. >> YOU GOT THIS, JIMMY. >> WHOSE IDEA WAS THIS? …",
      "srt": "1\n00:00:00,000 --> 00:00:02,800\nDON'T POP THE BALLOON.\n\n2\n00:00:02,800 --> 00:00:05,760\n>> THIS IS A LOT OF WATER.\n\n3\n00:00:05,760 --> 00:00:08,360\n>> OH MY GOD.\n\n4\n00:00:08,360 --> 00:00:10,120\n>> I SWEAR I FEEL LIKE IT'S GOING TO POP.\n\n5\n…"
    }
  ],
  "title": "Don't Pop the Balloon",
  "id": "egvLKQe6I4I",
  "url": "https://www.youtube.com/shorts/egvLKQe6I4I",
  "thumbnailUrl": "https://i.ytimg.com/vi/egvLKQe6I4I/hqdefault.jpg",
  "viewCount": 384147113,
  "likes": 5752974,
  "commentsCount": 28000,
  "date": "2026-07-10T16:00:09Z",
  "duration": "00:00:51",
  "durationSeconds": 51,
  "text": null,
  "hashtags": [],
  "category": "Entertainment",
  "keywords": [],
  "channelName": "MrBeast",
  "channelId": "UCX6OQ3DkcsbYNE6H8uQQuVA",
  "channelUrl": "https://www.youtube.com/@MrBeast",
  "channelUsername": "MrBeast",
  "numberOfSubscribers": 530000000,
  "channelTotalVideos": null,
  "channelTotalViews": null,
  "channelAvgViews": null,
  "channelLocation": null,
  "isChannelVerified": true,
  "error": null
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
