# YouTube Shorts Outlier Finder: Hooks & Transcripts, $1/1k

`wulfcare/youtube-shorts-viral-outlier`: Find YouTube Shorts that beat their own channel's normal views, by keyword or channel. Each winner has its outlier score, views per day, 5-second hook, full transcript & SRT. Searches every topic 5 ways; filter by spoken language & date. $1 per 1,000 winners; Shorts that don't qualify are free.

**Use it for:**
- find YouTube Shorts that beat their own channel's normal views, by keyword or channel, with 5-second opening hooks and full transcripts for outlier scores of 2 or more

- Store page: https://apify.com/wulfcare/youtube-shorts-viral-outlier
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~youtube-shorts-viral-outlier/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/youtube-shorts-viral-outlier`

**Price:**
- $0.001 per qualified viral outlier short (viral-outlier): One YouTube Short that beat its own channel's normal views, with outlier score, views per day and, for scores of 2 or more, the 5-second hook, full transcript and SRT. Shorts that don't qualify are free.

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
| `channels` | array |  | [] |  | Channels (optional): Competitor channels (@handle, /channel/UC..., or channel Shorts URL) to scan for Shorts that beat the channel's own median views. |
| `spokenLanguage` | string |  |  |  | Spoken language (optional): Only Shorts spoken in this language: en, es, pt, hi, fr... Others, and Shorts without speech, are left out and not charged. Leave empty for every language. |
| `minViews` | integer |  | 25000 | 0– | Minimum views: Only return Shorts with at least this many views. |
| `minOutlierMultiplier` | number |  | 2 | 0– | Minimum outlier multiplier (x): Minimum outlier score: the Short's views divided by the median views of the channel's recent Shorts. Example: 2.0 means the Short got at least 2x the channel's normal views. |
| `maxChannelSubscribers` | integer |  | 0 | 0– | Max channel subscribers (0 = no limit): Optional ceiling to find smaller/mid-size creators going viral (e.g. 500000 to exclude mega-channels). Set 0 for no cap. |
| `maxOutliersPerSource` | integer |  | 15 | 1–200 | Max viral outliers per keyword / channel: Maximum viral Shorts to return per keyword or channel, highest outlier score first. This caps what a run can cost: 15 = at most $0.015 per keyword or channel. |
| `scanDepthPerSource` | integer |  |  | 10–600 | Shorts scanned per source: How many Shorts to look through per keyword or channel. Leave empty for up to 500 per keyword (the topic is searched in 5 ways, because YouTube lists only 100-130 per search) and the latest 100 per channel. Shorts that don't qualify are never billed. |
| `dateFilter` | string |  | "month" | `today` (Today), `week` (Last 7 days), `month` (Last month), `year` (Last year), `any` (Any time) | Published in (searches): Only Shorts published in this period, for keyword searches. Channels are scanned newest first. |
| `oldestPostDate` | string |  |  |  | Only Shorts published on or after: Optional cutoff date (2026-01-31) or relative age ("7 days", "30 days", "3 months"), for keywords and channels. Used instead of the period above. |
| `includeTranscript` | boolean |  | true |  | Extract 5-second opening hook & full transcript: Extract each viral Short's first-5-second spoken hook (`openingHook`), full spoken `transcript`, and SRT `subtitles`. Included in the price, for Shorts with an outlier score of 2 or more. Shorts without speech or captions have none. |
| `onlyWithTranscript` | boolean |  | false |  | Only Shorts with a transcript: Leave out Shorts without speech or captions (about a third are music only) and Shorts with an outlier score under 2. You don't pay for them, and the next best Shorts take their place. |
| `transcriptLanguage` | string |  |  |  | Preferred transcript language (optional): Language code (e.g. en, es, fr). Leave empty for the language spoken in the Short. If YouTube has no captions in your language and won't translate them, you get the original language; `subtitles` says which. |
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
