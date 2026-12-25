# AliExpress Dropshipping Tools by Omkar Cloud

Two AliExpress jobs for dropshippers in Claude, on live AliExpress data:

- **Product research.** Claude finds products worth dropshipping from AliExpress, scored from AliExpress's own sold counts, for the country your customers are in.
- **Price tracking.** Claude finds the best-selling AliExpress products for any keyword (or takes your suppliers' links), checks their prices every morning, and tells you what changed and what it does to your margin.

## Product research

```
Find me a product to dropship from AliExpress in pet supplies.
```

A report from 25 December 2026, for shoppers in the US (5 of the 10 ideas):

| Idea | Verdict | Sold (top 10) | Typical price | New listings selling | Sellers with sales |
|---|---|---|---|---|---|
| Flapping bird cat toy | 🟢 Worth testing | 68,601 | $6.05 | 3 | 27 of 60 |
| Washable dog pee pad | 🟡 Maybe | 37,687 | $3.14 | 1 | 33 of 60 |
| Sisal cat scratcher | 🟡 Maybe | 50,791 | $8.22 | 0 | 36 of 60 |
| Stainless steel raised cat bowl | 🔴 Skip | 95,389 | $2.59 | 2 | 51 of 60 |
| Cat litter mat | 🔴 Skip | 90,863 | $1.33 | 2 | 35 of 60 |

Name a niche or your own product ideas. Claude works in three passes:

1. **Wide.** It reads about 240 best sellers in the niche and picks ten product ideas.
2. **Screen.** For each idea it reads page one of AliExpress (60 listings) and runs five checks (enough buyers, still rising, not every seller has it yet, a price that leaves room, buyers who like it) for a verdict. Before it starts, Claude asks which country your customers are in (recommending your own), then which numbers to judge by for it, with a recommended set for the kind of product, a stricter one, a looser one, or your own. The lowest price is set for you, in that country's currency. You can also set the numbers in your message: "price from 10 dollars, at least 50,000 sold".
3. **Deep.** Each of the three best ideas is checked in one call: the product page of the listing to start with (price, bulk price, shipping, how fast orders really arrive, returns, store), your cost per unit delivered and the price to sell at, a second search under other words to see whether the verdict holds, and its 1 to 3 star reviews, counted by what buyers complain about.

You get a ranked table with a worth testing, maybe or skip verdict for all ten ideas, a best pick and two runners-up checked in depth with your cost per unit delivered and the price to sell at, and the ten listings you are up against, for those three and for every other idea that passes. Ads and packs are marked, so a pack of 26 is not read as one item, and a new-shopper price (a first-order price) is never used as your cost.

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

From the next check on, every report shows each product's old price, new price and change, your margin (tell Claude what you sell it for), stock, and what else moved: its lowest price so far, low stock, sold out, back in stock, shipping, Choice, coupons, or a target price reached. New-shopper prices are marked, and your margin always uses the regular price. Say "Run this every morning at 8." to get it daily.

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

- `Find me a product to dropship from AliExpress in pet supplies.`
- `Is a cat water fountain worth dropshipping? My customers are in Germany.`
- `Find me a product to dropship in kitchen for the UK, price from 10 pounds, at least 30,000 sold.`
- `Compare these ideas: posture corrector, car phone holder, cat water fountain.`
- `Find the 10 best-selling LED face masks on AliExpress and track their prices.`
- `Track these AliExpress products:` and paste your supplier links.
- `I sell the HTMCK mask at 39.99. Warn me when my margin drops under 20 dollars.`
- `Run this every morning at 8.`

Works for 64 ship-to countries (US, UK, Germany, France, Canada, Australia, Brazil, ...), in each country's currency, or in the one you ask for ("ship to the US, prices in euros").

## Pricing

One product research report takes 17 calls (4 best-seller lists, 10 ideas screened, 3 checked in depth). Each product price-checked uses one call, so a daily check of 10 products takes about 300 calls a month.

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
| `skills/aliexpress-product-research/SKILL.md` | Product research: the three passes, the checks, the verdicts and the report layout |
| `skills/aliexpress-price-tracker/SKILL.md` | Price tracking: the steps, the margin and the report layout Claude follows |
| `.mcp.json` | Connects Claude to the Omkar Cloud AliExpress data |

Questions: [contact us](https://www.omkar.cloud/contact-us).
