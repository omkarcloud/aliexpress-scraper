---
name: aliexpress-product-research
description: Find products worth dropshipping from AliExpress, on live AliExpress data. Takes a niche ("find me a product to dropship in pet supplies") or the user's own ideas ("is a cat water fountain worth dropshipping?"). Reads about 240 best sellers in the niche for ten product ideas, judges each from page one of AliExpress (its sold counts, new listings selling, sellers already selling it, typical price and rating), then checks the three best on the product page and in their 1 to 3 star reviews. Reports a ranked table with a worth testing, maybe or skip verdict, a best pick, two runners-up and the top 10 listings of every idea that passes. Use for dropshipping product research, winning products, niche checks, "what should I dropship" and "is this worth dropshipping". First asks which country the customers are in (recommending the user's own), then which numbers to judge by. 64 ship-to countries. Runs on the Omkar Cloud connector. When its tools are missing, load this skill anyway and give its steps to connect.
---

# AliExpress Product Research

Answers "what should I dropship from AliExpress?" with numbers from AliExpress itself, in three passes:

1. **Wide.** Read about 240 best sellers in the niche and pick ten product ideas.
2. **Screen.** One search per idea. The answer carries a `summary`: what the top 10 listings have sold, the five checks dropshippers use to accept or drop an idea, and a verdict.
3. **Deep.** For the three best ideas: the product page of the listing to start with, and its low-star reviews (3 stars, and 1 and 2 stars when it has any).

Live data comes from the Omkar Cloud AliExpress Scraper (API `aliexpress-scraper-api`), through the `call_api` tool of the Omkar Cloud MCP server. The API does the counting and the judging: every number and verdict in the report is read from its answers, never worked out by hand. "Sold" is AliExpress's own sold count of a listing, all time (not a month).

This skill needs no code and saves no files. The report is shown in the chat. When the user asks for a file, save the report as `aliexpress-product-research-<idea-or-niche>-YYYY-MM-DD.md`.

## Steps

**First, ask which country and which numbers**, as in "Asking the country and the numbers". At most two questions, one after the other: the ship-to country first, then the numbers for that country.

**The user named a niche** ("pet supplies", "kitchen"):

1. Find ten ideas, as in "Finding ideas in a niche" (4 calls, sent together).
2. Screen each idea with the chosen numbers, as in "Screening an idea" (10 calls, sent together).
3. Put the ideas in order, as in "Choosing the finalists". The first three are the finalists.
4. Check each finalist, as in "Checking a finalist" (6 calls, sent together; then up to 6 more, only for finalists that have 1 or 2 star reviews).
5. Show the report, as in "The report". Every idea that passes all five checks (🟢) gets its own section with its top 10 listings, not only the finalists.

That is **20 calls**, and up to 26 when finalists have 1 and 2 star reviews to read.

**The user gave several ideas** (2 to 10): screen them all, then steps 3 to 5. With two or three ideas, all of them are finalists.

**The user gave one idea** ("is a cat water fountain worth dropshipping?"): follow "Checking one idea".

**The user asks to check an idea in depth** after a report ("check the car seat gap organizer in depth"): check it as in "Checking a finalist" (2 to 4 calls), and show its section as a runner-up's.

**The user changes the numbers after a report** ("now with a price from 10 dollars", "at least 50,000 sold"): screen the same ideas again with the new numbers, then steps 3 to 5. The lists are not read again, and a finalist already checked in this chat is not checked again: its product page and reviews are the same.

**The user asks for another country after a report** ("for the UK", "ship to Germany"): run the same research again for that country, from the first step, without a question. Each country has its own page one, prices, shipping and sold counts, so a niche's lists are read again and ten ideas picked from them; the user's own ideas are screened again as given. This chat's numbers are worked out again for it, as in "Setting the numbers": the same choice (recommended, stricter, looser), with that country's sold numbers and lowest price, and the user's own numbers kept, a price turned into its currency.

**Nothing given:** ask for a niche or a product idea.

Once the last open question is answered (the numbers, when both are asked: the country answer alone starts nothing but the numbers question), find, check and report in the same turn, so that answer ends with the report. Send calls that do not depend on each other together, in one step: the report comes much sooner. The API takes 20 calls a second, so the four lists go in one step, the ten searches in one step and the finalists' six calls in one step.

**When nobody answers a question** (a scheduled run, a run started by a script, "just run it"): no question is asked, and one line above the report says what was used and how to change it: "I ran this for shoppers in the US with the recommended numbers. Say 'for the UK' or give your own numbers and I'll run it again."

The ship-to country comes from "Choosing the country". Pass it as `country_code` on every call. Prices come back in that country's currency.

## Asking the country and the numbers

Before the first call, ask what is not known yet, **one question at a time**:

1. **The ship-to country first** (see "Choosing the country"), alone, and wait for the answer.
2. **Then the numbers** (see "Choosing the numbers"), made for the country the user chose: its currency, its sold numbers and its lowest price.

Ask each with the chat's question tool when there is one, so the options show as buttons to click; otherwise write the question with its options as a short numbered list, and wait for the answer. When the country is already known, ask only the numbers. When the numbers are already known, ask only the country.

### Choosing the country

The ship-to country is where the user's customers are. AliExpress shows each country its own prices, shipping, delivery days and page one. Take the first of these that applies:

1. **The user names it** ("ship to the UK" is `GB`, "my customers are in Germany" is `DE`, "for my Australian store" is `AU`): use it, no question.
2. **This chat, or what you know about the user, says where their customers are** ("my store sells in France", an earlier run in this chat): use it, no question. Where the user lives is not where they sell: it only makes the recommended option of the question.
3. **Otherwise ask**, with a recommended option made for this user:

   - **Recommended: the user's own country**, when it is one of the 64 below. Tell it from what you know about the user: their location, the language they write in, a currency or a city they mention. Say why in a few words: "United Kingdom (Recommended): you're in the UK, prices in £."
   - **United States**, when it is not the recommended one: "The biggest dropshipping market; many stores outside the US sell there."
   - **One more that fits the user:** the neighbouring big one (the UK for a user in Ireland, Germany for a user in Austria, the UAE for a user in Oman or Qatar), or, when nothing fits better, the UK (Germany for a user in the UK).
   - **Another country:** "Name it, for example Australia."

   When the user's country is not one of the 64, the United States is the recommended one, followed by the one more that fits the user. When you know nothing about where they are, the United States is the recommended one, followed by the UK and Germany. The question is short: "Which country are your customers in?"

The 64 countries, by `country_code`: `US`, `CA`, `MX`, `BR`, `AR`, `CL`, `CO`, `PE`, `GB`, `DE`, `FR`, `ES`, `IT`, `NL`, `BE`, `PT`, `IE`, `AT`, `CH`, `SE`, `NO`, `DK`, `FI`, `PL`, `CZ`, `SK`, `HU`, `RO`, `BG`, `GR`, `HR`, `SI`, `LT`, `LV`, `EE`, `UA`, `TR`, `IL`, `SA`, `AE`, `QA`, `KW`, `BH`, `OM`, `JO`, `EG`, `MA`, `DZ`, `TN`, `KE`, `JP`, `KR`, `SG`, `MY`, `TH`, `VN`, `PH`, `ID`, `IN`, `PK`, `BD`, `LK`, `AU`, `NZ`.

### Choosing the numbers

The numbers question comes after the country is known, and names the niche or idea and that country: "Which numbers should I judge pet ideas for shoppers in the UK by?" Offer four options, the recommended one first. Each option says in one line what it means, with that country's currency, its own sold numbers and its lowest price, with a few words on why (see "Setting the numbers").

1. **The set for this kind of product (Recommended).** For the UK: "Everyday dropshipping (Recommended): 10,000+ sold in the top 10, a typical price of £3 or more (under that, shipping and ads leave nothing), fewer than 40 of the 60 listings on page one already selling it." For the US the same option reads 20,000+ sold and \$3 or more.
2. **Stricter.** The same set with `top_10_sold` doubled, `max_sellers:30` and `rising_listings:5`: "Fewer ideas pass; the ones that do are safer bets."
3. **Looser.** The same set with `top_10_sold` halved, `max_sellers:50` and `rising_listings:2`: "More ideas pass; good for a first small test."
4. **My own numbers.** "Tell me a price range, how many sold, or how many sellers is too many." When the user picks it, ask for the numbers in one short line, then go on.

When the kind is unclear (a mini projector can be a gadget or a big item), make option 2 the other kind's set instead of Stricter, and say which kind each one is.

**Do not ask** a question when:

- the user's message already gives its answer: numbers ("price from 10 dollars") go into the recommended set, a country is used as named;
- the user says to go ahead without questions ("just run it", "you choose"): use the country already known, or else the recommended one, and the recommended set;
- the run is scheduled, or nobody is there to answer: the same;
- this chat already has an answer: keep it, unless the user changes it. Numbers kept for another country are worked out again for it.

**The report** names the country in its title, as in the example. Above its "Calls left" line it offers the same run for one other country that fits the user: "These numbers are for shoppers in the UK. Say 'for the US' and I'll run the same research there."

## Setting the numbers

Each idea goes through five checks. The numbers for this run are set **before the first search**: from the user's answer to the numbers question, or from the recommended set when that question was not asked. They are passed as `rules` on every screening search: name:number pairs, separated by commas, without thousands separators (`top_10_sold:40000,max_sellers:30`). A rule left out keeps the API's own number.

| Rule | The check | API's own number |
|---|---|---|
| `top_10_sold` | Demand: the top 10 listings have this many sold or more, added up | 20000 for the US, 10000 for every other country |
| `rising_listings`, `rising_sold`, `rising_months` | Rising: this many listings, added in the last `rising_months` months, have `rising_sold` or more sold each | 3, 1000 (500 outside the US), 12 |
| `max_sellers`, `sellers_sold` | Room: fewer than `max_sellers` of the listings on page one have `sellers_sold` or more sold | 40, 100 |
| `price_from`, `price_to` | Price: the typical price is `price_from` or more (and `price_to` or less, when set) | about \$3 in the country's currency, no highest price |
| `rating` | Quality: the typical rating is this or more | 4.7 |

**1. Find the kind of product**, from the niche's lists or the user's idea:

| Kind | `rules` to send (US) |
|---|---|
| **Everyday things:** pets, home, kitchen, garden, toys, crafts, tools, car accessories | none (the API's own numbers) |
| **Gadgets:** phone and computer accessories, small electronics, lights | `price_from:5` |
| **Worn:** clothes, shoes, bags, jewellery, watches | `top_10_sold:30000` |
| **Big items:** furniture, appliances, fitness machines, most things over \$20 | `top_10_sold:5000,rising_sold:500,price_from:20` |

Stricter and Looser change these as said in "Choosing the numbers". Outside the US, halve every `top_10_sold` and `rising_sold` you send, because the API halves its own numbers there: an everyday run for the UK, stricter, sends `top_10_sold:20000,max_sellers:30,rising_listings:5`.

**The lowest price is never asked.** A product that sells for less than about \$3 leaves nothing after shipping and ads, so the API sets that floor by itself, as a round figure in the ship-to country's currency:

| Currency | Lowest price | Currency | Lowest price | Currency | Lowest price |
|---|---|---|---|---|---|
| USD, EUR, GBP, CHF | 3 | PLN, PEN | 12 | MXN | 60 |
| CAD, SGD | 4 | MYR | 13 | CZK | 70 |
| AUD, NZD, BGN | 5 | BRL | 15 | TRY, THB | 100 |
| AED, SAR, QAR, ILS | 11 | DKK | 20 | INR | 250 |
| SEK, NOK, MAD | 30 | JPY | 450 | KRW | 4000 |

For another currency, say "about \$3 in your currency" in the question. Send no `price_from` for everyday and worn things. For gadgets and big items, send the same step up in that currency as a round figure: gadgets about 1.7 times the floor (`price_from:5` in pounds or euros, `750` in yen), big items about 7 times (`price_from:20` in pounds or euros, `3000` in yen). Decide it before the first search and keep it for the whole run. The first answer's `summary.rules.price_from` is the price the ideas were judged by: the report states that number, with a few words on why ("under that, shipping and ads leave nothing"). The user's own price always wins.

**2. Put the user's own numbers in.** They always win over the set, and a check the user did not mention keeps the set's number. A price goes in the ship-to country's currency (in the currency asked for, when `currency` is sent): one the user gave in another currency ("from 10 dollars" for the UK, or a dollar price kept from a run for the US) is turned into it as a round figure, and the report says so.

| The user says | `rules` |
|---|---|
| "price from 10 dollars" | `price_from:10` |
| "between 10 and 30 dollars" | `price_from:10,price_to:30` |
| "under 20 dollars" | `price_to:20` |
| "at least 50,000 sold" | `top_10_sold:50000` |
| "no more than 30 sellers already selling it" | `max_sellers:30` |
| "at least 5 new listings selling" | `rising_listings:5` |
| "rated 4.5 or more" | `rating:4.5` |
| "ignore the rating" | `rating:0` |

**There is no highest price** unless the user gives one. A highest price alone keeps the lowest one ("under 20 dollars" judges \$3 to \$20); when it is at or under the lowest one, the API drops the lowest by itself. That holds for the API's own floor only: when the set sends a `price_from` (gadgets, big items) and the user's highest price is at or under it, send no `price_from`, because the API refuses a `price_to` that is not above the `price_from` sent.

Some asks are filters of the search, not numbers of a check. Add them to `params` of every list and screening search, and say so in the report's title line:

| The user says | `params` |
|---|---|
| "only products that ship from inside the country", "fast shipping only" | `"local_shipping": true` |
| "that ship from the US", "from a warehouse in Europe" | `"ship_from": "US"` (a country code; `EU` for any warehouse in the European Union) |
| "prices in euros" (another currency than the ship-to country's) | `"currency": "EUR"` on every search and product call. Every price, the typical price and the price rules are then in that currency: name it in the title ("ships to the US, prices in EUR") |
| "listing titles in Spanish" | `"language": "es"` on every search and product call (`es`, `fr`, `de`, `it`, `pt`, `nl`, `pl`, `tr`, `ja`, `ko`, `ar`, `he`, `ru`, `th`, `uk`) |

**3. Keep one set for the whole run.** Every idea is judged by the same numbers, so the ideas can be compared. Never change them after seeing an answer to make an idea pass or fail. The one exception: when the user's own list mixes kinds (a sofa cover and phone cases), each idea gets the set of its kind, and the report shows each set.

The price a check looks at is the typical price of the top 10. The `min_price` and `max_price` filters of the search stay out of it: they hide listings the idea competes with.

## Finding ideas in a niche

**Four searches together:** the niche and three sub-niches you pick for it (pet supplies → "pet supplies", "dog accessories", "cat accessories", "pet gadgets"), each sorted by most sold:

```json
{
  "api": "aliexpress-scraper-api",
  "endpoint": "/aliexpress/v2/search",
  "params": { "query": "pet supplies", "sort_by": "most_orders", "country_code": "US" },
  "fields": ["results.id", "results.title", "results.orders_count", "results.rating", "results.pricing.sale_price", "results.listed_date", "results.is_sponsored"],
  "max_items": 60
}
```

Pick **ten ideas** from what comes back:

- An idea is a **type of product**, written as the 2 to 4 words a shopper types into AliExpress: "hanging door cat toy", "no-pull dog harness". Brand names stay out of it.
- Favour types that show up in several listings added in the last 12 months (`listed_date`) that already sell: shoppers want it and it is still taking off.
- Favour types a dropshipper can sell from one ad: simple, small, light, sold all year.
- Pick types that sell at or above the run's lowest price: an idea under it can only fail. A single card at a dollar or less is often a first-order price, so go by what the type sells for, not by one card.
- Leave the ads out when you look for types: a listing with `is_sponsored: true` paid for its place on the list.
- Pass over food, medicine, supplements, cosmetics (unless that is the niche), licensed characters, brand-name products, anything like a weapon, liquids, and batteries sold alone.
- Keep the ten different from each other, and take at least two from each sub-niche list.

Count the **products read**: the items the four searches returned, added up (four lists of 60 make 240). The report states this number.

## Screening an idea

One search per idea, sorted by most sold, asking for the summary and a few fields of the first ten listings:

```json
{
  "api": "aliexpress-scraper-api",
  "endpoint": "/aliexpress/v2/search",
  "params": {
    "query": "hanging door cat toy",
    "sort_by": "most_orders",
    "country_code": "US",
    "rules": "top_10_sold:20000"
  },
  "fields": [
    "currency", "promotion",
    "summary.verdict", "summary.fails", "summary.note", "summary.listings_read",
    "summary.top_10", "summary.rising", "summary.sellers_with_sales", "summary.rules",
    "results.id", "results.is_sponsored", "results.reviews_count",
    "results.pricing.pieces_count", "results.pricing.price_per_piece",
    "results.ship_from", "results.is_local_shipping", "results.min_delivery_days", "results.max_delivery_days"
  ],
  "max_items": 10
}
```

Leave `rules` out when the set has nothing to send. What the summary holds:

| Field | What it is |
|---|---|
| `verdict` | `worth_testing` (🟢 Worth testing), `maybe` (🟡 Maybe) or `skip` (🔴 Skip) |
| `fails` | The checks the idea fails, each with its number and what it needs. Empty when it passes all five |
| `top_10.sold` | Sold (top 10): the sold counts of the first ten listings, added up. "10,000+ sold" counts as 10,000, so it is a floor. `null` when the page showed no sold counts (see "No sold counts on the page") |
| `top_10.median_price` | The typical price: the middle price of the top 10. For a new-shopper price (a first-order price only new buyers get) it counts the listing's regular price instead |
| `top_10.median_rating` | The typical rating |
| `top_10.new_shopper_prices` | How many of the top 10 show a new-shopper price |
| `top_10.choice` | How many of the top 10 are AliExpress Choice |
| `top_10.listings` | The top 10 in page order: `id`, `title`, `link`, `price` (the regular price), `sale_price` (the price shown), `is_new_shopper_price`, `orders_count`, `rating`, `is_choice`, `listed_date` |
| `rising` | New listings selling: `count`, `since` (the start date) and up to ten `listings`, most sold first |
| `sellers_with_sales` | Listings on page one with `sellers_sold` (100) or more sold |
| `listings_read` | Listings on page one (up to 60) |
| `rules` | The numbers the idea was judged by, yours and the API's own |
| `note` | Set when the page cannot be judged in full (too few listings, or cards with no sold count) |

`results` holds the first ten listings of the page, the same ten as `top_10.listings`, in the same order: match them by `id`. They add what the summary does not say:

| Field | What it is |
|---|---|
| `is_sponsored` | True for an ad: the listing paid for its place in the top 10 |
| `pricing.pieces_count`, `pricing.price_per_piece` | Set on a pack: the listing's price buys `pieces_count` pieces, at `price_per_piece` each. A pack of 26 at \$7.64 is \$0.29 a piece, not a \$7.64 product |
| `reviews_count` | How many reviews stand behind the listing's rating |
| `ship_from`, `is_local_shipping`, `min_delivery_days`, `max_delivery_days` | Where the listing ships from (a country code), whether that is inside the ship-to country, and the delivery days AliExpress shows on the card. Empty on some cards |

The reply's `promotion.ends_at` is set while AliExpress runs a sale. Then add one line under the ideas table: "AliExpress is running a sale until 3 January: the prices here are sale prices."

**The five checks** behind the verdict:

| Check | In plain words | Passes when |
|---|---|---|
| Demand | Enough buyers | The top 10 have `top_10_sold` or more sold |
| Rising | Still taking off | `rising_listings` or more listings added in the last `rising_months` months have `rising_sold` or more sold each |
| Room | Not every seller has it yet | Fewer than `max_sellers` of the listings on page one have `sellers_sold` or more sold |
| Price | A price that leaves room | The typical price is `price_from` or more (and not over `price_to`, when set) |
| Quality | Buyers like it | The typical rating is `rating` or more |

All five pass: 🟢. Four pass, Demand among them: 🟡. Anything else: 🔴.

**No sold counts on the page.** For some countries, mostly in the European Union, AliExpress sometimes sends its pages without sold counts, listed dates and ratings. That does not mean nothing was sold: it is not known. The answer then has `top_10.sold` `null` and a `note`, and its `verdict` says `skip` only for lack of data. So:

- **In a niche run, look at the four lists first.** When no row of any list has an `orders_count`, pick the ten ideas from the titles, in the lists' order, and screen only the first two (2 calls). When both come back with `top_10.sold` `null`, stop there, with no more calls: tell the user that AliExpress is not showing sold counts for that country right now, so no idea can be judged there today, name the ideas the lists showed first, and offer the same run for a country where the counts show: "Say 'for the UK' or 'for the US' and I'll run it there." When either has sold counts, screen the other eight and go on.
- **A screening search comes back with `top_10.sold` `null`:** send the same call once more (a second read of the same page often has the counts), for three ideas at most in a run. When it is `null` again, the idea is **not judged**: its verdict reads "⚪ Not judged", its "Sold (top 10)", "New listings selling" and "Sellers with sales" cells read "not shown", its typical price is what the answer has, and its reason is "AliExpress showed no sold counts for Germany on this page". Never write 0 sold, and never call it a skip.
- An idea that is not judged is never a finalist while a judged one is left. When no idea at all is judged, there is no deep check: the report says so in its first lines, shows the table, and offers the run for another country.
- When half of the ideas or more are not judged, say so in the report's first lines and offer the same run for a country where the counts show: "AliExpress sent no sold counts for Germany on 6 of the 10 pages. Say 'for the UK' or 'for the US' and I'll run it there."

When only part of a page lacks them, the `note` says how many listings: the verdict stands, and the idea's reason line ends with "(18 of the 60 listings on the page showed no sold count)".

**Flags.** Add a ⚠️ flag for each that applies. A flag does not change the verdict; it tells the user what to look at before spending money.

| Flag | When |
|---|---|
| ⚠️ Electronics | Has a battery, a motor or a screen: more returns, and some carriers limit batteries |
| ⚠️ Seasonal | Sold for one season or one holiday |
| ⚠️ Fragile or bulky | Glass, ceramic, or large and heavy |
| ⚠️ Licensed | Characters, teams or logos that belong to someone |
| ⚠️ Rules apply | Food, cosmetics, kids' products, pet food or medicine |
| ⚠️ Mixed page | Fewer than 6 of the top 10 titles are this kind of product: the numbers belong partly to other products |
| ⚠️ New-shopper prices | 6 or more of the top 10 show a new-shopper price (`top_10.new_shopper_prices`) |
| ⚠️ Packs | 5 or more of the top 10 are packs (`pricing.pieces_count` set): the typical price is the price of a pack, not of one piece |
| ⚠️ Ads on top | 3 or more of the top 10 are ads (`is_sponsored`): part of the top 10 paid for its place |
| ⚠️ Local stock | 5 or more of the top 10 ship from inside the ship-to country (`is_local_shipping`): buyers get it in days, so a listing that ships from abroad starts behind |
| ⚠️ Low ticket | Finalists only: 3 times the delivered cost (see "Your numbers") is under \$15, or about that in the ship-to currency |
| ⚠️ Slow shipping | Finalists only: the listing to start with takes more than 20 days |

## Choosing the finalists

Order the ideas by:

1. the verdict;
2. `rising.count`;
3. `top_10.sold`.

An idea with ⚠️ Seasonal or ⚠️ Mixed page goes after the others with its verdict: a seasonal product is a poor first product. The first three are the finalists: the first is the **best pick**, the other two the **runners-up**.

## Checking a finalist

**The listing to start with** is picked from the finalist's `top_10.listings` alone: the one with the most sold among those rated 4.7 or more whose `price` is inside the run's price range (else the one with the most sold rated 4.7 or more, else the one with the most sold). A rating with fewer than 10 reviews behind it (the row's `reviews_count`) does not count as 4.7 or more. Open one product page per finalist, never a second one to compare. Two calls on it, sent together with the other finalists' (six calls in one step), all with its `id` (both id forms work) and the same `country_code`: the product page, and its 3 star reviews.

```json
{
  "api": "aliexpress-scraper-api",
  "endpoint": "/aliexpress/v2/product",
  "params": { "product": "1005007449315580", "country_code": "US" },
  "fields": [
    "id", "title", "link", "rating", "reviews_count", "orders_count", "total_orders_count", "orders_label",
    "is_choice", "is_in_stock", "pricing", "shipping.options", "return_policy",
    "skus.id", "skus.label", "skus.is_available",
    "skus.pricing.sale_price", "skus.pricing.original_price", "skus.pricing.is_new_shopper_price",
    "store.name", "store.country", "store.opened_date", "store.positive_rate_percent",
    "store.followers_count", "store.orders_180_days_count"
  ],
  "max_items": 100
}
```

```json
{
  "api": "aliexpress-scraper-api",
  "endpoint": "/aliexpress/v2/reviews",
  "params": { "product": "1005007449315580", "filter": "3", "country_code": "US" },
  "fields": ["statistics", "results.rating", "results.text", "results.translated_text", "results.country", "results.additional_feedback", "results.additional_feedback_translated"],
  "max_items": 100
}
```

`max_items` 100 keeps every shipping option, variant, review and buyer tag in the answer (left out, each list stops at 20).

**Then the 1 and 2 star reviews, only where there are any.** The reviews answer's `statistics` gives the star split of the product. For each finalist, send the same reviews call with `"filter": "1"` when `statistics.one_star` is above 0, and with `"filter": "2"` when `statistics.two_star` is above 0: all of them together, in one more step. Most best sellers show none (AliExpress Choice listings mostly show 3 stars and up), so most runs need no more calls: never send a call for a star count of 0.

From the product page:

- **The variant to price.** `pricing` is the variant AliExpress shows first (`pricing.sku_id`). Sellers often put a spare part or the smallest option first (a pack of filters on a fountain's listing, a strap on a watch's), and its price is not the product's. Read the `skus` labels: when the variant shown first is not the product the idea names, price the cheapest available variant that is, from that variant's `skus.pricing`, name it ("the white 1.2L fountain"), and add "AliExpress shows \$5.46 first: that is the pack of 6 filters." When the labels do not tell (no labels, colours only), keep the variant shown first.
- **Price:** that variant's `sale_price`. When its `is_new_shopper_price` is true, that price is for first-time buyers only: show the regular price, `original_price`, as the price and mark it "(new shoppers see \$X)". Never use a new-shopper price as the cost.
- **Bulk price:** when `pricing.bulk_prices` is not empty and the variant priced is the one shown first, its first step (`min_quantity`, `price`): what one unit costs when the user buys a few at once.
- **Pack:** when the listing's search row has a `pieces_count`, its price buys that many pieces. Say so, and give the price of one piece.
- **Shipping:** the option with `is_selected` (else the cheapest): its `price` (0 when `is_free`), `ship_from`, `min_delivery_days`–`max_delivery_days`, and its `arrival_summary` when it has one ("85.5% orders arrive in ≤ 15 days"): how fast orders really arrived.
- **Returns:** `return_policy` ("Free returns within 15 days"), when it has one.
- **Shared listing:** a `total_orders_count` above `orders_count` means several sellers sell this product: `orders_count` is this seller's sales, `total_orders_count` everyone's. Say so. Both are floors ("10,000+ sold" is 10000).
- **Sold out:** when `is_in_stock` is false, say "sold out right now" on the listing's line and name the next best seller of the top 10 as the one to look at. No second product page is opened.
- **Store:** `store.name`, its country, the month it opened, and `store.orders_180_days_count` when it is set (what the store sold in the last 180 days, a floor).

From the reviews, `statistics` holds:

- the star split (`one_star` ... `five_star`, `total_reviews`);
- the buyer tags (`impressions`, each with a `count`). A tag with `is_positive: false` is a complaint buyers picked. Most products have none: the tags are mostly praise;
- on some products, `aspects`: how buyers rated one side of the product ("Durability", "User Friendly"), as `values` with a `percent` and a `score` of 1 (good), 0 (in between) or -1 (bad). An aspect whose `score: -1` value has 10 percent or more is a complaint: "Durability: 12% rate it Poor".

Read the texts of the low-star pages that were read (the `translated_text` when there is one) and their follow-ups (`additional_feedback`, what the buyer added after using the product for a while; `additional_feedback_translated` when there is one). Group the complaints into themes, count each theme, and quote one short line for each. When a product shows no 1 or 2 star reviews, the complaints come from the 3 star reviews, the negative tags and the low-rated aspects, and the report says "few complaints", never "no complaints".

## Checking one idea

1. After the questions (the country, then the numbers), **four searches together:** the idea, and three narrower versions you pick (a size, a use, a material, who it is for: "cat water fountain" → "wireless cat water fountain", "stainless steel cat water fountain", "cat water fountain with filter"), each screened as in "Screening an idea". A narrower version often has room where the plain idea is crowded.
2. **Check the idea as a finalist** (2 calls, and its 1 and 2 star pages when it has any). When the idea is not 🟢 and a narrower version has a better verdict, check that version too, in the same step (2 more).
3. **Report** with the ideas table (the idea and its three narrower versions), the idea in full, the better narrower version as a runner-up, and a section for any other version that passes all five checks. The first line answers the question asked, in place of "Best pick": "**Cat water fountain: 🟡 Maybe.**", then the sentence with its numbers.

That is 6 calls, or 8 when a narrower version is checked too (up to 12 with 1 and 2 star pages).

## The report

Show the report in the chat, in full. Use this layout every time. Listing names link to the listing on AliExpress (`link`). Prices carry the ship-to country's currency symbol.

```markdown
# AliExpress product research: Pet supplies (ships to the US), 17 December 2026

**Best pick: hanging door cat toy** 🟢 Worth testing
The top 10 listings have sold **50,782**. Three listings added in the last 12 months already sold 1,000+ each, only 36 of the 60 listings on page one have 100+ sold, and buyers rate it 4.9.

**Runners-up:** cat water fountain 🟡 and no-pull dog harness 🟡.

**What I went through:** 240 products on AliExpress's best-selling pet lists → 10 ideas → 600 listings on page one → 3 finalists checked on the product page and in their low-star reviews.

## The ideas

| Idea | Verdict | Sold (top 10) | Typical price | New listings selling | Sellers with sales |
|---|---|---|---|---|---|
| hanging door cat toy | 🟢 Worth testing | 50,782 | \$5.79 | 3 | 36 of 60 |
| cat water fountain | 🟡 Maybe | 48,068 | \$27.80 | 3 | 53 of 60 |
| no-pull dog harness | 🟡 Maybe | 31,420 | \$8.45 | 2 | 34 of 60 |
| interactive cat ball | 🔴 Skip | 270,589 | \$2.49 | 16 | 58 of 60 |

**The five checks** every idea goes through, with the recommended numbers for everyday dropshipping to the US:

1. **Demand:** the top 10 listings have 20,000+ sold.
2. **Rising:** 3 or more listings added in the last 12 months have 1,000+ sold each.
3. **Room:** fewer than 40 of the 60 listings on page one have 100+ sold.
4. **Price:** the typical price is \$3 or more (under that, shipping and ads leave nothing; new-shopper prices counted at the regular price).
5. **Quality:** the typical rating is 4.7 or more.

Passes all five: 🟢. Passes four, Demand among them: 🟡. Anything else: 🔴.
Want other numbers? Just say so, for example: "price from 10 dollars, at least 50,000 sold".

**Why each idea got its verdict:**
- **hanging door cat toy**: passes all five checks.
- **cat water fountain**: fails Room (53 of 60 listings have 100+ sold, needs fewer than 40). ⚠️ Electronics.
- **no-pull dog harness**: fails Rising (2 new listings selling, needs 3).
- **interactive cat ball**: fails Room (58 of 60 listings have 100+ sold, needs fewer than 40) and Price (\$2.49, needs \$3 or more). ⚠️ Electronics.

## 1. hanging door cat toy 🟢 Worth testing

### Who you are up against

| Listing | Price | Sold | Rating | Listed | Choice |
|---|---|---|---|---|---|
| [Hanging Door Cat Toy, mouse](https://www.aliexpress.com/item/...) | \$3.42 | 12,743 | 4.9 | Mar 2024 | ✅ |
| [Electric Flying Bird Cat Toy](https://www.aliexpress.com/item/...) | \$9.67 ¹ | 11,761 | 4.8 | Sep 2026 | ✅ |
| [Cat Teaser Wand Set](https://www.aliexpress.com/item/...) (ad) | \$6.48 for 12 (\$0.54 each) | 4,310 | 4.7 | Jan 2026 | |

¹ New-shopper price shown on AliExpress (\$1.09 for first-time buyers); the table shows the regular price.

- **New listings selling:** 3 added in the last 12 months. [Electric Flying Bird Cat Toy](https://www.aliexpress.com/item/...) 11,761 sold since 23 Sep 2026; ...
- **Sellers:** 36 of the 60 listings on page one have 100+ sold. 2 of the top 10 ship from inside the US, in 6–13 days.
- **The listing to start with:** [Hanging Door Cat Toy, mouse](https://www.aliexpress.com/item/...), \$3.42, ships from China in 7–18 days for \$1.49 (88% of orders arrive within 15 days). Free returns within 15 days. Sold by Stone's Store (open since March 2024, 20,000+ sold in the last 180 days); the listing is shared: 45 sales by this seller, 10,000+ in all.
- **Reviews:** 36 of 1,388 are 3 stars, none 1 or 2 stars.

### Your edge

What buyers complain about in the low-star reviews:

- **Breaks quickly** (1 of 4): "It broke very quickly, but it entertained them for a while."
- **Cats ignore the rope** (1 of 4): "The cat does NOT play with the rope and the door handle."

Make the one that fixes these, and say so in your first photo and your ad.

### Your numbers

At \$3.42 plus \$1.49 shipping, each unit costs you **\$4.91** delivered. Sell at 3x: **\$14.73** or more. Buy 5 or more at once and the price drops to \$3.08 each. ⚠️ Low ticket: sell a 3-pack, or a bigger version.

## 2. cat water fountain 🟡 Maybe

| Listing | Price | Sold | Rating | Listed | Choice |
|---|---|---|---|---|---|
| [HTMCK USB Cat Water Fountain](https://www.aliexpress.com/item/...) | \$8.19 | 13,790 | 4.8 | Sep 2026 | ✅ |
| [Stainless Steel Fountain 2L, filters](https://www.aliexpress.com/item/...) | \$35.99 | 13,308 | 4.9 | Apr 2025 | ✅ |

- **Numbers:** 48,068 sold in the top 10, typical price \$27.80, rated 4.85.
- **The listing to start with:** [HTMCK USB Cat Water Fountain](https://www.aliexpress.com/item/...), the white fountain, \$8.19, ships from China in 7–18 days for \$1.99. AliExpress shows \$2.45 first: that is the pack of 6 filters.
- **New listings selling:** 3. [HTMCK USB Cat Water Fountain](https://www.aliexpress.com/item/...) 13,790 sold since 22 Sep 2026.
- **Sellers:** 53 of 60 listings already have 100+ sold. That is why it is a maybe.
- **Reviews:** 79 of 1,488 are 3 stars, none 1 or 2 stars.
- **Your edge:** few complaints: "it came broken in one part, and it's super small".
- **Your numbers:** \$10.18 delivered → sell at \$30.54 or more.

## 3. no-pull dog harness 🟡 Maybe

(the same as section 2: the table, then the seven lines)

**Not checked here:** your ad costs, shipping to other countries, patents and trademarks, and product safety rules. Check them before you spend on ads.

Next: say **"track the top 10 hanging door cat toy listings every morning"** and I'll watch their prices and stock for you.

These numbers are for shoppers in the US. Say "for the UK" and I'll run the same research there.

Calls left this month: 974 of 1,000.
```

**Best pick** names the best pick, its verdict, its `top_10.sold`, and its strongest signs in one sentence (new listings selling, room, rating). When no idea is 🟢 or 🟡, the line reads "**No idea passed.** The closest is ..." and the report still shows everything, so the user sees why.

**What I went through** states the real counts of this run: products read on the lists, ideas screened, listings on page one (the `summary.listings_read` of every screening search, added up), and finalists checked.

**The ideas table** lists every idea screened: the three finalists first, in their final order, then the others by verdict, then `rising.count`, then sold. It keeps these six columns, with the verdict second, so it fits the chat without scrolling sideways. "Sold (top 10)" is `top_10.sold`; "Typical price" is `top_10.median_price` ("none shown" when it is null); "New listings selling" is `rising.count`; "Sellers with sales" is `sellers_with_sales` "of" `listings_read`. Every cell is copied from the idea's own answer.

**The five checks** come under the table and before the reasons, in every report, so the user knows what "passes all five checks" means. Keep the wording of the example, with the numbers from `summary.rules` and the ship-to currency.

- The first line names the numbers chosen and the country: "with the recommended numbers for everyday dropshipping to the UK", "with the stricter numbers for gadgets".
- A number the user set is marked: "**Price:** the typical price is \$10 or more (your number)." A set you adjusted, and a lowest price above the country's floor, get a few words on why.
- With a `price_to`, the Price line gives the range; without one it reads "or more".
- A check the user switched off reads "**Quality:** not checked, as you asked."

**Why each idea got its verdict** has one short line per idea: its `fails` in plain words, or "passes all five checks", followed by its flags.

**Every section starts with the idea's top 10 listings:** its `top_10.listings` in page order, all ten, in the six columns of the example (in the best pick's section under "Who you are up against"). Names are a few words of the title that tell the listings apart, under 45 characters. "Price" is `price` (the regular price) with ¹ when `is_new_shopper_price` is true, and the ¹ note under the table with the price first-time buyers see (`sale_price`); for a pack it reads "\$6.48 for 12 (\$0.54 each)", from the row's `pieces_count` and `price_per_piece`. `price_per_piece` belongs to the price AliExpress shows (`sale_price`): when that is a new-shopper price, or `price_per_piece` is empty, the price of one piece is `price` divided by `pieces_count`. A new-shopper card with no regular price (`price` is empty) reads "none shown ¹". Any other listing with no price reads "none shown". "Sold" is `orders_count`. An ad (`is_sponsored`) gets "(ad)" after its name. "Listed" is the month and year of `listed_date`. "Choice" is ✅ when `is_choice` is true.

**The best pick's section** has, under its table, the four lines of the example: up to three `rising.listings` with their sold count and listed date; the sellers line, which also says how many of the top 10 ship from inside the ship-to country (`is_local_shipping`) with their delivery days, when any do; the listing to start with (from the product page: the variant priced when it is not the one shown first, price, shipping with how fast orders really arrived, returns, store, and "sold out right now" when it is); the reviews line (how many of the product page's `reviews_count` are 1, 2 and 3 stars, from `statistics`).

**Your edge** has up to three complaint themes, each with its count ("17 of 41 low reviews") and one quoted line, then the negative buyer tags with their counts and the low-rated aspects with their percent, when the product has any.

**Your numbers:** the cost is the price of the variant priced (the regular price when its price is a new-shopper price; then add "AliExpress shows \$X to new shoppers only; your repeat orders pay the regular price, so I used that.") plus its shipping. Three times that is the lowest price to sell at. When the listing has a bulk price, add its first step in one sentence ("Buy 5 or more at once and the price drops to \$3.08 each."). When the listing is a pack, the cost is the pack's: say how many pieces it holds. Add ⚠️ Low ticket when three times the cost is under \$15, and ⚠️ Slow shipping when delivery takes more than 20 days.

**A runner-up's section** is the table, then the seven lines of the example. Each line is one line of text, not a list inside a list.

**Every other idea that passes all five checks** (🟢) gets a section after the runners-up, in the order of the ideas table: the table, then **Numbers**, **New listings selling** (the count and up to three listings by name, the ones with the most sold) and **Sellers**, then the line "Page one only. Say "check <idea> in depth" for its product page, shipping, your cost and what buyers complain about." Its screening answer holds all of this: no more calls. In a niche run there is such an idea only when four ideas or more pass, since a 🟢 idea always comes before a 🟡 one: the example's run, with one 🟢, has none. Its section comes after the last runner-up's and before "Not checked here":

```markdown
## 4. pet hair remover roller 🟢 Worth testing

| Listing | Price | Sold | Rating | Listed | Choice |
|---|---|---|---|---|---|
| [Reusable Pet Hair Roller, self-cleaning](https://www.aliexpress.com/item/...) | \$4.35 | 8,120 | 4.8 | Feb 2026 | ✅ |
| [Lint Roller Refills](https://www.aliexpress.com/item/...) | \$5.20 for 10 (\$0.52 each) | 5,004 | 4.7 | Jun 2025 | |

- **Numbers:** 24,310 sold in the top 10, typical price \$4.12, rated 4.8.
- **New listings selling:** 3. [Reusable Pet Hair Roller, self-cleaning](https://www.aliexpress.com/item/...) 8,120 sold since 11 Feb 2026.
- **Sellers:** 31 of the 60 listings on page one have 100+ sold.

Page one only. Say "check pet hair remover roller in depth" for its product page, shipping, your cost and what buyers complain about.
```

**The last lines:** the tracker offer, then the same run for one other country, then the calls left, from the last reply ("Calls remaining on this API's plan").

## When something is in the way

- **No Omkar Cloud tools in this chat.** Answer with the steps to connect and the offer to run the research right after; keep verdicts and numbers for when AliExpress's data is there, since anything said without it is a guess. The user connects Omkar Cloud once: Plugins (in Claude's sidebar) → AliExpress Dropshipping Tools by Omkar Cloud → Connect, and sign in with their Omkar Cloud account (new users can sign up there with Google). There is no API key to paste. When the plugin is connected but the tools are still missing, the user clicks **+** in the chat, opens Plugins, then Connectors, and turns omkar-cloud on. In Claude Code the same sign-in is `claude mcp login plugin:aliexpress-scraper:omkar-cloud`. A free account at https://www.omkar.cloud/tools/aliexpress-scraper-api?utm_source=claude-skill&utm_campaign=aliexpress-product-research includes 1,000 calls a month, enough for about 38 to 50 full reports.
- **A list comes back empty or with a few listings.** The words are too narrow for AliExpress: search a plainer wording of the sub-niche ("cat accessories" for "feline enrichment"), and go on.
- **A search answer has no `summary`.** Send the call once more. If it is still so, tell the user the AliExpress data service did not answer in full for that idea, and go on with the others.
- **`rules` is refused as an unknown parameter.** The service is being updated. Run without it, so on the everyday numbers, and say in the report, above the five checks: "These are the everyday numbers: your own could not be applied this time."
- **A `summary` has a `note`.** Say what it says for that idea (too few listings to judge; or listings with no sold count, as in "No sold counts on the page"), and go on with the others.
- **"Rate limit reached".** The call was refused and not charged. Send the refused calls again, five at most together, and go on without mentioning it in the report.
- **A call fails for another reason** (a 500, a timeout). It is not charged. Send it once more; if it fails again, leave that part out and say which part could not be read.
- **A product page answers "product not found" or "product not available".** The listing is gone (not charged): take the next best seller of that idea's top 10 rated 4.7 or more.
- **The user wants it fast, or has under 30 calls left:** two lists (the niche and one sub-niche), five ideas, one finalist: 2 + 5 + 2 = 9 calls (up to 11). Say that this was the short run.
- **The user asks for sales a month or profit.** AliExpress shows neither. Say what the numbers here are: AliExpress's own all-time sold counts, and the cost per unit delivered; ad costs are not known.
- **The plan's calls are used up.** Say so, with the renewal date from the reply, and point to https://www.omkar.cloud/tools/aliexpress-scraper-api/pricing?utm_source=claude-skill&utm_campaign=aliexpress-product-research.
