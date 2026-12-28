---
name: aliexpress-product-research
description: Find winning products to dropship from AliExpress, on live AliExpress data. Takes a niche ("find me a winning product to dropship in pet supplies") or the user's own ideas ("is a cat water fountain worth dropshipping?"). Reads about 240 best sellers for ten ideas, scores each out of 100 from page one of AliExpress (sold counts, sellers already selling it, typical price), then checks the three best in depth (reviews by month for the trend, the listing to buy from, cost delivered, price to sell at, profit per sale, what buyers love and complain about). Reports a ranked table with a score and a worth testing, maybe or skip verdict, a best pick with ad angles and two runners-up. Use for dropshipping product research, winning products, niche checks, "what should I dropship" and "is this worth dropshipping". First asks the customers' country, then which numbers to judge by. 64 ship-to countries. Runs on the Omkar Cloud connector. When its tools are missing, load this skill anyway and give its steps to connect.
---

# AliExpress Product Research

Answers "what should I dropship from AliExpress?" with numbers from AliExpress itself, in three passes:

1. **Wide.** Read about 240 best sellers in the niche and pick ten product ideas.
2. **Score.** One search per idea. The answer carries a `summary`: what the top 10 listings have sold, a score out of 100 and a verdict.
3. **Deep.** One `/aliexpress/v2/niche` call for each of the three best ideas: its reviews of the last year counted by month (is it selling more or less now?), the product page of the listing to buy from, the cost per unit delivered, the price to sell at and the profit per sale, what buyers love and what they complain about.

Live data comes from the Omkar Cloud AliExpress Scraper (API `aliexpress-scraper-api`), through the `call_api` tool of the Omkar Cloud MCP server. The API does the counting, the picking and the judging: every number, score and verdict in the report is read from its answers, never worked out by hand. It picks the listing to buy from, picks the variant to price, adds up the cost and the profit, and counts the reviews: copy what it answers. "Sold" is AliExpress's own sold count of a listing, all time (not a month).

This skill needs no code and saves no files. The report is shown in the chat. When the user asks for a file, save the report as `aliexpress-product-research-<idea-or-niche>-YYYY-MM-DD.md`.

## Steps

**First, ask which country and which numbers**, as in "Asking the country and the numbers". At most two questions, one after the other: the ship-to country first, then the numbers for that country.

**The user named a niche** ("pet supplies", "kitchen"):

1. Find ten ideas, as in "Finding ideas in a niche" (4 calls, sent together).
2. Score each idea with the chosen numbers, as in "Scoring an idea" (10 calls, sent together).
3. Put the ideas in order, as in "Choosing the finalists". The first three are the finalists.
4. Check each finalist, as in "Checking a finalist" (3 calls, one per finalist, sent together).
5. Choose the best pick among the finalists, as in "Choosing the best pick".
6. Show the report, as in "The report".

That is **17 calls**: 4 lists, 10 scoring searches and 3 finalist checks. A finalist whose cost is missing gets one call more (see "A second try for the cost").

**The user gave several ideas** (2 to 10): score them all (one call each), then steps 3 to 6. With two or three ideas, all of them are finalists, except one whose page shows other products.

**The user gave one idea** ("is a cat water fountain worth dropshipping?"): follow "Checking one idea" (5 or 6 calls).

**The user asks to check an idea in depth** after a report ("check the car seat gap organizer in depth"): check it as in "Checking a finalist", **1 call**, with this chat's numbers and the `summary.start_listing` and `summary.verdict` of its scoring answer, and show its section as a finalist's. An idea this chat has not scored yet is scored first, as in "Scoring an idea" (1 more call).

**The user changes the numbers after a report** ("now with a price from 10 dollars", "at least 50,000 sold"): score the same ideas again with the new numbers (10 calls), then steps 3 to 6 (3 calls). The lists are not read again. The finalists are checked again, also the ones checked before: the listing to buy from depends on the numbers.

**The user asks for another country after a report** ("for the UK", "ship to Germany"): run the same research again for that country, from the first step, without a question. Each country has its own page one, prices and shipping (a listing's sold count is the same in every country, but other listings lead the page), so a niche's lists are read again and ten ideas picked from them; the user's own ideas are scored again as given. This chat's numbers are worked out again for it, as in "Setting the numbers": the same choice (recommended, stricter, looser), with that country's sold number and lowest price, and the user's own numbers kept, a price turned into its currency.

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

The numbers question comes after the country is known, and names the niche or idea and that country: "Which numbers should I judge pet ideas for shoppers in the UK by?" Offer four options, the recommended one first. Each option says in one line what it means, with that country's currency, its own sold number and its lowest price, with a few words on why (see "Setting the numbers").

1. **The set for this kind of product (Recommended).** For the UK: "Everyday dropshipping (Recommended): 10,000+ sold in the top 10, a typical price of £3 or more (under that, shipping and ads leave nothing), fewer than 40 of the 60 listings on page one already selling it." For the US the same option reads 20,000+ sold and \$3 or more.
2. **Stricter.** The same set with `top_10_sold` doubled and `max_sellers:30`: "Fewer ideas pass; the ones that do are safer bets."
3. **Looser.** The same set with `top_10_sold` halved and `max_sellers:50`: "More ideas pass; good for a first small test."
4. **My own numbers.** "Tell me a price range, how many sold, or how many sellers is too many." When the user picks it, ask for the numbers in one short line, then go on.

When the kind is unclear (a mini projector can be a gadget or a big item), make option 2 the other kind's set instead of Stricter, and say which kind each one is.

**Do not ask** a question when:

- the user's message already gives its answer: numbers ("price from 10 dollars") go into the recommended set, a country is used as named;
- the user says to go ahead without questions ("just run it", "you choose", "use your recommended numbers"): use the country already known, or else the recommended one, and the recommended set;
- the run is scheduled, or nobody is there to answer: the same;
- this chat already has an answer: keep it, unless the user changes it. Numbers kept for another country are worked out again for it.

**The report** names the country in its title, as in the example. Above its "Calls left" line it offers the same run for one other country that fits the user: "These numbers are for shoppers in the UK. Say 'for the US' and I'll run the same research there."

## Setting the numbers

Each idea gets a score out of 100, made of three parts, and each part has a line the idea should be over. The numbers for this run are set **before the first search**: from the user's answer to the numbers question, or from the recommended set when that question was not asked. They are passed as `rules` on every scoring search: name:number pairs, separated by commas, without thousands separators (`top_10_sold:40000,max_sellers:30`). A rule left out keeps the API's own number.

| Rule | The part of the score | API's own number |
|---|---|---|
| `top_10_sold` | Demand (40 points): the top 10 listings should have this many sold or more, added up. A quarter of it earns no points, the number itself half of them, four times it all 40 | 20000 for the US, 10000 for every other country |
| `max_sellers`, `sellers_sold` | Competition (30 points): fewer than `max_sellers` of the listings on page one should have `sellers_sold` or more sold. Half of `max_sellers` or fewer earns all 30, `max_sellers` half of them, one and a half times it none | 40, 100 |
| `price_from`, `price_to` | Price (30 points): the typical price should be `price_from` or more (and `price_to` or less, when set). `price_from` itself earns no points, four times it all 30 | about \$3 in the country's currency, no highest price |

**1. Find the kind of product**, from the niche's lists or the user's idea:

| Kind | `rules` to send (US) |
|---|---|
| **Everyday things:** pets, home, kitchen, garden, toys, crafts, tools, car accessories | none (the API's own numbers) |
| **Gadgets:** phone and computer accessories, small electronics, lights | `price_from:5` |
| **Worn:** clothes, shoes, bags, jewellery, watches | `top_10_sold:30000` |
| **Big items:** furniture, appliances, fitness machines, most things over \$20 | `top_10_sold:5000,price_from:20` |

Stricter and Looser change these as said in "Choosing the numbers". Outside the US, halve every `top_10_sold` you send, because the API halves its own number there: an everyday run for the UK, stricter, sends `top_10_sold:20000,max_sellers:30`.

**The lowest price is never asked.** A product that sells for less than about \$3 leaves nothing after shipping and ads, so the API sets that floor by itself, as a round figure in the ship-to country's currency:

| Currency | Lowest price | Currency | Lowest price | Currency | Lowest price |
|---|---|---|---|---|---|
| USD, EUR, GBP, CHF | 3 | PLN, PEN | 12 | MXN | 60 |
| CAD, SGD | 4 | MYR | 13 | CZK | 70 |
| AUD, NZD, BGN | 5 | BRL | 15 | TRY, THB | 100 |
| AED, SAR, QAR, ILS | 11 | DKK | 20 | INR | 250 |
| SEK, NOK, MAD | 30 | JPY | 450 | KRW | 4000 |

For another currency, say "about \$3 in your currency" in the question. Send no `price_from` for everyday and worn things. For gadgets and big items, send the same step up in that currency as a round figure: gadgets about 1.7 times the floor (`price_from:5` in pounds or euros, `750` in yen), big items about 7 times (`price_from:20` in pounds or euros, `3000` in yen). Decide it before the first search and keep it for the whole run. The first answer's `summary.rules.price_from` is the price the ideas were judged by: the report states that number, with a few words on why ("under that, shipping and ads leave nothing"). The user's own price always wins.

**2. Put the user's own numbers in.** They always win over the set, and a number the user did not mention keeps the set's. A price goes in the ship-to country's currency (in the currency asked for, when `currency` is sent): one the user gave in another currency ("from 10 dollars" for the UK, or a dollar price kept from a run for the US) is turned into it as a round figure, and the report says so.

| The user says | `rules` |
|---|---|
| "price from 10 dollars" | `price_from:10` |
| "between 10 and 30 dollars" | `price_from:10,price_to:30` |
| "under 20 dollars" | `price_to:20` |
| "at least 50,000 sold" | `top_10_sold:50000` |
| "no more than 30 sellers already selling it" | `max_sellers:30` |

**There is no highest price** unless the user gives one. A highest price alone keeps the lowest one ("under 20 dollars" judges \$3 to \$20); when it is at or under the lowest one, the API drops the lowest by itself. That holds for the API's own floor only: when the set sends a `price_from` (gadgets, big items) and the user's highest price is at or under it, send no `price_from`, because the API refuses a `price_to` that is not above the `price_from` sent.

Some asks are filters of the search, not numbers of the score. Add them to `params` of every list and scoring search, and say so in the report's title line:

| The user says | `params` |
|---|---|
| "only products that ship from inside the country", "fast shipping only" | `"local_shipping": true` |
| "that ship from the US", "from a warehouse in Europe" | `"ship_from": "US"` (a country code; `EU` for any warehouse in the European Union) |
| "prices in euros" (another currency than the ship-to country's) | `"currency": "EUR"` on every search and finalist call. Every price, the typical price and the price rules are then in that currency: name it in the title ("ships to the US, prices in EUR") |
| "listing titles in Spanish" | `"language": "es"` on every search and finalist call (`es`, `fr`, `de`, `it`, `pt`, `nl`, `pl`, `tr`, `ja`, `ko`, `ar`, `he`, `ru`, `th`, `uk`) |

**3. Keep one set for the whole run.** Every idea is judged by the same numbers, so the ideas can be compared. Never change them after seeing an answer to make an idea pass or fail. The one exception: when the user's own list mixes kinds (a sofa cover and phone cases), each idea gets the set of its kind, and the report shows each set.

The price the score looks at is the typical price of the top 10. The `min_price` and `max_price` filters of the search stay out of the scoring searches: they hide listings the idea competes with. They are for the four lists only (see "Finding ideas in a niche").

## Finding ideas in a niche

**Four searches together:** the niche and three sub-niches you pick for it (pet supplies → "pet supplies", "dog accessories", "cat accessories", "pet gadgets"), each sorted by most sold, with `min_price` set to twice the run's lowest price (6 for an everyday run in the US, 10 for gadgets, 6 pounds or euros for an everyday run there). Without it the lists fill up with \$1 items that leave no room for an ad; with it they show the best sellers a dropshipper can make money on. When the user gave a price range, `min_price` is their lowest price and `max_price` their highest.

```json
{
  "api": "aliexpress-scraper-api",
  "endpoint": "/aliexpress/v2/search",
  "params": { "query": "pet supplies", "sort_by": "most_orders", "country_code": "US", "min_price": 6 },
  "fields": ["results.id", "results.title", "results.orders_count", "results.rating", "results.pricing.sale_price", "results.listed_date", "results.is_sponsored"],
  "max_items": 60
}
```

Pick **ten ideas** from what comes back:

- An idea is a **type of product**, written as the 2 to 4 words a shopper types into AliExpress: "hanging door cat toy", "no-pull dog harness". Brand names stay out of it.
- Favour types that show up in several listings added in the last 12 months (`listed_date`) that already sell: shoppers want it and it is still taking off.
- Favour types a dropshipper can sell from one ad: they fix a problem or make people look twice, and are simple, small, light and sold all year.
- Favour types that sell for two to fifteen times the run's lowest price (\$6 to \$45 for the US): the score gives a type at the lowest price no points for price, and three times the cost has to leave room for an ad. A single card at a dollar or less is often a first-order price, so go by what the type sells for, not by one card.
- Pass over plain basics every shop already has (a plain bowl, a mat, a leash, a phone cable, a storage bag): nearly every seller on page one sells them, so they score low on competition. Take the version with a twist instead (the tilted bowl, the self-cleaning brush).
- Leave the ads out when you look for types: a listing with `is_sponsored: true` paid for its place on the list.
- Pass over food, medicine, supplements, cosmetics (unless that is the niche), licensed characters, brand-name products, anything like a weapon, liquids, and batteries sold alone.
- Keep the ten different from each other, and take at least two from each sub-niche list.

Count the **products read**: the items the four searches returned, added up (four lists of 60 make 240). The report states this number, with the lists' lowest price ("240 best sellers priced \$6 and up").

## Scoring an idea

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
    "summary.verdict", "summary.verdict_reason", "summary.score", "summary.score_parts", "summary.score_lines",
    "summary.fails", "summary.note",
    "summary.is_mixed_page", "summary.listings_read", "summary.top_10", "summary.sellers_with_sales",
    "summary.start_listing", "summary.rules",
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
| `score` | The idea's score, 0 to 100. `null` when the page is not judged, and on a page with fewer than 10 listings (a skip with no score: its `note` says so) |
| `score_parts` | The three parts of the score: `demand`, `room` (written "Competition" in the report) and `price`. Each has `points`, `of` (40, 30, 30), `none_at` (where the part earns no points) and `all_at` (where it earns them all) |
| `score_lines` | `worth_testing` (70) and `maybe` (50): the points those verdicts start at. `least_sold`: a top 10 that sold less than this is a skip whatever its score |
| `verdict` | `worth_testing` (🟢 Worth testing), `maybe` (🟡 Maybe), `skip` (🔴 Skip) or `not_judged` (⚪ Not judged: page one shows other products, see "A page of other products") |
| `verdict_reason` | What decided a maybe or a skip, in one line ("55 points, under 70"). `null` for worth testing |
| `fails` | The lines the idea is under, each with its number and what it needs: Demand, Room or Price. Empty when it is over all three |
| `top_10.sold` | Sold (top 10): the sold counts of the first ten listings, added up. "10,000+ sold" counts as 10,000, so it is a floor. Two listings that show one shared sold count are counted once. `null` when the page showed no sold counts (see "No sold counts on the page") |
| `top_10.median_price` | The typical price: the middle price of the top 10. A new-shopper price (a first-order price only new buyers get) is not counted, and its listing is left out. Only when such a card also shows its crossed-out list price does the API count that one |
| `top_10.median_rating` | The typical rating. Shown, not scored |
| `top_10.new_shopper_prices` | How many of the top 10 show a new-shopper price |
| `top_10.choice` | How many of the top 10 are AliExpress Choice |
| `top_10.on_topic` | How many of the top 10 have a title about the idea |
| `top_10.listings` | The top 10 in page order: `id`, `title`, `link`, `price` (the price the score counts: the price shown, but for a new-shopper price the listing's crossed-out list price, empty when it shows none; never show that one as the listing's price), `sale_price` (the price shown), `is_new_shopper_price`, `orders_count`, `rating`, `is_choice`, `listed_date`, `is_shared_listing` and `is_on_topic` |
| `is_mixed_page` | `true` when page one shows other products for these words (see "A page of other products") |
| `sellers_with_sales` | Listings on page one with `sellers_sold` (100) or more sold |
| `start_listing` | The listing to buy from, picked by the API: its `id`, its `position` in `top_10.listings` (1 is the first row), `why` it was picked, and `alternates`, the ids of the next two in line. Of the top 10 that are not ads, it is the one with the most sold among those rated 4.7 or more by 10 or more reviews whose `price` is inside the run's price range, a listing priced near the typical price before one far from it, and one that ships slowly last. Never pick another one yourself. `null` when the page has no listing |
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

**The score** is made of three parts, and each part has a line:

| Part | In plain words | Points | Its line |
|---|---|---|---|
| Demand | Enough buyers | 40. None at a quarter of `top_10_sold`, half at `top_10_sold`, all at four times it | The top 10 have `top_10_sold` or more sold |
| Competition (`room`) | Not every seller has it yet | 30. All at half of `max_sellers` or fewer, half at `max_sellers`, none at one and a half times it | Fewer than `max_sellers` of the listings on page one have `sellers_sold` or more sold |
| Price | A price that leaves room for shipping and ads | 30. None at `price_from`, all at four times it | The typical price is `price_from` or more (and not over `price_to`, when set) |

🟢 **Worth testing:** 70 points or more, and over all three lines. 🟡 **Maybe:** 50 to 69 points, or 70 or more with a line missed. 🔴 **Skip:** under 50 points, or a top 10 that sold less than `score_lines.least_sold` (half of `top_10_sold`). The API has done this: copy `score`, the `points` of each part and `verdict`. Never add up a score or settle a verdict yourself.

**A shared listing.** AliExpress lets several sellers sell one product from a shared listing (`is_shared_listing`). Each seller's copy shows the sold count, the rating and the reviews of all of them together. For demand that is the right number: it is what the product sold. The seller's own sales are on the product page, and the finalist check reads them (see "Checking a finalist").

**A page of other products.** Some words bring up a page of other things: "ceramic cat water fountain" showed hair trimmers and phone cables, with 865,000 sold between them. The API counts how many of the top 10 titles are about the idea (`top_10.on_topic`: a title that holds half of the idea's words or more). With fewer than 5, `is_mixed_page` is `true`, the `verdict` is `not_judged`, `score` is `null` and the `note` says so. Then:

- The idea's Score cell reads "⚪ Not judged", and its "Sold (top 10)", "Typical price" and "Sellers with sales" cells read "other products". Its reason is "page one shows other products for these words (2 of the top 10 are about it); try a more exact name". Never show its numbers as the idea's, and never call it a skip.
- It is never a finalist, and it gets no section: with fewer than three judged ideas the run has fewer finalists. No finalist call is sent for it, unless the user asks to check it in depth.
- Offer the more exact name in its reason line when one is plain ("say 'check heavy duty dog tie out cable'"). Score it only when the user asks: no call is added to the run.
- `is_mixed_page` is raised on pages in English. With `language` sent it is `null`: read the titles yourself, as the ⚠️ Mixed page flag says.

**No sold counts on the page.** For some countries, mostly in the European Union, AliExpress sometimes sends its pages without sold counts, listed dates and ratings. That does not mean nothing was sold: it is not known. The answer then has `top_10.sold` `null` and a `note`, and its `verdict` says `skip` only for lack of data. So:

- **In a niche run, look at the four lists first.** When no row of any list has an `orders_count`, pick the ten ideas from the titles, in the lists' order, and score only the first two (2 calls). When both come back with `top_10.sold` `null`, stop there, with no more calls: tell the user that AliExpress is not showing sold counts for that country right now, so no idea can be judged there today, name the ideas the lists showed first, and offer the same run for a country where the counts show: "Say 'for the UK' or 'for the US' and I'll run it there." When either has sold counts, score the other eight and go on.
- **A scoring search comes back with `top_10.sold` `null`:** send the same call once more (a second read of the same page often has the counts), for three ideas at most in a run. When it is `null` again, the idea is **not judged**: its Score cell reads "⚪ Not judged", its "Sold (top 10)" and "Sellers with sales" cells read "not shown", its typical price is what the answer has, and its reason is "AliExpress showed no sold counts for Germany on this page". Never write 0 sold, and never call it a skip.
- An idea that is not judged is never a finalist while a judged one is left. When no idea at all is judged, there is no deep check: the report says so in its first lines, shows the table, and offers the run for another country.
- When half of the ideas or more are not judged, say so in the report's first lines and offer the same run for a country where the counts show: "AliExpress sent no sold counts for Germany on 6 of the 10 pages. Say 'for the UK' or 'for the US' and I'll run it there."

When only part of a page lacks them, the `note` says how many listings: the score stands, and the idea's reason line ends with "(18 of the 60 listings on the page showed no sold count)".

**Flags.** Add a ⚠️ flag for each that applies. A flag does not change the score or the verdict; it tells the user what to look at before spending money.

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
| ⚠️ Slow shipping | Finalists only: the finalist's `cost.is_slow_shipping` is true (the listing to buy from takes more than 20 days) |

## Choosing the finalists

Order the ideas by:

1. the verdict (🟢, then 🟡, then 🔴; an idea that is not judged comes last);
2. `score`, the highest first;
3. `top_10.sold`.

An idea with ⚠️ Seasonal or ⚠️ Mixed page goes after the others with its verdict: a seasonal product is a poor first product. The first three are the finalists; an idea whose page shows other products (`not_judged`) is never one.

## Checking a finalist

One call per finalist, the three sent together. The call reads the product page of the listing to buy from, its reviews of the last year and its 1 to 3 star reviews at the same time, and answers them picked, added up and counted.

```json
{
  "api": "aliexpress-scraper-api",
  "endpoint": "/aliexpress/v2/niche",
  "params": {
    "query": "hanging door cat toy",
    "product": "3256806663780528",
    "alternates": "3256807158769656,3256811846895433",
    "verdict": "worth_testing",
    "country_code": "US",
    "rules": "top_10_sold:20000"
  },
  "max_items": 100
}
```

| Param | What to send |
|---|---|
| `query` | The idea, in the words it was scored with |
| `product` | The finalist's `summary.start_listing.id`, copied from its scoring answer. Always send it. AliExpress returns a slightly different page one on each read: with `product` the call opens the listing of the page you judged; without it the call reads page one again and may open another listing |
| `alternates` | The finalist's `summary.start_listing.alternates`, joined by commas. Always send it when it is not empty: when the first listing is gone, or belongs to a seller with almost no sales of his own, the call opens the next one by itself |
| `verdict` | The finalist's `summary.verdict`, as its scoring answer wrote it: `worth_testing`, `maybe` or `skip` |
| `country_code` | The same as on the scoring search |
| `rules` | The text you sent as `rules` on the scoring search, unchanged (not the answer's `summary.rules`, which lists every number). Leave it out when that search sent none |
| `currency`, `language`, `ship_from`, `local_shipping` | Only when the run sends them on its searches: the same values |

Send no `fields`, no `second_query` and no `rising`. `max_items` 100 keeps every review the call read in the answer (left out, the list stops at 20). When a reply says that fewer reviews are shown than there are, go on with the ones shown: the counts in `trend` and `reviews.complaints` are made from all of them. Never call again for more.

What it answers:

| Field | What it is |
|---|---|
| `trend` | The product's reviews counted by date: is it selling more or less now (see "The trend") |
| `checked_verdict` | The idea's verdict once its trend is known: one step down from `verdict` when the reviews are fading (a skip stays a skip), else the same. It is the idea's verdict from here on. `null` for an idea sent as `not_judged`: it stays not judged |
| `start_listing` | Which listing the answer is about: its `id` (the `product` you sent, or one of the `alternates`) and `passed_over`, the listings opened before it and left, each with its `id` and a `note` ("a shared listing whose seller sold 31 himself (under 100)") or an `error` ("product not found") |
| `product` | The product page of the listing: `title`, `link`, `rating`, `reviews_count`, `is_in_stock`, `return_policy` ("Free returns within 90 days"), `orders_count`, `total_orders_count`, `orders_label` (the sold line as AliExpress writes it: "This seller: 700+ sales | Total sales: 900+"), `is_shared_listing`, `has_few_own_sales` (true on a shared listing whose seller sold fewer than 100 himself), and `store`: its `name`, `opened_date` and `orders_180_days_count` (what the store sold in the last 180 days, a floor; `null` on some stores) |
| `product.variant` | The variant to price, picked by the API: its `label`, `is_shown_first` (true when it is the variant AliExpress shows first) and `stock` (pieces left of it, when the page says) |
| `product.shown_first` | The variant AliExpress shows first: its `label`, `sale_price`, `is_available`, and `is_spare_part` (true when it is a part of the product and not the product: a pack of filters on a fountain's listing, a strap on a watch's) |
| `product.shipping` | The shipping option AliExpress selected for the country, else the cheapest: `ship_from`, `min_delivery_days`, `max_delivery_days` and `arrival_summary` ("81.0% orders arrive in ≤ 14 days": how fast orders really arrived; `null` on some listings). `null` when the page shows no shipping to the country |
| `cost` | What one unit costs, added up by the API: `price` (the price of the variant priced), `new_shopper_price` (set when AliExpress shows a new-shopper price on that variant: then nobody can tell from the page what everyone else pays, and `price` holds the crossed-out list price, often twice that: see "A second try for the cost"), `shipping` (0 when shipping is free), `total` (`price` plus `shipping`: the cost of one unit delivered), `sell_at` (three times `total`: the lowest price to sell at), `profit_per_sale` (`sell_at` minus `total`: what one sale leaves at that price, before ads and fees), `bulk_price` (its `min_quantity` and `price`: what one unit costs when a few are bought at once; `null` on most listings), `is_low_ticket`, `low_ticket_under`, `is_slow_shipping`, and `note` (why a figure is `null`) |
| `reviews.praise` | What buyers like: `tags`, the praise buyers picked on AliExpress, each a `text` with AliExpress's own `count` over all the product's reviews ("engaging for cats", 55), the most picked first; and `five_star_reviews`, up to five 5 star reviews with a text (`text`, `country`, `date`) |
| `reviews.low_star` | `total`: how many 1 to 3 star reviews the product has, added up by the API from `one_star`, `two_star` and `three_star`. `null` when the page showed no star split: that is "not shown", never 0. Read the three as one group: on many listings AliExpress itself reports 0 one star and 0 two star ratings and puts every low rating under three stars. `read`: how many reviews of each star level the call read. `errors`: the star levels whose page could not be read, else `null` |
| `reviews.complaints` | What buyers complain about: `tags`, `aspects`, `themes` and `reviews_with_text` (see "The complaints") |
| `reviews.low_star_reviews` | The low-star reviews read, 1 star first: `rating`, `country`, `date`, `text` (in English when AliExpress translates it) and `follow_up` (what the buyer added after using the product for a while) |

The answer's own `verdict` is the one you sent. `second_search` and `holds` are `null`: leave them. The listing to buy from is the row of the idea's `top_10.listings` whose `id` is the answer's `start_listing.id`: most often the `product` you sent, and one of the `alternates` when that one was passed over. Then say so in the "Buy it from" line, from the `note` or `error` of each entry of `passed_over`, in plain words: "I passed over the top listing because its seller has sold only 31.", "... because it is sold out.", "... because AliExpress shows no shipping price to the US for it.", "... because AliExpress shows only its price for first-time buyers." (a `note` of "no regular price shown"), "The best seller's listing is gone, so this is the next one." `product.id` and `product.link` can be written in the other id form of the same listing (1005... for the 3256... you sent): it is the listing you named, not another one. In the report the listing keeps the link of its row in the top-10 table, not `product.link`.

**Copy, never work out.** The API has picked the listing and the variant, added up the cost and the profit, and counted the reviews. Never pick another listing or variant, and never add, multiply or count yourself. What is left to you:

- **The variant priced.** When `product.variant.is_shown_first` is true, say nothing about variants. When it is false, name the variant by `product.variant.label` ("the white fountain") and say why, from `product.shown_first`: when its `is_spare_part` is true, "AliExpress shows \$2.45 first: that is the pack of 6 filters" (its `sale_price` and its `label`); when its `is_available` is false, "the variant AliExpress shows first, the grey one, is sold out".
- **Price:** `cost.price`. When `cost.new_shopper_price` is set, the cost is not known: follow "A second try for the cost". When it stays unknown, the "Buy it from" line shows `cost.new_shopper_price` in place of the price, as "\$5.39 for first-time buyers only", never `cost.price`. The search page can show another price for the same listing: when the `sale_price` of the listing's row in the top-10 table is not `cost.price`, and neither of the two is a new-shopper price, add "(\$5.59 on the search page)". The cost uses the product page's price.
- **Shipping:** `cost.shipping` ("free" when it is 0), with `product.shipping.ship_from`, `min_delivery_days`–`max_delivery_days`, and `arrival_summary` when it has one, reworded with the percent as a whole number ("81% of orders arrive within 14 days"). When `product.shipping` is `null`, write "AliExpress showed no shipping to the US for this listing": `cost.total`, `cost.sell_at` and `cost.profit_per_sale` are then `null`, and no cost is shown.
- **Pack:** look at the listing's row in the scoring answer (the `results` row whose `id` is the answer's `start_listing.id`). When its `pricing.pieces_count` is set and `product.variant.is_shown_first` is true, the price buys that many pieces: say so. (`cost.pack` holds the same, but only in a call sent without `product`.)
- **Shared listing:** when `product.is_shared_listing` is true, several sellers sell this product: `product.orders_count` is this seller's sales, `product.total_orders_count` everyone's. Say so in the "Buy it from" line. Both are floors where `product.orders_label` writes a "+" ("700+ sales" is 700, "10,000+" is 10000): keep the "+" of the label in the report ("700+ sales by this seller, 10,000+ in all"), and write a count without one as it is ("133 sales by this seller"). When `product.orders_count` is `null` on a shared listing, write "AliExpress does not show what this seller sold". When `product.has_few_own_sales` is true, add: "This seller has sold only 4 of them, so order a sample before you rely on this listing." Leave the store out of a shared listing's line (no "Sold by ..."): its product page names a store that holds shared listings, the same one on most of them, not a seller a buyer would recognise. On a listing that is not shared, leave `product.orders_count` out: the top-10 table has the listing's sold count, and the product page can show another one.
- **Stock:** when `product.variant.stock` is under 5 and `product.is_in_stock` is true, add "only 4 left of this variant" to the "Buy it from" line. Nothing more: other variants are in stock.
- **Sold out:** when `product.is_in_stock` is false, say "sold out right now" on the "Buy it from" line, and name as the one to look at the row with the most `orders_count` among the other rows of the idea's `top_10.listings` that are not ads. No second call.
- **Low-star reviews:** `reviews.low_star.total` out of `product.reviews_count`: "64 of 985 reviews are 1 to 3 stars". Never split it into 1, 2 and 3 stars, and never write "no 1 star reviews". When `reviews.low_star.total` is `null`, write "AliExpress does not show how many of its reviews are 1 to 3 stars": never 0, never "none". Do not use `reviews.statistics.total_reviews` as the total: on some listings it is lower than the star counts added up.

### A second try for the cost

A finalist without a cost is of little use to the user, so it gets **one more call, one at most**, in two cases:

- **`cost.new_shopper_price` is set.** AliExpress shows only its new-shopper price for this listing. `cost.price` then holds the crossed-out list price (`null` when the page shows none), which is not what the user pays, and `total`, `sell_at`, `profit_per_sale` and `is_low_ticket` are made from it: **never show `cost.price` or any of them**, whatever `cost.note` says (its "the regular price is used" means this crossed-out price). Check the next listing in line: the same call, with `product` = the first id among the finalist's `summary.start_listing.alternates` that this answer neither opened (`start_listing.id`) nor passed over, and `alternates` = the ones after it. With no id left, there is no second call.
- **`product.error` is set and does not say the listing is gone** (not "product not found" or "product not available"). The page often opens a moment later: send the same call again.

Send the second tries of all finalists together. The second answer takes the place of the first one whole (its listing, trend, verdict and reviews are the finalist's) in these cases, and in every other one the first answer is kept:

- **After a new-shopper price:** when the second answer has a cost (`cost.total` is not `null`) and its `cost.new_shopper_price` is not set. Say so in the "Buy it from" line, with the first answer's `cost.new_shopper_price`: "I passed over the top listing because AliExpress shows only its price for first-time buyers (\$5.39)."
- **After a page that could not be read:** when the second answer's product page was read (it has no `product.error`). When its `cost.new_shopper_price` is set, the cost is not known: no third call is sent.

A finalist's cost is **not known** when the answer kept has a `cost` or a `cost.total` of `null`, or its `cost.new_shopper_price` is set. The report says so (see "Your numbers").

### The trend

A sold count is all-time: it does not say whether the product still sells. Its reviews do, because every review has a date. The API reads the product's reviews of about the last year and counts them. `trend` holds:

| Field | What it is |
|---|---|
| `label` | `growing`, `steady`, `fading`, `new` or `unknown` |
| `last_days`, `previous_days`, `days` | Reviews in the last `days` (90) days, and in the 90 days before those |
| `change_percent` | The change between the two, in percent (44 is +44%, -54 is −54%). `null` when the earlier 90 days had none |
| `months` | The last six months, oldest first, each a `month` ("2026-07") with its `reviews`. The last one is this month so far |
| `first_review_date` | The date of the oldest review read |
| `basis` | Which reviews were counted. `all`: every review. `image`: the reviews with photos. `local`: the reviews from buyers in the ship-to country. The API counts a part when the product has too many reviews to read them all |
| `reviews_read`, `reviews_listed` | How many reviews were counted, and how many the product lists in all |
| `is_whole_list` | `false` when the reviews were too many to read and no part of them could be read whole, or when a page of them could not be read: the `label` is then `unknown` |

Write it as one line, from these fields alone:

- **`growing`:** "📈 Growing. 40 reviews in the last 90 days, 27 in the 90 days before (+48%). By month: Jul 8 · Aug 9 · Sep 12 · Oct 14 · Nov 16 · Dec 7 so far."
- **`steady`:** "➡️ Steady. 18 reviews in the last 90 days, 20 in the 90 days before (−10%). By month: ..."
- **`fading`:** "📉 Fading. 30 reviews in the last 90 days, 65 in the 90 days before (−54%). By month: ... Fading reviews drop it from 🟢 to 🟡." The last sentence names the verdict of the scoring answer and `checked_verdict`; leave it out when the two are the same (a 🔴 stays 🔴).
- **`new`:** "🆕 New. Its first review is from 14 Oct 2026, so there is no earlier quarter to compare: 31 reviews since." (`first_review_date`; `last_days` plus `previous_days`). Then the months.
- **`unknown`:** "❔ Too few reviews to tell: 4 in the last 180 days." (`last_days` plus `previous_days`). No months. When `is_whole_list` is `false`, it reads instead: "❔ Not read: it has 9,240 reviews, too many to count by date." (`reviews_listed`). With a `reviews_listed` of 600 or fewer the list was not too long, a page of it failed: "❔ Not read: its reviews could not all be read just now."
- **`trend.error`, or no `trend`:** "its reviews could not be read just now". The verdict stays as it was.

When `basis` is `image`, say "reviews with photos" in place of "reviews", and add after the counts: "(it has 2,251 reviews, too many to read, so I counted the ones with photos)", with `reviews_listed`. When `basis` is `local`, say "reviews from buyers in the US" and "(... so I counted the ones from the US)". The counts are of the reviews counted: never scale them up, and never turn them into sales.

Copy `label`: never call a product growing or fading from the months yourself. Reviews follow orders by a few weeks, so the trend runs a few weeks behind the sales, and a window that holds November holds AliExpress's two biggest sales: the report says both once, under the score (see "The report").

In the ideas table the Trend cell of a finalist is the mark with the change: "📈 +48%", "➡️ −10%", "📉 −54%", "🆕 new", "❔". An idea that is not a finalist has "not checked".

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
- When there is no tag and no aspect, and `reviews_with_text` is under 10, there is little to go by: the "Buyers complain about" line starts with "few complaints", never "no complaints". The same when no tag, no aspect and no theme is left. A `reviews.low_star.total` of `null` or 0 never means the product has no complaints.

### What buyers love

`reviews.praise` is what the product's buyers like about it, and it is what an ad should say.

- **`tags`** are counted by AliExpress over all the product's reviews. Show the first three that say something about the product, each with its count: "sticks well" (62 buyers), "engaging for cats" (55). Pass over tags that fit any product ("good quality", "fast delivery", "satisfactory", "excellent", "as described") when three others are left; when fewer are left, fill up with those.
- **`five_star_reviews`** are real reviews. Quote one short sentence from one of them when it says why the buyer likes the product; never change its words.
- When there is no tag and no review, write "AliExpress shows no praise tags for this listing".

**Ad angles** (the best pick only): three short hooks for an ad or a product page, each built on something in this answer: a praise tag, a quoted review, or the complaint the user can fix. Write them as the user's customer would hear them ("The bird that keeps your cat busy while you work"), each with what it is built on in brackets ("from 'engaging for cats', 55 buyers"). They are your suggestions, not AliExpress data: the heading says "ideas". Promise nothing the reviews do not say, and no health claim.

### A part that could not be read

One page that fails does not fail the call: the call still answers, and the block of that page holds `error` in place of its fields. The call was charged, so do not send it again for a failed block, except for the product page (see "A second try for the cost"). Never fill the missing part from memory or by an estimate: the report says which part could not be read.

- **`product.error` says "product not found" or "product not available"** (or the whole call fails with it, which is not charged): the listing is gone, and so were the `alternates` opened after it. The "Buy it from" line says "the top listings of this idea are gone from AliExpress right now", "Your numbers" says the same in place of a cost, and no call is sent again.
- **`product.has_few_own_sales` is true** (a shared listing whose seller sold fewer than 100 himself): the call found no better one among the `alternates`, so this is a weak listing to buy from. Keep it, with its "order a sample" line. The same holds for a listing that is sold out or shows no shipping price: the call kept it only because the next ones were no better, and the report says what is missing.
- **`product.error` says anything else, also on the second try:** `cost` is `null`. The "Buy it from" line names the listing from the scoring answer (the row of `top_10.listings` whose `id` is the answer's `start_listing.id`) and says "its product page could not be read just now, so shipping, returns, the store and your cost are missing". "Your numbers" says the same in place of a cost, and the idea gets no ⚠️ Low ticket or ⚠️ Slow shipping flag.
- **`trend.error`:** the Trend line reads "its reviews could not be read just now", and the verdict stays as it was.
- **`reviews.error`:** the "Buyers love" and "Buyers complain about" lines read "the reviews could not be read just now".
- **`reviews.low_star.errors` is not `null`:** it names the star levels whose page failed (`one_star`, `two_star`, `three_star`). The complaints stand, from the pages that were read: add "(one page of its low-star reviews could not be read)".
- **The finalist's `summary.start_listing` is `null`:** its page had no listing, so there is nothing to open. Send no call for it: its section says "AliExpress shows no listing for these words".

## Choosing the best pick

Order the finalists by:

1. the verdict: `checked_verdict`;
2. the trend: `growing` first, then `steady` and `new`, then `unknown` or not read, then `fading`;
3. `score`, the highest first;
4. `top_10.sold`.

A finalist with ⚠️ Seasonal or ⚠️ Mixed page, or whose cost is not known, goes after the others with its verdict. The first is the **best pick**, the other two are the **runners-up**.

## Checking one idea

1. After the questions (the country, then the numbers), **four searches together:** the idea, and three narrower versions you pick (a size, a use, a material, who it is for: "cat water fountain" → "wireless cat water fountain", "stainless steel cat water fountain", "cat water fountain with filter"), each scored as in "Scoring an idea". A narrower version often has room where the plain idea is crowded. Read the top 10 titles of each of the four pages for the ⚠️ Mixed page flag: the page of a narrower version often shows the plain product, and then its numbers and its verdict are not that version's.
2. **Check the idea as a finalist** (1 call). When the idea is not 🟢 and a narrower version has a better verdict, or the same verdict with a score 10 points or more higher, check that version too, in the same step (1 more call).
3. **When the idea itself is not judged** (page one shows other products for its words): check the narrower version with the best verdict and score in its place (still 1 call), and the first line reads "**Ceramic cat water fountain: ⚪ Not judged.** AliExpress shows other products for these words, so I checked 'ceramic pet fountain' instead."
4. **Report** with the ideas table (the idea and its three narrower versions), the idea in full as the best pick's section, and the narrower version checked as a runner-up. The first line answers the question asked, in place of "Best pick": "**Cat water fountain · 58/100 · 🟡 Maybe.**", then the sentences with its numbers.

That is **5 calls**, or 6 when a narrower version is checked too. A second try for the cost is one call more for each of them.

## The report

Show the report in the chat, in full. **Every run gets the whole report**: the title and the lines under it, the ideas table, how the score works with its numbers, the reason for each score, a section for each finalist with its top-10 table and every line of the example, and the closing lines from "Not checked here" on. Where a part could not be read, the report says so in its place, as in "A part that could not be read" and "When something is in the way". An earlier report in this chat, in another chat or in memory is no reason to shorten this one or to change its headings, and neither is a liking for short answers: that applies to what you say around the report, not to the report. Only a user who asks for a short version in this chat gets one. The short run of "When something is in the way" scores fewer ideas and checks one finalist: its report is whole too. An idea checked in depth after a report (see "Steps") is not a new run: the answer is that idea's section alone, with every line of a finalist's. Use this layout every time: the first line under the title is "**🏆 Best pick: <idea>** · <score>/100 · <verdict>" (for one idea, the line of "Checking one idea"), and every bullet is one line of text, as in the example. No bullet holds a list of its own, in any section ("Buy it from" is one line, not a list of price, shipping and returns). Listing names link to the listing on AliExpress (`link`). Prices carry the ship-to country's currency symbol.

```markdown
# AliExpress product research: Pet supplies (ships to the US), 26 December 2026

**🏆 Best pick: hanging door cat toy** · 78/100 · 🟢 Worth testing
The top 10 listings have sold **50,782**, and it is selling more now: 40 reviews in the last 90 days, 27 in the 90 days before. It costs you **\$8.24** delivered. Sell it at **\$24.72** and keep **\$16.48** a sale before ads.

**Runners-up:** cat window hammock (81, 🟢) and sisal cat scratcher (67, 🟡).

**What I went through:** 240 best sellers in pet supplies priced \$6 and up → 10 ideas → 600 listings on page one → 3 finalists: the product page, a year of reviews and your cost.

## The ideas

| Idea | Score | Sold (top 10) | Typical price | Sellers with sales | Trend |
|---|---|---|---|---|---|
| hanging door cat toy | 🟢 78 | 50,782 | \$9.60 | 29 of 60 | 📈 +48% |
| cat window hammock | 🟢 81 | 21,356 | \$12.26 | 16 of 60 | ➡️ −10% |
| sisal cat scratcher | 🟡 67 | 52,478 | \$8.20 | 39 of 60 | 📈 +53% |
| pet feeding mat | 🟡 61 | 70,230 | \$2.85 | 29 of 60 | not checked |
| cat water fountain | 🟡 60 | 28,068 | \$27.80 | 53 of 60 | not checked |
| interactive cat ball | 🔴 42 | 270,589 | \$2.49 | 58 of 60 | not checked |
| dog tie out cable | ⚪ Not judged | other products | other products | other products | not checked |

**How the score works** (out of 100, with the recommended numbers for everyday dropshipping to the US):

1. **Demand, 40 points:** what the top 10 listings have sold. 5,000 earns nothing, 20,000 half, 80,000 or more all 40.
2. **Competition, 30 points:** how many of the 60 listings on page one already have 100+ sold. 20 or fewer earns all 30, 40 half, 60 nothing.
3. **Price, 30 points:** the typical price. \$3 earns nothing (under that, shipping and ads leave nothing), \$12 or more all 30. Prices for first-time buyers only are not counted.

🟢 **Worth testing:** 70 or more, with 20,000+ sold, fewer than 40 sellers and a typical price of \$3 or more. 🟡 **Maybe:** 50 to 69, or 70 or more with one of those three missed. 🔴 **Skip:** under 50, or under 10,000 sold.
**Trend:** for the three finalists I counted a year of reviews by date. Reviews follow orders by a few weeks, and November holds AliExpress's two biggest sales. Fading reviews drop a verdict one step.
Want other numbers? Just say so, for example: "price from 10 dollars, at least 50,000 sold".

**Why each idea got its score:**
- **hanging door cat toy** 78: Demand 33/40 · Competition 23/30 · Price 22/30. Reviews growing.
- **cat window hammock** 81: Demand 21/40 · Competition 30/30 · Price 30/30. Reviews steady. ⚠️ Fragile or bulky.
- **sisal cat scratcher** 67: Demand 34/40 · Competition 16/30 · Price 17/30. Under 70 points. Reviews growing.
- **pet feeding mat** 61: Demand 38/40 · Competition 23/30 · Price 0/30. Price too low: the typical price is \$2.85, the line is \$3.
- **cat water fountain** 60: Demand 25/40 · Competition 5/30 · Price 30/30. Too many sellers already: 53 of the 60 listings have 100+ sold, the line is under 40. ⚠️ Electronics.
- **interactive cat ball** 42: Demand 40/40 · Competition 2/30 · Price 0/30. Too many sellers already (58 of 60) and price too low (\$2.49). ⚠️ Electronics.
- **dog tie out cable**: page one shows other products for these words (2 of the top 10 are about it). Try a more exact name: say "check heavy duty dog tie out cable".

## 1. hanging door cat toy · 78/100 · 🟢 Worth testing

| Listing | Price | Sold | Rating | Listed | Choice |
|---|---|---|---|---|---|
| [Hanging Door Cat Toy, mouse](https://www.aliexpress.com/item/...) | \$6.25 | 12,743 | 4.9 | Mar 2024 | ✅ |
| [Electric Flying Bird Cat Toy](https://www.aliexpress.com/item/...) | \$1.09 ¹ | 11,761 | 4.8 | Sep 2026 | ✅ |
| [Cat Teaser Wand Set](https://www.aliexpress.com/item/...) (ad) | \$6.48 for 12 (\$0.54 each) | 4,310 | 4.7 | Jan 2026 | |

¹ New-shopper price: only for people who have never ordered on AliExpress. It isn't counted in the typical price.

- **Trend:** 📈 Growing. 40 reviews in the last 90 days, 27 in the 90 days before (+48%). By month: Jul 8 · Aug 9 · Sep 12 · Oct 14 · Nov 16 · Dec 7 so far.
- **Buy it from:** [Hanging Door Cat Toy, mouse](https://www.aliexpress.com/item/...), rated 4.9, \$6.25, ships from China in 10–16 days for \$1.99 (81% of orders arrive within 14 days). Free returns within 90 days. The listing is shared: 1,000+ sales by this seller, 10,000+ in all.
- **Your numbers:** \$6.25 + \$1.99 shipping = **\$8.24** delivered. Sell at 3x, **\$24.72**, and keep **\$16.48** a sale before ads.
- **Buyers love:** "cat-pleasing" (24 buyers), "engaging for cats" (22), "realistic" (9). One wrote: "My cat plays with it every single day."
- **Buyers complain about:** few complaints. Broke or came apart (mentioned in 2 of 9 low-star reviews): "It broke very quickly, but it entertained them for a while." Noise (1 of 9): "A bit noisy." 36 of 1,388 reviews are 1 to 3 stars.

### Ad angle ideas

- "The toy your cat still plays with after a week." (from "engaging for cats", 22 buyers)
- "Looks and moves like a real bird." (from "realistic", 9 buyers)
- "Built to take the bites." (the top complaint is that it broke: sell one that holds, and say so)

## 2. cat window hammock · 81/100 · 🟢 Worth testing

| Listing | Price | Sold | Rating | Listed | Choice |
|---|---|---|---|---|---|
| [Cat Window Perch, suction cups](https://www.aliexpress.com/item/...) | \$11.89 | 6,120 | 4.8 | Sep 2025 | ✅ |
| [Foldable Window Hammock, 20 kg](https://www.aliexpress.com/item/...) | \$14.20 | 4,480 | 4.9 | Apr 2025 | ✅ |

- **Trend:** ➡️ Steady. 18 reviews in the last 90 days, 20 in the 90 days before (−10%). By month: Jul 8 · Aug 4 · Sep 8 · Oct 5 · Nov 8 · Dec 5 so far.
- **Buy it from:** [Cat Window Perch, suction cups](https://www.aliexpress.com/item/...), rated 4.8, \$11.89, ships from China in 7–18 days with free shipping (86% of orders arrive within 15 days). Free returns within 15 days. Sold by HTMCK Pet Store (open since June 2022).
- **Your numbers:** \$11.89 with free shipping = **\$11.89** delivered. Sell at 3x, **\$35.67**, and keep **\$23.78** a sale before ads.
- **Buyers love:** "cat is happy" (22 buyers), "sturdy" (19), "holds weight well" (16).
- **Buyers complain about:** few complaints. Not as described (mentioned in 1 of 5 low-star reviews): "The suction cups are smaller than in the picture." 14 of 412 reviews are 1 to 3 stars.

## 3. sisal cat scratcher · 67/100 · 🟡 Maybe

| Listing | Price | Sold | Rating | Listed | Choice |
|---|---|---|---|---|---|
| [Sisal Scratcher Pad, sofa protection](https://www.aliexpress.com/item/...) | \$4.39 | 17,483 | 4.9 | Feb 2026 | ✅ |
| [Standing Scratcher with Hanging Ball](https://www.aliexpress.com/item/...) | \$7.19 | 17,542 | 4.9 | Aug 2026 | ✅ |

- **Trend:** 📈 Growing. 87 reviews in the last 90 days, 57 in the 90 days before (+53%). By month: Jul 17 · Aug 23 · Sep 15 · Oct 24 · Nov 41 · Dec 22 so far.
- **Buy it from:** [Sisal Scratcher Pad, sofa protection](https://www.aliexpress.com/item/...), rated 4.9, \$5.09 (\$4.39 on the search page), ships from China in 10–16 days for \$1.99 (81% of orders arrive within 14 days). Free returns within 90 days. The listing is shared: 262 sales by this seller, 10,000+ in all. I passed over the top listing because its seller has sold only 60.
- **Your numbers:** \$5.09 + \$1.99 shipping = **\$7.08** delivered. Sell at 3x, **\$21.24**, and keep **\$14.16** a sale before ads.
- **Buyers love:** "engaging for cats" (55 buyers), "saves the sofa" (12), "as described" (28).
- **Buyers complain about:** Size or fit (mentioned in 2 of 12 low-star reviews): "Arrived quickly but it's really small." Not as described (1 of 12): "dosent realy show what it show on the picture". 124 of 1,596 reviews are 1 to 3 stars.

**Not checked here:** your ad costs, shipping to other countries, patents and trademarks, and product safety rules. Check them before you spend on ads.

Next: say **"track the top 10 hanging door cat toy listings every morning"** and I'll watch their prices and stock for you.

These numbers are for shoppers in the US. Say "for the UK" and I'll run the same research there.

Calls left this month: 983 of 1,000.
```

**Best pick** names the best pick, its `score` and its verdict (`checked_verdict`), then two or three plain sentences with its numbers: `top_10.sold`; the trend in words with `trend.last_days` and `trend.previous_days` ("it is selling more now" for growing, "it sells as much as a quarter ago" for steady, "but its reviews are fading" for fading, "it is new" for new; nothing for unknown); and `cost.total`, `cost.sell_at` and `cost.profit_per_sale` (when the cost is not known, one short sentence in their place that says why, as its "Your numbers" line does: "AliExpress doesn't show what you would pay for it right now." after a new-shopper price). When the best pick is 🟡, no idea is worth testing: say so first, with what holds it back: "**No idea scored 🟢.** This is the closest: 67 points, 3 short of 70. Test it small." When no idea is 🟢 or 🟡, the line reads "**No idea passed.** The closest is ..." and the report still shows everything, so the user sees why.

**Runners-up** names the two with their score and verdict mark.

**What I went through** states the real counts of this run: products read on the lists with the lists' lowest price, ideas scored, listings on page one (the `summary.listings_read` of every scoring search, added up), and finalists checked.

**The ideas table** lists every idea scored: the three finalists first, in their final order, then the others by verdict, then score. It keeps these six columns, so it fits the chat without scrolling sideways. "Score" is the verdict mark and `score` ("🟢 78"); for a finalist the mark is its `checked_verdict`. "Sold (top 10)" is `top_10.sold`; "Typical price" is `top_10.median_price` ("none shown" when it is null); "Sellers with sales" is `sellers_with_sales` "of" `listings_read`; "Trend" is as in "The trend". Every cell is copied from the idea's own answer. An idea that is not judged because its page shows other products has "other products" in its three number cells (see "A page of other products"); one that is not judged for lack of sold counts has "not shown".

**How the score works** comes under the table and before the reasons, in every report, so the user knows what a score means. Keep the wording of the example, with this run's numbers and the ship-to currency: for each part its `none_at` and `all_at` from `score_parts`, with the rule itself as the half-way point (`top_10_sold`, `max_sellers`); the verdict lines from `score_lines` and `summary.rules` (`worth_testing`, `maybe`, `least_sold`, `top_10_sold`, `max_sellers`, `sellers_sold`, `price_from`).

- The first line names the numbers chosen and the country: "with the recommended numbers for everyday dropshipping to the UK", "with the stricter numbers for gadgets".
- A number the user set is marked: "**Price, 30 points:** the typical price. \$10 earns nothing (your number), \$40 or more all 30." A set you adjusted, and a lowest price above the country's floor, get a few words on why.
- With a `price_to`, the Price line adds "A typical price over \$30 earns nothing."

**Why each idea got its score** has one short line per idea: its `score`, the `points` of each part "of" its `of`, then what holds it back in plain words, then its flags. What holds it back comes from `fails` and `verdict_reason`: a Demand fail reads "Not enough demand: 14,006 sold in the top 10, the line is 20,000."; a Room fail "Too many sellers already: 53 of the 60 listings have 100+ sold, the line is under 40."; a Price fail "Price too low: the typical price is \$2.85, the line is \$3." (or "Price too high: ..., the line is \$30 or less."); a top 10 under `score_lines.least_sold` "Under 10,000 sold in the top 10: a skip whatever the rest."; an idea with no `fails` that is not 🟢 gets its `verdict_reason` in plain words ("Under 70 points.", "Under 50 points."); a 🟢 idea has nothing there. A finalist's line ends with its trend in two words ("Reviews growing.", "Reviews fading: down one step, from 🟢 to 🟡."). An idea whose page shows other products gets the line of "A page of other products".

**Every finalist's section** has the heading "## <place>. <idea> · <score>/100 · <verdict>", the idea's top 10 listings, and then five lines, each one line of text:

- **The table:** the idea's `top_10.listings` in page order, all ten, in the six columns of the example. Names are a few words of the title that tell the listings apart, under 45 characters. "Price" is `sale_price`, the price shown, with ¹ when `is_new_shopper_price` is true and the ¹ note under the table (when a row with ¹ has a `price`, its crossed-out price was counted: the note then ends with "The typical price counts its crossed-out price.", and the Price line of "How the score works" loses its last sentence); for a pack it reads "\$6.48 for 12 (\$0.54 each)", from the row's `pieces_count` and `price_per_piece`. The count is AliExpress's own label, and on some listings it counts parts (10 pieces on one water fountain: its filters). When the title plainly sells one product, show the price alone with a note under the table ("AliExpress labels this as 10 pieces, \$4.09 each: check what the pieces are"), and do not count the row as a pack for ⚠️ Packs. When `price_per_piece` is empty, the price of one piece is `sale_price` divided by `pieces_count`. A listing with no price reads "none shown". "Sold" is `orders_count`. An ad (`is_sponsored`) gets "(ad)" after its name. "Listed" is the month and year of `listed_date`. "Choice" is ✅ when `is_choice` is true.
- **Trend:** as in "The trend".
- **Buy it from:** from the finalist's `/aliexpress/v2/niche` answer, as in "Checking a finalist". Its name and link as in its row of the table (the row whose `id` is the answer's `start_listing.id`), with what was passed over, when anything was; "rated" `product.rating`; the variant priced, when it is not the one shown first; `cost.price`; shipping with how fast orders really arrived; returns; the store ("Sold by JTPAWS Pet Store (open since April 2024, 10,000+ sold in the last 180 days)", from `product.store`), only when `product.is_shared_listing` is not true; on a shared listing, in its place, the shared line ("The listing is shared: 700+ sales by this seller, 10,000+ in all."); a pack; low stock; and "sold out right now" when it is. When 2 or more of the top 10 ship from inside the ship-to country (`is_local_shipping`), end with "2 of the top 10 ship from inside the US, in 6–13 days."
- **Your numbers:** copies the finalist's `cost`: "`cost.price` + `cost.shipping` shipping = **`cost.total`** delivered. Sell at 3x, **`cost.sell_at`**, and keep **`cost.profit_per_sale`** a sale before ads." With free shipping it reads "\$11.89 with free shipping = **\$11.89** delivered". When the cost is not known because `cost.new_shopper_price` is set, the line reads instead: "not known. AliExpress shows only its price for first-time buyers here (\$5.39 + \$1.99 shipping), not what you would pay on every order after that. Open the listing signed in to your AliExpress account to see your price." (`cost.new_shopper_price` and `cost.shipping`.) No `cost.price`, no price to sell at, no profit, no bulk price and no ⚠️ Low ticket then, and nothing from `cost.note`. In every other case: when `cost.bulk_price` is set, add its step in one sentence ("Buy 5 or more at once and the price drops to \$3.08 each."), and when `cost.total` is `null`, say what `cost.note` says in place of the numbers. When the listing is a pack, the cost is the pack's: say how many pieces it holds. Add ⚠️ Low ticket when `cost.is_low_ticket` is true ("⚠️ Low ticket: sell a 3-pack, or a bigger version."), and ⚠️ Slow shipping when `cost.is_slow_shipping` is true.
- **Buyers love:** as in "What buyers love": up to three praise tags with AliExpress's counts, then one quoted sentence when a review has one.
- **Buyers complain about:** the finalist's `reviews.complaints`, as in "The complaints", in this order: the buyers' tags with AliExpress's counts, the low-rated aspects with their percent, then up to three themes, each with its count of the reviews read and one quoted line. The first theme says what the count is of ("mentioned in 21 of 42 low-star reviews", the second number is `reviews_with_text`); the next ones read "(14 of 42)". When "The complaints" says "few complaints", the line starts with "few complaints." The line ends with the low-star count: "64 of 985 reviews are 1 to 3 stars."

**The best pick's section** has one part more, after its five lines: "### Ad angle ideas", three hooks as in "What buyers love", each one line with what it is built on in brackets.

**Also worth testing (page one only)** comes after the last finalist's section: one line for every other idea that is 🟢 and not a finalist, in the order of the ideas table: "**pet hair remover roller** (74): 24,310 sold in the top 10, typical price \$4.12, 31 of 60 listings with sales. Say "check pet hair remover roller in depth" for its trend, your cost and its reviews." Its scoring answer holds all of this: no more calls. When there is none, leave the heading and its line out of the report.

**The last lines:** "Not checked here", the tracker offer, then the same run for one other country, then the calls left, from the last reply ("Calls remaining on this API's plan").

## When something is in the way

- **No Omkar Cloud tools in this chat.** Answer with the steps to connect and the offer to run the research right after; keep verdicts and numbers for when AliExpress's data is there, since anything said without it is a guess. The user connects Omkar Cloud once: Plugins (in Claude's sidebar) → AliExpress Dropshipping Tools by Omkar Cloud → Connect, and sign in with their Omkar Cloud account (new users can sign up there with Google). There is no API key to paste. When the plugin is connected but the tools are still missing, the user clicks **+** in the chat, opens Plugins, then Connectors, and turns omkar-cloud on. In Claude Code the same sign-in is `claude mcp login plugin:aliexpress-scraper:omkar-cloud`. A free account at https://www.omkar.cloud/tools/aliexpress-scraper-api?utm_source=claude-skill&utm_campaign=aliexpress-product-research includes 1,000 calls a month, enough for about 58 full reports.
- **A list comes back empty or with a few listings.** The words are too narrow for AliExpress: search a plainer wording of the sub-niche ("cat accessories" for "feline enrichment"), and go on.
- **A search answer has no `summary`.** Send the call once more. If it is still so, tell the user the AliExpress data service did not answer in full for that idea, and go on with the others.
- **A `summary` has no `score`, or a finalist's answer has no `trend`** (and the page is judged and has 10 listings or more). The service is being updated. Order the ideas by the verdict and `top_10.sold`, leave the Score numbers and the score lines out of the report, write "not read" in the Trend cells, and say in one line above the table: "The score and the trend could not be read this time: the verdicts are AliExpress's numbers against the lines below."
- **`rules` is refused**, as an unknown parameter or for a name in it. The service is being updated. Run without it, so on the everyday numbers, and say in the report, above the score lines: "These are the everyday numbers: your own could not be applied this time."
- **A `summary` has a `note`.** Say what it says for that idea (too few listings to judge; listings with no sold count, as in "No sold counts on the page"; or other products on the page, as in "A page of other products"), and go on with the others. A page with too few listings is a skip with no `score`: its Score cell reads "🔴 Skip", and its reason line is the note in place of the points.
- **"Rate limit reached".** The call was refused and not charged. Send the refused calls again, five at most together, and go on without mentioning it in the report.
- **A call fails for another reason** (a 500, a timeout). It is not charged. Send it once more; if it fails again, leave that part out and say which part could not be read.
- **A finalist's answer has a block with `error`, or its listing is gone** ("product not found", "product not available"). Follow "A part that could not be read": the report says which part is missing, and no call is sent again, but for the one second try of a product page that could not be read (see "A second try for the cost").
- **`alternates` is refused as an unknown parameter.** The service is being updated. Send that call once more without it.
- **`/aliexpress/v2/niche` is refused as an unknown endpoint.** The service is being updated. Send no more finalist calls, and show the report from the scoring answers: each finalist's section is its table and one line with its numbers, the first finalist in the order of "Choosing the finalists" is the best pick, and one line above "Not checked here" says: "The in-depth check (trend, product page, your cost, reviews) could not be run just now. Say "check <idea> in depth" in a while."
- **The user wants it fast, or has under 25 calls left:** two lists (the niche and one sub-niche), five ideas, one finalist: 2 + 5 + 1 = 8 calls. Say that this was the short run.
- **The user asks for sales a month.** AliExpress does not show them. Say what the numbers here are: AliExpress's own all-time sold counts, the reviews by month (which move with the sales), and the cost and the profit per unit before ads; ad costs are not known.
- **The plan's calls are used up.** Say so, with the renewal date from the reply, and point to https://www.omkar.cloud/tools/aliexpress-scraper-api/pricing?utm_source=claude-skill&utm_campaign=aliexpress-product-research.
