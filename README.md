# eBay Sold Listings Scraper - Sold Prices, Dates & Price Stats

Get eBay sold (completed) listings by keyword: sold price, sold date, condition, shipping, auction or buy-it-now, bids, location, seller, link and photo, plus a free price summary per keyword (average, median, quartiles, sell-through rate). eBay.de today. $0.002 per listing.

**[Run it on Apify](https://apify.com/pomlabs/ebay-sold-listings?utm_source=github&utm_medium=readme&utm_campaign=ebay-sold-listings)**: no install, free credit on a new Apify account.

Find out **what things actually sell for on eBay**. Give keywords, get the **sold** (completed) listings with the real sold price, the sold date, condition, shipping, auction, buy-it-now or best offer (and whether the offer was accepted), bids, item location, seller, seller feedback and seller type, product id, link and full-size photo, on **8 eBay sites**.

Each keyword also gets a **free analysis row**: the **recommended price** with outliers left out, the price range, a confidence level, **sales per day**, the weekly median price with the **price trend**, auction vs fixed-price and new vs used medians, the share of accepted best offers and the **sell-through rate**. That is what resellers, appraisers and pricing tools look for.

Optional: open the **item page** of the first listings for the category path, item specifics (brand, model, storage...), product ids (GTIN, MPN), quantity sold, watchers and the return policy.

You pay only for listings delivered. Keywords with no results, blocked pages and unavailable sites are listed with the reason and never charged.

> **Sites:** all 13: eBay.com, eBay.co.uk, eBay.de, eBay.fr, eBay.it, eBay.es, eBay.ca, eBay.com.au, eBay.at, eBay.ch, eBay.ie, eBay.nl and eBay.pl.

## What you get

For each listing:
- Item ID (`itemId`, also `listingId`), title, link, photo and **full-size photo**
- **Sold price** (number and the text eBay shows), currency, **sold date** (`soldDate`, `soldAt`)
- `priceIsListedPrice`, `bestOfferAccepted`, `hasBestOffer`: whether the price is the listed one or an accepted offer (eBay shows accepted offers struck through)
- Condition, buying format (`auction`, `buy_it_now`, `best_offer`) and number of bids
- Shipping cost, currency and type (`free`, `paid`, `not_specified`)
- Item location; seller name, positive feedback %, feedback count and **seller type** (`private` or `business`, where eBay shows it)
- Product rating and eBay product id (`epid`) when the card has them
- The keyword, the site, the total results eBay reports and the time it was read
- With `includeDetails`: `categoryPath`, `categoryId`, `breadcrumbs`, `itemSpecifics`, `conditionDetails`, `productDetails` (GTIN, MPN, brand, model), `quantitySold`, `quantityAvailable`, `watchers`, `returnsAccepted`, `freeReturns`, `returnsText` and the seller description link
- With `includeRaw`: every text of the listing card

For each keyword (free, optional):
- `recommendedPrice`, `priceRange`, `outliersRemoved`, `confidence` and `confidenceNote`
- Average, median, min, max, 25th and 75th percentile prices
- `salesPerDay`, `sampleDays`, `weeklyMedianPrice` and `priceTrendPercent`
- `medianPriceAuction`, `medianPriceFixedPrice`, `medianPriceNew`, `medianPriceUsed`, `bestOfferAcceptedShare`
- Sold total, completed total and **sell-through rate** (sold / completed)

## Use cases

- **Reselling and flipping:** check the real resale value before you buy at a garage sale, an auction or a liquidation lot.
- **Pricing your own listings:** start from the recommended price, and see whether auctions or fixed price sell higher.
- **Market research:** sales per day, weekly price trend and sell-through show how fast a product moves and where the price is going.
- **Monitoring:** schedule the run with `deltaMode` and get only the sales you have not received before, never charged twice.
- **Appraisal and insurance:** document the market value of used items with dated sales.
- **Catalog building:** item specifics and GTIN/MPN from the item page.

## Input

| Field | Type | Description |
|---|---|---|
| `keywords` | array of strings | What to search, one per line (also `searchQueries`, `query`, `search`) |
| `site` | string | `com`, `co.uk`, `de` (default), `fr`, `it`, `es`, `ca`, `com.au`, `at`, `ch`, `ie`, `nl`, `pl` |
| `maxItems` | integer | Listings per keyword, 1 to 2,000. Default `50` (also `count`, `maxItemsPerQuery`) |
| `soldWithinDays` | integer | Only sales of the last N days (also `daysToScrape`, `days`) |
| `condition` | array | `new`, `open_box`, `refurbished`, `used`, `for_parts`. Empty: any |
| `minPrice`, `maxPrice` | number | Price range, in the site currency |
| `sort` | string | `endedRecently` (default), `priceHigh`, `priceLow`, `bestMatch`, `newlyListed`, `endingSoonest`, `distanceNearest` |
| `buyingFormat` | string | `all`, `auction`, `buyItNow`, `acceptsOffers` |
| `itemLocation` | string | `default`, `domestic`, `worldwide` |
| `sellerCountry` | string | Only items located in this country (US, GB, DE, CN, JP...) |
| `postalCode` | string | Delivery postal code (shipping costs and distance sort) |
| `sellerType` | string | `any`, `private`, `business` (EU sites) |
| `categoryId` | string | eBay category number |
| `aspectFilter` | object | Item specifics, e.g. `{"Brand": "Apple", "Storage Capacity": ["128 GB"]}` |
| `freeShippingOnly` | boolean | Only free shipping |
| `exactMatch` | boolean | Exact phrase |
| `excludeKeywords` | array | Words to leave out (case, box, broken...) |
| `skipOtherModels` | boolean | Drop listings that name another model than the keyword (PS4 when you searched PS5) |
| `soldOnly` | boolean | `true` (default): only sold. `false`: all completed listings (also `includeCompletedListings`) |
| `includeSummary` | boolean | The free analysis row per keyword. Default `true` |
| `deltaMode` | boolean | Only sales not delivered before for the same keyword, site and filters (also `onlyNewSales`); `deltaStateKey` keeps separate monitors |
| `includeDetails`, `maxDetails` | boolean, integer | Open the item page of the first N listings (default 10) |
| `includeRaw` | boolean | Every text of the listing card |
| `maxWaitSeconds` | integer | Stop and return what was read after N seconds |

```json
{ "keywords": ["nintendo switch oled"], "site": "de", "maxItems": 50, "condition": ["used"], "soldWithinDays": 30 }
```

The input names of the other eBay sold scrapers (`searchQueries`, `count`, `daysToScrape`, `onlyNewSales`, `includeCompletedListings`...) work too, so you can switch without changing your input.

## Output

A sold listing:

```json
{
  "itemId": "147687974443",
  "sold": true,
  "title": "Nintendo Switch OLED Bundle - White Console, Box, Game, Dock, Grip, Power, HDMI",
  "soldPrice": 409,
  "currency": "AUD",
  "priceText": "AU $409,00",
  "soldDate": "2026-11-25",
  "condition": "Gebraucht",
  "shippingCost": 54.68,
  "shippingCurrency": "EUR",
  "listingType": null,
  "bids": null,
  "itemLocation": "aus Australien",
  "seller": "ultimate_hub",
  "sellerFeedback": "99,8% positiv (1.079)",
  "url": "https://www.ebay.de/itm/147687974443",
  "image": "https://i.ebayimg.com/images/g/GBIAAeSwhCJq~umM/s-l500.jpg",
  "keyword": "nintendo switch oled",
  "site": "de",
  "status": "ok"
}
```

The summary row:

```json
{ "type": "summary", "keyword": "nintendo switch oled", "site": "de", "currency": "USD", "listingsInSample": 50, "pricesUsed": 19, "averagePrice": 179.09, "medianPrice": 180, "minPrice": 11.99, "maxPrice": 358.03, "p25Price": 149.59, "p75Price": 240, "soldTotal": 218, "completedTotal": 247, "sellThroughRate": 0.883, "status": "ok"}
```

Prices are shown as eBay shows them, in the seller's currency when the seller is abroad. The summary uses the listings in the most common currency of the sample (`pricesUsed`).

## Pricing

**$0.002 per listing** on the free plan, less on paid Apify plans (Bronze $0.0018, Silver $0.0016, Gold and up $0.0015). Item page details: **$0.004 per enriched listing** (Bronze $0.0036, Silver $0.0032, Gold and up $0.003), only when it opened. The analysis row, errors and empty keywords are free. No start fee. Set a maximum cost per run in the Apify console and the Actor stops cleanly at it.

## FAQ

**Do I need an eBay account?** No.

**Why are some prices in another currency?** eBay shows sales of sellers abroad in their currency, and eBay.com may convert prices to the currency of the reading location. The analysis uses the most common currency of the sample.

**Are these real sale prices?** Yes: the price eBay shows on the sold listing, as on the website.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~ebay-sold-listings/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"keywords": ["nintendo switch oled"], "site": "de", "maxItems": 50}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/ebay-sold-listings").call(run_input={"keywords": ["nintendo switch oled"], "site": "de", "maxItems": 50})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add ebay-sold-listings "https://mcp.apify.com?tools=pomlabs/ebay-sold-listings" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=ebay-sold-listings)
