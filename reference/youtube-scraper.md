# YouTube Search Scraper: No 500 Cap, $0.25/1k Videos

`wulfcare/youtube-scraper`: YouTube search scraper that goes past YouTube's 500-result cap: thousands of videos per keyword with Deep search. Also channels, Shorts, playlists and hashtags. Views, likes, comments count, publish time, duration, tags and channel subscribers. $0.25 per 1,000 videos, no start fee, no login.

**Use it for:**
- YouTube video metadata (views, likes, comment count, publish date, duration, tags) from searches, channels, playlists, hashtags
- YouTube channel stats (subscribers, total views, country)
- YouTube search without YouTube Data API quota

- Store page: https://apify.com/wulfcare/youtube-scraper
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~youtube-scraper/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/youtube-scraper`

**Price:**
- $0.00025 per video (video): One YouTube video, Short or stream row with all its details. Errors and not-found inputs are never charged. No start fee.

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~youtube-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchQueries": ["python tutorial"], "maxResults": 20}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/youtube-scraper").call(run_input={"searchQueries": ["python tutorial"], "maxResults": 20})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `searchQueries` | array |  |  |  | Search terms: What you would type in YouTube's search box. Each term is searched separately and gets up to "Maximum videos" results (and Shorts / live streams if you ask for them below). |
| `maxResults` | integer |  | 10 | 0–999999 | Maximum videos per search term, channel, playlist or hashtag: Regular videos to get from each search term, channel (its Videos tab), playlist and hashtag. 0 = none. Video URLs in Direct URLs are always scraped. |
| `maxResultsShorts` | integer |  | 0 | 0–999999 | Maximum Shorts per search term or channel: Shorts to get from each search term (YouTube's "Shorts" search filter) and each channel (its Shorts tab). 0 = none. |
| `maxResultStreams` | integer |  | 0 | 0–999999 | Maximum live streams per search term or channel: Live streams to get from each channel (its Live tab: past, current and upcoming streams) and each search term (YouTube's "Live" filter: streams live right now). 0 = none. |
| `deepSearch` | boolean |  | false |  | Deep search: more than 500 videos per search term: YouTube ends every search after about 500 videos. Turn this on and raise "Maximum videos" to go further: the search is repeated for one date range after another, without duplicates. Works for regular videos from Search terms. Costs nothing extra per video. |
| `startUrls` | array |  | [] |  | Direct URLs: YouTube URLs: videos, Shorts, channels (@handle, /channel/UC..., /c/..., /user/...; a channel tab URL like /@name/shorts gets only that tab), playlists, search result pages (with their filters) and hashtag pages. Bare video ids, @handles and channel ids work too. |
| `sortingOrder` | string |  |  | `relevance` (Relevance), `rating` (Rating), `date` (Upload date), `views` (View count) | Sorting order: How YouTube orders the search results. YouTube doesn't follow "Upload date" strictly. |
| `dateFilter` | string |  |  | `hour` (Last hour), `today` (Today), `week` (This week), `month` (This month), `year` (This year) | Upload date: Only videos uploaded within this time. |
| `videoType` | string |  |  | `video` (Video), `movie` (Movie) | Type: Videos (default) or movies. |
| `lengthFilter` | string |  |  | `under4` (Under 4 minutes), `between420` (4-20 minutes), `plus20` (Over 20 minutes) | Duration: Only videos of this length. |
| `isHD` | boolean |  |  |  | HD: Only videos with the "HD" feature. |
| `hasSubtitles` | boolean |  |  |  | Subtitles/CC: Only videos with the "Subtitles/CC" feature. |
| `hasCC` | boolean |  |  |  | Creative Commons: Only videos with the "Creative Commons" feature. |
| `is3D` | boolean |  |  |  | 3D: Only videos with the "3D" feature. |
| `isLive` | boolean |  |  |  | Live: Only streams that are live now. |
| `isBought` | boolean |  |  |  | Purchased: Only videos with the "Purchased" feature. |
| `is4K` | boolean |  |  |  | 4K: Only videos with the "4K" feature. |
| `is360` | boolean |  |  |  | 360°: Only videos with the "360°" feature. |
| `hasLocation` | boolean |  |  |  | Location: Only videos with the "Location" feature. |
| `isHDR` | boolean |  |  |  | HDR: Only videos with the "HDR" feature. |
| `isVR180` | boolean |  |  |  | VR180: Only videos with the "VR180" feature. |
| `oldestPostDate` | string |  |  |  | Only videos published on or after: A date (2026-01-31) or an age ("7 days", "2 weeks", "3 months", "1 year"). Works for every source. On a channel listed newest first the run stops at the first older video; elsewhere older videos are skipped. |
| `sortVideosBy` | string |  | "NEWEST" | `NEWEST` (Newest), `POPULAR` (Popular), `OLDEST` (Oldest) | Channel order: The order of a channel's videos, Shorts and streams (the channel page's Latest / Popular / Oldest buttons). |
| `includeVideoDetails` | boolean |  | true |  | Open every video (likes, comments, exact date, description, tags...): On: each video's likes, comment count, exact publish time, full description with its links, hashtags, category, tags and more. Off: only what the list shows (title, views, duration, "3 days ago"), several times faster. Video URLs are always opened. |
| `includeChannelInfo` | boolean |  | true |  | Add channel info to each video: The channel's subscribers, total views, video count, country, joined date, description, links, avatar and banner, on every row (one small request per channel). |
| `maxConcurrency` | integer |  | 10 | 1–30 | Videos at a time: How many videos are fetched in parallel. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "title": "DOJ scores MAJOR win in Ilhan Omar case",
  "id": "pzEf5BC-QHg",
  "url": "https://www.youtube.com/shorts/pzEf5BC-QHg",
  "type": "shorts",
  "thumbnailUrl": "https://i.ytimg.com/vi/pzEf5BC-QHg/hqdefault.jpg",
  "viewCount": 98943,
  "likes": 3878,
  "commentsCount": 377,
  "date": "2026-12-15T19:00:02Z",
  "dateText": "Dec 15, 2026",
  "duration": "00:00:21",
  "durationSeconds": 21,
  "text": "Judge James Boasberg rejects a push by 15 news organizations to release the main Ilhan Omar search warrant affidavit. #foxnews #news #us #fox\n\nDon’t just watch Fox News—be part of it. Become a Fox News Patriot today. https://youtube.com/fox…",
  "descriptionLinks": [
    {
      "url": "https://youtube.com/foxnews/join",
      "text": "https://youtube.com/foxnews/join"
    },
    {
      "url": "https://bit.ly/2vBUvAS",
      "text": "https://bit.ly/2vBUvAS"
    },
    {
      "url": "http://video.foxnews.com/",
      "text": "http://video.foxnews.com/"
    },
    "… 12 more"
  ],
  "hashtags": [
    "#foxnews",
    "#news",
    "#us",
    "… 1 more"
  ],
  "location": null,
  "category": "News & Politics",
  "keywords": [
    "Fox News Channel",
    "FNC",
    "Fox News",
    "… 2 more"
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
  "translatedTitle": null,
  "translatedText": null,
  "channelName": "Fox News",
  "channelId": "UCXIJgqnII2ZOINSWNOGFThA",
  "channelUrl": "https://www.youtube.com/@FoxNews",
  "channelUsername": "FoxNews",
  "numberOfSubscribers": 15600000,
  "isChannelVerified": true,
  "channelAvatarUrl": "https://yt3.googleusercontent.com/G3gLy3HBgiZ21mEt1uzR0VPA6VXpsgJReuD7Z91nHwcgyFVu_QpHNpxuULN1D0YEQBwD0F1HwQ=s900-c-k-c0x00ffffff-no-rj",
  "channelBannerUrl": "https://yt3.googleusercontent.com/Sb1FJ3XDIfEdIabAXPccqHXwn3EbAEhoMvx09M10XBKeoSqehMM-_X2V0KxBPDUZEWfBZJJAng=w2560-fcrop64=1,00005a57ffffa5a8-k-c0xffffffff-no-nd-rj",
  "channelDescription": "FOX News Channel (FNC) is a 24-hour all-encompassing news service dedicated to delivering breaking news as well as political and business news. A top cable network in both total viewers and Adults 25-54, FNC has been the most-watched news c…",
  "channelDescriptionLinks": [
    {
      "text": "Facebook",
      "url": "https://www.facebook.com/FoxNews/"
    },
    {
      "text": "Instagram",
      "url": "https://www.instagram.com/foxnews/"
    },
    {
      "text": "Fox News",
      "url": "http://www.foxnews.com"
    },
    "… 11 more"
  ],
  "channelLocation": "United States",
  "channelJoinedDate": "2006-09-18",
  "channelTotalVideos": 149204,
  "channelTotalViews": 27813977456,
  "input": "news",
  "fromYTUrl": "https://www.youtube.com/results?search_query=news&sp=EgIQCQ%3D%3D",
  "order": 1,
  "error": null
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
