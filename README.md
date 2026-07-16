# eBay Scraper - Listings, Prices & Sellers

Extract structured data from [ebay.com](https://ebay.com) — eBay active and sold listings with price, condition, item specifics, images, and seller data. Supports keyword and seller search, incremental change tracking, and price-history research.

**[eBay Scraper - Listings, Prices & Sellers on Apify →](https://apify.com/blackfalcondata/ebay-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 🛒 listing status, 🌍 ebay marketplace, 🏷️ condition, and more.

**Detail enrichment** — Fetch full descriptions, structured metadata for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Result cap** — Stop after N listings (up to 1.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from ebay.com on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from ebay.com.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "Nintendo Switch OLED",
  "country": "US",
  "condition": "used",
  "maxResults": 100
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `itemStatus` | enum | `"active"` | Active — live listings currently for sale. Sold — sold & completed listings for price research (final sale price and sold date). |
| `query` | string | — | What to search for. Use a JSON array for multiple searches, e.g. ["Nintendo Switch OLED","PS5 slim"]. |
| `country` | enum | `"US"` | Which eBay marketplace to search. |
| `condition` | enum | `"any"` | Filter listings by item condition. |
| `minPrice` | integer | — | Only return listings at or above this price (marketplace currency). |
| `maxPrice` | integer | — | Only return listings at or below this price (marketplace currency). |
| `sort` | enum | `"best_match"` | How to order results within each search. |
| `listingType` | enum | `"all"` | Only return listings of this buying format. |
| `freeShipping` | boolean | `false` | Only return listings that ship free. |
| `returnsAccepted` | boolean | `false` | Only return listings from sellers who accept returns. |
| `seller` | string | — | A seller's username. Combine with a search term to narrow to that seller's matching listings, or leave the search term empty to pull the seller's entire listing set (active listings, or full sold history in sold mode). |
| `soldWithinDays` | integer | — | Sold mode only. Keep listings sold within this many days. Leave empty for all sold results eBay returns. Ignored for active listings. |
| `startUrls` | array | — | Paste eBay search URLs or item URLs directly instead of a search term. Active-search URLs and sold-search URLs (…&LH_Sold=1&LH_Complete=1) both work — the URL's own filters are preserved as-is. |
| `maxResults` | integer | `25` | Maximum total listings to return (0 = unlimited). |
| `maxPages` | integer | `5` | Maximum search result pages to scrape per search source. |
| `includeDetails` | boolean | `false` | Off (default) — fast mode: a quick search-results pass returning title, price, condition, and shipping. Best for price scans and high-volume runs. On — deep mode: adds brand, model, MPN, EAN, the full item-specifics table, seller identity, condition text, and the true listing-currency price. Considerably slower. |
| `compact` | boolean | `false` | Output only core fields (for AI-agent/MCP workflows). |
| `incrementalMode` | boolean | `false` | Compare against previous run state to surface only new or changed listings. stateKey is optional — it defaults to a value derived from your search inputs (listing status, query, marketplace, condition, price range) so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe (e.g. "us-switch-oled"). Leave empty to auto-generate from search inputs. |
| `emitUnchanged` | boolean | `false` | When incremental, also emit records that haven't changed. |
| `emitExpired` | boolean | `false` | When incremental, also emit records no longer found. |
| `skipReposts` | boolean | `false` | When incremental, skip listings whose content matches an expired listing from a prior run (cross-run duplicate detection). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `notificationLimit` | integer | `5` | Maximum number of listings included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED listings. Has no effect outside incremental mode. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 32-field schema. Missing values are `null` — never omitted.

- `listingId`
- `title`
- `soldDate`
- `soldDateText`
- `priceText`
- `priceValue`
- `priceCurrency`
- `serpPriceText`
- `shippingText`
- `buyingFormat`
- `bidCount`
- `isAuction`
- `condition`
- `brand`
- `model`
- `mpn`
- `ean`
- `itemSpecifics`
- `imageUrl`
- `galleryUrls`
- `sellerName`
- `sellerFeedbackCount`
- `sellerUrl`
- `canonicalUrl`
- `sourceUrl`
- `sourceCountry`
- `sourceDomain`
- `searchQuery`
- `searchUrl`
- `fetchedAt`
- `detailFetched`
- `contentQuality`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "listingId": "9c84641c0b02af42cb8b18bd717973f8f9d64ec16c7b6404449e80b917189c32",
  "title": "Nintendo Switch – OLED Model w/ Neon Red & Neon Blue Joy-Con and 1 TB microSD",
  "soldDate": "2026-07-15",
  "soldDateText": "Sold Jul 15, 2026",
  "priceText": "$224.95",
  "priceValue": 224.95,
  "priceCurrency": "USD",
  "serpPriceText": "$224.95",
  "shippingText": null,
  "buyingFormat": null,
  "bidCount": null,
  "isAuction": false
}
```

*Truncated — full records contain 32 fields. See Output fields for the complete schema.*

**[Try eBay Scraper - Listings, Prices & Sellers now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/ebay-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.02 |
| Listing (with item details) | $0.004 |
| Listing (fast) | $0.0024 |

See the [actor on Apify](https://apify.com/blackfalcondata/ebay-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape ebay.com?**
Use this actor on Apify to extract structured data from ebay.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get ebay.com data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape ebay.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check ebay.com's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [eBay Scraper - Listings, Prices & Sellers](https://apify.com/blackfalcondata/ebay-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 07*
