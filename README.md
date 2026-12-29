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

AliExpress Scraper turns AliExpress into clean JSON, pulled live from the site — no blocks, no proxies to manage. Pull full product details — every SKU variant with its own price, stock and image, bulk prices, images, video, specifications, shipping estimates, the return policy, and store info — search products with sorting and filters (price, free shipping, ships-from, Local+ and more), and page through every customer review and every customer question with its answer — all via one API.

Prices come back numeric with the discount (and per-SKU pricing on product pages), so you can compare, monitor, and analyze prices programmatically instead of scraping HTML yourself.

It works across **64 ship-to countries** via `country_code` — results are localized and **prices come back in each country's own currency automatically**. Want another currency or language? Add `currency` (49 currencies) or `language` (16 languages).

- **Rated Excellent — 4.7 based on 37 reviews** on [Trustpilot](https://www.trustpilot.com/review/omkar.cloud). Our open source work is sponsored by [1000+ devs on GitHub](https://github.com/sponsors/omkarcloud).

[![Try the AliExpress Scraper API free, no sign-up](https://img.shields.io/badge/%E2%96%B6%20Try%20it%20now-No%20sign--up%20needed-brightgreen?style=for-the-badge)](https://www.omkar.cloud/tools/aliexpress-scraper-api/playground?utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=try-it)

[![Sign up free on Omkar Cloud, 1,000 calls every month](https://img.shields.io/badge/Sign%20up%20free-1%2C000%20calls%20every%20month-blue?style=for-the-badge)](https://www.omkar.cloud/auth/sign-up?redirect=/tools/aliexpress-scraper-api/playground&utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=try-it-sign-up)

The same scraper is also available on **Apify**: [![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-blue)](https://apify.com/omkar-cloud/aliexpress-scraper)

## 🏆 Find Winning Products to Dropship with Claude

[![How to Find Winning Products for Dropshipping with Claude (video)](https://raw.githubusercontent.com/omkarcloud/aliexpress-scraper/master/aliexpress-product-research-video.jpg)](https://www.youtube.com/watch?v=B8jW91_Gt4o)

Ask Claude:

```
Find me a winning product to dropship in pet supplies. I sell to the United States.
```

About two minutes later, you get 10 ideas scored out of 100 from AliExpress's own sold counts. From the video (5 of the 10):

| Idea | Score | Sold (top 10) | Typical price | Sellers with sales | Trend |
|---|---|---|---|---|---|
| Cat window hammock | 🟢 81 | 21,356 | $12.26 | 16 of 60 | ➡️ −33% |
| LED pet nail clipper | 🟢 86 | 43,326 | $13.26 | 27 of 60 | ➡️ −8% |
| Dog stairs for bed | 🟡 71 | 10,932 | $26.19 | 15 of 60 | 📈 +162% |
| Sisal cat scratcher | 🟡 63 | 33,307 | $8.20 | 35 of 60 | not checked |
| Dog treat pouch | 🔴 42 | 27,470 | $3.09 | 37 of 60 | not checked |

The three best ideas are checked in depth: whether their reviews are growing, your cost delivered, the price to sell at, your profit per sale, and what buyers love and complain about.

## 📉 Track AliExpress Prices Every Morning with Claude

[![Claude Scheduled Tasks: Track AliExpress Prices Daily (video)](https://raw.githubusercontent.com/omkarcloud/aliexpress-scraper/master/aliexpress-price-tracker-video.jpg)](https://www.youtube.com/watch?v=zqdRw_hBmvo)

Ask Claude:

```
Find the 10 best-selling LED face masks on AliExpress and track their prices.
```

```
Run this every morning at 8.
```

Every morning you see what went up, what went down, your margin and what is almost sold out. From a report of 27 December 2026 on 10 pet products (3 of the 10):

| Product | Was | Now | Change | Margin | Stock |
|---|---|---|---|---|---|
| LED pet nail clipper | $16.65 | $22.05 | 🔴 +$5.40 (+32%) | 🔻 $17.94 (45%) | 49 |
| Sisal cat scratcher with ball | $7.15 | $4.33 | 🟢 −$2.82 (−39%) | — | 692 |
| Dog stairs, 2 steps | $16.69 | $16.69 | ⚪ Same | — | ⚠️ 3 left |

## ⚡ Install Both Skills (Free, 1 Minute)

Both skills come in one plugin. You get 1,000 free calls a month, no credit card needed.

**In the Claude app** (web or desktop):

1. Go to **Plugins → Add → Add marketplace**.
2. Type `omkarcloud/aliexpress-scraper`, select it, and click **Sync**.
3. Open the **AliExpress Dropshipping Tools by Omkar Cloud** plugin, add it, and click **Connect**.
4. Sign up to Omkar Cloud with Google and click **Allow**.

**In Claude Code:**

```bash
claude plugin marketplace add omkarcloud/aliexpress-scraper
claude plugin install aliexpress-scraper@omkarcloud-aliexpress
claude mcp login plugin:aliexpress-scraper:omkar-cloud
```

## Example: AliExpress Product Data in One Request

One request to the product details API — here for a best-selling necklace:

```
GET https://aliexpress-scraper-api.omkar.cloud/aliexpress/v2/product?product=3256809570114841
```

```json
{
  "id": "1005009756429593",
  "title": "A-Z Initial Necklace 18K Gold Plated Necklace Cute Letter Stainless Steel Necklace for Women",
  "link": "https://www.aliexpress.com/item/1005009756429593.html",
  "brand": "MECYLIFE",
  "rating": 4.6,
  "reviews_count": 2567,
  "orders_count": 10000,
  "wishlist_count": 4368,
  "is_in_stock": true,
  "stock": 1258,
  "is_choice": true,
  "pricing": {"sale_price": 1.95, "original_price": 4.38, "discount_percent": 55, "currency": "USD", "is_new_shopper_price": true, "sku_id": "12000050070190064"},
  "video": {"link": "https://video.aliexpress-media.com/play/u/ae_sg_item/3000923856025/p/1/e/6/t/10301/5000284426458.mp4"},
  "sku_properties": [{"name": "Metal Color", "values": [{"id": 200003759, "name": "K"}, {"id": 361180, "name": "A"}, {"id": 200003758, "name": "M"}, "…"]}],
  "skus": [
    {"id": "12000050070190057", "label": "D", "is_available": true, "stock": 51, "pricing": {"sale_price": 2.02, "original_price": 4.52, "discount_percent": 55, "currency": "USD"}, "image": "https://ae-pic-a1.aliexpress-media.com/kf/S42b256e0d28b40b9b75650848cf833ce0.jpg"},
    {"id": "12000050070190056", "label": "C", "is_available": true, "stock": 77, "pricing": {"sale_price": 2.0, "original_price": 4.49, "discount_percent": 55, "currency": "USD"}, "image": "https://ae-pic-a1.aliexpress-media.com/kf/S32e2ce5c9fc34b928fc4dcb1091b2b23t.jpg"}
  ],
  "shipping": {
    "ship_to": "US",
    "options": [
      {"name": "AliExpress Selection Standard Shipping", "carrier": "AliExpress Selection Standard", "price": 1.99, "currency": "USD", "ship_from": "China", "min_delivery_days": 8, "max_delivery_days": 15, "has_tracking": true, "arrival_summary": "85.5% orders arrive in ≤ 15 days"}
    ]
  },
  "return_policy": "Free returns within 15 days",
  "delivery_guarantees": ["$1.00 coupon code if delayed", "Refund if package lost", "Refund if items damaged"],
  "store": {"name": "MECYLIFE Store", "positive_rate_percent": 94.8, "is_top_rated": false, "orders_180_days_count": 20000}
}
````

*Trimmed for readability — the full response also has all images, every SKU variant with its own price, stock and image, the full `sku_properties`, specifications, category, bulk prices, per-option shipping estimates with dates and how fast orders really arrive, compliance notices, and the store. See the [sample response](#product-details) in the API reference.*

Add `country_code` to localize the product to any of 64 countries — prices come back in that country's currency automatically. `currency` and `language` switch either one, and `include_description=true` adds the seller's description as text.

**[Run this exact request in the playground →](https://www.omkar.cloud/tools/aliexpress-scraper-api/playground?utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=try-it)** It comes pre-filled: click **Get Live Data** and the live JSON appears next to it.

## ⚡ Try It in 60s

The API is hosted on Omkar Cloud, so there is nothing to install.

1. [Open the playground](https://www.omkar.cloud/tools/aliexpress-scraper-api/playground?utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=try-it) and click **Get Live Data**. No sign-up needed.
2. Change the parameters or pick another endpoint. All of them have working example values.
3. [Sign up free](https://www.omkar.cloud/auth/sign-up?redirect=/tools/aliexpress-scraper-api/playground&utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=try-it-sign-up) for 1,000 calls every month, no credit card.
4. Open the **Code** tab and copy the code (Python, Node.js or cURL) into your project.

```python
import requests

# Scrape AliExpress product search results, live
response = requests.get(
    "https://aliexpress-scraper-api.omkar.cloud/aliexpress/v2/search",
    params={"query": "rubber duck", "sort_by": "most_orders", "country_code": "US"},
    headers={
        "API-Key": "YOUR_API_KEY",
    },
)

print(response.json())
```

## API Reference

All endpoints are GET requests against `https://aliexpress-scraper-api.omkar.cloud`, authenticated with your [API key](https://www.omkar.cloud/api-key) in the `API-Key` header, returning JSON.

Add `country_code` to any request to localize results to one of [64 ship-to countries](#supported-countries) — **prices come back in that country's currency automatically**. Product Search and Product Details also take `currency` and `language`.

### Product Search

▶ [Try it in the playground →](https://www.omkar.cloud/tools/aliexpress-scraper-api/product-search?utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=api-reference)

```
GET https://aliexpress-scraper-api.omkar.cloud/aliexpress/v2/search?query=rubber+duck
```

Real-time AliExpress product search with sorting and filters. Returns 60 products per page with `next`/`previous` pagination links.

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `query` | Yes | — | Keyword or phrase to search for (e.g. `raspberry pi`). |
| `page` | No | `1` | Page number, 60 products per page. |
| `country_code` | No | `US` | Ship-to country — localizes results and returns prices in its currency. |
| `sort_by` | No | `best_match` | `best_match`, `most_orders`, `price_low_to_high`, `price_high_to_low`. |
| `min_price` / `max_price` | No | — | Price range, in the reply's currency (the selected country's, or `currency` when set). |
| `free_shipping` | No | `false` | Only products with free shipping. |
| `savings` | No | `false` | Only products with savings/discount deals. |
| `four_star_and_up` | No | `false` | Only products rated 4 stars and above. |
| `choice` | No | `false` | Only AliExpress Choice products. |
| `local_shipping` | No | `false` | Only products that ship from inside the ship-to country (AliExpress's Local+), so they arrive in days. |
| `ship_from` | No | — | Only products that ship from this country, as a two-letter code (`US`, `CN`, `UK`, `DE`, `EU`, …). The reply's `filters.ship_from` lists the countries AliExpress offers for your search. |
| `currency` | No | the country's own | Currency of every price, e.g. `EUR`. 49 currencies, and any country can be priced in any of them. |
| `language` | No | `en` | Language of titles, tags and sold labels: `en`, `es`, `fr`, `de`, `it`, `pt`, `nl`, `pl`, `tr`, `ja`, `ko`, `ar`, `he`, `ru`, `th`, `uk`. |
| `rules` | No | — | Your own thresholds for the `summary` verdict, as `name:number` pairs, e.g. `top_10_sold:50000,price_from:10`. Names: `top_10_sold`, `sellers_sold`, `max_sellers`, `price_from`, `price_to`, `rating`. |

Each result has the rating with `reviews_count`, `orders_count` with AliExpress's own `orders_label` ("2K+ sold"), `tags`, and `pricing` with `original_price`, `sku_id` and `is_new_shopper_price` (true when the price is a first-order price for new shoppers). A pack also carries `pricing.pieces_count` and `pricing.price_per_piece`: a 26-piece pack at $7.64 reads as $0.29 a piece, not as a $7.64 item. Without `currency`, `country_code=US` is always priced in USD.

Flags say what a listing is without reading its tags: `is_sponsored` (an ad), `is_choice`, `is_free_shipping`, `is_local_shipping`, `is_on_sale`, `is_super_deal`, `is_brand_plus`, `is_fashion_plus` and `is_free_gift`. Delivery comes as `ship_from`, `min_delivery_days` / `max_delivery_days` and the estimated dates. You also get `store_name`, `company_name`, `variant_images` and `canonical_id` (the `1005…` id Product Details answers with). A result links to `www.aliexpress.us` for the US and to `www.aliexpress.com` for every other country.

Every answer also has a `summary` of the page (made for page 1 sorted by `most_orders`): `top_10` (total sold, median / min / max price, median rating, the ten listings), `score` (0 to 100, with `score_parts`: the points of demand, room and price, and `score_lines`: the lines of the verdict), `checks` (demand, room, price: `passed`, `value`, `needs`), `verdict` (`worth_testing` at 70 points or more with all three checks passed, `skip` under 50 points or when the top 10 sold under half of `top_10_sold`, `maybe` in between), `verdict_reason` (what decided a `maybe` or a `skip`), `fails` (one line per failed check), `note` and the `rules` used.

Next to it come `filters` (the page's own switches, ship-from countries, price ranges, categories and attributes for your search), `promotion` (the sale running on AliExpress and when it ends) and `result_type` (`normal_result`, or `few_result` when AliExpress found little).

<details>
<summary>Sample Response (click to expand)</summary>

```json
{
  "count": 5200,
  "per_page": 60,
  "current_page": 1,
  "total_pages": 87,
  "next": "https://aliexpress-scraper-api.omkar.cloud/aliexpress-scraper/v2/search?query=rubber+duck&page=2",
  "previous": null,
  "currency": "USD",
  "results": [
    {
      "id": "3256809886820870",
      "canonical_id": "1005010073135622",
      "title": "Joyfy Rubber Ducks Random Assortment Mini Rubber Duckie Toys for Kids Bath Shower Toys Birthday Gifts Summer Beach Pool Activity",
      "link": "https://www.aliexpress.us/item/3256809886820870.html",
      "image": "https://ae-pic-a1.aliexpress-media.com/kf/Sf1ea8500f8bb4e37b31702f533e083a8v.jpg",
      "images": [
        "https://ae-pic-a1.aliexpress-media.com/kf/Sf1ea8500f8bb4e37b31702f533e083a8v.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/S3f715f2a467142728261a755015531703.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/Scb9da701446e4e9e94e073855144f63bT.jpg"
      ],
      "variant_images": [],
      "rating": 4.8,
      "reviews_count": 111,
      "orders_count": 898,
      "orders_label": "898 sold",
      "is_hot_sale": false,
      "is_choice": false,
      "is_sponsored": false,
      "pricing": {
        "sale_price": 8.31,
        "original_price": 20.29,
        "discount_percent": 59,
        "currency": "USD",
        "tax_rate": 0.0,
        "sku_id": "12000051037761685",
        "is_new_shopper_price": false,
        "price_per_piece": null,
        "pieces_count": null
      },
      "tags": [
        "Fastest delivery in 6 days",
        "Free shipping",
        "3-6 Years | Bathroom | Beach | Plastic | Pool"
      ],
      "is_free_shipping": true,
      "is_local_shipping": true,
      "is_on_sale": true,
      "is_super_deal": true,
      "is_brand_plus": false,
      "is_fashion_plus": false,
      "is_free_gift": false,
      "ship_from": "US",
      "min_delivery_days": 6,
      "max_delivery_days": 13,
      "estimated_delivery_min_date": "2026-12-29",
      "estimated_delivery_max_date": "2027-01-05",
      "store_name": null,
      "company_name": null,
      "category_ids": [
        26,
        200389159,
        100001766
      ],
      "listed_date": "2025-09-29"
    },
    {
      "id": "3256811696163743",
      "canonical_id": "1005011882478495",
      "title": "Rubber Duck Fun Rubber Duck Swimming Pool Bathroom Toy, Floating Toy, Suitable for Swimming Pools and Beaches, Suitable for Birthday Gifts",
      "link": "https://www.aliexpress.us/item/3256811696163743.html",
      "image": "https://ae-pic-a1.aliexpress-media.com/kf/S653e16268dfe450395ac6e6a28a3b3b8B.png",
      "images": [
        "https://ae-pic-a1.aliexpress-media.com/kf/S653e16268dfe450395ac6e6a28a3b3b8B.png",
        "https://ae-pic-a1.aliexpress-media.com/kf/S5d1a72df57ab47dabd3a7eca17e62c38d.png"
      ],
      "variant_images": [
        "https://ae-pic-a1.aliexpress-media.com/kf/S23d4ac8b344e42598505994ae0184cfc1.png"
      ],
      "rating": 4.4,
      "reviews_count": 40,
      "orders_count": 691,
      "orders_label": "691 sold",
      "is_hot_sale": false,
      "is_choice": true,
      "is_sponsored": true,
      "pricing": {
        "sale_price": 7.64,
        "original_price": 23.85,
        "discount_percent": 68,
        "currency": "USD",
        "tax_rate": 0.0,
        "sku_id": "12000056878950564",
        "is_new_shopper_price": false,
        "price_per_piece": 0.29,
        "pieces_count": 26
      },
      "tags": [
        "Delivery: Dec. 31 - Jan. 08",
        "Bath Time Joy",
        "26 pcs,$0.29/pc"
      ],
      "is_free_shipping": false,
      "is_local_shipping": false,
      "is_on_sale": false,
      "is_super_deal": false,
      "is_brand_plus": false,
      "is_fashion_plus": false,
      "is_free_gift": false,
      "ship_from": "CN",
      "min_delivery_days": 8,
      "max_delivery_days": 16,
      "estimated_delivery_min_date": "2026-12-31",
      "estimated_delivery_max_date": "2027-01-08",
      "store_name": "Magnetic Toy Premium Store",
      "company_name": "成都锦甜繁华电子商务有限公司",
      "category_ids": [
        26,
        200389159,
        100001766
      ],
      "listed_date": "2026-03-17"
    }
  ],
  "summary": {
    "listings_read": 60,
    "top_10": {"sold": 9267, "median_price": 6.46, "median_rating": 4.8, "min_price": 0.33, "max_price": 12.25, "new_shopper_prices": 4, "choice": 9, "shared": 1, "on_topic": 10, "listings": ["…"]},
    "sellers_with_sales": 30,
    "start_listing": {"position": 6, "id": "3256810554614749", "why": "the most sold of the top 10 rated 4.7 or more with a price inside the range, near the typical price", "alternates": ["3256811633966944", "3256810494090204"]},
    "is_mixed_page": false,
    "score": 43,
    "score_parts": {
      "demand": {"points": 9, "of": 40, "none_at": 5000, "all_at": 80000},
      "room": {"points": 22, "of": 30, "none_at": 60, "all_at": 20},
      "price": {"points": 12, "of": 30, "none_at": 3, "all_at": 12}
    },
    "score_lines": {"worth_testing": 70, "maybe": 50, "least_sold": 10000},
    "checks": {
      "demand": {"passed": false, "value": 9267, "needs": "20,000 or more sold in the top 10"},
      "room": {"passed": true, "value": 30, "needs": "fewer than 40 of the 60 listings with 100+ sold"},
      "price": {"passed": true, "value": 6.46, "needs": "a typical price of 3 or more USD"}
    },
    "verdict": "skip",
    "verdict_reason": "The top 10 sold 9,267, under 10,000: a skip whatever the score",
    "fails": ["Demand (9,267 sold in the top 10, needs 20,000)"],
    "note": null,
    "rules": {"top_10_sold": 20000, "sellers_sold": 100, "max_sellers": 40, "price_from": 3, "price_to": null, "rating": 4.7}
  },
  "filters": {
    "switches": [
      {"param": "savings", "name": "Sale", "is_selected": false},
      {"param": "free_shipping", "name": "Free shipping", "is_selected": false},
      {"param": "local_shipping", "name": "Local+", "is_selected": false},
      {"param": "choice", "name": "Choice", "is_selected": false},
      {"param": "four_star_and_up", "name": "& up", "is_selected": false}
    ],
    "ship_from": [
      {"code": "US", "name": "United States", "is_selected": false}
    ],
    "price_ranges": [
      {"min_price": 0.0, "max_price": 1.0, "chosen_percent": 8.0, "is_selected": false},
      {"min_price": 1.0, "max_price": 3.0, "chosen_percent": 42.0, "is_selected": false},
      {"min_price": 3.0, "max_price": 9.0, "chosen_percent": 30.0, "is_selected": false}
    ],
    "categories": [],
    "attributes": []
  },
  "promotion": {"period": "big_sale_period", "ends_at": null},
  "result_type": "normal_result"
}
`````

</details>

---

### Product Details

▶ [Try it in the playground →](https://www.omkar.cloud/tools/aliexpress-scraper-api/playground?utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=api-reference)

```
GET https://aliexpress-scraper-api.omkar.cloud/aliexpress/v2/product?product=3256809570114841
```

Real-time full product details. `product` accepts a product URL or a numeric ID — both the `1005…` and `3256…` ID forms work for any country; conversion is automatic. Returns 404 if the product does not exist.

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `product` | Yes | — | Product URL or numeric product ID. |
| `country_code` | No | `US` | Ship-to country — prices (including per-SKU) come back in its currency. |
| `currency` | No | the country's own | Currency of every price, per-SKU and bulk prices included, e.g. `EUR`. 49 currencies. |
| `language` | No | `en` | Language of the title, specifications, labels, return policy and description: the same 16 as in Product Search. |
| `include_description` | No | `false` | Also return the seller's description as `description_text` and `description_images`. |

Returns the product's pricing with discount (with the selected `sku_id`, `is_new_shopper_price` and `bulk_prices`, the quantity discounts a seller offers), the `is_choice` and `is_super_deal` flags, `brand` and `origin`, every SKU variant with its own stock, pricing and image, `sku_properties`, images, video, specifications, rating/reviews/orders/wishlist counts, `is_in_stock`, per-option shipping estimates (carrier, ships-from, dates and how fast orders really arrive), `return_policy` with `return_days`, `delivery_guarantees`, `compliance` notices, `documents`, and store info (logo, level, feedback score, orders in the last 180 days).

`orders_count` is a number whatever the label says: "10,000+ sold" is 10000. On a listing several sellers share, `orders_count` is this seller's sales and `total_orders_count` the product's total. The sample below was captured with `include_description=true`.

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
  "reviews_count": 2567,
  "orders_count": 10000,
  "total_orders_count": 10000,
  "orders_label": "10,000+ sold",
  "is_choice": true,
  "is_super_deal": true,
  "brand": "MECYLIFE",
  "origin": "Mainland China",
  "wishlist_count": 4368,
  "is_in_stock": true,
  "stock": 1258,
  "max_per_buyer": 1,
  "pricing": {
    "sale_price": 1.95,
    "original_price": 4.38,
    "discount_percent": 55,
    "currency": "USD",
    "is_new_shopper_price": true,
    "estimated_tax": null,
    "sku_id": "12000050070190064",
    "bulk_prices": [],
    "promotion_label": null,
    "promotion_ends_at": null,
    "lot_label": null,
    "notes": ["Extra 1% off with coins"],
    "tax_note": null
  },
  "coupons": [],
  "category": {
    "id": 200000162,
    "path": "36/1509/200000162",
    "ids": [36, 1509, 200000162]
  },
  "sku_properties": [
    {
      "id": 200001034,
      "name": "Metal Color",
      "values": [
        {
          "id": 200003759,
          "name": "K",
          "image": "https://ae-pic-a1.aliexpress-media.com/kf/Sb749e46e85234be6b931be1c3bf14529C.jpg",
          "is_hot": true,
          "ship_from": null
        },
        {
          "id": 361180,
          "name": "A",
          "image": "https://ae-pic-a1.aliexpress-media.com/kf/S28f3e4546e934ef6bd5b630825300aebo.jpg",
          "is_hot": false,
          "ship_from": null
        }
      ]
    },
    {
      "id": 200000639,
      "name": "Length",
      "values": [
        {
          "id": 200661028,
          "name": "45cm",
          "image": null,
          "is_hot": false,
          "ship_from": null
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
      "stock": 51,
      "max_per_buyer": 1,
      "pricing": {
        "sale_price": 2.02,
        "original_price": 4.52,
        "discount_percent": 55,
        "currency": "USD",
        "is_new_shopper_price": true,
        "bulk_prices": [],
        "promotion_label": null,
        "promotion_ends_at": null,
        "lot_label": null
      },
      "image": "https://ae-pic-a1.aliexpress-media.com/kf/S42b256e0d28b40b9b75650848cf833ce0.jpg"
    },
    {
      "id": "12000050070190056",
      "label": "C",
      "attributes": "200001034:17053024#C;200000639:200661028",
      "is_available": true,
      "stock": 77,
      "max_per_buyer": 1,
      "pricing": {
        "sale_price": 2.0,
        "original_price": 4.49,
        "discount_percent": 55,
        "currency": "USD",
        "is_new_shopper_price": true,
        "bulk_prices": [],
        "promotion_label": null,
        "promotion_ends_at": null,
        "lot_label": null
      },
      "image": "https://ae-pic-a1.aliexpress-media.com/kf/S32e2ce5c9fc34b928fc4dcb1091b2b23t.jpg"
    }
  ],
  "specifications": [
    {
      "name": "Certification",
      "value": "REACH"
    },
    {
      "name": "High-concerned chemical",
      "value": "None"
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
        "min_delivery_days": 8,
        "max_delivery_days": 15,
        "estimated_delivery_min_date": "2026-12-31",
        "estimated_delivery_max_date": "2027-01-07",
        "has_tracking": true,
        "guaranteed_delivery_days": 60,
        "is_selected": true,
        "carrier": "AliExpress Selection Standard",
        "ship_from_code": "CN",
        "delay_compensation_amount": 1.0,
        "free_shipping_note": null,
        "arrival_summary": "85.5% orders arrive in ≤ 15 days",
        "arrival_distribution": [
          {"days": "≤8 days", "percent": 19.33},
          {"days": "12 days", "percent": 42.54}
        ],
        "warehouse_type": "own_warehouse"
      }
    ]
  },
  "return_policy": "Free returns within 15 days",
  "return_days": 15,
  "delivery_guarantees": [
    "$1.00 coupon code if delayed",
    "Refund if package lost",
    "Refund if items damaged"
  ],
  "compliance": [
    {
      "title": "Disclaimer",
      "text": "⚠ WARNING: This product can expose you to chemicals including lead and cadmium, which are known to the State of California to cause cancer and birth defects or other reproductive harm. For more information go to www.P65Warnings.ca.gov."
    }
  ],
  "documents": [],
  "related_product_id": null,
  "store": {
    "id": 1105052645,
    "name": "MECYLIFE Store",
    "link": "https://www.aliexpress.com/store/1105052645",
    "seller_id": 6003240024,
    "country": "China",
    "province": "",
    "opened_date": "2025-08-07",
    "is_top_rated": false,
    "is_local_seller": false,
    "positive_rate_percent": 94.8,
    "positive_reviews_count": 2442,
    "reviews_count": 4636,
    "followers_count": 269,
    "logo": "https://ae-pic-a1.aliexpress-media.com/kf/Se90fceedf9d34ad1a8979283c98a1e45I/144x144.png",
    "orders_180_days_count": 20000,
    "badge": null,
    "badge_image": null,
    "level": "23-s",
    "feedback_score": 3935,
    "stats": [
      {"name": "sold in 180 days", "value": "20,000+"},
      {"name": "positive reviews", "value": "94.9%"}
    ],
    "business_info_link": "https://shoprenderview.aliexpress.com/credential/showcredential.htm?storeNum=1105052645&_lang=en_US&_currency=USD"
  },
  "description_link": "https://pdp.aliexpress-media.com/product/description/pc/v2/en_US/desc.htm?productId=1005009756429593&key=Se6cb7bc64924436b9a0296c7df7ac996V.zip&token=2f69725d3293b4264878be819859c995&sellerId=6003240024",
  "description_json_link": "https://pdp.aliexpress-media.com/product/description/stdmobile/v2/en_US/desc.json?productId=1005009756429593&key=Sd4adf0814af74c0196408d4d494e4f79M.json&token=4bb7691d8e7fbef4723183b4039b8a4a&sellerId=6003240024",
  "description_text": "Versatile Gift Choice\nThis cute and fashionable necklace is an ideal gift for women, suitable for various occasions from casual wear to special events.\nBox Chain Type\nFeaturing a sleek box chain, this necklace provides a modern and stylish addition to your jewelry collection.\nStainless Steel Materia...",
  "description_images": [
    "https://ae-pic-a1.aliexpress-media.com/kf/S6dd275b624de4f328fd1919f168df6c8t.jpg",
    "https://ae-pic-a1.aliexpress-media.com/kf/S41ec8ed3d92b4d3a8e2785e4576b5586O.jpg"
  ]
}
````

</details>

---

### Product Reviews

▶ [Try it in the playground →](https://www.omkar.cloud/tools/aliexpress-scraper-api/get-product-reviews?utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=api-reference)

```
GET https://aliexpress-scraper-api.omkar.cloud/aliexpress/v2/reviews?product=1005008320757869
```

Every customer review of a product, 20 per page with `next`/`previous` links, plus the star breakdown, the tags buyers picked and how many reviews each filter holds.

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `product` | Yes | — | Product URL or numeric product ID. |
| `page` | No | `1` | Page number, 20 reviews per page. |
| `filter` | No | `all` | `all`, `image` (with photos), `local` (shopper's country), `additional` (with a follow-up), or a star level `1`–`5`. |
| `country_code` | No | `US` | Picks the `local` filter's country and the translation language. |

Each review has the rating, text and translation, its `language`, the variant bought (`sku` and `sku_id`), photos, votes, and the follow-up a buyer added later (`additional_feedback` with its translation, date and photos). `statistics` holds the star breakdown, `impressions` (the buyer tags, each with a count), `filter_counts` and `aspects` (how buyers rated aspects such as durability, on the products AliExpress asks it for).

<details>
<summary>Sample Response (click to expand)</summary>

```json
{
  "count": 1072,
  "per_page": 20,
  "current_page": 1,
  "total_pages": 54,
  "next": "https://aliexpress-scraper-api.omkar.cloud/aliexpress-scraper/v2/reviews?product=1005008320757869&filter=all&page=2",
  "previous": null,
  "statistics": {
    "average_rating": 4.8,
    "total_reviews": 1074,
    "positive_rate_percent": 96.9,
    "five_star": 962,
    "four_star": 79,
    "three_star": 13,
    "two_star": 7,
    "one_star": 13,
    "impressions": [
      {"text": "cute design", "count": 274, "is_positive": true},
      {"text": "perfect fit", "count": 74, "is_positive": true},
      {"text": "matches image", "count": 57, "is_positive": true}
    ],
    "filter_counts": {"additional": 6, "local": 379, "image": 283, "all": 1072},
    "aspects": []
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
        "https://ae-pic-a1.aliexpress-media.com/kf/A560965e25ee24287b4b59c17234007eaT.jpg",
        "https://ae-pic-a1.aliexpress-media.com/kf/A287caf80f6fb4e07885baf3f0e70b967F.jpg"
      ],
      "thumbnails": [
        "http://ae-pic-a1.aliexpress-media.com/kf/A560965e25ee24287b4b59c17234007eaT.jpg_220x220.jpg",
        "http://ae-pic-a1.aliexpress-media.com/kf/A287caf80f6fb4e07885baf3f0e70b967F.jpg_220x220.jpg"
      ],
      "upvotes": 0,
      "downvotes": 0,
      "is_anonymous": false,
      "additional_feedback": null,
      "logistics": "AliExpress Selection Standard Shipping",
      "sku_id": "12000045981261211",
      "language": "en",
      "author_gender": null,
      "author_avatar": null,
      "aspects": [],
      "additional_feedback_translated": null,
      "additional_feedback_date": null,
      "additional_feedback_days": null,
      "additional_feedback_images": []
    }
  ]
}
````

</details>

---

### Product Questions

▶ [Try it in the playground →](https://www.omkar.cloud/tools/aliexpress-scraper-api/get-product-questions?utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=api-reference)

```
GET https://aliexpress-scraper-api.omkar.cloud/aliexpress/v2/questions?product=3256804853498073
```

The product's customer Q&A, 20 per page: each question with the asker, date, followers, number of answers and the top answer (its `id`, author and date), with translations.

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `product` | Yes | — | Product URL or numeric product ID. |
| `page` | No | `1` | Page number, 20 questions per page. |
| `country_code` | No | `US` | Translation language of questions and answers. |

<details>
<summary>Sample Response (click to expand)</summary>

```json
{
  "count": 69,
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
        "country": "CA",
        "avatar": "https://ae-pic-a1.aliexpress-media.com/kf/Sd0d9a41458df45b39c31d0dd3b50fe8b6/144x144.png"
      },
      "is_anonymous": false,
      "followers_count": 0,
      "answers_count": 1,
      "answer": {
        "text": "Yes",
        "translated_text": null,
        "language": "nl",
        "date": "2026-10-13",
        "author": "J***d",
        "country": "NL",
        "is_purchaser": true,
        "id": "1000018377255",
        "author_avatar": "https://ae-pic-a1.aliexpress-media.com/kf/A403e071c88e54aceafaa0f8ea1cdd9102.jpg_120x120.jpg",
        "is_anonymous": false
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
| Free | $0 | 1,000 |
| Starter | $16 | 3,000 |
| Grow | $48 | 15,000 |
| Scale | $148 | 75,000 |

1 API call = 1 request. One search page, one full product, one page of reviews or one page of questions is a single request.

Start on the free plan — [sign up on Omkar Cloud →](https://www.omkar.cloud/auth/sign-up?redirect=/tools/aliexpress-scraper-api/playground&utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=try-it-sign-up). No credit card for the free tier; upgrade only when your volume grows.

## FAQs

### Can I try the API before paying?

Yes. Run any endpoint in the [playground](https://www.omkar.cloud/tools/aliexpress-scraper-api/playground?utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=try-it), no sign-up needed. Then [sign up free](https://www.omkar.cloud/auth/sign-up?redirect=/tools/aliexpress-scraper-api/playground&utm_source=github&utm_medium=readme&utm_campaign=aliexpress-scraper-api&utm_content=try-it-sign-up) for 1,000 calls a month, no credit card. The response pane shows the live JSON instantly, and the free requests are enough to evaluate all four endpoints.

### How do I search AliExpress products?

Call Product Search (`GET /aliexpress/v2/search?query=rubber+duck`) with a keyword. It returns 60 products per page — id, title, link, images, rating, review and order counts, delivery days, ships-from, and pricing with discount — plus a `next` link to walk through every page. Refine with `sort_by`, `min_price`/`max_price`, `free_shipping`, `savings`, `four_star_and_up`, `choice`, `local_shipping` and `ship_from`.

### Do I get every SKU variant and its price?

Yes. Product Details returns each SKU variant with its own `stock`, `pricing` (sale price, original price, discount, bulk prices) and `image`, plus `sku_properties` describing the options (color, size, ships-from). Perfect for price monitoring and building product catalogs.

### Does it work outside the US, in local currency?

Yes. Pass `country_code` — 64 ship-to countries are supported (`GB`, `DE`, `FR`, `BR`, `JP`, `IN`, `AU`, and more). Results are localized and prices come back in that country's own currency automatically.

### Can I get prices in another currency, or results in another language?

Yes. `currency` prices any ship-to country in any of 49 currencies (Germany in `USD`, the US in `EUR`), and `language` returns titles, tags and specifications in 16 languages, from Spanish and German to Japanese and Arabic. Both work on Product Search and Product Details.

### Can I find products that ship from my own country?

Yes. Add `local_shipping=true` for AliExpress's Local+ products, which ship from inside the ship-to country, or `ship_from=US` for one country's warehouses. Every search result also carries `ship_from`, `is_local_shipping` and its delivery-day range, so you can tell fast shippers from slow ones yourself.

### How do I tell an ad from a real result, or a pack from a single item?

Every search result has `is_sponsored`, true for an ad. A pack carries `pricing.pieces_count` and `pricing.price_per_piece`, so a 26-piece pack at $7.64 reads as $0.29 a piece.

### How fresh is the data?

Data is scraped from AliExpress in real time. Every API call fetches live data: never cached, always live. Prices, stock, ratings, and order counts reflect what's on AliExpress right now.

### Can I get a product's reviews and Q&A?

Yes. Product Reviews pages through every review (20 per page) with the rating, text and translation, photos and votes — filter to photo reviews, the shopper's country, reviews with a follow-up or one star level — and returns the star breakdown, the tags buyers picked and the number of reviews behind each filter. Product Questions returns the customer Q&A with the top answer to each question.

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

## Love It? Star It! ⭐

From one developer to another: if the AliExpress Scraper API saved you time, please [star this repo](https://github.com/omkarcloud/aliexpress-scraper).

It takes only 1 second, and means the world to me.
