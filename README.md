<p align="center">
  <img src="https://raw.githubusercontent.com/omkarcloud/botasaurus/master/images/mascot.png" alt="aliexpress scraper" />
</p>
<div align="center" style="margin-top: 0;">
  <h1>✨ AliExpress Scraper 🤖</h1>
  <p><strong>Scrape AliExpress product search, full product details, prices, SKU variants, customer reviews and Q&amp;A in real time — across 64 ship-to countries. Clean JSON, no blocks, no proxies.</strong></p>
</div>
<em>
  <h5 align="center">(Programming Language - Python 3)</h5>
</em>
<p align="center">
  <a href="#">
    <img alt="aliexpress-scraper forks" src="https://img.shields.io/github/forks/omkarcloud/aliexpress-scraper?style=for-the-badge" />
  </a>
  <a href="#">
    <img alt="Repo stars" src="https://img.shields.io/github/stars/omkarcloud/aliexpress-scraper?style=for-the-badge&color=yellow" />
  </a>
</p>
<p align="center">
  <img src="https://views.whatilearened.today/views/github/omkarcloud/aliexpress-scraper.svg" width="80px" height="28px" alt="View" />
</p>

AliExpress Scraper turns AliExpress into clean JSON, pulled live from the site — no blocks, no proxies to manage. Pull full product details — every SKU variant with its own price and stock, images, video, specifications, shipping estimates, and store info — search products with sorting and filters, and page through every customer review and every customer question with its answer — all via one API.

Prices come back numeric with the discount (and per-SKU pricing on product pages), so you can compare, monitor, and analyze prices programmatically instead of scraping HTML yourself.

It works across **64 ship-to countries** via `country_code` — results are localized and **prices come back in each country's own currency automatically**.

- **Rated Excellent — 4.7 based on 37 reviews** on [Trustpilot](https://www.trustpilot.com/review/omkar.cloud). Our open source work is sponsored by [1000+ devs on GitHub](https://github.com/sponsors/omkarcloud).

[![Try the AliExpress Scraper API free on RapidAPI — 1,000 calls/month](https://img.shields.io/badge/%E2%96%B6%20Try%20it%20on%20RapidAPI-1%2C000%20free%20calls%2Fmonth-brightgreen?style=for-the-badge&logo=rapidapi)](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/pricing)

[![Open the RapidAPI playground](https://img.shields.io/badge/Playground-Test%20every%20endpoint%20in%20one%20click-blue?style=for-the-badge)](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/playground/apiendpoint_90ef7686-9aa2-44a6-b9a1-cf6c2ad40b96)

The same scraper is also available on **Apify**: [![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-blue)](https://apify.com/omkar-cloud/aliexpress-scraper)

## Example: AliExpress Product Data in One Request

One request to the product details API — here for a best-selling necklace:

```
GET https://aliexpress-scraper-api1.p.rapidapi.com/product?product=3256809570114841
```

```json
{
  "id": "1005009756429593",
  "title": "A-Z Initial Necklace 18K Gold Plated Necklace Cute Letter Stainless Steel Necklace for Women",
  "link": "https://www.aliexpress.com/item/1005009756429593.html",
  "rating": 4.6,
  "reviews_count": 2165,
  "orders_count": 10000,
  "wishlist_count": 3628,
  "stock": 1004,
  "pricing": {"sale_price": 1.09, "original_price": 4.37, "discount_percent": 75, "currency": "USD"},
  "video": "https://video.aliexpress-media.com/play/u/ae_sg_item/3000923856025/p/1/e/6/t/10301/5000284426458.mp4",
  "sku_properties": [{ "name": "Metal Color", "values": [{"id": 361180, "name": "A"}, {"id": 17053024, "name": "C"}, {"id": 201447815, "name": "B"}, "…"] }],
  "skus": [
    { "id": "12000050070190057", "label": "D", "is_available": true, "stock": 57, "pricing": {"sale_price": 1.09, "original_price": 4.3, "discount_percent": 74, "currency": "USD"} },
    { "id": "12000050070190056", "label": "C", "is_available": true, "stock": 29, "pricing": {"sale_price": 1.09, "original_price": 4.3, "discount_percent": 74, "currency": "USD"} }
  ],
  "shipping": {
    "ship_to": "US",
    "options": [
      { "name": "AliExpress Selection Standard Shipping", "price": 1.99, "currency": "USD", "ship_from": "China", "min_delivery_days": 6, "max_delivery_days": 10, "has_tracking": true }
    ]
  },
  "store": { "name": "MECYLIFE Store", "positive_rate_percent": 93.7, "is_top_rated": false }
}
````

*Trimmed for readability — the full response also has all images, every SKU variant with its own price and stock, the full `sku_properties`, specifications, category, per-option shipping estimates with dates, and the store. See the [sample response](#product-details) in the API reference.*

Add `country_code` to localize the product to any of 64 countries — prices come back in that country's currency automatically.

**[Run this exact request in the RapidAPI playground →](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/playground/apiendpoint_90ef7686-9aa2-44a6-b9a1-cf6c2ad40b96)** — it comes prefilled; click **Test Endpoint** and the live JSON appears in the response pane.

## ⚡ Try It in 60s

The API is hosted on RapidAPI, so there is nothing to install and your key is injected for you.

1. [Subscribe to the free plan](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/pricing) — 1,000 calls/month, no credit card.
2. [Open the playground](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/playground/apiendpoint_90ef7686-9aa2-44a6-b9a1-cf6c2ad40b96). Click **Test Endpoint** to see data.
3. Change the parameters or pick another endpoint — all 4 have working example values.
4. Copy the generated snippet (Python, Node.js, cURL, PHP, Java, C# and more) — your key and the host are already filled in.

```python
import requests

# Scrape AliExpress product search results, live
response = requests.get(
    "https://aliexpress-scraper-api1.p.rapidapi.com/search",
    params={"query": "rubber duck", "sort_by": "most_orders", "country_code": "US"},
    headers={
        "x-rapidapi-key": "YOUR_RAPIDAPI_KEY",
        "x-rapidapi-host": "aliexpress-scraper-api1.p.rapidapi.com",
    },
)

print(response.json())
```

## API Reference

All endpoints are GET requests against `https://aliexpress-scraper-api1.p.rapidapi.com`, authenticated with your `x-rapidapi-key` header, returning JSON.

Add `country_code` to any request to localize results to one of [64 ship-to countries](#supported-countries) — **prices come back in that country's currency automatically**.

### Product Search

▶ [Try it in the RapidAPI playground →](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/playground/apiendpoint_ca71e1f7-cced-4b40-81c0-5cdf1322633b)

```
GET https://aliexpress-scraper-api1.p.rapidapi.com/search?query=rubber+duck
```

Real-time AliExpress product search with sorting and filters. Returns 60 products per page with `next`/`previous` pagination links.

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `query` | Yes | — | Keyword or phrase to search for (e.g. `raspberry pi`). |
| `page` | No | `1` | Page number, 60 products per page. |
| `country_code` | No | `US` | Ship-to country — localizes results and returns prices in its currency. |
| `sort_by` | No | `best_match` | `best_match`, `most_orders`, `price_low_to_high`, `price_high_to_low`. |
| `min_price` / `max_price` | No | — | Price range, in the selected country's currency. |
| `free_shipping` | No | `false` | Only products with free shipping. |
| `savings` | No | `false` | Only products with savings/discount deals. |
| `four_star_and_up` | No | `false` | Only products rated 4 stars and above. |
| `choice` | No | `false` | Only AliExpress Choice products. |
| `rules` | No | — | Your own thresholds for the `summary` verdict, as `name:number` pairs, e.g. `top_10_sold:50000,price_from:10`. Names: `top_10_sold`, `rising_sold`, `rising_listings`, `rising_months`, `sellers_sold`, `max_sellers`, `price_from`, `price_to`, `rating`. |

Each result has `is_choice`, `tags` and `pricing` with `original_price`, `sku_id` and `is_new_shopper_price` (true when the price is a first-order price for new shoppers). `country_code=US` is always priced in USD.

Every answer also has a `summary` of the page (made for page 1 sorted by `most_orders`): `top_10` (total sold, median / min / max price, median rating, the ten listings), `rising` (recent listings that already sell), `checks` (demand, rising, room, price, quality: `passed`, `value`, `needs`), `verdict` (`worth_testing`, `maybe` or `skip`), `fails` (one line per failed check), `note` and the `rules` used.

<details>
<summary>Sample Response (click to expand)</summary>

```json
{
  "count": 10188,
  "per_page": 60,
  "current_page": 1,
  "total_pages": 170,
  "next": "https://aliexpress-scraper-api.omkar.cloud/aliexpress-scraper/v2/search?query=rubber+duck&page=2",
  "previous": null,
  "currency": "USD",
  "results": [
    {
      "id": "3256810554614749",
      "title": "Joyfy Rubber Ducks Random Assortment Mini Rubber Duckie Toys for Kids Bath Shower Toys Birthday Gifts Summer Beach Pool Activity",
      "link": "https://www.aliexpress.us/item/3256810554614749.html",
      "image": "https://ae-pic-a1.aliexpress-media.com/kf/Sf1ea8500f8bb4e37b31702f533e083a8v.jpg",
      "images": [
        "https://ae-pic-a1.aliexpress-media.com/kf/Sf1ea8500f8bb4e37b31702f533e083a8v.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/S3f715f2a467142728261a755015531703.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/Scb9da701446e4e9e94e073855144f63bT.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/S35cdd5e9f0cc4420b047d3fb42cde035B.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/S1c8d53453e1d4a6c9fa6f54a31bf41d2T.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/See10b68ebd3542e2a8a449bb78e693b4i.jpg"
      ],
      "rating": 4.9,
      "orders_count": 700,
      "is_hot_sale": null,
      "is_choice": false,
      "pricing": {
        "sale_price": 3.54,
        "original_price": 19.06,
        "discount_percent": 81,
        "currency": "USD",
        "tax_rate": 0.0,
        "sku_id": "12000055944024788",
        "is_new_shopper_price": true
      },
      "tags": [
        "New shoppers save $15.52",
        "Lowest price in 90 days"
      ],
      "store_name": null,
      "category_ids": [
        26,
        200389159,
        100001766
      ],
      "listed_date": "2026-01-07"
    }
  ],
  "summary": {
    "listings_read": 60,
    "top_10": {"sold": 16748, "median_price": 19.06, "median_rating": 4.7, "min_price": 5.25, "max_price": 55.21, "new_shopper_prices": 7, "choice": 8, "listings": ["…"]},
    "rising": {"count": 3, "since": "2025-12-19", "listings": ["…"]},
    "sellers_with_sales": 32,
    "checks": {
      "demand": {"passed": false, "value": 16748, "needs": "20,000 or more sold in the top 10"},
      "rising": {"passed": true, "value": 3, "needs": "3 or more listings from the last 12 months with 1,000+ sold"},
      "room": {"passed": true, "value": 32, "needs": "fewer than 40 of the 60 listings with 100+ sold"},
      "price": {"passed": true, "value": 19.06, "needs": "a typical price of 3 or more USD"},
      "quality": {"passed": true, "value": 4.7, "needs": "a typical rating of 4.7 or more"}
    },
    "verdict": "skip",
    "fails": ["Demand (16,748 sold in the top 10, needs 20,000)"],
    "note": null,
    "rules": {"top_10_sold": 20000, "rising_sold": 1000, "rising_listings": 3, "rising_months": 12, "sellers_sold": 100, "max_sellers": 40, "price_from": 3, "price_to": null, "rating": 4.7}
  }
}
`````

</details>

---

### Product Details

▶ [Try it in the RapidAPI playground →](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/playground/apiendpoint_90ef7686-9aa2-44a6-b9a1-cf6c2ad40b96)

```
GET https://aliexpress-scraper-api1.p.rapidapi.com/product?product=3256809570114841
```

Real-time full product details. `product` accepts a product URL or a numeric ID — both the `1005…` and `3256…` ID forms work for any country; conversion is automatic. Returns 404 if the product does not exist.

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `product` | Yes | — | Product URL or numeric product ID. |
| `country_code` | No | `US` | Ship-to country — prices (including per-SKU) come back in its currency. |

Returns the product's pricing with discount (with the selected `sku_id` and `is_new_shopper_price`), the `is_choice` flag, every SKU variant with its own stock and pricing, `sku_properties`, images, video, specifications, rating/reviews/orders/wishlist counts, per-option shipping estimates, and store info.

<details>
<summary>Sample Response (click to expand)</summary>

```json
{
  "id": "1005009756429593",
  "canonical_id": "1005009756429593",
  "title": "A-Z Initial Necklace 18K Gold Plated Necklace Cute Letter Stainless Steel Necklace for Women",
  "link": "https://www.aliexpress.com/item/1005009756429593.html",
  "images": [
    "https://ae-pic-a1.aliexpress-media.com/kf/S9231a1e540d54ab9a0fa34603e6ca4988.jpg?has_lang=1&ver=2",
    "https://ae-pic-a1.aliexpress-media.com/kf/S41ec8ed3d92b4d3a8e2785e4576b5586O.jpg?has_lang=1&ver=2"
  ],
  "video": {
    "link": "https://video.aliexpress-media.com/play/u/ae_sg_item/3000923856025/p/1/e/6/t/10301/5000284426458.mp4",
    "thumbnail": "https://ae-pic-a1.aliexpress-media.com/kf/S58260c9ce8c047f1a393f9d5608465eeG.jpg"
  },
  "rating": 4.6,
  "reviews_count": 2165,
  "orders_count": 10000,
  "orders_label": "10,000+ sold",
  "wishlist_count": 3628,
  "stock": 1004,
  "max_per_buyer": 1,
  "is_choice": true,
  "pricing": {
    "sale_price": 1.09,
    "original_price": 4.37,
    "discount_percent": 75,
    "currency": "USD",
    "is_new_shopper_price": true,
    "sku_id": "12000050070190061"
  },
  "coupons": [],
  "category": {
    "id": 200000162,
    "path": null
  },
  "sku_properties": [
    {
      "id": 200001034,
      "name": "Metal Color",
      "values": [
        {
          "id": 361180,
          "name": "A",
          "image": "https://ae-pic-a1.aliexpress-media.com/kf/S28f3e4546e934ef6bd5b630825300aebo.jpg_640x640.jpg_.webp"
        },
        {
          "id": 17053024,
          "name": "C",
          "image": "https://ae-pic-a1.aliexpress-media.com/kf/S32e2ce5c9fc34b928fc4dcb1091b2b23t.jpg_640x640.jpg_.webp"
        }
      ]
    }
  ],
  "skus": [
    {
      "id": "12000050070190057",
      "label": "D",
      "attributes": "200001034:201673808#D;200000639:200661028",
      "is_available": true,
      "stock": 57,
      "max_per_buyer": 1,
      "pricing": {
        "sale_price": 1.09,
        "original_price": 4.3,
        "discount_percent": 74,
        "currency": "USD"
      }
    },
    {
      "id": "12000050070190056",
      "label": "C",
      "attributes": "200001034:17053024#C;200000639:200661028",
      "is_available": true,
      "stock": 29,
      "max_per_buyer": 1,
      "pricing": {
        "sale_price": 1.09,
        "original_price": 4.3,
        "discount_percent": 74,
        "currency": "USD"
      }
    }
  ],
  "specifications": [
    {
      "name": "Certification",
      "value": "REACH"
    },
    {
      "name": "High-concerned chemical",
      "value": "none"
    }
  ],
  "shipping": {
    "ship_to": "US",
    "options": [
      {
        "code": "CAINIAO_FULFILLMENT_STD",
        "name": "AliExpress Selection Standard Shipping",
        "price": 1.99,
        "currency": "USD",
        "is_free": false,
        "ship_from": "China",
        "min_delivery_days": 6,
        "max_delivery_days": 10,
        "estimated_delivery_min_date": "2026-11-04",
        "estimated_delivery_max_date": "2026-11-08",
        "has_tracking": true,
        "guaranteed_delivery_days": 60,
        "is_selected": true
      }
    ]
  },
  "store": {
    "id": 1105052644,
    "name": "MECYLIFE Store",
    "link": "https://www.aliexpress.com/store/1105052644",
    "seller_id": 6003240024,
    "country": null,
    "province": null,
    "opened_date": null,
    "is_top_rated": false,
    "is_local_seller": false,
    "positive_rate_percent": 93.7,
    "positive_reviews_count": null,
    "reviews_count": null,
    "followers_count": null
  },
  "description_link": null,
  "description_json_link": "https://pdp.aliexpress-media.com/product/description/stdmobile/v2/en_US/desc.json?productId=1005009756429593&key=Sd4adf0814af74c0196408d4d494e4f79M.json&token=4bb7691d8e7fbef4723183b4039b8a4a&sellerId=6003240024"
}
````

</details>

---

### Product Reviews

▶ [Try it in the RapidAPI playground →](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/playground/apiendpoint_c0f39c07-49c1-4a26-ae3a-82911bb1faef)

```
GET https://aliexpress-scraper-api1.p.rapidapi.com/reviews?product=1005008320757869
```

Every customer review of a product, 20 per page with `next`/`previous` links, plus the star breakdown and — on page 1 — the tags buyers picked.

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `product` | Yes | — | Product URL or numeric product ID. |
| `page` | No | `1` | Page number, 20 reviews per page. |
| `filter` | No | `all` | `all`, `image` (with photos), `local` (shopper's country), `additional` (with a follow-up), or a star level `1`–`5`. |
| `country_code` | No | `US` | Picks the `local` filter's country and the translation language. |

<details>
<summary>Sample Response (click to expand)</summary>

```json
{
  "count": 1099,
  "per_page": 20,
  "current_page": 1,
  "total_pages": 55,
  "next": "https://aliexpress-scraper-api.omkar.cloud/aliexpress-scraper/v2/reviews?product=1005008320757869&filter=all&page=2",
  "previous": null,
  "statistics": {
    "average_rating": 4.8,
    "total_reviews": 1105,
    "positive_rate_percent": 96.7,
    "five_star": 979,
    "four_star": 90,
    "three_star": 15,
    "two_star": 7,
    "one_star": 14,
    "impressions": [
      {
        "text": "cute design",
        "count": 269,
        "is_positive": true
      },
      {
        "text": "perfect fit",
        "count": 75,
        "is_positive": true
      },
      {
        "text": "nice quality",
        "count": 54,
        "is_positive": true
      }
    ]
  },
  "results": [
    {
      "id": "60096731722701860",
      "rating": 5.0,
      "author": "0***r",
      "country": "US",
      "date": "2026-05-13",
      "text": "Shipped very fast! And the case is very cute, arrived in mint condition. If you’re looking for something that will protect your phone long term, this is unfortunately not the case because it is made of silicone or a silicone like material as shown in the images but very cute for photo shoots or going out and I still 100% recommend. One small complaint is that it has some fitting issues on the top of my phone and camera. Also this made me realize actually how badly I needed to clean my phone without the case, GUYS CLEAN YOUR DEVICES!! I 100% recommend buying for decorative purposes 🙂",
      "translated_text": null,
      "sku": "Color:Pink Compatible-Phone Models:iPhone 11",
      "images": [
        "https://ae-pic-a1.aliexpress-media.com/kf/A287caf80f6fb4e07885baf3f0e70b967F.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/A6ab6f10fd45740fc93eab8c5893c6275k.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/A24128d6eea684017b52a8ac5337d24d4a.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/A560965e25ee24287b4b59c17234007eaT.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/Ab81f548425104f0e81917957f60ac4a1S.jpg"
      ],
      "thumbnails": [
        "http://ae-pic-a1.aliexpress-media.com/kf/A287caf80f6fb4e07885baf3f0e70b967F.jpg_220x220.jpg",
        "http://ae-pic-a1.aliexpress-media.com/kf/A6ab6f10fd45740fc93eab8c5893c6275k.jpg_220x220.jpg",
        "http://ae-pic-a1.aliexpress-media.com/kf/A24128d6eea684017b52a8ac5337d24d4a.jpg_220x220.jpg",
        "http://ae-pic-a1.aliexpress-media.com/kf/A560965e25ee24287b4b59c17234007eaT.jpg_220x220.jpg",
        "http://ae-pic-a1.aliexpress-media.com/kf/Ab81f548425104f0e81917957f60ac4a1S.jpg_220x220.jpg"
      ],
      "upvotes": 4,
      "downvotes": 0,
      "is_anonymous": false,
      "additional_feedback": null,
      "logistics": "AliExpress Selection Standard Shipping"
    }
  ]
}
````

</details>

---

### Product Questions

▶ [Try it in the RapidAPI playground →](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/playground/apiendpoint_c8bcb372-9b49-4037-bd77-25ae124ec60d)

```
GET https://aliexpress-scraper-api1.p.rapidapi.com/questions?product=3256804853498073
```

The product's customer Q&A, 20 per page: each question with the asker, date, number of answers and the top answer, with translations.

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `product` | Yes | — | Product URL or numeric product ID. |
| `page` | No | `1` | Page number, 20 questions per page. |
| `country_code` | No | `US` | Translation language of questions and answers. |

<details>
<summary>Sample Response (click to expand)</summary>

```json
{
  "count": 68,
  "per_page": 20,
  "current_page": 1,
  "total_pages": 4,
  "next": "https://aliexpress-scraper-api.omkar.cloud/aliexpress-scraper/v2/questions?product=3256804853498073&page=2",
  "previous": null,
  "total_answers": 31,
  "results": [
    {
      "id": "120000020617248",
      "question": "does it come with retail packing",
      "translated_question": null,
      "language": "en",
      "asked_date": "2026-10-11",
      "asker": {
        "name": "G***n",
        "country": "CA"
      },
      "answers_count": 1,
      "answer": {
        "text": "Yes",
        "translated_text": null,
        "language": "nl",
        "date": "2026-10-13",
        "author": "J***d",
        "country": "NL",
        "is_purchaser": true
      }
    }
  ]
}
````

</details>

---

### Supported Countries

Add `country_code` to any request to localize results and return prices in that country's currency. 64 ship-to countries are supported:

`US`, `UK`/`GB`, `DE`, `FR`, `ES`, `IT`, `NL`, `BE`, `PT`, `IE`, `AT`, `CH`, `SE`, `NO`, `DK`, `FI`, `PL`, `CZ`, `SK`, `HU`, `RO`, `BG`, `GR`, `HR`, `SI`, `LT`, `LV`, `EE`, `UA`, `TR`, `CA`, `MX`, `BR`, `AR`, `CL`, `CO`, `PE`, `IL`, `SA`, `AE`, `QA`, `KW`, `BH`, `OM`, `JO`, `EG`, `MA`, `DZ`, `TN`, `KE`, `JP`, `KR`, `SG`, `MY`, `TH`, `VN`, `PH`, `ID`, `IN`, `PK`, `BD`, `LK`, `AU`, `NZ`

## Pricing

| Plan | Price | Requests/Month |
|------|-------|----------------|
| Basic | $0 | 1,000 |
| Pro | $16 | 20,000 |
| Ultra | $48 | 100,000 |
| Mega | $148 | 400,000 |

1 API call = 1 request. One search page, one full product, one page of reviews or one page of questions is a single request.

Start on the free plan — [subscribe on RapidAPI →](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/pricing). No credit card for the free tier; upgrade only when your volume grows.

## FAQs

### Can I try the API before paying?

Yes. [Subscribe to the free plan on RapidAPI](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/pricing) — 1,000 calls a month, no credit card — and run any endpoint from the [playground](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1/playground/apiendpoint_90ef7686-9aa2-44a6-b9a1-cf6c2ad40b96). The response pane shows the live JSON instantly, and the free requests are enough to evaluate all four endpoints.

### How do I search AliExpress products?

Call Product Search (`GET /search?query=rubber+duck`) with a keyword. It returns 60 products per page — id, title, link, images, rating, order count, and pricing with discount — plus a `next` link to walk through every page. Refine with `sort_by`, `min_price`/`max_price`, `free_shipping`, `savings`, `four_star_and_up`, and `choice`.

### Do I get every SKU variant and its price?

Yes. Product Details returns each SKU variant with its own `stock` and `pricing` (sale price, original price, discount), plus `sku_properties` describing the options (color, size, ships-from). Perfect for price monitoring and building product catalogs.

### Does it work outside the US, in local currency?

Yes. Pass `country_code` — 64 ship-to countries are supported (`GB`, `DE`, `FR`, `BR`, `JP`, `IN`, `AU`, and more). Results are localized and prices come back in that country's own currency automatically.

### How fresh is the data?

Data is scraped from AliExpress in real time. Every API call fetches live data: never cached, always live. Prices, stock, ratings, and order counts reflect what's on AliExpress right now.

### Can I get a product's reviews and Q&A?

Yes. Product Reviews pages through every review (20 per page) with the rating, text and translation, photos and votes — filter to photo reviews, the shopper's country or one star level — and returns the star breakdown plus the tags buyers picked. Product Questions returns the customer Q&A with the top answer to each question.

### Will I get blocked or need proxies?

No. We handle the scraping infrastructure — you call a normal REST API and never touch AliExpress directly, so there are no proxies, headless browsers, or CAPTCHAs on your side.

### Can I pass a product URL instead of an ID?

Yes. Product Details, Reviews and Questions accept a full item URL or a bare numeric ID, and both the `1005…` and `3256…` ID forms work for any country — conversion is automatic.

## More E-commerce & Data Scrapers: Amazon & Google Maps

- **[Amazon Scraper](https://github.com/omkarcloud/amazon-scraper)** — the same clean JSON for Amazon: product search, full product details, category browsing, and top reviews across 24 marketplaces. Compare the same product's price on AliExpress and Amazon.

- **[Google Maps Scraper (3,100+ GitHub Stars)](https://github.com/omkarcloud/google-maps-scraper)** — need tens of thousands of leads? Type a niche and a city ("dentists in New York") and get every matching business as a ready-to-call lead list — name, address, phone, website, emails, rating, and reviews. The free tier alone pulls up to 100K leads a month.

- **[Website Email Contact Scraper](https://github.com/omkarcloud/website-email-contact-scraper)** — **Free and open source.** Point it at any website and get every email, phone number, and social profile on it, each with source pages and an official/unofficial flag.

## Support

Built by developers, for developers — when you reach out, you talk to the engineers who built the API, not a support script. Message us anytime and we'll solve your query within 1 working day.


[![Contact Us on WhatsApp about AliExpress Scraper](https://raw.githubusercontent.com/omkarcloud/assets/master/images/whatsapp-us.png)](https://www.omkar.cloud/l/aliexpress-scraper-github-whatsapp)

Email: [happy.to.help@omkar.cloud](mailto:happy.to.help@omkar.cloud?subject=AliExpress%20Scraper%20API%20Question)

[![Email Us about AliExpress Scraper](https://raw.githubusercontent.com/omkarcloud/assets/master/images/ask-on-email.png)](mailto:happy.to.help@omkar.cloud?subject=AliExpress%20Scraper%20API%20Question)

## Love It? Rate It! ⭐

From one developer to another: if the AliExpress Scraper API saved you time, please [rate it on RapidAPI](https://rapidapi.com/OmkarCloud/api/aliexpress-scraper-api1) and [star this repo](https://github.com/omkarcloud/aliexpress-scraper).

Here's why it matters: most developers judge an API by its rating before subscribing. Your rating helps the next developer — someone deciding whether the AliExpress data here is real and reliable — subscribe with confidence.

It takes only 1 second, and means the world to me.
