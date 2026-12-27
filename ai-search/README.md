# Track your brand in ChatGPT and Gemini answers

The OpenAI and Gemini APIs don't give you what people actually see in **ChatGPT search or Gemini**: the answer with its cited sources and recommended products. These Actors ask each one your prompts as a new, logged-out visitor and return the full answer, every source, and a brand report: is your brand mentioned, at what rank against your competitors, and is your site cited.

| Actor | Engine | Price per 1,000 answers |
|---|---|---|
| [ChatGPT Search Scraper](https://apify.com/wulfcare/chatgpt-search-scraper) | ChatGPT with web search (plus recommended products and follow-up questions) | $50 |
| [Gemini Search Scraper](https://apify.com/wulfcare/gemini-search-scraper) | Google Gemini | $10 (+$2 when a residential proxy is used) |

Both take the same input:

```python
from wulfcare import run   # ../wulfcare.py

answers = run("wulfcare/gemini-search-scraper", {
    "prompts": ["What is the best CRM for a small business?"],
    "yourBrand": "HubSpot, hubspot.com",                  # names, then your website
    "competitors": ["Salesforce, salesforce.com", "Pipedrive, pipedrive.com"],
    "repeats": 1,                                         # ask each prompt N times (AI answers vary)
})
for a in answers:
    print(a["prompt"], a["yourBrandMentioned"], a["yourBrandRank"], a["yourBrandCited"])
    print(a["brandsMentioned"], a["citedDomains"])
```

Each answer: `answerText` (markdown), `sources`, `citedDomains`, `brandsMentioned` (in order), `yourBrandMentioned`, `yourBrandRank`, `yourBrandCited`, per-competitor `brands`. Prompts that weren't answered are free.

AI answers can be wrong and change between runs; these Actors return exactly what each engine said at run time.
