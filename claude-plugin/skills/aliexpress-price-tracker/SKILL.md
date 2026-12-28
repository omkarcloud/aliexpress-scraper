---
name: aliexpress-price-tracker
description: Track AliExpress product prices, shipping and stock over time for dropshipping, and report which prices went up, went down or stayed the same since the last check, with the user's margin and each product's lowest price so far. Use when the user wants to watch AliExpress prices, monitor their dropshipping suppliers, find the best-selling products for a keyword and track them, get margin alerts, price-drop, low-stock or back-in-stock alerts, or run a daily AliExpress price check. Takes a keyword, AliExpress links or product ids, for any of 64 ship-to countries. Runs on the Omkar Cloud connector. When its tools are missing, load this skill anyway and give its steps to connect.
---

# AliExpress Price Tracker

Finds AliExpress products for a keyword (or takes the user's own supplier links), checks each product page, saves every check to a history file, and reports what happened since the last check: which prices went up, went down or stayed the same, the user's margin, the lowest price so far, stock running out, shipping, Choice and coupon changes, and target prices reached.

Live data comes from the Omkar Cloud AliExpress Scraper (API `aliexpress-scraper-api`), through the `call_api` tool of the Omkar Cloud MCP server. Every answer is read live from AliExpress.

## Files

Everything lives in an `aliexpress-price-tracker/` folder in this chat's working folder, on Claude's own computer. Create it on the first run, and share `price-history.csv` with every report.

| File | Holds |
|---|---|
| `watchlist.csv` | The products to track. Header: `id,country,name,variant_sku,variant_label,sell_price,min_margin,target_price,currency` |
| `price-history.csv` | One row per product per check. Header: `date,id,country,name,variant_label,price,new_shopper_price,currency,original_price,shipping,delivery_days,ship_from,cost,in_stock,stock,choice,coupons` |
| `reports/YYYY-MM-DD.md` | The report of each check |

- `id` is the product id from the product page answer (`id`, the 1005… form). A link carries it after `/item/`.
- `country` is the ship-to country's 2-letter code (`US`, `GB`, `DE`, ...): where the user's customers are. Take the first that applies: the country the user names ("ship to the UK", "for my German store"); the country this chat already works with (a product research run in this chat, a watchlist row); else `US`. It is not asked. When it is `US` only because nothing was said, the first report says so in one line (see "The report").
- `currency` is empty for the ship-to country's own currency. When the user asks for another one ("ship to the US, prices in euros"), it holds its code (`EUR`). A watchlist saved without this column has none: read it as empty.
- `name` is a short name written once when the product is added: brand or kind and model, under 40 characters, no commas.
- `variant_sku` / `variant_label`: the variant tracked (see "The tracked variant"). When the user picks a variant that has no label on AliExpress, `variant_label` is the user's own word for it ("the \$4.45 one"), so its rows can be told apart. For the same reason, a variant that takes the place of another one with the same label (both empty, or one label on two variants) gets a word of its own, with its price that day when nobody gave one ("the \$4.45 one").
- `sell_price`, `min_margin`, `target_price` are optional, from the user. `min_margin` is an amount (`20`) or a percent (`30%`).
- `price` is the price everyone pays, empty when AliExpress shows only a new-shopper price (see "The price"). `new_shopper_price` holds the new-shopper price when AliExpress shows one, else is empty.
- **A row with a `new_shopper_price` has no price everyone pays, whatever its `price` says**: an older version of this skill saved the crossed-out price there. Read that row's `price` and `cost` as empty.
- `original_price` is the crossed-out price, kept for reference only.
- `shipping` is the shipping cost (0 when free), `delivery_days` is `min-max`, `cost` is `price` + `shipping` (empty when `price` is).
- **Only the tracked variant's rows count.** A row whose `variant_label` is another than the one in `watchlist.csv` belongs to a variant tracked before: leave it out of every comparison and of the lowest price. Write each new row with the label of `watchlist.csv`.
- A product's **last known price** is the `price` of its latest earlier row that has one. When that row is in another currency than today's, the product has no known price.
- `in_stock` is `yes` or `no`; `choice` is `yes` or `no`; `coupons` is the coupons' text joined with ` | `, or empty.

## Steps

1. **Build the watchlist.**
   - The user gave a keyword ("track the 10 best-selling LED face masks"): find the products first, as in "Finding products by keyword", and add them.
   - The user gave AliExpress links or product ids: add the new ones.
   - The user named a variant ("track the US Plug version"), a selling price, a margin floor or a target price: save it on that product. **This needs no call**: answer from the last check, as in "The margin answer".
   - A watchlist exists and the user gave nothing new: use it as it is.
   - No watchlist and nothing given: ask for a keyword or for product links.

2. **Check every product**, one call each, ten at most together, then the next ten (the API takes 20 calls a second):

   ```json
   {
     "api": "aliexpress-scraper-api",
     "endpoint": "/aliexpress/v2/product",
     "params": { "product": "1005006678225060", "country_code": "US" },
     "fields": [
       "id", "title", "link", "is_choice", "is_in_stock", "stock", "pricing", "coupons",
       "skus.id", "skus.label", "skus.is_available", "skus.stock",
       "skus.pricing.sale_price", "skus.pricing.original_price", "skus.pricing.is_new_shopper_price", "skus.pricing.bulk_prices",
       "shipping.options.price", "shipping.options.is_free", "shipping.options.min_delivery_days",
       "shipping.options.max_delivery_days", "shipping.options.ship_from", "shipping.options.is_selected",
       "store.name"
     ],
     "max_items": 1000
   }
   ```

   Send `max_items` and `fields` exactly as here. A product can have hundreds of variants: `max_items` 1000 asks for all of them, and the short `fields` keep the answer small enough to hold them.

   **Was the whole variant list read?** Look under the JSON of the reply. A line like `skus: 125 of 300 shown.` means the list was cut: only the first 125 variants are in the answer. No such line means every variant is there.

   When the product's `currency` is set, add it to `params` (`"currency": "EUR"`): every price of the answer, the shipping too, comes back in it.

   **Each product checked uses one call of the user's plan**: 10 products use 10 calls. There is no bulk call. A product that answers "product not found" or "product not available" is not charged. The reply ends with the calls left this month.

3. **Compare** each product with its latest earlier row in `price-history.csv`, and its price with its last known price. When that row is in another currency than today's, there is nothing to compare: treat today as the product's first check. A new-shopper price is never compared (see "The price").

4. **Append** one row per product to `price-history.csv`. Earlier rows stay as they are.

5. **Write the report** to `reports/YYYY-MM-DD.md` and show it in full.

6. After a first check, offer the margin and the daily run in one line, as in the first report.

Find, check and report in the same turn, so one request from the user ends with the report.

## Finding products by keyword

One search call finds the products:

```json
{
  "api": "aliexpress-scraper-api",
  "endpoint": "/aliexpress/v2/search",
  "params": { "query": "led face mask", "sort_by": "most_orders", "country_code": "US" },
  "fields": ["results.id", "results.title", "results.is_choice", "results.is_sponsored"],
  "max_items": 20
}
```

- `sort_by` is `most_orders` (best-selling first), unless the user asks for another order: `best_match`, `price_low_to_high`, `price_high_to_low`.
- Filters the user states go into `params`: `min_price` and `max_price` (whole numbers, in the reply's currency), `choice`, `free_shipping`, `four_star_and_up`, `local_shipping` (only products that ship from inside the ship-to country) and `ship_from` (a country code, "that ship from the US").
- Keep the results in their order. Skip the ads (`is_sponsored: true`: the listing paid for its place, it is not a best seller) and near-duplicates (the same product listed twice with almost the same title).
- Take as many as the user asked for, 10 when they gave no number. For more than 10, set `max_items` to twice the number asked for, 60 at most (a page holds 60 listings). The search uses one call, then each product uses one call per check.
- **Never take prices from the search.** A search card's price often differs from the product page; every price comes from the product page.

The first report opens with one line naming what was found: "Found the 10 best-selling LED face masks on AliExpress US."

## Reading a product page

**The tracked variant.** The variant the user named (match its `skus.label`); else the one AliExpress shows first, which is `pricing.sku_id`. One exception on a first check: sellers often put a spare part or an add-on first (a pack of filters on a fountain's listing, a strap on a watch's). When the labels plainly say that the variant shown first is not the product itself, track the cheapest available variant that is, and say so under the first report's table: "² AliExpress shows the pack of 6 filters first (\$5.46); I track the white fountain." When the labels do not tell (no labels, colours only), keep the variant shown first. Save the tracked variant's `skus.id` and `skus.label` on the first check, and read that same SKU at every check: find it by its `skus.id` (labels can be empty or shared by several variants). When the user names a variant and no label matches, list a few variants with their prices and ask which one; when the list was cut (see step 2), say too that only the first 125 of its 300 variants could be read.

A variant is **gone** only when the whole variant list was read (see step 2) and the saved `skus.id` is not in it. Then say so and track the one shown first.

When the list was cut and the saved SKU is not in the part shown, the variant may still be on the page. Never call it gone and never switch to another variant. Check that product once more with the same `params` (its `currency` too, when set) and only the variant fields, which fits about twice as many variants:

```json
{
  "api": "aliexpress-scraper-api",
  "endpoint": "/aliexpress/v2/product",
  "params": { "product": "1005006678225060", "country_code": "US" },
  "fields": ["skus.id", "skus.is_available", "skus.stock", "skus.pricing.sale_price", "skus.pricing.original_price", "skus.pricing.is_new_shopper_price"],
  "max_items": 1000
}
```

That is one more call for that product: say so under the report ("1 product has so many variants that it took 2 calls"). Look under this reply's JSON too. With no `skus:` line the whole list was read: a saved SKU that is not in it is gone, as above. When the list was cut again and the saved SKU is still not in the part shown:

- **It is the variant shown first** (the saved SKU is today's `pricing.sku_id`): its price is in `pricing` (`sale_price`, `original_price`, `is_new_shopper_price`, `bulk_prices`), so the product is checked as usual. Only its stock is not known: leave `in_stock` and `stock` empty in the row and write "—" in the Stock cell.
- **Any other variant:** keep it on the watchlist, add no row to `price-history.csv` for that product today, count it as stayed the same, and write in "Also changed": "❓ **Name**: could not read your variant today (the product has 300 variants, 250 were read)."

A first check reads its variant the same way: a variant shown first that is not in the part shown is saved by its `pricing.sku_id`, with an empty `variant_label`.

**The price.** The tracked variant's `skus.pricing.sale_price` (for the variant shown first, the same as `pricing.sale_price`), in the reply's currency.

When `is_new_shopper_price` is true, `sale_price` is a first-order price that only new buyers get, and AliExpress does not show what everyone else pays. The crossed-out `original_price` does not tell it either: it is a list price, often twice what everyone pays. **Never use `original_price` as a price, a cost, a "Was" or a "Now", and never present a new-shopper price as the cost.** So, on such a day:

- `price` and `cost` stay empty in the row, and `new_shopper_price` = the sale price;
- the product's price is **not compared**: it did not go up, go down or stay the same, and it is no "Watch out", "Biggest drop", lowest price or target reached;
- the margin uses the last known price with today's shipping; with no known price it is "—";
- the report shows the new-shopper price with a ¹ mark, and the note under the table.

When AliExpress shows the price for everyone again, it is compared with the last known price. With no known price it is not compared that day; the next check compares with it.

**Shipping.** The option with `is_selected` (else the first): `price` (0 when `is_free`), `min_delivery_days`–`max_delivery_days`, `ship_from`.

**Stock.** The tracked variant's `skus.stock` and `skus.is_available` (stock 0 or not available is sold out). `is_in_stock` false means every variant is sold out.

**Bulk price.** The tracked variant's `skus.pricing.bulk_prices` (for the variant shown first, `pricing.bulk_prices`): the price of one unit when several are bought at once, as steps of `min_quantity` and `price`. Empty on most products. It is not the price to plan with; it shows in the margin answer.

**Choice.** `is_choice`. **Coupons.** `coupons`.

**Sale.** `pricing.promotion_ends_at`, when it is set and the tracked variant is the one shown first (`pricing` is that variant's; another variant's sale is not in the answer): the price shown is a sale price until that day. It is not saved; it shows in "Also changed".

**Lowest so far.** The product's lowest `price` over all of its rows in `price-history.csv` that have one and are in today's currency, today's included, with the date it was first seen.

**Margin.** `sell_price` − cost (on a day with only a new-shopper price, the cost is the last known price + today's shipping); percent = margin ÷ `sell_price`, whole numbers. Call it "margin", never "profit" (ads and fees are not in it).

## The margin answer (no call)

When the user gives a selling price, a margin floor, a target price or a variant, save it and answer from the last check, with no call:

```
HTMCK 7 Color LED Mask: $13.19 + $1.99 shipping = $15.18.
You sell it at $39.99: your margin is $24.81 a sale (62%).
I'll warn you in the morning report when it drops under $20.00.
```

When the product has no known price yet, only a new-shopper price, save what the user gave and say so: "7 Colors LED Facial Mask: AliExpress shows only its new-shopper price (\$4.65), so I can't tell what you pay yet. Your margin shows in the first report with the price for everyone."

When the tracked variant has a bulk price, add one line with its first step: "Order 3 or more at once and it costs $12.53 each."

A variant change needs that variant's price: use the last check's answer when it holds the SKU, else check the product (1 call) and say so. Then append a row for the new variant to `price-history.csv`, with the date of the check its price is from, so the next check compares with it.

## The report

Use this layout every time, so reports are easy to compare from day to day. Product names link to the product on AliExpress (`link`). Prices carry the currency symbol and two decimals. Percentages are whole numbers. Six columns at most, so the table fits the chat.

**The first check** has nothing to compare:

```markdown
# AliExpress price report: 17 December 2026

Found the 10 best-selling LED face masks on AliExpress US.

**First check: 10 prices saved.** The next check shows which prices went up, went down or stayed the same.

| Product | Variant | Price | Shipping | Delivery | Stock |
|---|---|---|---|---|---|
| [HTMCK 7 Color LED Mask](https://www.aliexpress.com/item/1005006678225060.html) | White | $13.19 | $1.99 | 7–18 days | 217 |
| [8 Colors LED Face & Neck Mask](https://www.aliexpress.com/item/1005007805753049.html) | Face + neck, US plug | $64.89 | $1.99 | 7–18 days | 40 |
| [7 Colors LED Facial Mask](https://www.aliexpress.com/item/1005009570303095.html) | — | $4.65 ¹ | $1.99 | 11–18 days | ⚠️ 9 left |

¹ New-shopper price: only for people who have never ordered on AliExpress. It doesn't show what everyone else pays right now, so I don't use this price for your margin.

Prices are for shipping to the US. Selling somewhere else? Say: ship to the UK.

Tell me what you sell them for, and I'll show your margin. Want this every morning? Say: run this every morning at 8.

Calls left this month: 989 of 1,000.
```

"Variant" is the tracked variant's label, cut to 25 characters; "—" when the product has one variant or the label is empty. It shows the user which variant is tracked, so they can name another ("track the black one"). Stock cell: the number; "⚠️ N left" under 10; "❌ Sold out"; "—" when it could not be read. The "Found ..." line shows only for a keyword. A new-shopper price carries ¹; the ¹ note shows only when a row has the mark. The "Prices are for shipping to ..." line shows only when the country is `US` because nothing was said.

**Every later check:**

```markdown
# AliExpress price report: 20 December 2026

**10 products checked** on AliExpress US. Since 19 December: 🔴 **2 went up** · 🟢 **1 went down** · ⚪ **6 stayed the same** · 🔵 **1 not compared**

**Watch out:** [HTMCK 7 Color LED Mask](https://www.aliexpress.com/item/1005006678225060.html) went up $3.30, to $16.49. Your margin is now $21.51 (54%).

**Biggest drop:** [7 Colors LED Facial Mask](https://www.aliexpress.com/item/1005009570303095.html) is $1.83 cheaper, now $24.10, its lowest price so far.

## Prices

| Product | Was | Now | Change | Margin | Stock |
|---|---|---|---|---|---|
| [HTMCK 7 Color LED Mask](https://www.aliexpress.com/item/1005006678225060.html) | $13.19 | **$16.49** | 🔴 +$3.30 (+25%) | $21.51 (54%) | 210 |
| [7 Colors LED Facial Mask](https://www.aliexpress.com/item/1005009570303095.html) | $25.93 | **$24.10** | 🟢 -$1.83 (-7%) | — | ⚠️ 4 left |
| [8 Colors LED Face & Neck Mask](https://www.aliexpress.com/item/1005007805753049.html) | $64.89 | $64.89 | ⚪ Same | $93.11 (58%) | 40 |
| [7 Colors Wireless Mask with Neck](https://www.aliexpress.com/item/1005012076874871.html) | $26.49 | $19.87 ¹ | 🔵 Not compared | — | 12 |

## Also changed

- ⭐ **7 Colors LED Facial Mask**: $24.10 is its lowest price so far (was $25.40 on 18 Dec).
- ⚠️ **7 Colors LED Facial Mask**: only 4 left.
- 🚚 **7 Colors Wireless Mask with Neck**: shipping went from free to $1.99.
- ¹ **7 Colors Wireless Mask with Neck**: AliExpress now shows a new-shopper price ($19.87). The last price for everyone was $26.49, on 19 Dec.
- 🎟️ **8 Colors mask**: new coupon, $6.00 off on $45.00.

¹ New-shopper price: only for people who have never ordered on AliExpress. It doesn't show what everyone else pays right now, so I don't count it as a rise or a drop, and your margin uses the last price everyone paid.

Calls left this month: 959 of 1,000.
```

**The summary line** counts every product once: went up, went down, stayed the same, or not compared, on `price`. "Not compared" counts the products with a new-shopper price today, and the ones with no known price to compare with (the price for everyone shows for the first time, the variant is new, or the product was added today); with none, that part is left out. A product gone, with no price shown at all, or whose variant could not be read counts as stayed the same. The date after "Since" is the date of the last check; when the last check was earlier today, write "Since the last check today".

**Watch out** names the price change that costs the user most: when a product with a selling price went up, the one of them whose margin fell the most, with its new margin (and "under your \$20 floor" when it is); otherwise the biggest rise in money ("**Biggest rise:** ... went up \$3.30, to \$16.49."). The line is left out when no price went up.

**Biggest drop** names the product whose price fell the most in money, and ends with "its lowest price so far" when that product has the ⭐ line of "Also changed" today. The line is left out when no price went down.

With no price change at all, one line takes the place of both: "No price changed since 19 December." (with products not compared: "None of the 8 prices I could compare changed since 19 December.")

**The Prices table** lists every product: rises first (biggest first), then drops (biggest first), then the ones that stayed the same, then the ones not compared. "Was" is the last known price, "Now" is bold when it changed. The "Margin" column shows only when at least one product has a selling price ("—" for the others); with none, that column is "Shipping". A margin under the floor gets 🔻. A product with a new-shopper price today shows its last known price under "Was" ("—" with none), the new-shopper price with ¹ under "Now" and "🔵 Not compared" under "Change", with the ¹ note under the table. One with no known price to compare with has "—" under "Was" and "🔵 First price" under "Change"; a product added today is the exception: it has no row yet, only its ➕ line in "Also changed". A product that is gone from AliExpress comes last, with its last known price under "Was" ("—" with none), "Gone" under "Now" and "—" in the other cells.

**Also changed** lists what else is new since the last check, one line each. Leave the section out when there is nothing.

| Line | When |
|---|---|
| 🔻 Margin under your floor | The margin is under `min_margin` and was not at the last check |
| 🎯 Target reached | The price is at or under `target_price`, and the last known price was above it (or there is none) |
| ⭐ Lowest price so far | Today's price is under every earlier price of the product, over three checks with a price or more (today's included). With the lowest earlier price and its date |
| ⏳ Sale ends | The tracked variant's `pricing.promotion_ends_at` (see "Sale") is set and at most 3 days away: "the price shown is a sale price until 28 Dec" |
| ❌ Sold out / ✅ Back in stock | The tracked variant's stock went to 0 (or not available), or came back |
| ⚠️ Low stock | Under 10 of the tracked variant left, and not at the last check |
| 🗑️ Gone from AliExpress | The product answered "product not found" or "product not available" |
| 🚫 Variant gone | The whole variant list was read and the tracked SKU is not in it; the variant shown first is tracked from now on |
| ❓ Variant not read | The variant list was cut and the tracked SKU was not in the part shown, even after the second call, and it is not the variant shown first |
| 🚚 Shipping changed | The shipping cost or the delivery days changed |
| 🏷️ Joined / left Choice | `is_choice` flipped |
| 🎟️ Coupon new / ended | `coupons` changed |
| ¹ New-shopper price started / ended | `is_new_shopper_price` flipped since the last check. Started: "AliExpress now shows a new-shopper price (\$19.87). The last price for everyone was \$26.49, on 19 Dec." (with no known price, the first sentence only). Ended: "the new-shopper price ended: everyone now pays \$26.49." |
| ➕ Added | The product is new on the watchlist; it shows in the Prices table from the next check |

## Running it every day

When the user asks for a daily check ("run this every morning at 8"):

1. **Look at this chat's scheduled tasks first.** When a price tracker task exists already, change its time instead of adding a second one.
2. **Make one scheduled task in this chat** that repeats every day at that time, in the user's time zone, with this prompt:

   ```
   Run the AliExpress price tracker and show me what changed.
   ```

   Each run reports in this chat, under the earlier reports, and reads the same files.

   When only a one-time task can be made, make it for the next morning, and end every scheduled run by making the next day's run the same way, so the chain never stops.
3. **Tell the user, in four short lines:**
   - "Your report will show up in this chat every day at 8:00 AM, your time. Your computer can be off."
   - "If Claude asks to use Omkar Cloud, choose Always allow, so the morning check doesn't wait for you."
   - "To stop or move it, say: stop the daily price check, or: move it to 9."
   - "It checks 10 products a day, which uses about 300 of your 1,000 calls a month." Put in the real numbers: the products on the watchlist (one that took 2 calls counts twice), times 30, and the plan's calls from the reply. When that is more than the plan has, say so before making the task, and offer a shorter watchlist, a check every few days, or a bigger plan (https://www.omkar.cloud/tools/aliexpress-scraper-api/pricing?utm_source=claude-skill&utm_campaign=aliexpress-price-tracker).

**During a scheduled run** nobody is there to answer:

- Use the watchlist as it is, and ask nothing.
- When `price-history.csv` is gone (a chat keeps its files for a limited time), take each product's price, stock and shipping from the latest report in this chat, use them as the last check, and compare as usual. A price with a ¹ in a report is not a price everyone pays: take that product's latest price without the mark from this chat's reports, and with none it has no known price. For a variant changed after that report, take the price this chat gave for the new one. Add one line under the summary: "Your saved files had expired, so I compared with the last report in this chat."
- Share the updated `price-history.csv` with the report, so the user always has a copy.
- End with the report.

## When something is in the way

- **No Omkar Cloud tools in this chat.** The user connects Omkar Cloud once: Plugins (in Claude's sidebar) → AliExpress Dropshipping Tools by Omkar Cloud → Connect, and sign in with their Omkar Cloud account (new users can sign up there with Google). There is no API key to paste. When the plugin is connected but the tools are still missing, the user clicks **+** in the chat, opens Plugins, then Connectors, and turns omkar-cloud on. In Claude Code the same sign-in is `claude mcp login plugin:aliexpress-scraper:omkar-cloud`. Give these steps and the offer to run the check right after; a price said without AliExpress's data is a guess. A free account at https://www.omkar.cloud/tools/aliexpress-scraper-api?utm_source=claude-skill&utm_campaign=aliexpress-price-tracker includes 1,000 calls a month, enough to check about 30 products every day.
- **"Product not found" or "product not available".** The listing is gone (not charged). Show it as 🗑️ in "Also changed", keep it on the watchlist, and ask the user whether to remove it or replace it.
- **A product comes back with no price** (the tracked variant's `sale_price` is empty). AliExpress shows no price for it right now. Save the row with an empty price, show "No price shown" under "Now" and "Change", count it as stayed the same, and at the next check compare with its last known price.
- **"Rate limit reached".** The call was refused and not charged. Send it again, five at most together.
- **A call fails for another reason** (a 500, a timeout). It is not charged. Send it once more; if it fails again, add no row for that product today, count it as stayed the same, and name it under the report: "1 product could not be read today: ...".
- **The search finds nothing.** Say so and ask for another keyword.
- **The watchlist has more products than the plan has calls left.** Check the products the calls cover, in the watchlist's order, name the ones left out, and give the renewal date from the reply.
- **The plan's calls are used up.** Say so, with the renewal date from the reply, and point to https://www.omkar.cloud/tools/aliexpress-scraper-api/pricing?utm_source=claude-skill&utm_campaign=aliexpress-price-tracker.
- **No files can be saved** (file creation is off for this account). Show the report, and tell the user: "Turn on Code execution and file creation in Settings → Capabilities, so I can save your prices and compare them every day." Until then, compare with the latest report in this chat, read as in "During a scheduled run": a price with a ¹ is not a price everyone pays.
