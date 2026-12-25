---
name: aliexpress-product-research
description: Find products worth dropshipping from AliExpress, on live AliExpress data. Takes a niche ("find me a product to dropship in pet supplies") or the user's own ideas ("is a cat water fountain worth dropshipping?"). Reads about 240 best sellers in the niche for ten product ideas, judges each from page one of AliExpress (its sold counts, new listings selling, sellers already selling it, typical price and rating), then checks the three best in depth (product page, cost, second search, complaints). Reports a ranked table with a worth testing, maybe or skip verdict, a best pick, two runners-up and the top 10 listings of every idea that passes. Use for dropshipping product research, winning products, niche checks, "what should I dropship" and "is this worth dropshipping". First asks which country the customers are in (recommending the user's own), then which numbers to judge by. 64 ship-to countries. Runs on the Omkar Cloud connector. When its tools are missing, load this skill anyway and give its steps to connect.
---

# AliExpress Product Research

Answers "what should I dropship from AliExpress?" with numbers from AliExpress itself, in three passes:

1. **Wide.** Read about 240 best sellers in the niche and pick ten product ideas.
2. **Screen.** One search per idea. The answer carries a `summary`: what the top 10 listings have sold, the five checks dropshippers use to accept or drop an idea, and a verdict.
3. **Deep.** One `/aliexpress/v2/niche` call for each of the three best ideas: the product page of the listing to start with, the cost per unit delivered, a second search, what buyers complain about in its 1 to 3 star reviews, and what the sellers of its new shared listings sold themselves.

Live data comes from the Omkar Cloud AliExpress Scraper (API `aliexpress-scraper-api`), through the `call_api` tool of the Omkar Cloud MCP server. The API does the counting, the picking and the judging: every number and verdict in the report is read from its answers, never worked out by hand. It picks the listing to start with, picks the variant to price, adds up the cost and counts the complaints: copy what it answers. "Sold" is AliExpress's own sold count of a listing, all time (not a month).

This skill needs no code and saves no files. The report is shown in the chat. When the user asks for a file, save the report as `aliexpress-product-research-<idea-or-niche>-YYYY-MM-DD.md`.

## Steps

**First, ask which country and which numbers**, as in "Asking the country and the numbers". At most two questions, one after the other: the ship-to country first, then the numbers for that country.

**The user named a niche** ("pet supplies", "kitchen"):

1. Find ten ideas, as in "Finding ideas in a niche" (4 calls, sent together).
2. Screen each idea with the chosen numbers, as in "Screening an idea" (10 calls, sent together).
3. Put the ideas in order, as in "Choosing the finalists". The first three are the finalists.
4. Check each finalist, as in "Checking a finalist" (3 calls, one per finalist, sent together).
5. Choose the best pick among the finalists, as in "Choosing the best pick".
6. Show the report, as in "The report". Every idea that passes all five checks (🟢) gets its own section with its top 10 listings, not only the finalists.

That is **17 calls**: 4 lists, 10 screening searches and 3 finalist checks. A finalist whose listing is gone, or belongs to a seller with almost no sales of his own, takes 1 more call (see "A part that could not be read"), so a run can reach 20.

**The user gave several ideas** (2 to 10): screen them all (one call each), then steps 3 to 6. With two or three ideas, all of them are finalists, except one whose page shows other products.

**The user gave one idea** ("is a cat water fountain worth dropshipping?"): follow "Checking one idea" (5 or 6 calls).

**The user asks to check an idea in depth** after a report ("check the car seat gap organizer in depth"): check it as in "Checking a finalist", **1 call**, with this chat's numbers and the `summary.start_listing.id`, `summary.verdict` and `summary.rising.check` of its screening answer, and show its section as a runner-up's. An idea this chat has not screened yet is screened first, as in "Screening an idea" (1 more call).

**The user changes the numbers after a report** ("now with a price from 10 dollars", "at least 50,000 sold"): screen the same ideas again with the new numbers (10 calls), then steps 3 to 6 (3 calls). The lists are not read again. The finalists are checked again, also the ones checked before: the listing to start with and the second search both depend on the numbers.

**The user asks for another country after a report** ("for the UK", "ship to Germany"): run the same research again for that country, from the first step, without a question. Each country has its own page one, prices and shipping (a listing's sold count is the same in every country, but other listings lead the page), so a niche's lists are read again and ten ideas picked from them; the user's own ideas are screened again as given. This chat's numbers are worked out again for it, as in "Setting the numbers": the same choice (recommended, stricter, looser), with that country's sold numbers and lowest price, and the user's own numbers kept, a price turned into its currency.

**Nothing given:** ask for a niche or a product idea.

Once the last open question is answered (the numbers, when both are asked: the country answer alone starts nothing but the numbers question), find, check and report in the same turn, so that answer ends with the report. Send calls that do not depend on each other together, in one step: the report comes much sooner. The API takes 20 calls a second, so the four lists go in one step, the ten searches in one step and the three finalist checks in one step.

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
2. **Stricter.** The same set with `top_10_sold` doubled, `max_sellers:30` and `rising_listings:4`: "Fewer ideas pass; the ones that do are safer bets."
3. **Looser.** The same set with `top_10_sold` halved, `max_sellers:50` and `rising_listings:1`: "More ideas pass; good for a first small test."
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
| `rising_listings`, `rising_sold`, `rising_months` | Rising: this many listings, added in the last `rising_months` months, have `rising_sold` or more sold each | 2, 1000 (500 outside the US), 12 |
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

Stricter and Looser change these as said in "Choosing the numbers". Outside the US, halve every `top_10_sold` and `rising_sold` you send, because the API halves its own numbers there: an everyday run for the UK, stricter, sends `top_10_sold:20000,max_sellers:30,rising_listings:4`.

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
    "summary.verdict", "summary.fails", "summary.note", "summary.is_mixed_page", "summary.listings_read",
    "summary.top_10", "summary.rising", "summary.sellers_with_sales", "summary.start_listing", "summary.rules",
    "results.id", "results.is_sponsored",
    "results.pricing.pieces_count", "results.pricing.price_per_piece",
    "results.ship_from", "results.is_local_shipping", "results.min_delivery_days", "results.max_delivery_days"
  ],
  "max_items": 10
}
```

Leave `rules` out when the set has nothing to send. What the summary holds:

| Field | What it is |
|---|---|
| `verdict` | `worth_testing` (🟢 Worth testing), `maybe` (🟡 Maybe), `skip` (🔴 Skip) or `not_judged` (⚪ Not judged: page one shows other products, see "A page of other products") |
| `fails` | The checks the idea fails, each with its number and what it needs. Empty when it passes all five |
| `top_10.sold` | Sold (top 10): the sold counts of the first ten listings, added up. "10,000+ sold" counts as 10,000, so it is a floor. Two listings that share one sold count (see "Shared listings") are counted once. `null` when the page showed no sold counts (see "No sold counts on the page") |
| `top_10.median_price` | The typical price: the middle price of the top 10. For a new-shopper price (a first-order price only new buyers get) it counts the listing's regular price instead |
| `top_10.median_rating` | The typical rating |
| `top_10.new_shopper_prices` | How many of the top 10 show a new-shopper price |
| `top_10.choice` | How many of the top 10 are AliExpress Choice |
| `top_10.shared`, `top_10.on_topic` | How many of the top 10 are shared listings, and how many have a title about the idea |
| `top_10.listings` | The top 10 in page order: `id`, `title`, `link`, `price` (the regular price), `sale_price` (the price shown), `is_new_shopper_price`, `orders_count`, `rating`, `is_choice`, `listed_date`, `is_shared_listing`, `same_pool_as` (the `id` of the row above it that shows the same sold count of the same sellers, else `null`) and `is_on_topic` |
| `rising` | New listings selling. `count`: the new products that sell by a count of their own (a product listed twice counts once). `shared_count`: the other new products, whose listings are all shared. `since` (the start date) and up to ten `listings` of both kinds, most sold first, each with `is_shared_listing` and `same_pool_as` (the `id` of the listing in this list it is counted with, else `null`). `check`: a text to pass to the finalist check, or `null` (see "Shared listings") |
| `is_mixed_page` | `true` when page one shows other products for these words (see "A page of other products") |
| `sellers_with_sales` | Listings on page one with `sellers_sold` (100) or more sold |
| `start_listing` | The listing to start with, picked by the API: its `id`, its `position` in `top_10.listings` (1 is the first row) and `why` it was picked. Of the top 10 that are not ads, it is the one with the most sold among those rated `rating` (4.7) or more by 10 or more reviews whose `price` is inside the run's price range; else the most sold rated that well; else the most sold. Never pick another one yourself. `null` when the page has no listing |
| `listings_read` | Listings on page one (up to 60) |
| `rules` | The numbers the idea was judged by, yours and the API's own |
| `note` | Set when the page cannot be judged in full (too few listings, cards with no sold count, or other products on the page) |

`results` holds the first ten listings of the page, the same ten as `top_10.listings`, in the same order: match them by `id`. They add what the summary does not say:

| Field | What it is |
|---|---|
| `is_sponsored` | True for an ad: the listing paid for its place in the top 10 |
| `pricing.pieces_count`, `pricing.price_per_piece` | Set on a pack: the listing's price buys `pieces_count` pieces, at `price_per_piece` each. A pack of 26 at \$7.64 is \$0.29 a piece, not a \$7.64 product |
| `ship_from`, `is_local_shipping`, `min_delivery_days`, `max_delivery_days` | Where the listing ships from (a country code), whether that is inside the ship-to country, and the delivery days AliExpress shows on the card. Empty on some cards |

The reply's `promotion.ends_at` is set while AliExpress runs a sale. Then add one line under the ideas table: "AliExpress is running a sale until 3 January: the prices here are sale prices."

**The five checks** behind the verdict:

| Check | In plain words | Passes when |
|---|---|---|
| Demand | Enough buyers | The top 10 have `top_10_sold` or more sold |
| Rising | Still taking off | `rising_listings` or more listings added in the last `rising_months` months have `rising_sold` or more sold each, by their own count: a shared listing is not counted (see "Shared listings") |
| Room | Not every seller has it yet | Fewer than `max_sellers` of the listings on page one have `sellers_sold` or more sold |
| Price | A price that leaves room | The typical price is `price_from` or more (and not over `price_to`, when set) |
| Quality | Buyers like it | The typical rating is `rating` or more |

All five pass: 🟢. Four pass, Demand among them: 🟡. Anything else: 🔴.

**Shared listings.** AliExpress lets several sellers sell one product from a shared listing. Each seller's copy shows the sold count, the rating and the reviews of all of them together, next to the date that seller's copy was added. So a copy added last month can show 13,000 sold while its seller sold 2. The API marks these listings (`is_shared_listing`) and handles them:

- **Sold (top 10)** counts two copies that show the same sold count once. `same_pool_as` names the row a copy is counted with.
- **New listings selling** (`rising.count`) counts new products with a listing that is not shared: its sold count is its own. A listing and its shared copy are one product and count once. `rising.shared_count` says how many more new products have shared listings only, and a failed Rising check says so in `fails`.
- What a shared listing's own seller sold is on its product page only. The finalist check reads it: when `rising.check` is not `null`, pass it to that call as `rising` (see "Checking a finalist"). It is `null` when there is nothing to find out, or when it could not change the verdict.

In the report a shared listing is never called a new listing that sells, unless the finalist check read its seller's own sales.

**A page of other products.** Some words bring up a page of other things: "ceramic cat water fountain" showed hair trimmers and phone cables, with 865,000 sold between them. The API counts how many of the top 10 titles are about the idea (`top_10.on_topic`: a title that holds half of the idea's words or more). With fewer than 5, `is_mixed_page` is `true`, the `verdict` is `not_judged` and the `note` says so. Then:

- The idea's verdict reads "⚪ Not judged", and its "Sold (top 10)", "Typical price", "New listings selling" and "Sellers with sales" cells read "other products". Its reason is "page one shows other products for these words (2 of the top 10 are about it); try a more exact name". Never show its numbers as the idea's, and never call it a skip.
- It is never a finalist, and it gets no section: with fewer than three judged ideas the run has fewer finalists. No finalist call is sent for it, unless the user asks to check it in depth.
- Offer the more exact name in its reason line when one is plain ("say 'check heavy duty dog tie out cable'"). Screen it only when the user asks: no call is added to the run.
- `is_mixed_page` is raised on pages in English. With `language` sent it is `null`: read the titles yourself, as the ⚠️ Mixed page flag says.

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
| ⚠️ Mixed page | `is_mixed_page` is not `true`, and still fewer than 6 of the top 10 titles are this kind of product when you read them (jigsaw puzzles with a cat on them for "cat puzzle box toy"): the numbers belong partly to other products |
| ⚠️ New-shopper prices | 6 or more of the top 10 show a new-shopper price (`top_10.new_shopper_prices`) |
| ⚠️ Packs | 5 or more of the top 10 are packs (`pricing.pieces_count` set): the typical price is the price of a pack, not of one piece |
| ⚠️ Ads on top | 3 or more of the top 10 are ads (`is_sponsored`): part of the top 10 paid for its place |
| ⚠️ Local stock | 5 or more of the top 10 ship from inside the ship-to country (`is_local_shipping`): buyers get it in days, so a listing that ships from abroad starts behind |
| ⚠️ Low ticket | Finalists only: the finalist's `cost.is_low_ticket` is true (three times the delivered cost is under `cost.low_ticket_under`: \$15, or about that in the ship-to currency) |
| ⚠️ Slow shipping | Finalists only: the finalist's `cost.is_slow_shipping` is true (the listing to start with takes more than 20 days) |

## Choosing the finalists

Order the ideas by:

1. the verdict (🟢, then 🟡, then 🔴; an idea that is not judged comes last);
2. among ideas with the same verdict, the ones whose `rising.check` is not `null` first: the finalist check can lift their verdict;
3. `rising.count`;
4. `top_10.sold`.

An idea with ⚠️ Seasonal or ⚠️ Mixed page goes after the others with its verdict: a seasonal product is a poor first product. The first three are the finalists; an idea whose page shows other products (`not_judged`) is never one.

## Checking a finalist

One call per finalist, the three sent together. The call reads the product page of the listing to start with, its 1 to 3 star reviews, a second search and the product pages of the new shared listings at the same time, and answers them picked, added up and counted.

```json
{
  "api": "aliexpress-scraper-api",
  "endpoint": "/aliexpress/v2/niche",
  "params": {
    "query": "no pull dog harness",
    "product": "3256806663780528",
    "verdict": "maybe",
    "rising": "own:1,needs:1,then:worth_testing,ids:3256812807722302-3256811467767289-3256810520396858-3256811438510586",
    "second_query": "anti pull dog harness",
    "country_code": "US",
    "rules": "top_10_sold:20000"
  },
  "max_items": 100
}
```

`rising` is in the call only when the finalist's `summary.rising.check` is not `null`.

| Param | What to send |
|---|---|
| `query` | The idea, in the words it was screened with |
| `product` | The finalist's `summary.start_listing.id`, copied from its screening answer. Always send it. AliExpress returns a slightly different page one on each read: with `product` the call opens the listing of the page you judged; without it the call reads page one again and may open another listing |
| `verdict` | The finalist's `summary.verdict`, as its screening answer wrote it: `worth_testing`, `maybe`, `skip` or `not_judged` |
| `rising` | The finalist's `summary.rising.check`, copied letter for letter. Leave it out when it is `null`. It names the new shared listings to open (five at most) and what page one already settled. It can end with `same:` parts, which name ids that are one product: copy them too. Never write it yourself |
| `second_query` | The same product under the next most common name a shopper would type ("anti pull dog harness" for "no pull dog harness", "pet drinking fountain" for "cat water fountain", "cat scratching pad" for "sisal cat scratcher"). Another name for it, not the same words in another order: AliExpress answers those with the very same page. Keep to plain words shoppers really use, and to the same product: not a narrower version of it, and not a neighbouring product (a scratching post is not a scratching pad) |
| `country_code` | The same as on the screening search |
| `rules` | The text you sent as `rules` on the screening search, unchanged (not the answer's `summary.rules`, which lists every number). Leave it out when that search sent none |
| `currency`, `language`, `ship_from`, `local_shipping` | Only when the run sends them on its searches: the same values |

Send no `fields`. `max_items` 100 keeps every review the call read in the answer (left out, the list stops at 20). When a reply says that fewer reviews are shown than there are, go on with the ones shown: the counts in `reviews.complaints` are made from all of them. Never call again for more.

What it answers:

| Field | What it is |
|---|---|
| `product` | The product page of the listing: `title`, `link`, `reviews_count`, `is_in_stock`, `return_policy` ("Free returns within 90 days"), `orders_count`, `total_orders_count`, `orders_label` (the sold line as AliExpress writes it: "This seller: 700+ sales | Total sales: 900+"), `is_shared_listing`, `has_few_own_sales` (true on a shared listing whose seller sold fewer than 100 himself), and `store`: its `name`, `opened_date` and `orders_180_days_count` (what the store sold in the last 180 days, a floor; `null` on some stores) |
| `product.variant` | The variant to price, picked by the API: its `label`, `is_shown_first` (true when it is the variant AliExpress shows first) and `stock` (pieces left of it, when the page says) |
| `product.shown_first` | The variant AliExpress shows first: its `label`, `sale_price`, `is_available`, and `is_spare_part` (true when it is a part of the product and not the product: a pack of filters on a fountain's listing, a strap on a watch's) |
| `product.shipping` | The shipping option AliExpress selected for the country, else the cheapest: `ship_from`, `min_delivery_days`, `max_delivery_days` and `arrival_summary` ("81.0% orders arrive in ≤ 14 days": how fast orders really arrived; `null` on some listings). `null` when the page shows no shipping to the country |
| `cost` | What one unit costs, added up by the API: `price` (the regular price of the variant priced, never a new-shopper price), `new_shopper_price` (set only when AliExpress shows first-time buyers a lower price), `shipping` (0 when shipping is free), `total` (`price` plus `shipping`: the cost of one unit delivered), `sell_at` (three times `total`: the lowest price to sell at), `bulk_price` (its `min_quantity` and `price`: what one unit costs when a few are bought at once; `null` on most listings), `is_low_ticket`, `low_ticket_under`, `is_slow_shipping`, and `note` (why a figure is `null`) |
| `reviews.low_star` | `total`: how many 1 to 3 star reviews the product has, added up by the API from `one_star`, `two_star` and `three_star`. `null` when the page showed no star split: that is "not shown", never 0. Read the three as one group: on many listings AliExpress itself reports 0 one star and 0 two star ratings and puts every low rating under three stars. `read`: how many reviews of each star level the call read (the first page of each, 20 at most; AliExpress often lists fewer reviews than it counts). `errors`: the star levels whose page could not be read, else `null` |
| `reviews.complaints` | What buyers complain about: `tags`, `aspects`, `themes` and `reviews_with_text` (see "The complaints") |
| `reviews.low_star_reviews` | The reviews read, 1 star first: `rating`, `country`, `date`, `text` (in English when AliExpress translates it) and `follow_up` (what the buyer added after using the product for a while) |
| `second_search` | The `summary` of the second search, without its listings: `query`, `verdict`, `fails`, `top_10.sold`, `note` |
| `holds` | `true` when the second search judges the idea as well as the idea's verdict (`checked_verdict` when it is set, else the screening's), or better. `false` when it judges it worse. `null` when the second search could not be read, when it is a skip on a page that could not be fully judged (too few listings, or listings with no sold count), or when its page shows other products (`second_search.verdict` is `not_judged`) |
| `rising_check` | Set when you sent `rising`: the Rising check, judged by what the sellers sold themselves. `own`: new products page one showed selling. `checked`: shared listings whose seller's own sales were read on their product page. `selling`: how many products among those have a seller who sold `sold_needed` (1,000) or more himself (two copies of one product count once). `not_checked`: the ones whose seller's own sales were not read (a page that was slow, more than five, or a page that does not show them). `count`: `own` plus `selling`, the new listings that really sell. `listings_needed`: how many new listings the Rising check asks for in all (2): the number the report writes after "needs". `needs`: how many of the shared ones had to sell for the check to pass, never written in the report. `passed`. And `listings`: each with `title`, `link`, `orders_count` (its seller's own sales, `null` when the page does not show them), `total_orders_count` (all its sellers'), `orders_label` (the line as AliExpress writes it), `is_selling`, `same_pool_as` (the `id` of the listing in this list that is the same product, else `null`) and `error` |
| `checked_verdict` | The idea's verdict after that check: a better one than `verdict` when enough of the shared listings sell by their own count, else the same. `null` when nothing was checked |

The answer's own `verdict` is the one you sent, and its `start_listing` only repeats the `product` you sent. When `checked_verdict` is set, it is the idea's verdict from here on (see "The checked verdict"). `product.id` and `product.link` can be written in the other id form of the same listing (1005... for the 3256... you sent): it is the listing you named, not another one. In the report the listing keeps the link of its row in the top-10 table, not `product.link`.

**Copy, never work out.** The API has picked the listing and the variant, added up the cost and counted the complaints. Never pick another listing or variant, and never add, multiply or count yourself. What is left to you:

- **The variant priced.** When `product.variant.is_shown_first` is true, say nothing about variants. When it is false, name the variant by `product.variant.label` ("the white fountain") and say why, from `product.shown_first`: when its `is_spare_part` is true, "AliExpress shows \$2.45 first: that is the pack of 6 filters" (its `sale_price` and its `label`); when its `is_available` is false, "the variant AliExpress shows first, the grey one, is sold out".
- **Price:** `cost.price`. When `cost.new_shopper_price` is set, mark the price "(new shoppers see \$X)". When `cost.price` is `null`, AliExpress shows this variant with a new-shopper price only: write "regular price not shown", and no cost. The search page can show another price for the same listing: when the listing's `price` in the top-10 table is not `cost.price`, add "(\$5.59 on the search page)". The cost uses the product page's price.
- **Shipping:** `cost.shipping` ("free" when it is 0), with `product.shipping.ship_from`, `min_delivery_days`–`max_delivery_days`, and `arrival_summary` when it has one, reworded with the percent as a whole number ("81% of orders arrive within 14 days"). When `product.shipping` is `null`, write "AliExpress showed no shipping to the US for this listing": `cost.total` and `cost.sell_at` are then `null`, and no cost is shown.
- **Pack:** look at the listing's row in the screening answer (the `results` row whose `id` is `summary.start_listing.id`). When its `pricing.pieces_count` is set and `product.variant.is_shown_first` is true, the price buys that many pieces: say so. (`cost.pack` holds the same, but only in a call sent without `product`.)
- **Shared listing:** when `product.is_shared_listing` is true, several sellers sell this product: `product.orders_count` is this seller's sales, `product.total_orders_count` everyone's. Say so. Both are floors where `product.orders_label` writes a "+" ("700+ sales" is 700, "10,000+" is 10000): keep the "+" of the label in the report ("700+ sales by this seller, 900+ in all"), and write a count without one as it is ("133 sales by this seller"). When `product.orders_count` is `null` on a shared listing, write "AliExpress does not show what this seller sold". The sold count of its row in the top-10 table is then every seller's too, and its listed date is the day this seller's copy was added, not the day the product started to sell. So where the report names this listing under **New listings selling**, write "12,046 sold by all its sellers (this seller's listing was added on 23 Sep 2026)" in place of "12,046 sold since 23 Sep 2026" (when the call read its seller's own sales in `rising_check.listings`, quote those, as in "The checked verdict"). When `product.has_few_own_sales` is true, add: "This seller has sold only 4 of them, so order a sample before you rely on this listing." Leave the store out of a shared listing's line (no "Sold by ..."): its product page names a store that holds shared listings, the same one on most of them, not a seller a buyer would recognise. On a listing that is not shared, leave `product.orders_count` out: the top-10 table has the listing's sold count, and the product page can show another one.
- **Stock:** when `product.variant.stock` is under 10 and `product.is_in_stock` is true, add "only 4 left of this variant" to the listing's line, and add to "Your numbers": "This is the price of a variant with only 4 left: check the price of the one you will sell."
- **Sold out:** when `product.is_in_stock` is false, say "sold out right now" on the listing's line, and name as the one to look at the row with the most `orders_count` among the other rows of the idea's `top_10.listings` that are not ads. No second call.
- **Reviews:** `reviews.low_star.total` out of `product.reviews_count`: "64 of 985 reviews are 1 to 3 stars". Never split it into 1, 2 and 3 stars, and never write "no 1 star reviews". When `reviews.low_star.total` is `null`, write "AliExpress does not show how many of its reviews are 1 to 3 stars": never 0, never "none". Do not use `reviews.statistics.total_reviews` as the total: on some listings it is lower than the star counts added up.

### The checked verdict

Page one cannot tell what the seller of a shared listing sold himself, so the screening leaves new shared listings out of **New listings selling**. A finalist sent with `rising` comes back with `rising_check` and `checked_verdict`, read from those listings' product pages. Copy them:

- **The verdict.** When `checked_verdict` is set, it is the finalist's verdict everywhere in the report: the ideas table, its section title, the Best pick line and "Choosing the best pick". When it differs from the verdict of the screening, its reason line says why in one sentence: "page one showed 1 new listing with 1,000+ sold; I opened the 3 shared listings and 2 of them sold 1,000+ by their own seller, so Rising passes" (`rising_check.own`, `checked` and `selling`). A finalist lifted from 🔴 to 🟡 still fails one other check: that fail of the screening stays in the line, before this sentence. When it is the same, the reason line keeps the fails of the screening, with the Rising fail written from the check, the total first and then where it comes from, so no listing reads as counted twice: "fails Rising (1 new listing with 1,000+ sold, needs 2: none on page one, and 1 of the 3 shared listings I opened sold 1,000+ by its own seller)", from `rising_check.count`, `listings_needed`, `own`, `selling` and `checked`. When `selling` is 0: "fails Rising (1 new listing with 1,000+ sold, needs 2; I opened the 4 shared listings and none sold 1,000+ by its own seller)".
- **New listings selling**, in the table and in the finalist's section, is `rising_check.count`, and the line says what was checked, with `rising_check.listings_needed` after "needs": "**New listings selling:** 1 (needs 2). Page one shows none with 1,000+ sold of its own; of the 5 shared listings I opened, 1 sold 1,000+ by its own seller." Name that listing with its `orders_label` in plain words ("1,000+ sold by this seller, 2,000+ by all its sellers"). The call opens five shared listings at most: when the screening's `rising.shared_count` is more than 5, write "I opened 5 of the 7 new shared listings" (the second number is `rising.shared_count`) in place of "the 5 shared listings I opened". When `rising_check.not_checked` is not 0, say why from the lines of `rising_check.listings`, since it counts two kinds. A line with an `error` was not read: add "(1 could not be read in time)", with the number of lines that have an `error`. A line whose `is_selling` is `null` and that has no `error` was read: it is written "its seller's own sales are not shown" ("for 1, its seller's own sales are not shown"), not "could not be read in time".
- **One product, several listings.** The API counts a product once. A line of `rising.listings` or `rising_check.listings` whose `same_pool_as` is not `null` is another listing of the product of that `id`: never name it as one more new listing selling.
- **The second search was not checked this way.** `holds` compares the second search with `checked_verdict` when it is set. The second search itself is judged from page one only: when `checked_verdict` is better than `verdict`, add to the Second search line: "This search was judged from page one only, without opening its shared listings."
- **Numbers to quote** are `orders_count` (the seller's own) for a listing in `rising_check.listings`, never the sold count of its card.
- A finalist sent without `rising` has `rising_check` `null`: its **New listings selling** is `rising.count`, and the line names only listings of `rising.listings` whose `is_shared_listing` is not true. When `rising.shared_count` is not 0, add "(4 more are shared listings, not counted)".

### The complaints

`reviews.complaints` holds three kinds of complaint. Show them in this order, the strongest first:

1. **`tags`:** the complaints buyers picked on AliExpress, each a `text` with AliExpress's own `count` over all the product's reviews ("incorrect sizing.", 29). The strongest sign a product has. Most products have none.
2. **`aspects`:** a side of the product that 10 percent or more of its buyers rated badly: `name`, `value` and `percent` ("Durability: 12% rate it Poor"). Most products have none.
3. **`themes`:** the low-star reviews the call read, counted by the words they use. Each theme has a `name` (one of 13, such as "Size or fit", "Broke or came apart", "Weak or poor quality"), `reviews` (how many of the reviews read mention it) and one `quote`, the most mentioned theme first. The API never quotes a sentence that praises and never quotes one sentence under two themes, so a `quote` can be `null`. `reviews_with_text` is how many of the reviews read have a text: the counts were made from those. It is the number to write after "of", never the `read` counts added up.

The themes are word counts, not a reading of the reviews: a review can be in several themes, and a mention is not always a complaint. So:

- Write a theme with its count of the reviews read: "**Size or fit** (mentioned in 21 of 42 low-star reviews)", from `reviews` and `reviews_with_text`. Never write it as a share of all buyers.
- Copy `name` and `reviews`. Never count the reviews yourself, rename a theme, merge two themes or add one of your own.
- A `quote` is one sentence the API picked by a word. Read it before you use it. When it is `null`, or praise ("Works well and perfect size"), or the same sentence an earlier theme already shows, quote in its place one line from `reviews.low_star_reviews` (a `text` or a `follow_up`) that complains about that theme. When no review read complains about it, leave the theme out.
- Show three themes at most, in the order given.
- When there is no tag and no aspect, and `reviews_with_text` is under 10, there is little to go by: "Your edge" starts with "few complaints", never "no complaints". The same when no tag, no aspect and no theme is left. A `reviews.low_star.total` of `null` or 0 never means the product has no complaints.

### A part that could not be read

One page that fails does not fail the call: the call still answers, and the block of that page holds `error` in place of its fields. The call was charged, so do not send it again for a failed block, except for a listing that is gone. Never fill the missing part from memory or by an estimate: the report says which part could not be read.

- **`product.error` says "product not found" or "product not available"** (or the whole call fails with it, which is not charged): the listing is gone. Send the call once more without `product` and without `rising`, one time only (1 more call). The API then reads page one itself and opens the next listing that is still there: `start_listing` names it (`title`, `link`, `price`, `orders_count`) and lists the ones `passed_over`. Its `verdict`, its `search` block and a `rising_check` and `checked_verdict` of its own come from a second read of page one: leave them, the idea keeps the verdict, the numbers and the top 10 of its screening answer. In this answer `cost.pack` is set for a pack (`pieces_count`). **When the first call answered** (its `product` held the `error`), send the second one without `second_query` too: read `start_listing`, `product`, `cost` and `reviews` from the second answer, and keep `second_search`, `holds`, `rising_check` and `checked_verdict` from the first, which were judged against the verdict the idea keeps. **When the whole first call failed**, there is no first answer: send the second call with `second_query`, read `second_search` and `holds` from it too, and report the finalist as one sent without `rising`. That `holds` was judged against the second answer's own verdict (its `checked_verdict` when set, else its `verdict`): when that is not the verdict the idea keeps, `holds` counts as `null`. When the second answer's `product` has an `error` too, read it as "`product.error` says anything else" below says.
- **`product.has_few_own_sales` is true** (a shared listing whose seller sold fewer than 100 himself): it is a weak listing to start with. Send the call once more without `product`, without `rising` and without `second_query`, one time only (1 more call). The API then reads page one itself, passes such a listing over and opens the next best one, three at most: `start_listing` names the one it kept and lists the ones `passed_over`. When this second answer's `product.has_few_own_sales` is not true, read `start_listing`, `product`, `cost` and `reviews` from it, and keep `second_search`, `holds`, `rising_check` and `checked_verdict` from the first answer. As with a listing that is gone, leave the second answer's `verdict`, its `search` block and any `rising_check` and `checked_verdict` of its own: the idea keeps the verdict, the numbers and the top 10 of its screening answer. When the second answer's `product.has_few_own_sales` is true too, or it holds a `product.error`, keep the first answer whole, with its "order a sample" line. Do this for a finalist only, never for a listing opened by the Rising check.
- **`product.error` says anything else:** `cost` is `null`. The listing's line names the listing from the screening answer (the row of `top_10.listings` at `summary.start_listing.position`) and says "its product page could not be read just now, so shipping, returns, the store and your cost are missing". "Your numbers" says the same in place of a cost, and the idea gets no ⚠️ Low ticket or ⚠️ Slow shipping flag.
- **`reviews.error`:** the Reviews line and "Your edge" read "the reviews could not be read just now".
- **`reviews.low_star.errors` is not `null`:** it names the star levels whose page failed (`one_star`, `two_star`, `three_star`). The complaints stand, from the pages that were read: add "(one page of its low-star reviews could not be read)".
- **`second_search.error`:** the Second search line reads "could not be read just now", and `holds` is `null`.
- **`second_search.verdict` is `not_judged`:** page one of the second wording shows other products. The Second search line reads "not judged: AliExpress shows other products for these words", and `holds` is `null`.
- **A listing of `rising_check.listings` has an `error`:** it was not read. It is not counted, and the line says how many were not ("1 could not be read in time"). Do not call again for it.
- **`second_search.top_10.sold` is `null`:** AliExpress showed no sold counts on that page (see "No sold counts on the page"). The Second search line reads "not judged: AliExpress showed no sold counts on this page", whatever its `verdict` says, and `holds` counts as `null`.
- **The finalist's `summary.start_listing` is `null`:** its page had no listing, so there is nothing to open. Send no call for it: its section says "AliExpress shows no listing for these words".

## Choosing the best pick

Order the finalists by:

1. the verdict: `checked_verdict` when it is set, else the verdict of the screening;
2. the second search: a finalist whose `holds` is `false` goes after the finalists with the same verdict whose `holds` is `true` or `null`;
3. new listings selling: `rising_check.count` when it is set, else `rising.count`;
4. `top_10.sold`.

A finalist with ⚠️ Seasonal or ⚠️ Mixed page goes after the others with its verdict. The first is the **best pick**, the other two are the **runners-up**.

## Checking one idea

1. After the questions (the country, then the numbers), **four searches together:** the idea, and three narrower versions you pick (a size, a use, a material, who it is for: "cat water fountain" → "wireless cat water fountain", "stainless steel cat water fountain", "cat water fountain with filter"), each screened as in "Screening an idea". A narrower version often has room where the plain idea is crowded. Read the top 10 titles of each of the four pages for the ⚠️ Mixed page flag: the page of a narrower version often shows the plain product, and then its numbers and its verdict are not that version's.
2. **Check the idea as a finalist** (1 call). Its `second_query` is another wording of the idea, not one of the three narrower versions. When the idea is not 🟢 and a narrower version has a better verdict, check that version too, in the same step (1 more call).
3. **When the idea itself is not judged** (page one shows other products for its words): check the narrower version with the best verdict in its place (still 1 call), and the first line reads "**Ceramic cat water fountain: ⚪ Not judged.** AliExpress shows other products for these words, so I checked 'ceramic pet fountain' instead."
4. **Report** with the ideas table (the idea and its three narrower versions), the idea in full, the better narrower version as a runner-up, and a section for any other version that passes all five checks. The first line answers the question asked, in place of "Best pick": "**Cat water fountain: 🟡 Maybe.**", then the sentence with its numbers.

That is **5 calls**, or 6 when a narrower version is checked too.

## The report

Show the report in the chat, in full. **Every run gets the whole report**: the title and the lines under it, the ideas table, the five checks with their numbers, the reason for each verdict, a section for each finalist with its top-10 table and every line of the example, a section for every other idea that passes all five checks, and the closing lines from "Not checked here" on. Where a part could not be read, the report says so in its place, as in "A part that could not be read" and "When something is in the way". An earlier report in this chat, in another chat or in memory is no reason to shorten this one or to change its headings, and neither is a liking for short answers: that applies to what you say around the report, not to the report. Only a user who asks for a short version in this chat gets one. The short run of "When something is in the way" screens fewer ideas and checks one finalist: its report is whole too. An idea checked in depth after a report (see "Steps") is not a new run: the answer is that idea's section alone, with every line of a runner-up's. Use this layout every time: the first line under the title is "**Best pick: <idea>** <verdict>" (for one idea, the line of "Checking one idea"), and every bullet is one line of text, as in the example. No bullet holds a list of its own, in any section ("The listing to start with" is one line, not a list of price, shipping and returns). Listing names link to the listing on AliExpress (`link`). Prices carry the ship-to country's currency symbol.

```markdown
# AliExpress product research: Pet supplies (ships to the US), 17 December 2026

**Best pick: hanging door cat toy** 🟢 Worth testing
The top 10 listings have sold **50,782**. Three listings added in the last 12 months already sold 1,000+ each, only 36 of the 60 listings on page one have 100+ sold, buyers rate it 4.9, and the idea holds on a second search.

**Runners-up:** cat water fountain 🟡 and no-pull dog harness 🟡.

**What I went through:** 240 products on AliExpress's best-selling pet lists → 10 ideas → 600 listings on page one → 3 finalists checked on the product page, in their low-star reviews and on a second search.

## The ideas

| Idea | Verdict | Sold (top 10) | Typical price | New listings selling | Sellers with sales |
|---|---|---|---|---|---|
| hanging door cat toy | 🟢 Worth testing | 50,782 | \$5.79 | 3 | 36 of 60 |
| cat water fountain | 🟡 Maybe | 48,068 | \$27.80 | 3 | 53 of 60 |
| no-pull dog harness | 🟡 Maybe | 31,420 | \$8.45 | 1 | 34 of 60 |
| interactive cat ball | 🔴 Skip | 270,589 | \$2.49 | 16 | 58 of 60 |
| dog tie out cable | ⚪ Not judged | other products | other products | other products | other products |

**The five checks** every idea goes through, with the recommended numbers for everyday dropshipping to the US:

1. **Demand:** the top 10 listings have 20,000+ sold.
2. **Rising:** 2 or more listings added in the last 12 months have 1,000+ sold each. A shared listing (one product that several sellers sell, each copy showing what all of them sold together) counts only when I opened its page and its own seller sold 1,000+.
3. **Room:** fewer than 40 of the 60 listings on page one have 100+ sold.
4. **Price:** the typical price is \$3 or more (under that, shipping and ads leave nothing; new-shopper prices counted at the regular price).
5. **Quality:** the typical rating is 4.7 or more.

Passes all five: 🟢. Passes four, Demand among them: 🟡. Anything else: 🔴.
Want other numbers? Just say so, for example: "price from 10 dollars, at least 50,000 sold".

**Why each idea got its verdict:**
- **hanging door cat toy**: passes all five checks.
- **cat water fountain**: fails Room (53 of 60 listings have 100+ sold, needs fewer than 40). ⚠️ Electronics.
- **no-pull dog harness**: fails Rising (1 new listing with 1,000+ sold, needs 2; I opened the 4 shared listings and none sold 1,000+ by its own seller), and is weaker on the second search.
- **interactive cat ball**: fails Room (58 of 60 listings have 100+ sold, needs fewer than 40) and Price (\$2.49, needs \$3 or more). ⚠️ Electronics.
- **dog tie out cable**: page one shows other products for these words (2 of the top 10 are about it). Try a more exact name: say "check heavy duty dog tie out cable".

## 1. hanging door cat toy 🟢 Worth testing

### Who you are up against

| Listing | Price | Sold | Rating | Listed | Choice |
|---|---|---|---|---|---|
| [Hanging Door Cat Toy, mouse](https://www.aliexpress.com/item/...) | \$3.42 | 12,743 ² | 4.9 | Mar 2024 | ✅ |
| [Electric Flying Bird Cat Toy](https://www.aliexpress.com/item/...) | \$9.67 ¹ | 11,761 | 4.8 | Sep 2026 | ✅ |
| [Flapping Bird Toy, hanging](https://www.aliexpress.com/item/...) | \$4.89 | 12,046 ² | 4.9 | Sep 2026 | ✅ |
| [Cat Teaser Wand Set](https://www.aliexpress.com/item/...) (ad) | \$6.48 for 12 (\$0.54 each) | 4,310 | 4.7 | Jan 2026 | |

¹ New-shopper price shown on AliExpress (\$1.09 for first-time buyers); the table shows the regular price.
² A listing several sellers share: the count is what all of them sold.

- **New listings selling:** 3 added in the last 12 months have 1,000+ sold. [Electric Flying Bird Cat Toy](https://www.aliexpress.com/item/...) 11,761 sold since 23 Sep 2026; ... (2 more are shared listings, not counted.)
- **Sellers:** 36 of the 60 listings on page one have 100+ sold. 2 of the top 10 ship from inside the US, in 6–13 days.
- **The listing to start with:** [Hanging Door Cat Toy, mouse](https://www.aliexpress.com/item/...), \$3.42, ships from China in 7–18 days for \$1.49 (88% of orders arrive within 15 days). Free returns within 15 days. The listing is shared: 700+ sales by this seller, 10,000+ in all.
- **Reviews:** 36 of 1,388 reviews are 1 to 3 stars.
- **Second search** ("cat door teaser toy"): 46,310 sold in the top 10, 🟢 Worth testing. The idea holds.

### Your edge

Few complaints, from the 9 low-star reviews that have a text:

- **Broke or came apart** (mentioned in 2 of 9 low-star reviews): "It broke very quickly, but it entertained them for a while."
- **Noise** (1 of 9): "A bit noisy."

Make the one that fixes these, and say so in your first photo and your ad.

### Your numbers

At \$3.42 plus \$1.49 shipping, each unit costs you **\$4.91** delivered. Sell at 3x: **\$14.73** or more. Buy 5 or more at once and the price drops to \$3.08 each. ⚠️ Low ticket: sell a 3-pack, or a bigger version.

## 2. cat water fountain 🟡 Maybe

| Listing | Price | Sold | Rating | Listed | Choice |
|---|---|---|---|---|---|
| [HTMCK USB Cat Water Fountain](https://www.aliexpress.com/item/...) | \$8.19 | 13,790 | 4.8 | Sep 2025 | ✅ |
| [Stainless Steel Fountain 2L, filters](https://www.aliexpress.com/item/...) | \$35.99 | 13,308 | 4.9 | Apr 2025 | ✅ |

- **Numbers:** 48,068 sold in the top 10, typical price \$27.80, rated 4.85.
- **The listing to start with:** [HTMCK USB Cat Water Fountain](https://www.aliexpress.com/item/...), the white fountain, \$8.19, ships from China in 7–18 days for \$1.99 (86% of orders arrive within 15 days). AliExpress shows \$2.45 first: that is the pack of 6 filters. Free returns within 15 days. Sold by HTMCK Pet Store (open since June 2022).
- **New listings selling:** 3. [Stainless Steel Fountain 2.2L, window](https://www.aliexpress.com/item/...) 2,091 sold since 25 Feb 2026. (5 more are shared listings, not counted.)
- **Sellers:** 53 of the 60 listings on page one have 100+ sold. That is why it is a maybe.
- **Reviews:** 79 of 1,488 reviews are 1 to 3 stars.
- **Second search** ("pet drinking fountain"): 47,963 sold in the top 10, 🟡 Maybe (fails Room). The idea holds.
- **Your edge:** few complaints. Broke or came apart (mentioned in 1 of 5 low-star reviews): "it came broken in one part, and it's super small".
- **Your numbers:** \$10.18 delivered → sell at \$30.54 or more.

## 3. no-pull dog harness 🟡 Maybe

| Listing | Price | Sold | Rating | Listed | Choice |
|---|---|---|---|---|---|
| [Adjustable No Pull Harness, front clip](https://www.aliexpress.com/item/...) | \$5.59 | 8,070 | 4.7 | Apr 2024 | ✅ |
| [Personalized No Pull Harness Vest](https://www.aliexpress.com/item/...) | \$15.31 | 5,497 | 4.8 | Dec 2019 | |

- **Numbers:** 31,420 sold in the top 10, typical price \$8.45, rated 4.9.
- **The listing to start with:** [Adjustable No Pull Harness, front clip](https://www.aliexpress.com/item/...), \$6.15 (\$5.59 on the search page), ships from China in 10–16 days for \$1.99 (81% of orders arrive within 14 days). Free returns within 90 days. Sold by JTPAWS Pet Store (open since April 2024, 10,000+ sold in the last 180 days).
- **New listings selling:** 1 (needs 2). [Heavy Duty Harness for Large Dogs](https://www.aliexpress.com/item/...) 3,586 sold since 3 Jun 2026. I opened the 4 shared listings: none sold 1,000+ by its own seller (the most: 262). That is why it is a maybe.
- **Sellers:** 34 of the 60 listings on page one have 100+ sold.
- **Reviews:** 64 of 985 reviews are 1 to 3 stars.
- **Second search** ("anti pull dog harness"): 70,308 sold in the top 10, 🔴 Skip (fails Room and Price). The idea is weaker on this search.
- **Your edge:** buyers' own tag on AliExpress: "incorrect sizing." (29 buyers). Size or fit (mentioned in 21 of 42 low-star reviews): "NOT true to size." Weak or poor quality (14 of 42): "Unfortunately, it's not very stable." Broke or came apart (7 of 42): "Broke in a second".
- **Your numbers:** \$8.14 delivered → sell at \$24.42 or more.

**Not checked here:** your ad costs, shipping to other countries, patents and trademarks, and product safety rules. Check them before you spend on ads.

Next: say **"track the top 10 hanging door cat toy listings every morning"** and I'll watch their prices and stock for you.

These numbers are for shoppers in the US. Say "for the UK" and I'll run the same research there.

Calls left this month: 983 of 1,000.
```

**Best pick** names the best pick, its verdict, its `top_10.sold`, and its strongest signs in one sentence (new listings selling, room, rating, holding on the second search). When the best pick is 🟡, no idea passed all five checks: say so before its numbers, and name the check it fails with its number: "**No idea passed all five checks.** This is the closest: it fails Rising (1 new listing with 1,000+ sold, needs 2). Test it small." When no idea is 🟢 or 🟡, the line reads "**No idea passed.** The closest is ..." and the report still shows everything, so the user sees why.

**What I went through** states the real counts of this run: products read on the lists, ideas screened, listings on page one (the `summary.listings_read` of every screening search, added up), and finalists checked.

**The ideas table** lists every idea screened: the three finalists first, in their final order, then the others by verdict, then `rising.count`, then sold. It keeps these six columns, with the verdict second, so it fits the chat without scrolling sideways. "Sold (top 10)" is `top_10.sold`; "Typical price" is `top_10.median_price` ("none shown" when it is null); "New listings selling" is `rising.count`, or the finalist's `rising_check.count` when its check gave one; "Sellers with sales" is `sellers_with_sales` "of" `listings_read`. The verdict of a finalist is its `checked_verdict` when that is set. Every cell is copied from the idea's own answer. An idea that is not judged because its page shows other products has "other products" in its four number cells (see "A page of other products"); one that is not judged for lack of sold counts has "not shown".

**The five checks** come under the table and before the reasons, in every report, so the user knows what "passes all five checks" means. Keep the wording of the example, with the numbers from `summary.rules` and the ship-to currency.

- The first line names the numbers chosen and the country: "with the recommended numbers for everyday dropshipping to the UK", "with the stricter numbers for gadgets".
- A number the user set is marked: "**Price:** the typical price is \$10 or more (your number)." A set you adjusted, and a lowest price above the country's floor, get a few words on why.
- With a `price_to`, the Price line gives the range; without one it reads "or more".
- A check the user switched off reads "**Quality:** not checked, as you asked."

**Why each idea got its verdict** has one short line per idea: its `fails` in plain words, or "passes all five checks", followed by its flags. A Rising fail reads "fails Rising (1 new listing with 1,000+ sold, needs 2)", with the sold number of `summary.rules.rising_sold`; when it names shared listings, "fails Rising (1 new listing with 1,000+ sold, needs 2; 4 more are shared listings, not counted)". A finalist with a `rising_check` says what the check found in their place, as in "The checked verdict", and an idea whose page shows other products gets the line of "A page of other products". A finalist whose `holds` is `false` gets "and is weaker on the second search" after its fails ("but is weaker on the second search" after "passes all five checks").

**Every section starts with the idea's top 10 listings:** its `top_10.listings` in page order, all ten, in the six columns of the example (in the best pick's section under "Who you are up against"). Names are a few words of the title that tell the listings apart, under 45 characters. "Price" is `price` (the regular price) with ¹ when `is_new_shopper_price` is true, and the ¹ note under the table with the price first-time buyers see (`sale_price`); for a pack it reads "\$6.48 for 12 (\$0.54 each)", from the row's `pieces_count` and `price_per_piece`. The count is AliExpress's own label, and on some listings it counts parts (10 pieces on one water fountain: its filters). When the title plainly sells one product, show the price alone with a note under the table ("AliExpress labels this as 10 pieces, \$4.09 each: check what the pieces are"), and do not count the row as a pack for ⚠️ Packs. `price_per_piece` belongs to the price AliExpress shows (`sale_price`): when that is a new-shopper price, or `price_per_piece` is empty, the price of one piece is `price` divided by `pieces_count`. A new-shopper card with no regular price (`price` is empty) reads "none shown ¹". Any other listing with no price reads "none shown". "Sold" is `orders_count`, with ² when the row's `is_shared_listing` is true, and the ² note under the table: "² A listing several sellers share: the count is what all of them sold." A row whose `same_pool_as` is not `null` gets ³ after its count, and the ³ note: "³ The same product as another row here: its count is not added again in Sold (top 10)." So the Sold column can add up to more than "Sold (top 10)". An ad (`is_sponsored`) gets "(ad)" after its name. "Listed" is the month and year of `listed_date`. "Choice" is ✅ when `is_choice` is true.

**The best pick's section** has, under its table, the five lines of the example. Each is one line of text, as in the example, not a list inside a list:

- **New listings selling:** `rising_check.count` when the finalist has a `rising_check`, else `rising.count`, then up to three listings with their sold count and listed date: listings of `rising.listings` that are not shared, and listings of `rising_check.listings` whose `is_selling` is true, with their seller's own count. The line says what was checked, as in "The checked verdict". A shared listing whose seller's sales were not read is never named here as selling.
- **Sellers:** `sellers_with_sales` of `listings_read`. It also says how many of the top 10 ship from inside the ship-to country (`is_local_shipping`) with their delivery days, when any do.
- **The listing to start with:** from the finalist's `/aliexpress/v2/niche` answer, as in "Checking a finalist". Its name and link as in its row of the table (the row at `summary.start_listing.position`; a listing the API opened in its place, as in "A part that could not be read", is named by the `title` and `link` of that second answer's `start_listing`, not by that row); the variant priced, when it is not the one shown first; `cost.price`; shipping with how fast orders really arrived; returns; the store ("Sold by JTPAWS Pet Store (open since April 2024, 10,000+ sold in the last 180 days)", from `product.store`), only when `product.is_shared_listing` is not true; on a shared listing, in its place, the shared line ("The listing is shared: 700+ sales by this seller, 10,000+ in all."); a pack; and "sold out right now" when it is.
- **Reviews:** `reviews.low_star.total` out of `product.reviews_count`, as one group ("64 of 985 reviews are 1 to 3 stars"). "Not shown" when `reviews.low_star.total` is `null`. When `product` could not be read, give the count without "of".
- **Second search:** `second_search.query` in quotes, its `top_10.sold`, its `verdict` as 🟢 Worth testing, 🟡 Maybe or 🔴 Skip with the checks it fails by name (from `second_search.fails`), then "The idea holds." when `holds` is true and "The idea is weaker on this search." when `holds` is false. On a 🔴 finalist, `holds` true reads "This search does not change the skip." in place of "The idea holds.": a skip that holds is still a skip. Keep these sentences word for word. When `second_search.top_10.sold` is the very number of the screening answer's `top_10.sold`, AliExpress answered both wordings with the same top 10: write "AliExpress showed the same top 10 for both wordings, so this is no second opinion." in place of the sentence about `holds`, whatever `holds` says (the same page cannot make the idea weaker either). `holds` then counts as `null`, in "Choosing the best pick" and in the idea's reason line too, and the Best pick sentence does not say that the idea holds on a second search.

**Your edge** shows the finalist's `reviews.complaints`, as in "The complaints", in this order: the buyers' tags with AliExpress's counts, the low-rated aspects with their percent, then up to three themes, each with its count of the reviews read and one quoted line. The first theme says what the count is of ("mentioned in 21 of 42 low-star reviews", the second number is `reviews_with_text`); the next ones read "(14 of 42)". In the best pick's section it is a list under one opening line, and it ends with the sentence "Make the one that fixes these, and say so in your first photo and your ad.":

```markdown
What buyers complain about:

- **Buyers' own tag on AliExpress:** "incorrect sizing." (29 buyers)
- **Size or fit** (mentioned in 21 of 42 low-star reviews): "NOT true to size."
- **Weak or poor quality** (14 of 42): "Unfortunately, it's not very stable."
- **Broke or came apart** (7 of 42): "Broke in a second"
```

When "The complaints" says "few complaints", the opening line is the example's: "Few complaints, from the 9 low-star reviews that have a text:" (the number is `reviews_with_text`). In a runner-up's section it is one line with the same parts (tags, aspects, up to three themes), as in the example.

**Your numbers** copies the finalist's `cost`: "At `cost.price` plus `cost.shipping` shipping, each unit costs you `cost.total` delivered. Sell at 3x: `cost.sell_at` or more." With free shipping it reads "At \$3.42 with free shipping". When `cost.new_shopper_price` is set, add "AliExpress shows \$X to new shoppers only; your repeat orders pay the regular price, so I used that." When `cost.bulk_price` is set, add its step in one sentence ("Buy 5 or more at once and the price drops to \$3.08 each."). When the listing is a pack, the cost is the pack's: say how many pieces it holds. When `cost.total` is `null`, say what `cost.note` says in place of the numbers. Add ⚠️ Low ticket when `cost.is_low_ticket` is true, and ⚠️ Slow shipping when `cost.is_slow_shipping` is true.

**A runner-up's section** is the table, then the eight lines of the example. Each line is one line of text, not a list inside a list. Its lines carry the same parts as the best pick's, with two differences: **Numbers** comes first (`top_10.sold`, `top_10.median_price`, `top_10.median_rating`), and **New listings selling** gives the count (`rising_check.count`, else `rising.count`), names one listing that counts, the one with the most sold, and says what the check found in one sentence when there was one. On a 🟡 idea, the line of the check it fails (**Sellers** for Room, **New listings selling** for Rising, **Numbers** for Price or Quality) ends with "That is why it is a maybe." A 🟢 or 🔴 idea has no such sentence.

**Every other idea that passes all five checks** (🟢) gets a section after the runners-up, in the order of the ideas table: the table, then **Numbers**, **New listings selling** (the count and up to three listings by name, the ones with the most sold among those that are not shared) and **Sellers**, then the line "Page one only. Say "check <idea> in depth" for its product page, shipping, your cost, a second search and what buyers complain about." Its screening answer holds all of this: no more calls. In a niche run there is such an idea only when four ideas or more pass, since a 🟢 idea always comes before a 🟡 one: the example's run, with one 🟢, has none. Its section comes after the last runner-up's and before "Not checked here":

```markdown
## 4. pet hair remover roller 🟢 Worth testing

| Listing | Price | Sold | Rating | Listed | Choice |
|---|---|---|---|---|---|
| [Reusable Pet Hair Roller, self-cleaning](https://www.aliexpress.com/item/...) | \$4.35 | 8,120 | 4.8 | Feb 2026 | ✅ |
| [Lint Roller Refills](https://www.aliexpress.com/item/...) | \$5.20 for 10 (\$0.52 each) | 5,004 | 4.7 | Jun 2025 | |

- **Numbers:** 24,310 sold in the top 10, typical price \$4.12, rated 4.8.
- **New listings selling:** 3. [Reusable Pet Hair Roller, self-cleaning](https://www.aliexpress.com/item/...) 8,120 sold since 11 Feb 2026.
- **Sellers:** 31 of the 60 listings on page one have 100+ sold.

Page one only. Say "check pet hair remover roller in depth" for its product page, shipping, your cost, a second search and what buyers complain about.
```

**The last lines:** the tracker offer, then the same run for one other country, then the calls left, from the last reply ("Calls remaining on this API's plan").

## When something is in the way

- **No Omkar Cloud tools in this chat.** Answer with the steps to connect and the offer to run the research right after; keep verdicts and numbers for when AliExpress's data is there, since anything said without it is a guess. The user connects Omkar Cloud once: Plugins (in Claude's sidebar) → AliExpress Dropshipping Tools by Omkar Cloud → Connect, and sign in with their Omkar Cloud account (new users can sign up there with Google). There is no API key to paste. When the plugin is connected but the tools are still missing, the user clicks **+** in the chat, opens Plugins, then Connectors, and turns omkar-cloud on. In Claude Code the same sign-in is `claude mcp login plugin:aliexpress-scraper:omkar-cloud`. A free account at https://www.omkar.cloud/tools/aliexpress-scraper-api?utm_source=claude-skill&utm_campaign=aliexpress-product-research includes 1,000 calls a month, enough for about 58 full reports.
- **A list comes back empty or with a few listings.** The words are too narrow for AliExpress: search a plainer wording of the sub-niche ("cat accessories" for "feline enrichment"), and go on.
- **A search answer has no `summary`.** Send the call once more. If it is still so, tell the user the AliExpress data service did not answer in full for that idea, and go on with the others.
- **`rules` is refused as an unknown parameter.** The service is being updated. Run without it, so on the everyday numbers, and say in the report, above the five checks: "These are the everyday numbers: your own could not be applied this time."
- **`rising` is refused as an unknown parameter.** The service is being updated. Send that finalist's call once more without `rising`, and write its **New listings selling** from the screening answer alone, as for a finalist without a `rising_check`.
- **An answer has no `is_mixed_page`, `rising.check`, `rising.shared_count` or `is_shared_listing`.** The service is being updated: read each as `null`, send no `rising`, and judge a mixed page by reading the titles (⚠️ Mixed page).
- **A `summary` has a `note`.** Say what it says for that idea (too few listings to judge; listings with no sold count, as in "No sold counts on the page"; or other products on the page, as in "A page of other products"), and go on with the others.
- **"Rate limit reached".** The call was refused and not charged. Send the refused calls again, five at most together, and go on without mentioning it in the report.
- **A call fails for another reason** (a 500, a timeout). It is not charged. Send it once more; if it fails again, leave that part out and say which part could not be read.
- **A finalist's answer has a block with `error`, or its listing is gone** ("product not found", "product not available"). Follow "A part that could not be read": the report says which part is missing, and of the failed parts only a listing that is gone gets one more call (a listing whose `product.has_few_own_sales` is true gets one too, as said there).
- **`/aliexpress/v2/niche` is refused as an unknown endpoint.** The service is being updated. Send no more finalist calls, and show the report from the screening answers: each finalist's section is the page-one section (the table, then **Numbers**, **New listings selling** and **Sellers**), the first finalist in the order of "Choosing the finalists" is the best pick, and one line above "Not checked here" says: "The in-depth check (product page, your cost, reviews) could not be run just now. Say "check <idea> in depth" in a while."
- **The user wants it fast, or has under 25 calls left:** two lists (the niche and one sub-niche), five ideas, one finalist: 2 + 5 + 1 = 8 calls. Say that this was the short run.
- **The user asks for sales a month or profit.** AliExpress shows neither. Say what the numbers here are: AliExpress's own all-time sold counts, and the cost per unit delivered; ad costs are not known.
- **The plan's calls are used up.** Say so, with the renewal date from the reply, and point to https://www.omkar.cloud/tools/aliexpress-scraper-api/pricing?utm_source=claude-skill&utm_campaign=aliexpress-product-research.
