# AI Audio & Video Transcriber: Speech to Text, SRT & VTT

`wulfcare/ai-audio-video-transcriber`: Transcribe any audio or video URL (MP3, MP4, WAV, podcasts, YouTube, TikTok, Vimeo, SoundCloud, Reels) to clean text, timestamped segments, paragraphs, SRT & VTT subtitles in 99 languages. Built-in Whisper ($0.005/min, no API key) or BYOK Groq/OpenAI ($0.002/min).

**Use it for:**
- transcribe any audio or video URL (MP3, MP4, WAV, podcasts, YouTube, TikTok, Vimeo, SoundCloud) to text, ~30s RAG paragraphs, opening hook, SRT and VTT subtitles in 99 languages with built-in Whisper or BYOK Groq/OpenAI

- Store page: https://apify.com/wulfcare/ai-audio-video-transcriber
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~ai-audio-video-transcriber/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/ai-audio-video-transcriber`

**Price:**
- $0.005 per audio minute (built-in whisper) (audio-minute): One started minute of audio transcribed using built-in Whisper (no external API key required). Failed downloads and errors are never charged.
- $0.002 per audio minute (byok groq/openai) (audio-minute-byok): One started minute of audio transcribed using your own Groq or OpenAI API key.

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~ai-audio-video-transcriber/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://github.com/ggerganov/whisper.cpp/raw/master/samples/jfk.wav"]}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/ai-audio-video-transcriber").call(run_input={"urls": ["https://github.com/ggerganov/whisper.cpp/raw/master/samples/jfk.wav"]})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `urls` | array |  |  |  | Audio / video URLs: Direct audio/video URLs (MP3, MP4, WAV, M4A, OGG, WebM, podcast enclosure URLs) or platform links (YouTube, YouTube Shorts, TikTok, Vimeo, SoundCloud, Rumble, etc.). |
| `language` | string |  |  |  | Language (optional): Two-letter ISO language code (e.g. en, es, fr, de, ja, zh). Leave empty for automatic language detection across 99 languages. |
| `task` | string |  | "transcribe" | `transcribe` (Transcribe (keep original language)), `translate` (Translate to English) | Task: Transcribe speech in its spoken language, or translate non-English speech directly to English. |
| `modelSize` | string |  | "base" | `tiny` (tiny (fastest)), `base` (base (balanced — preloaded)), `small` (small (higher accuracy)) | Whisper model (built-in engine): Built-in local Whisper model (no external API key required). `base` is preloaded in the container for instant startup. |
| `byokProvider` | string |  | "none" | `none` (Built-in Whisper ($0.005/min, no API key)), `groq` (Groq Whisper Large v3 Turbo ($0.002/min, BYOK)), `openai` (OpenAI Whisper-1 ($0.002/min, BYOK)) | BYOK API provider (optional turbo mode): Optional: bring your own Groq or OpenAI API key for ultra-fast cloud transcription at $0.002/min instead of $0.005/min. |
| `byokApiKey` | string |  |  |  | BYOK API key (optional): Your Groq or OpenAI API key (only used if BYOK provider is selected; never logged or stored). |
| `includeSrtVtt` | boolean |  | true |  | Include SRT & VTT subtitles: Include ready-to-use `srt` and `vtt` subtitle strings in each output row. |
| `includeSegments` | boolean |  | true |  | Include timestamped segments & paragraphs: Include `segments` ([{start, end, text}]) and grouped ~30s `paragraphs` for LLM/RAG pipelines. |
| `maxDurationMinutes` | integer |  | 120 | 1–600 | Max minutes per file (safety cap): Skip files longer than this duration to protect your run budget. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "url": "https://github.com/ggerganov/whisper.cpp/raw/master/samples/jfk.wav",
  "title": "jfk.wav",
  "durationSeconds": 11,
  "durationMinutes": 0.18,
  "billableMinutes": 1,
  "language": "en",
  "languageProbability": 0.934,
  "engine": "whisper-base",
  "wordCount": 22,
  "openingHook": "And so my fellow Americans, ask not what your country can do for you, ask what you can do for your country.",
  "text": "And so my fellow Americans, ask not what your country can do for you, ask what you can do for your country.",
  "paragraphs": [
    {
      "start": 0,
      "end": 11,
      "text": "And so my fellow Americans, ask not what your country can do for you, ask what you can do for your country."
    }
  ],
  "segments": [
    {
      "start": 0,
      "end": 11,
      "text": "And so my fellow Americans, ask not what your country can do for you, ask what you can do for your country."
    }
  ],
  "srt": "1\n00:00:00,000 --> 00:00:11,000\nAnd so my fellow Americans, ask not what your country can do for you, ask what you can do for your country.\n",
  "vtt": "WEBVTT\n\n00:00:00.000 --> 00:00:11.000\nAnd so my fellow Americans, ask not what your country can do for you, ask what you can do for your country.\n",
  "transcribedAt": "2026-12-11T23:56:38Z",
  "error": null
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
