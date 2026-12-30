<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=voidu-scraper"><img src="images/banner.png" alt="Voidu Scraper API by Piloterr – scrape Voidu data as JSON" width="100%"></a>
</p>

# Voidu Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=voidu-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Voidu Scraper API** lets you extract public data from Voidu as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Voidu Product API** — Read a Voidu product page from its URL: price, stock, publisher, platforms, release date, description and images, as JSON.
- **Voidu Search API** — Search Voidu game keys by keyword or search URL and get each game's name, price, link and cover image as JSON, with result counts.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Voidu Product API](#voidu-product-api) | `/v2/voidu/product` | 100 | Read a Voidu product page from its URL |
| [Voidu Search API](#voidu-search-api) | `/v2/voidu/search` | 100 | Search Voidu game keys by keyword or search URL and get each game's name, price, link and cover image as JSON, with result counts. |

## Table of contents

- [How it works](#how-it-works)
- [Voidu Product API](#voidu-product-api)
- [Voidu Search API](#voidu-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=voidu-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Voidu Product API

Read a Voidu product page from its URL: price, stock, publisher, platforms, release date, description and images, as JSON.

`GET | POST https://api.piloterr.com/v2/voidu/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Voidu product URL, in the form /en/product/name/id. A bare numeric id currently returns 404. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/voidu/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.voidu.com/en/product/farming-life/49462",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type VoiduProduct = {
  id?: string;
  url?: string;
  name?: string;
  image?: string;
  price?: number;
  images?: string[];
  region?: string;
  currency?: string;
  in_stock?: boolean;
  platforms?: string[];
  publisher?: string;
  age_rating?: unknown;
  description?: string;
  release_date?: string;
  price_display?: string;
  operating_systems?: string[];
};

const params = new URLSearchParams({
  "query": "https://www.voidu.com/en/product/farming-life/49462",
});

const response = await fetch(`https://api.piloterr.com/v2/voidu/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as VoiduProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/voidu/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.voidu.com/en/product/farming-life/49462"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "49462",
  "url": "https://www.voidu.com/en/product/farming-life/49462",
  "name": "Farming Life",
  "image": "https://wl-static.voidu.com/cdn-cgi/image/format=webp,fit=cover,width=891,height=497,quality=75/games/49462/header.jpg",
  "price": 9.99,
  "images": [
    "https://wl-static.voidu.com/cdn-cgi/image/format=webp,fit=cover,width=891,height=497,quality=75/games/49462/header.jpg",
    "https://wl-static.voidu.com/cdn-cgi/image/format=webp,fit=cover,width=891,height=497,quality=75/games/49462/19-full.jpg"
  ],
  "region": "France, Metropolitan",
  "currency": "EUR",
  "in_stock": true,
  "platforms": [
    "Steam"
  ],
  "publisher": "Gaming Factory,Ultimate Games S.A.",
  "age_rating": null,
  "description": "Become the greatest agricultural entrepreneur! Are you tired of corporate life? Create your own farm from scratch! Plant vegetables and f…",
  "release_date": "2021-10-18",
  "price_display": "€9.99",
  "operating_systems": [
    "Windows"
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Product id, as found at the end of the URL. |
| `url` | string | Product page URL. |
| `name` | string | Game title. |
| `image` | string | Main picture URL. |
| `price` | number | Current price. |
| `images` | string[] | Up to 8 picture URLs. |
| `region` | string | Region where the key activates, as shown on the page. |
| `currency` | string | EUR, GBP or USD. |
| `in_stock` | boolean | Stock status, or null when the page does not say. |
| `platforms` | string[] | Activation platforms, such as Steam. |
| `publisher` | string | Publisher or publishers, as one string. |
| `age_rating` | null | Age rating such as 16+, or null. |
| `description` | string | Game description as plain text. |
| `release_date` | string | Release date as YYYY-MM-DD, or null. |
| `price_display` | string | Price as shown, with its currency sign. |
| `operating_systems` | string[] | Operating systems listed on the page. |

## Voidu Search API

Search Voidu game keys by keyword or search URL and get each game's name, price, link and cover image as JSON, with result counts.

`GET | POST https://api.piloterr.com/v2/voidu/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword to search on Voidu, or a voidu.com search URL carrying the keyword. |
| `page` | number | — | Page number, starting at 1. A page carried by the URL is used when this is omitted or 1. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/voidu/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "farming",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type VoiduSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: number;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "farming",
});

const response = await fetch(`https://api.piloterr.com/v2/voidu/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as VoiduSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/voidu/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "farming"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "49462",
      "url": "https://www.voidu.com/en/product/farming-life/49462",
      "name": "Farming Life",
      "image": "https://wl-static.voidu.com/cdn-cgi/image/format=webp,fit=cover,width=310,height=446/games/49462/farming-life.jpg",
      "price": 9.99,
      "price_display": "€9.99"
    },
    {
      "id": "6591",
      "url": "https://www.voidu.com/en/product/farming-simulator-15-steam/6591",
      "name": "Farming Simulator 15",
      "image": "https://static.voidu.com/cdn-cgi/image/format=webp,fit=cover,width=310,height=446/images/thumbs/0079266_farming-simulator-15.png",
      "price": 14.99,
      "price_display": "€14.99"
    }
  ],
  "pagination": {
    "next": "https://www.voidu.com/en/search/page/2?search=farming",
    "page": 1,
    "per_page": 50,
    "total_pages": 2,
    "total_results": 72
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Games found, each with id, name, url, price, price_display and image. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page (games returned), total_results, total_pages and next (a URL or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Voidu plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=voidu-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Voidu?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/voidu/product` **100**, `/v2/voidu/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=voidu-scraper) for plans.

### What data does the Voidu API return?

Each endpoint returns structured JSON: **Voidu Product** — `id`, `url`, `name`, `image`, `price`, `images`; **Voidu Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].image`, `results[].price`.

### How do I paginate Voidu results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=voidu-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=voidu-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=voidu-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=voidu-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Voidu is a trademark of its respective owner. This repository is not affiliated with or endorsed by Voidu. Examples are released under the MIT license.</sub>
