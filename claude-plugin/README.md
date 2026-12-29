# AliExpress Dropshipping Tools by Omkar Cloud

Two AliExpress jobs for dropshippers in Claude, on live AliExpress data:

- **Product research.** Claude finds products worth dropshipping from AliExpress, scored from AliExpress's own sold counts, for the country your customers are in. [Watch the video](https://www.youtube.com/watch?v=B8jW91_Gt4o) (4 min).
- **Price tracking.** Claude finds the best-selling AliExpress products for any keyword (or takes your suppliers' links), checks their prices every morning, and tells you what changed and what it does to your margin. [Watch the video](https://www.youtube.com/watch?v=zqdRw_hBmvo) (2 min).

## Product research

```
Find me a winning product to dropship in pet supplies.
```

The report from the video (26 December 2026, for shoppers in the US, 5 of the 10 ideas):

| Idea | Score | Sold (top 10) | Typical price | Sellers with sales | Trend |
|---|---|---|---|---|---|
| Cat window hammock | 🟢 81 | 21,356 | $12.26 | 16 of 60 | ➡️ −33% |
| LED pet nail clipper | 🟢 86 | 43,326 | $13.26 | 27 of 60 | ➡️ −8% |
| Dog stairs for bed | 🟡 71 | 10,932 | $26.19 | 15 of 60 | 📈 +162% |
| Sisal cat scratcher | 🟡 63 | 33,307 | $8.20 | 35 of 60 | not checked |
| Dog treat pouch | 🔴 42 | 27,470 | $3.09 | 37 of 60 | not checked |

The best pick, the cat window hammock, came with its numbers: $11.64 delivered, sell at $34.92, $23.28 a sale before ads.

Name a niche or your own product ideas. Claude works in three passes:

1. **Wide.** It reads about 240 best sellers in the niche and picks ten product ideas.
2. **Score.** For each idea it reads page one of AliExpress (60 listings) and scores it out of 100: demand (what the top 10 listings have sold), competition (how many sellers already sell it) and price (enough room for shipping and ads). Before it starts, Claude asks which country your customers are in (recommending your own), then which numbers to judge by for it, with a recommended set for the kind of product, a stricter one, a looser one, or your own. The lowest price is set for you, in that country's currency. You can also set the numbers in your message: "price from 10 dollars, at least 50,000 sold".
3. **Deep.** Each of the three best ideas is checked in one call: a year of its reviews counted by month, to tell whether it sells more or less now than a quarter ago; the listing to buy from (price, bulk price, shipping, how fast orders really arrive, returns, store); your cost per unit delivered, the price to sell at and your profit per sale before ads; what buyers love about it; and what they complain about in its 1 to 3 star reviews.

You get a ranked table with a score and a worth testing, maybe or skip verdict for all ten ideas, and a best pick and two runners-up checked in depth: the trend, the ten listings you are up against, your numbers, what buyers love and complain about, and ad angle ideas for the best pick. Ads and packs are marked, so a pack of 26 is not read as one item, and your cost never comes from a new-shopper price (a first-order price) or a crossed-out one.

## Price tracking

```
Find the 10 best-selling LED face masks on AliExpress and track their prices.
```

The first report from 25 December 2026 (3 of the 10 products):

| Product | Variant | Price | Shipping | Delivery | Stock |
|---|---|---|---|---|---|
| HTMCK 7 Color LED Mask | white | $12.75 | $1.99 | 10–16 days | 187 |
| Wireless 7 Color LED Mask | — | $19.69 | Free | 5–13 days | ⚠️ 3 left |
| 7 Color LED Mask with Neck | Only mask nobox | $36.79 | Free | 7–18 days | 994 |

From the next check on, every report shows each product's old price, new price and change, your margin (tell Claude what you sell it for), stock, and what else moved: its lowest price so far, low stock, sold out, back in stock, shipping, Choice, coupons, or a target price reached. A new-shopper price (only for first-time buyers) is marked, and never counted as a rise, a drop or your cost. Say "Run this every morning at 8." to get it daily.

## Install

**In the Claude app** (web or desktop):

1. Open **Plugins** in the sidebar, then click **Add → Add marketplace**.
2. Type `omkarcloud/aliexpress-scraper`, pick it, then click **Sync**.
3. Open **AliExpress Dropshipping Tools by Omkar Cloud** (it holds both skills), add it, and click **Connect**. Sign up to [Omkar Cloud](https://www.omkar.cloud/tools/aliexpress-scraper-api?utm_source=github&utm_medium=claude-plugin&utm_campaign=aliexpress-scraper) with Google, then click **Allow**. Free: 1,000 calls every month, no credit card.

**In Claude Code:**

```bash
claude plugin marketplace add omkarcloud/aliexpress-scraper
claude plugin install aliexpress-scraper@omkarcloud-aliexpress
claude mcp login plugin:aliexpress-scraper:omkar-cloud
```

## Use it

Say to Claude:

- `Find me a winning product to dropship in pet supplies.`
- `Is a cat water fountain worth dropshipping? My customers are in Germany.`
- `Find me a product to dropship in kitchen for the UK, price from 10 pounds, at least 30,000 sold.`
- `Compare these ideas: posture corrector, car phone holder, cat water fountain.`
- `Find the 10 best-selling LED face masks on AliExpress and track their prices.`
- `Track these AliExpress products:` and paste your supplier links.
- `I sell the HTMCK mask at 39.99. Warn me when my margin drops under 20 dollars.`
- `Run this every morning at 8.`

Works for 64 ship-to countries (US, UK, Germany, France, Canada, Australia, Brazil, ...), in each country's currency, or in the one you ask for ("ship to the US, prices in euros").

## Pricing

One product research report takes 17 calls (4 best-seller lists, 10 ideas scored, 3 checked in depth). Each product price-checked uses one call, so a daily check of 10 products takes about 300 calls a month.

| Plan | Calls a month | Research reports a month | Products checked every day |
|---|---|---|---|
| Free | 1,000 | about 58 | about 30 |
| $16 a month | 3,000 | about 175 | about 100 |
| $48 a month | 15,000 | about 880 | about 500 |
| $148 a month | 75,000 | about 4,400 | about 2,500 |

[See all plans](https://www.omkar.cloud/tools/aliexpress-scraper-api/pricing?utm_source=github&utm_medium=claude-plugin&utm_campaign=aliexpress-scraper)

## What's inside

| File | What it does |
|---|---|
| `skills/aliexpress-product-research/SKILL.md` | Product research: the three passes, the score, the trend, the verdicts and the report layout |
| `skills/aliexpress-price-tracker/SKILL.md` | Price tracking: the steps, the margin and the report layout Claude follows |
| `.mcp.json` | Connects Claude to the Omkar Cloud AliExpress data |

Questions: [contact us](https://www.omkar.cloud/contact-us).
