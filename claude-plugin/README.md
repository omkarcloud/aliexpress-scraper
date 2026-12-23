# AliExpress Dropshipping Tools by Omkar Cloud

Two AliExpress jobs for dropshippers in Claude, on live AliExpress data:

- **Product research.** Claude finds products worth dropshipping from AliExpress, scored from AliExpress's own sold counts.
- **Price tracking.** Claude checks your AliExpress suppliers every morning and tells you which prices went up or down, your margin, and what is running out of stock.

## Product research

```
Find me a product to dropship from AliExpress in pet supplies.
```

Name a niche or your own product ideas. Claude works in three passes:

1. **Wide.** It reads about 240 best sellers in the niche and picks ten product ideas.
2. **Screen.** For each idea it reads page one of AliExpress (60 listings) and runs five checks: enough buyers, still rising, not every seller has it yet, a price that leaves room, and buyers who like it. Ads and packs on page one are marked, so a pack of 26 is not read as a single item. Before it starts, Claude asks which numbers to judge by (recommended, stricter, looser, or your own). You can also set them in your message: "price from 10 dollars, at least 50,000 sold".
3. **Deep.** The three best ideas: the product page of the listing to start with (price, bulk price, shipping, how fast orders really arrive, returns, store) and its 1, 2 and 3 star reviews with the buyers' follow-ups, grouped into what buyers complain about.

You get a ranked table with a worth testing, maybe or skip verdict for all ten ideas, a best pick with the listings you are up against, your cost per unit delivered and the price to sell at, and two runners-up.

## Price tracking

```
Find the 10 best-selling LED face masks on AliExpress and track their prices.
```

Every report shows each product's price yesterday and today, the change, your margin (tell Claude what you sell it for), stock, and what else moved: low stock, sold out, shipping, Choice, coupons, or a target price reached. New-shopper prices (first-order prices) are marked, and your margin always uses the regular price. Say "Run this every morning at 8." to get it daily.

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
- `Is a cat water fountain worth dropshipping?`
- `Compare these ideas: posture corrector, car phone holder, cat water fountain.`
- `Find me a product to dropship in kitchen, price from 10 dollars.`
- `Find the 10 best-selling LED face masks on AliExpress and track their prices.`
- `Track these AliExpress products:` and paste your supplier links.
- `I sell the HTMCK mask at 39.99. Warn me when my margin drops under 20 dollars.`
- `Run this every morning at 8.`

Works for 64 ship-to countries (US, UK, Germany, France, Brazil, ...), in each country's currency, or in the one you ask for ("ship to the US, prices in euros").

## Pricing

One full product research report takes 26 calls. Each product price-checked uses one call, so a daily check of 10 products takes about 300 calls a month.

| Plan | Calls a month | Research reports a month | Products checked every day |
|---|---|---|---|
| Free | 1,000 | about 38 | about 30 |
| $16 a month | 3,000 | about 115 | about 100 |
| $48 a month | 15,000 | about 576 | about 500 |

[See all plans](https://www.omkar.cloud/tools/aliexpress-scraper-api/pricing?utm_source=github&utm_medium=claude-plugin&utm_campaign=aliexpress-scraper)

## What's inside

| File | What it does |
|---|---|
| `skills/aliexpress-product-research/SKILL.md` | Product research: the three passes, the checks, the verdicts and the report layout |
| `skills/aliexpress-price-tracker/SKILL.md` | Price tracking: the steps, the margin and the report layout Claude follows |
| `.mcp.json` | Connects Claude to the Omkar Cloud AliExpress data |

Questions: [contact us](https://www.omkar.cloud/contact-us).
