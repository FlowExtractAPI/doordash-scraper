**[DoorDash Scraper](https://apify.com/dz_omar/doordash-scraper?fpr=smcx63)** extracts **DoorDash stores, full menus, featured items and customer reviews** — from a search URL or a direct store URL, **scoped to the delivery address you choose**. Get ratings with star distribution, delivery and pickup fees and ETAs, DashPass, location, menu items with prices and badges, and optional reviews.

Perfect for **restaurant and food-delivery analysts**, **market researchers** and **ghost-kitchen and CPG teams**.

https://www.youtube.com/watch?v=q5PGi7bmdXw

## What does DoorDash Scraper do?

- **Search or store mode** — scrape many stores from a search URL, or the full detail of one store.
- **Location-aware** — results, fees and ETAs follow the street address you give.
- **Store data** — identity, cuisine tags, rating and star distribution, price range, fees, surge flag, DashPass, delivery/pickup ETAs, open status and reasons, capabilities, address, GPS, distance, photos.
- **Menus** — the "Featured Items" carousel with positions, recommendation signals and badges (e.g. `#1 Most liked`), every menu category incl. "Most Ordered", and menu hours.
- **Reviews (optional)** — text, stars, verification, reviewer tier, and item mentions linked to menu item IDs.

### What data can you extract from DoorDash?

| Record | Key fields |
|---|---|
| `store` | `store_id`, `name`, `tags`, `rating`, `num_ratings`, `stars_distribution`, `price_range_display`, `is_dashpass`, `delivery_fee_display`, `pickup_fee_display`, `is_open`, `asap_minutes`, `asap_pickup_minutes`, `offers`, `address`, `lat`, `lng`, `distance_from_consumer`, `menu_hours`, `featured_items`, `menu_categories` |
| `review` | `store_id`, `review_id`, `rating`, `review_text`, `marked_up_review_text`, `tagged_item_ids`, `is_verified`, `reviewed_at`, `reviewer_data` |

### Why use DoorDash Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **proxy rotation** without managing infrastructure.

## How to scrape DoorDash

1. Open [DoorDash Scraper](https://apify.com/dz_omar/doordash-scraper?fpr=smcx63) in Apify Console.
2. Paste a DoorDash search URL (e.g. `/search/store/pizza`) or store URLs into **Start URLs**.
3. Enter a **full street address** in **Address** — it decides which stores and fees you get.
4. Set **Max results** per search URL (start small: `10`), and turn on **Fetch reviews** if needed.
5. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape DoorDash?

You pay per record delivered — compute is included:

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Store result | $0.006 | $0.004 | $0.003 | $0.002 |
| Customer review (when Fetch reviews is on) | $0.001 | $0.0008 | $0.0006 | $0.0005 |

| What you want | FREE | GOLD |
|---|---|---|
| 100 stores, no reviews | $0.60 | $0.20 |
| 1,000 stores, no reviews | $6.00 | $2.00 |
| 100 stores + 10 reviews each | $1.60 | $0.70 |

- Unavailable, blocked or missing stores and duplicates across overlapping searches are never charged.
- `includeMenu` doesn't change the price — turn it off when you don't need menus (records shrink from ~100 KB to ~22 KB).
- Set **Max total charge**: the Actor reads it before fetching and scrapes only what the budget covers.

## Input and output examples

### Input

```json
{
  "address": "350 5th Ave, New York, NY",
  "startUrls": [
    { "url": "https://www.doordash.com/search/store/sushi?event_type=search" },
    { "url": "https://www.doordash.com/store/shake-shack-12345" }
  ],
  "maxResults": 5,
  "fetchReviews": true,
  "maxReviews": 20
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `startUrls` | array | — (required) | DoorDash search or store URLs |
| `address` | string | `233 S Wacker Dr, Chicago, IL 60606` | Full street address the results are scoped to |
| `maxResults` | integer | 10 | Stores per search URL (`0` = no limit); ignored for store URLs |
| `includeMenu` | boolean | true | Keep every menu category and item (featured items are kept either way) |
| `fetchReviews` | boolean | false | Fetch customer reviews for each store |
| `maxReviews` | integer | 10 | Reviews per store (`0` = all) |

| Mode | Example URL |
|------|-------------|
| Search | `https://www.doordash.com/search/store/pizza?event_type=search` |
| Search with filters | `https://www.doordash.com/search/store/sushi?filterQuery-star_rating=4.6` |
| Store | `https://www.doordash.com/store/joes-pizza-new-york-145565` or `/store/145565` |
| Locale-prefixed | `https://www.doordash.com/en-CA/search/store/pizza` |
| File of URLs | Any public `.txt` with one DoorDash URL per line |

### Store record (abridged)

```json
{
  "record_type": "store",
  "store_id": "27544161",
  "name": "Lena's Italian Kitchen",
  "tags": [{ "id": "96", "name": "Italian", "priority": 99 }],
  "rating": 4.6,
  "num_ratings": 1167,
  "stars_distribution": { "one": 20, "two": 27, "three": 27, "four": 200, "five": 893 },
  "price_range_display": "$$",
  "is_dashpass": true,
  "delivery_fee_display": "$0 delivery fee",
  "pickup_fee_display": "No fees",
  "is_open": false,
  "asap_pickup_minutes": 15,
  "offers": { "delivery": true, "pickup": true, "group_order": true, "scheduling": true, "catering": false },
  "address": "168 Mulberry St, New York, NY 10013, USA",
  "lat": 40.71956,
  "lng": -73.99734,
  "distance_from_consumer": "1.2 mi",
  "menu_hours": [{ "id": "64599346", "name": "Menu", "display_hours": "11:00 AM - 8:40 PM" }],
  "featured_items": {
    "collection_name": "Featured Items",
    "total_items": 25,
    "items": [
      {
        "item_id": "11839454237",
        "name": "Pasta Fiorentina",
        "price_display": "$18.95",
        "rating_pct": 94,
        "badges": [{ "text": "#1 Most liked", "type": "most_liked_1" }]
      }
    ]
  },
  "menu_categories": [
    {
      "category_name": "Most Ordered",
      "is_popular": true,
      "items": [
        {
          "item_id": "11839454237",
          "name": "Pasta Fiorentina",
          "description": "Spinach, mushroom, roasted garlic in a light cream sauce",
          "price_display": "$18.95",
          "price_cents": 1895
        }
      ]
    }
  ],
  "_source": "doordash-scraper",
  "_scrapedAt": "2026-05-12T10:49:34.000Z"
}
```

### Review record fields

| Field | Description |
|-------|-------------|
| `store_id` | Join key back to the store record |
| `review_id`, `rating`, `reviewer_name` | Aliases of the original UUID, star rating and display name |
| `review_text`, `marked_up_review_text` | Plain text; text with `<<taggedItemId=N>>` item markup |
| `tagged_item_ids` | Item IDs mentioned in the review |
| `is_verified`, `reviewed_at` | Verified order flag; ISO timestamp |
| `reviewer_data` | Display name, description, profile URI, consumer ID |

The dataset has two views: **Stores** and **Reviews**.

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[DoorDash Reviews Scraper](https://apify.com/dz_omar/doordash-review-scraper?fpr=smcx63)** | DoorDash store reviews: star ratings, ordered items, reviewer profiles & photos |
| **[Etsy Product & Reviews Scraper](https://apify.com/dz_omar/etsy-product-reviews-scraper?fpr=smcx63)** | Full Etsy product data from any URL plus buyer reviews with rating & media filters |
| **[Shopee Reviews Scraper](https://apify.com/dz_omar/shopee-reviews-scraper?fpr=smcx63)** | Photos, Videos & Star-Rating Filters |
| **[TikTok Shop Reviews Scraper](https://apify.com/dz_omar/tiktok-shop-reviews-scraper?fpr=smcx63)** | 16 Markets, Photos & Ratings |
| **[Etsy Search Scraper](https://apify.com/dz_omar/etsy-search-scraper?fpr=smcx63)** | Filters & 1,000+ Results |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Why does the address matter so much?

DoorDash results are entirely location-dependent — stores, fees and ETAs. Use a **full street address**: a city name alone is matched against nearby businesses (`Chicago, IL` resolves to Bloomfield Hills, MI; `233 S Wacker Dr, Chicago, IL 60606` resolves correctly). Every run logs the location used and warns on a mismatch. DoorDash operates in the US, Canada, Australia and New Zealand.

### How are reviews collected?

Only when `fetchReviews` is on: up to `maxReviews` per store (`0` = all), combining the preview reviews in the store response with the paginated reviews feed, de-duplicated by review UUID.

### How fresh is the data?

Availability, fees and menus change often — re-run for up-to-date data.

### Do I need a DoorDash account?

No. The Actor reads publicly visible store data — no login and no cookies.

### Is it legal to scrape DoorDash?

The Actor extracts publicly available data. Comply with DoorDash's terms and data-protection laws (GDPR, CCPA). This is not legal advice.

### Can I use DoorDash Scraper in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, or with the Apify API and client libraries.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — store data visible to any visitor, no login, no cookies.
- **Rate limiting** — modest request rates with back-off.
- **Data protection** — no storage of personal information beyond your own dataset.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by DoorDash is implied.

---

*DoorDash Scraper — by FlowExtract API. Turn any website into structured data.*
