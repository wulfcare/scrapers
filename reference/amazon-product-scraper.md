# Amazon Product Scraper: 10,000+ per Search, from $0.20/1k

`wulfcare/amazon-product-scraper`: Amazon.com stops at about 300 products per search. This keeps going: 10,000 from one search in our test. Prices, ratings, units bought, plus optional full details, PDF manuals and the "Customers usually keep" badge. By search, category or ASIN. No login. If we don't get the product, you don't pay.

**Use it for:**
- Amazon.com products from a search term, category or ASIN list, past the ~300 products Amazon shows per search
- Amazon price, rating, review count and units bought; optional full details (brand, seller, stock, specs, images, variants, best sellers rank)

- Store page: https://apify.com/wulfcare/amazon-product-scraper
- OpenAPI spec: https://api.apify.com/v2/acts/wulfcare~amazon-product-scraper/builds/default/openapi.json
- MCP: `https://mcp.apify.com?tools=wulfcare/amazon-product-scraper`

**Price:**
- $0.0002 per product from search results (product): One Amazon product with the data shown in the search results: title, price, rating, units bought, badges, delivery and image. Errors and products that can't be loaded are never charged. No start fee.
- $0.0009 per product with full details (product-with-details): One Amazon product with everything from its product page: brand, seller, stock, specs, images, variants, ranks, star breakdown, manuals and more. Charged instead of the search result price, not on top of it.

## Call it

```bash
curl -X POST "https://api.apify.com/v2/acts/wulfcare~amazon-product-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchTerms": ["yoga mat"], "maxProductsPerSearch": 100}'
```

```python
from apify_client import ApifyClient
client = ApifyClient(APIFY_TOKEN)
run = client.actor("wulfcare/amazon-product-scraper").call(run_input={"searchTerms": ["yoga mat"], "maxProductsPerSearch": 100})
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id  # apify-client 1-2 vs 3+
items = list(client.dataset(dataset_id).iterate_items())
```

## Input

| Field | Type | Required | Default | Allowed values | Description |
|---|---|---|---|---|---|
| `searchTerms` | array |  |  |  | Search terms: What you would type into Amazon's search box, one per line. Amazon.com only. |
| `maxProductsPerSearch` | integer |  | 100 | 0– | Max products per search: 0 = every product found. Amazon shows only about 300 products per search. Ask for more and the search is read again by price range, with duplicates removed. Broad searches can hold tens of thousands of products, so set a number or a maximum cost per run. |
| `includeDetails` | boolean |  | false |  | Get full product details: Opens every product page and adds brand, seller, stock, bullet points, specs, all images, variants, best sellers rank, star breakdown, Amazon's review summary, manuals and safety documents (PDF links), and the "Customers usually keep this item" badge. Costs more per product. |
| `urls` | array |  |  |  | Amazon addresses: amazon.com search, category or product addresses, one per line. Filters you picked on Amazon (brand, stars, Prime, department) are kept. |
| `asins` | array |  |  |  | ASINs: Product codes such as B00939I7EK. These always return full details. |
| `minPrice` | number |  |  | 0– | Lowest price: Only products at or above this price. |
| `maxPrice` | number |  |  | 0– | Highest price: Only products at or below this price. |
| `onlyMatchingTitles` | boolean |  | false |  | Only titles with all search words: Amazon adds loosely related products, most of all deep in the results. Turn this on to keep only products whose title has every word of your search. The others are not charged. |
| `includeSponsored` | boolean |  | false |  | Include sponsored products: Also return ads shown among the results, marked with isSponsored. |
| `sortBy` | string |  | "relevance" | `relevance` (Relevance (Amazon's default)), `best-selling` (Best selling), `rating` (Customer rating), `newest` (Newest), `price-low` (Price: low to high), `price-high` (Price: high to low) | Sort by: Amazon's own order for the first 300 or so products. Products past that come by price range. |
| `maxConcurrency` | integer |  | 8 | 1–20 | Pages at the same time: Higher is faster, but Amazon blocks more. |

## Output: one dataset item (real run, long values trimmed)

```json
{
  "input": "B0BZYCJK89",
  "position": null,
  "asin": "B0BZYCJK89",
  "title": "Owala FreeSip Stainless Steel Water Bottle 24 oz Denim",
  "price": 29.99,
  "listPrice": null,
  "discountPercent": null,
  "unitPrice": null,
  "rating": 4.6,
  "ratingsCount": 154069,
  "boughtPastMonth": 50000,
  "badge": null,
  "deal": null,
  "coupon": null,
  "isSponsored": null,
  "stockLeft": null,
  "delivery": null,
  "image": "https://m.media-amazon.com/images/I/61Gvw0-b0eL.jpg",
  "url": "https://www.amazon.com/dp/B0BZYCJK89",
  "scrapedAt": "2026-12-27T22:25:10Z",
  "error": null,
  "brand": "Owala",
  "availability": "In Stock",
  "inStock": true,
  "seller": "Amazon.com",
  "sellerId": null,
  "shipsFrom": "Amazon.com",
  "usedPrice": 28.49,
  "category": "Home & Kitchen > Kitchen & Dining > Storage & Organization > Thermoses > Insulated Beverage Containers > Thermoses",
  "bestSellersRank": [
    {
      "rank": 3,
      "category": "Kitchen & Dining"
    },
    {
      "rank": 1,
      "category": "Travel & To-Go Drinkware"
    },
    {
      "rank": 1,
      "category": "Insulated Bottles"
    }
  ],
  "customersUsuallyKeep": "item",
  "frequentlyReturned": false,
  "documents": [
    {
      "name": "User Guide",
      "url": "https://m.media-amazon.com/images/I/61fcE7JkepL.pdf"
    }
  ],
  "aiReviewSummary": "Customers find this Owala water bottle great, with one noting the perfect size, and appreciate its cute, well designed look and nice colors. It keeps water cold all day, doesn't leak, and the built-in hidden straw is awesome. Some customers…",
  "ratingBreakdown": {
    "1": 4,
    "2": 1,
    "3": 3,
    "4": 7,
    "5": 85
  },
  "features": [
    "TWO WAYS TO SIP: The Owala FreeSip 24 oz waterbottle spout lets you sip upright through the built-in straw or tilt to swig, with a push-button lid for easy opening that keeps the spout clean.",
    "100% LEAKPROOF WHEN LOCKED: The convenient carry loop doubles as a lock to help prevent accidental opening, making it easy to take on the go.",
    "COLD FOR UP TO 24 HOURS: Triple-wall insulated stainless steel keeps drinks cold throughout the day. Not intended for hot liquids.",
    "… 2 more"
  ],
  "description": "The Owala FreeSip Insulated Stainless-Steel Water Bottle with Locking Push-Button Lid easily tackles every thirst. With a built-in, easy-clean straw and a wide-mouth opening, the FreeSip reusable bottle is designed for drinking two differen…",
  "specs": {
    "Brand": "Owala",
    "Material": "Stainless Steel",
    "Bottle Type": "Sports Bottle",
    "Color": "Denim",
    "Capacity": "710 ml"
  },
  "dateFirstAvailable": null,
  "images": [
    "https://m.media-amazon.com/images/I/61Gvw0-b0eL.jpg",
    "https://m.media-amazon.com/images/I/81gPgBnMQML.jpg",
    "https://m.media-amazon.com/images/I/61Eher5nn0L.jpg",
    "… 5 more"
  ],
  "variants": [
    {
      "asin": "B0FFTNNXQD",
      "options": "Daybreak / 32 Ounces"
    },
    {
      "asin": "B0FFTLNC5S",
      "options": "Daybreak / 24 Ounces"
    },
    {
      "asin": "B0F3L5R5LB",
      "options": "Citrus Crush / 40 Ounces"
    },
    "… 107 more"
  ]
}
```

Results are what the source showed at run time and can contain errors; check anything important before relying on it.
