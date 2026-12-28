# Twitch Scraper: Streamer Emails & Live Streams from $0.25/1k

`wulfcare/twitch-scraper`: Scrape Twitch with no login or API key: streamer profiles with business emails & social links, hundreds of live streams per game, top games, clips, VODs and full VOD chat replay with a Top 10 Hype Moments list. $0.40/1k on the free plan, from $0.25/1k on Gold. Emails included, no start fee.

**Use it for:**
- Twitch live streams, channel profiles (followers, partner/affiliate, business emails, social links), top games, clips and VODs without login or API key
- full timestamped Twitch VOD chat replay with automatic hype-moment peak detection

- Store page: https://apify.com/wulfcare/twitch-scraper
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~twitch-scraper/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/twitch-scraper`

**Price:**
- $0.0004 per stream, channel, game, clip or vod (result): One Twitch live stream, channel profile (with emails & socials), game, clip, or VOD. Not-found targets and errors are never charged.
- $0.00005 per vod chat replay message (chat-message): One timestamped viewer chat message in VOD chat replay mode ($0.05 per 1,000 messages; Hype-Moment Peaks summary included free).

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~twitch-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"mode": "streams", "games": ["just-chatting"], "maxItems": 20}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/twitch-scraper").call(run_input={"mode": "streams", "games": ["just-chatting"], "maxItems": 20})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `mode` | string |  | "streams" | `streams` (Live streams (top global or by game)), `channels` (Channel profiles (followers, emails & social links)), `vod_chat` (VOD chat replay + hype-moment peaks), `clips` (Top clips (by channel or game)), `vods` (Past broadcasts / VODs (by channel)), `games` (Top games & categories) | What to scrape: Choose what to collect. VOD chat replay extracts full timestamped viewer chat messages and automatically finds the highest chat-per-minute hype moments in SUMMARY. |
| `channels` | array |  |  |  | Channels (usernames or URLs): Twitch channel usernames or URLs (e.g. shroud, https://www.twitch.tv/xqc). Used by Channels, Clips, and VODs modes. |
| `games` | array |  |  |  | Games / categories (names, slugs or URLs): Game or category names, slugs or directory URLs (e.g. Just Chatting, valorant, https://www.twitch.tv/directory/category/grand-theft-auto-v). Optional in Streams mode (leave empty for the top streams on all of Twitch); also used in Clips mode. |
| `vodUrls` | array |  |  |  | VOD URLs or IDs (for VOD chat replay): Twitch VOD URLs (https://www.twitch.tv/videos/2958427477) or numeric VOD IDs (2958427477). Used by VOD chat replay mode. |
| `maxItems` | integer |  | 50 | 0– | Max items to return: Maximum streams, games, clips, VODs, or chat messages to save. Live streams can go past 1,000 for a big game; games stop at 100. For clips and VODs this is the limit for the whole run, shared evenly between your channels and games (up to 100 from each). For VOD chat replay, set it higher (e.g. 5000 or 50000; 0 = unlimited for VOD chat). |
| `languages` | array |  |  |  | Language filter (streams): Optional two-letter Twitch language codes for Live streams mode (e.g. EN, ES, DE, FR, JA, KO, PT). Only streams in these languages are returned. |
| `minViewers` | integer |  |  | 0– | Minimum live viewers (streams): Optional: keep only live streams with at least this many concurrent viewers. |
| `clipsPeriod` | string |  | "LAST_WEEK" | `LAST_DAY` (Last 24 hours), `LAST_WEEK` (Last 7 days), `LAST_MONTH` (Last 30 days), `ALL_TIME` (All time) | Clips time period: Time window for Top clips mode. |
| `vodChatStartSeconds` | integer |  | 0 | 0– | VOD chat start offset (seconds): Start reading chat from this timestamp offset in seconds (0 = start of VOD). |
| `vodChatEndSeconds` | integer |  |  | 1– | VOD chat end offset (seconds, optional): Optional: stop reading chat once this timestamp offset in seconds is reached. |
| `vodChatKeyword` | string |  |  |  | VOD chat keyword filter (optional): Optional case-insensitive keyword filter for VOD chat messages (e.g. 'clip', 'insane', 'GG'). |
| `includeChannelPanels` | boolean |  | true |  | Extract business emails & social links from About panels: In Channels mode, inspects the channel's bio and About panels to extract business emails and social URLs (YouTube, X/Twitter, Instagram, TikTok, Discord, websites). |
| `maxConcurrency` | integer |  | 5 | 1–15 | Parallel requests: How many channels/games/VODs to fetch in parallel. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "type": "stream",
  "streamId": "316919149811",
  "login": "fps_shaka",
  "displayName": "fps_shaka",
  "channelId": "49207184",
  "title": "ぽりす",
  "game": "Grand Theft Auto V",
  "gameSlug": "grand-theft-auto-v",
  "viewersCount": 39733,
  "followersCount": 1710031,
  "isPartner": true,
  "isAffiliate": false,
  "language": "EN",
  "tags": [
    "日本語"
  ],
  "startedAt": "2026-12-14T07:55:10Z",
  "url": "https://www.twitch.tv/fps_shaka",
  "error": null
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
