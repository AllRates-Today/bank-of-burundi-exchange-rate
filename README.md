# Banque de la République du Burundi Exchange Rates API — bank-of-burundi-exchange-rate

[![npm version](https://img.shields.io/npm/v/bank-of-burundi-exchange-rate.svg)](https://www.npmjs.com/package/bank-of-burundi-exchange-rate)
[![license](https://img.shields.io/npm/l/bank-of-burundi-exchange-rate.svg)](https://github.com/AllRates-Today/bank-of-burundi-exchange-rate/blob/main/LICENSE)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](https://www.npmjs.com/package/bank-of-burundi-exchange-rate)
[![TypeScript](https://img.shields.io/badge/TypeScript-types%20included-3178C6.svg)](https://www.typescriptlang.org/)
[![USD/BIF today](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fbrb%3Fsource%3DUSD%26target%3DBIF&query=%24.rate&label=USD%2FBIF%20official%2C%20Banque%20de%20la%20R%C3%A9publique%20du%20Burundi&color=0A7E8C&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/brb/)
[![rate date](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fallratestoday.com%2Fapi%2Fopen%2Fcentral-bank%2Fbrb%3Fsource%3DUSD%26target%3DBIF&query=%24.rate_date&label=rate%20date&color=555&cacheSeconds=3600)](https://allratestoday.com/central-bank-rates-api/brb/)

**Official Banque de la République du Burundi (Burundi) daily exchange rates for Node.js and TypeScript. The published central bank rates behind tax filings, customs valuations, audits, and compliant invoicing — not market estimates, but the numbers Banque de la République du Burundi itself prints, every business day.**

## 🚀 Why this client?

- 🏛️ **Official rates** — Banque de la République du Burundi's own table, with the publisher's own `rate_date` on every response
- 📅 **History back to 2024** — point-in-time tables and daily series for any past date
- 🔀 **Official vs derived, always flagged** — computed inverse/cross pairs carry `derived: true`, never mixed with official prints
- ⚡ **Zero dependencies** — pure ESM + CJS over global `fetch`; Node 18+, Bun, Deno, and edge runtimes
- 🔷 **Type-safe** — full TypeScript definitions shipped with the package
- 🧾 **Compliance-grade metadata** — `rate_type`, publication date, and source disclaimer on every response

> **Official rate, not mid-market:** every value here is a number Banque de la République du Burundi itself published, fixed once printed and carrying the central bank's own `rate_date` — what filings and audits require. Need the live mid-market rate for pricing or display instead? Use the [mid-market API](https://allratestoday.com/docs/) or [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk). The two can diverge by several percent.

## 🔑 Get your API key

Get a free API key at [allratestoday.com/register](https://allratestoday.com/register) — no credit card required. Latest rates are on every plan, including free.

## 📈 Latest official table

[![Latest Banque de la République du Burundi table](https://allratestoday.com/api/open/central-bank/brb/table.svg)](https://allratestoday.com/central-bank-rates-api/brb/)

The image is rendered live from the keyless endpoint, so it follows the central bank's publications on npm and on GitHub alike without a new release. The same table as text is folded below for search and copy-paste: on GitHub [a daily Action](.github/workflows/daily-table.yml) refreshes it whenever the central bank publishes a new table; on npm it is as of the package's publish date.

<!-- daily-table:start -->
<details>
<summary>Table as text: published 2026-12-29 by Banque de la République du Burundi — 57 rates. Updated 2026-12-29.</summary>

| Base | Quote | Type | Rate |
| --- | --- | --- | ---: |
| AUD | BIF | buy | 1950.7715 |
| AUD | BIF | middle | 1966.5035 |
| AUD | BIF | sell | 1982.2356 |
| CAD | BIF | buy | 2086.4567 |
| CAD | BIF | middle | 2103.2829 |
| CAD | BIF | sell | 2120.1092 |
| CHF | BIF | buy | 3462.9058 |
| CHF | BIF | middle | 3490.8324 |
| CHF | BIF | sell | 3518.7591 |
| CNY | BIF | buy | 449.0063 |
| CNY | BIF | middle | 452.6273 |
| CNY | BIF | sell | 456.2483 |
| DKK | BIF | buy | 427.7016 |
| DKK | BIF | middle | 431.1508 |
| DKK | BIF | sell | 434.6 |
| EUR | BIF | buy | 3196.9964 |
| EUR | BIF | middle | 3222.7786 |
| EUR | BIF | sell | 3248.5609 |
| GBP | BIF | buy | 3829.8681 |
| GBP | BIF | middle | 3860.7542 |
| GBP | BIF | sell | 3891.6402 |
| JPY | BIF | buy | 18.4129 |
| JPY | BIF | middle | 18.5614 |
| JPY | BIF | sell | 18.7099 |
| KES | BIF | buy | 23.0571 |
| KES | BIF | middle | 23.243 |
| KES | BIF | sell | 23.429 |
| KWD | BIF | buy | 9623.2284 |
| KWD | BIF | middle | 9700.8351 |
| KWD | BIF | sell | 9778.4418 |
| NOK | BIF | buy | 301.7848 |
| NOK | BIF | middle | 304.2186 |
| NOK | BIF | sell | 306.6523 |
| RWF | BIF | buy | 2.0293 |
| RWF | BIF | middle | 2.0457 |
| RWF | BIF | sell | 2.0621 |
| SAR | BIF | buy | 799.2848 |
| SAR | BIF | middle | 805.7307 |
| SAR | BIF | sell | 812.1765 |
| SEK | BIF | buy | 284.8867 |
| SEK | BIF | middle | 287.1842 |
| SEK | BIF | sell | 289.4817 |
| TZS | BIF | buy | 1.0669 |
| TZS | BIF | middle | 1.0755 |
| TZS | BIF | sell | 1.0841 |
| UGX | BIF | buy | 0.6946 |
| UGX | BIF | middle | 0.7002 |
| UGX | BIF | sell | 0.7058 |
| USD | BIF | buy | 2997.3181 |
| USD | BIF | middle | 3021.49 |
| USD | BIF | sell | 3045.6619 |
| XDR | BIF | buy | 3979.7041 |
| XDR | BIF | middle | 4011.7985 |
| XDR | BIF | sell | 4043.8928 |
| ZAR | BIF | buy | 167.8021 |
| ZAR | BIF | middle | 169.1554 |
| ZAR | BIF | sell | 170.5086 |

</details>

Source: [Official rates published by BRB, served by AllRatesToday](https://allratestoday.com/central-bank-rates-api/brb/). Rates are as printed by the central bank; AllRatesToday is not affiliated with it.
<!-- daily-table:end -->

## 📦 Installation

```bash
npm install bank-of-burundi-exchange-rate
```

```bash
yarn add bank-of-burundi-exchange-rate
```

```bash
pnpm add bank-of-burundi-exchange-rate
```

Requires Node 18+ (global `fetch`); also runs on Bun, Deno and edge runtimes. Also published under the org scope as [`@allratestoday/bank-of-burundi-exchange-rate`](https://www.npmjs.com/package/@allratestoday/bank-of-burundi-exchange-rate) — same code, same versions.

## 🏁 Quick start

```js
import { getRate } from 'bank-of-burundi-exchange-rate';

const pair = await getRate('USD', 'BIF', { apiKey: 'art_live_...' });
console.log(pair.rate, pair.rate_date); // the official Banque de la République du Burundi rate, on the central bank's own date
```

## 📚 API reference

- [Latest pair rate](#latest-pair-rate) — one pair from the latest official table
- [Full official table](#full-official-table) — everything the central bank printed, in one call
- [Table for a date](#table-for-a-date) — the official table for an invoice or filing date
- [Daily time series](#daily-time-series) — one pair across a date range

---

### Latest pair rate

Free plan and up. Pairs the central bank does not print directly are resolved from its table and flagged (see *Official vs derived rates* below).

```js
const pair = await getRate('USD', 'BIF', { apiKey: 'art_live_...' });
```

**Response:**

```javascript
{
  bank: 'brb',
  name: 'Banque de la République du Burundi',
  rate_date: '2026-11-27',   // Banque de la République du Burundi's own publication date
  source: 'USD',
  target: 'BIF',
  rate: 3017.22,
  rate_type: 'middle',
  derived: false,
  method: 'published',
  disclaimer: 'Official rates as published by the named central bank. On weekends/holidays the most recent published rate_date is returned.'
}
```

### Full official table

Free plan and up. The complete table for the latest publication date.

```js
import { getLatestRates } from 'bank-of-burundi-exchange-rate';

const table = await getLatestRates({ apiKey: 'art_live_...' });
console.log(table.rate_date, table.rates.length);
```

**Response:**

```javascript
{
  bank: 'brb',
  name: 'Banque de la République du Burundi',
  rate_date: '2026-11-27',
  rates: [
    { "base": "USD", "quote": "BIF", "type": "middle", "value": 3017.22 },
    { "base": "USD", "quote": "BIF", "type": "sell", "value": 3041.3578 },
    { "base": "USD", "quote": "BIF", "type": "buy", "value": 2993.0822 },
    // … the rest of the official table (19 currencies vs BIF)
  ],
  disclaimer: '…'
}
```

### Table for a date

Medium plan and up. The official table for any date since 2024 — weekends and holidays return the most recent published date, flagged via `published_on_requested_date`, which is exactly the in-force rate a filing needs.

```js
import { getRatesForDate } from 'bank-of-burundi-exchange-rate';

const day = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...' });
// Optionally narrow to one pair:
const one = await getRatesForDate('2026-06-30', { apiKey: 'art_live_...', source: 'USD', target: 'BIF' });
```

**Response:**

```javascript
{
  bank: 'brb',
  requested_date: '2026-06-30',
  rate_date: '2026-06-30',                // the date actually published
  published_on_requested_date: true,      // false when a weekend/holiday fell back
  rates: [ /* the full table for that date */ ],
  disclaimer: '…'
}
```

### Daily time series

Medium plan and up. One resolved rate per publication date — ready for charting, revaluation runs, or audit workpapers.

```js
import { getHistory } from 'bank-of-burundi-exchange-rate';

const series = await getHistory(
  { source: 'USD', target: 'BIF', from: '2026-01-01', to: '2026-11-27' },
  { apiKey: 'art_live_...' }
);
```

**Response:**

```javascript
{
  bank: 'brb',
  source: 'USD',
  target: 'BIF',
  from: '2026-01-01',
  to: '2026-11-27',
  count: 152,
  rates: [
    // one entry per publication date
    { date: '2026-11-27', rate: 3017.22, rate_type: 'middle', derived: false, method: 'published' },
    // …
  ],
  disclaimer: '…'
}
```

Pass `{ symbol: 'USD' }` instead of `source`/`target` to get the raw published rows for one currency (all rate types, no pair resolution).

---

## 🗺️ Currencies covered

Banque de la République du Burundi currently publishes rates covering **19 currencies** against the BIF (as of the latest table):

🇦🇺 `AUD` · 🇨🇦 `CAD` · 🇨🇭 `CHF` · 🇨🇳 `CNY` · 🇩🇰 `DKK` · 🇪🇺 `EUR` · 🇬🇧 `GBP` · 🇯🇵 `JPY` · 🇰🇪 `KES` · 🇰🇼 `KWD` · 🇳🇴 `NOK` · 🇷🇼 `RWF` · 🇸🇦 `SAR` · 🇸🇪 `SEK` · 🇹🇿 `TZS` · 🇺🇬 `UGX` · 🇺🇸 `USD` · `XDR` · 🇿🇦 `ZAR`

## 🏛️ Source

The Banque de la République du Burundi publishes its official spot exchange rates every business day as a PDF bulletin, quoting 19 currencies, including the US dollar, euro, SDR and the East African shillings, as Burundian francs per unit with buying, middle and selling rates. Our history goes back to July 2024, from the bank's daily bulletins and its rates page.

- Publisher's own page: [Cours officiels des changes](https://www.brb.bi/affichagetoustauxchange) · [www.brb.bi](https://www.brb.bi)
- Publication: every business day; the exact schedule, freshness status and any current delay are on the [Banque de la République du Burundi rates page](https://allratestoday.com/central-bank-rates-api/brb/)
- Values are stored unmodified, with the publisher's own `rate_date` on every row — see the [methodology](https://allratestoday.com/official-rates-methodology/)

## 🧭 Reading the numbers

- `value` is always **quote currency per 1 unit of base currency** (`base: "EUR", quote: "USD", value: 1.15` means 1 EUR = 1.15 USD).
- Banque de la République du Burundi quotes **BIF per 1 unit of foreign currency** (e.g. `base: "USD", quote: "BIF"` means BIF per one US dollar).
- Need the other way round? Ask `getRate(target, source)` and the API inverts or crosses for you, flagged `derived: true` — never divide a published rate yourself in a compliance workflow.
- `rate_type` tells you which of the central bank's series a row belongs to (`middle` here); some publishers print buy/sell or several fixings for the same pair.

## 🧩 ERP & accounting systems

Loading the official Banque de la République du Burundi rate into an accounting system is a supported workflow, not a hack. Step-by-step guides with the direction each system expects:

- [Dynamics 365 Business Central](https://allratestoday.com/docs/integrations/business-central/) — built-in Currency Exchange Rate Service, no code
- [Xero](https://allratestoday.com/docs/integrations/xero/) · [QuickBooks Online](https://allratestoday.com/docs/integrations/quickbooks/) · [SAP S/4HANA and ECC](https://allratestoday.com/docs/integrations/sap/) · [Odoo](https://allratestoday.com/docs/integrations/odoo/)

The same keyed endpoints return `?format=csv`, `?format=xml` and `?format=xlsx`, and accept the key as `?api_key=` on the URL for importers that cannot send headers:

```bash
curl "https://allratestoday.com/api/v1/central-bank/brb/latest?format=xml&api_key=art_live_..."
```

## 🤖 AI agents

- MCP server: `npx -y @allratestoday/central-bank-mcp` (stdio) or the hosted endpoint `https://allratestoday.com/api/mcp` — tools for official rates, history, cross-bank comparison and publication calendars
- Already using the general SDK or MCP server? Since 2026-10-01 [`@allratestoday/sdk`](https://www.npmjs.com/package/@allratestoday/sdk) 1.4+ has `officialRates('brb')` and [`@allratestoday/mcp-server`](https://www.npmjs.com/package/@allratestoday/mcp-server) 0.6+ has a `get_official_rates` tool — both return this source's latest table with no key, so you can add it without a second dependency
- Claude Code plugin (no key): `/plugin marketplace add AllRates-Today/claude-code-plugin` then `/plugin install allratestoday@allratestoday` — bundles both MCP servers plus an `/official-rate brb ...` command
- Evaluating? Agents can self-issue a trial key with no signup: `POST https://allratestoday.com/api/agent/keys` (send `Content-Type: application/json`) returns a 100-call key valid 7 days that covers the free-plan methods (latest table, pairs); dated tables and history need the [Medium plan or higher](https://allratestoday.com/pricing/). The MCP servers expose it as `request_trial_key`
- Machine-readable site guide: [llms.txt](https://allratestoday.com/llms.txt) · [for-ai-agents](https://allratestoday.com/for-ai-agents/)

## ⚖️ Official vs derived rates

If Banque de la République du Burundi does not print a pair directly, the API resolves it from the central bank's own table and says so — official and computed values are never confused:

| `method` | `derived` | Meaning |
| --- | --- | --- |
| `published` | `false` | The central bank printed this pair directly |
| `inverse` | `true` | Computed as 1 ÷ the published opposite direction |
| `cross` | `true` | Computed via BIF from two published rates |

## 🛡️ Error handling

Errors are thrown as `Error` with `status` (HTTP code) and `body` (the API's JSON error) attached:

```js
try {
  const pair = await getRate('USD', 'XXX', { apiKey: 'art_live_...' });
} catch (err) {
  console.log(err.message); // human-readable reason
  console.log(err.status);  // e.g. 404
}
```

| Status | Meaning |
| ------ | ------- |
| — | Missing `apiKey` (thrown before any request) |
| `400` | Malformed date or parameters |
| `401` | Invalid API key |
| `403` | Endpoint needs the [Medium plan or higher](https://allratestoday.com/pricing/) (historical dates & series) |
| `404` | Pair or date range not covered by Banque de la République du Burundi |
| `429` | Monthly quota exceeded |

## 🔷 TypeScript

Full definitions ship with the package — no `@types` install:

```ts
import type { LatestRates, PairRate, DatedRates, RateEntry, HistoryQuery, RequestOptions } from 'bank-of-burundi-exchange-rate';
```

## 📦 CommonJS

```javascript
const { getRate } = require('bank-of-burundi-exchange-rate');

getRate('USD', 'BIF', { apiKey: 'art_live_...' }).then((pair) => console.log(pair.rate));
```

## 💡 Quota tips

- Rates change once per business day — cache the official table locally and a small monthly quota goes a long way.
- Every request counts toward your AllRatesToday quota, shared across all AllRatesToday endpoints on your key.

## 📖 Methods reference

| Method | Plan | Description |
| ------ | ---- | ----------- |
| `getRate(source, target, { apiKey })` | Free | Latest rate for one pair, resolved from the official table |
| `getLatestRates({ apiKey })` | Free | The central bank's full latest official table |
| `getRatesForDate(date, { apiKey, source?, target? })` | Medium and up | The official table (or one pair) for a YYYY-MM-DD date |
| `getHistory({ symbol \| source+target, from?, to? }, { apiKey })` | Medium and up | Daily series since 2024 |

## 📥 Bulk data (no key)

Need the whole archive rather than an API call? The same official tables are mirrored daily as open data:

- Hugging Face: [AllRatesToday/central-bank-exchange-rates](https://huggingface.co/datasets/AllRatesToday/central-bank-exchange-rates) — one CSV per institution (`rates/brb.csv`)
- Kaggle: [allratestoday/central-bank-exchange-rates](https://www.kaggle.com/datasets/allratestoday/central-bank-exchange-rates)
- Raw JSON on GitHub: `https://raw.githubusercontent.com/AllRates-Today/central-bank-exchange-rates/main/data/brb/latest.json`

## 🔗 Links

- **Website:** [allratestoday.com](https://allratestoday.com)
- [Banque de la République du Burundi rates page](https://allratestoday.com/central-bank-rates-api/brb/) — live table, publication cadence, FAQ
- [All central bank sources](https://allratestoday.com/central-bank-rates-api/) · [Full list of 141 central banks and 68 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) — one API, the same response shape for every source
- [Download central bank rates](https://allratestoday.com/download-central-bank-rates/) — every bank's latest table and history as Excel, CSV or JSON
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [Package docs on the site](https://allratestoday.com/docs/sdk/bank-of-burundi-exchange-rate/) · [ERP integration guides](https://allratestoday.com/docs/integrations/)
- [API documentation](https://allratestoday.com/docs/#central-bank) · [Interactive reference](https://allratestoday.com/api-reference/) · [Methodology](https://allratestoday.com/official-rates-methodology/)
- [Register (Free)](https://allratestoday.com/register) · [Dashboard](https://allratestoday.com/profile) · [Pricing](https://allratestoday.com/pricing/)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [GitHub](https://github.com/AllRates-Today/bank-of-burundi-exchange-rate)

## 📜 License

MIT
