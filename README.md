<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=eleclerc-scraper"><img src="images/banner.png" alt="E.Leclerc Scraper API by Piloterr – scrape E.Leclerc data as JSON" width="100%"></a>
</p>

# E.Leclerc Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=eleclerc-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr E.Leclerc Scraper API** lets you extract public data from E.Leclerc as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **E.Leclerc Product API** — Get an E.Leclerc product by EAN or URL: title, brand, image, rating, price and stock, online or for one store, to track prices and availability.
- **E.Leclerc Search API** — Search E.Leclerc by keyword and get pages of 32 products as JSON, with variants, offers, sellers, stock and prices in euro cents.
- **E.Leclerc Suggest API** — Get E.Leclerc product autocomplete suggestions for a keyword or an EAN: URL, title, author or brand and image, to build a typeahead or find products.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [E.Leclerc Product API](#eleclerc-product-api) | `/v2/eleclerc/product` | 100 | Get an E.Leclerc product by EAN or URL |
| [E.Leclerc Search API](#eleclerc-search-api) | `/v2/eleclerc/search` | 100 | Search E.Leclerc by keyword and get pages of 32 products as JSON, with variants, offers, sellers, stock and prices in euro cents. |
| [E.Leclerc Suggest API](#eleclerc-suggest-api) | `/v2/eleclerc/suggest` | 100 | Get E.Leclerc product autocomplete suggestions for a keyword or an EAN |

## Table of contents

- [How it works](#how-it-works)
- [E.Leclerc Product API](#eleclerc-product-api)
- [E.Leclerc Search API](#eleclerc-search-api)
- [E.Leclerc Suggest API](#eleclerc-suggest-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=eleclerc-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## E.Leclerc Product API

Get an E.Leclerc product by EAN or URL: title, brand, image, rating, price and stock, online or for one store, to track prices and availability.

`GET | POST https://api.piloterr.com/v2/eleclerc/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | EAN of the product, or its e.leclerc/fp/ page URL ending with the EAN. |
| `store_id` | string | — | E.Leclerc store code. The price and stock are then those of that store for drive and click-and-collect, not the shelf price. Without it, the online catalog is read. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/eleclerc/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "3564700201442",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ELeclercProduct = {
  ean?: string;
  brand?: string;
  image?: string;
  offer?: {
    price?: {
      price?: number;
      availability_status?: string;
      offer_availability_status?: string;
    };
    elected_offer?: {
      slug?: string;
      stock?: number;
      shop_id?: string;
      shop_name?: string;
      offer_type?: string;
      national_offer_id?: string;
    };
    cnc_offers_count?: number;
  };
  title?: string;
  data_layer?: {
    id?: string;
    ean?: string;
    name?: string;
    price?: string;
    vendor?: string;
    in_stock?: boolean;
  };
  rating_count?: number;
  rating_average?: number;
  environmental_cost?: {
    label?: string;
    impact_points?: number;
    points_per_kg?: number;
  };
};

const params = new URLSearchParams({
  "query": "3564700201442",
});

const response = await fetch(`https://api.piloterr.com/v2/eleclerc/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ELeclercProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/eleclerc/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "3564700201442"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "ean": "3564700201442",
  "brand": "RUSTICA",
  "image": "https://fgellaobb.filerobot.com/3564700201442",
  "offer": {
    "price": {
      "price": 1.08,
      "availability_status": "En stock",
      "offer_availability_status": "in-stock"
    },
    "elected_offer": {
      "slug": "fp/jus-de-citron-de-sicile-2-x-125-ml-rustica-3564700201442?offerId=s-3564700201442",
      "stock": 1,
      "shop_id": "Leclerc",
      "shop_name": "E.Leclerc",
      "offer_type": "leclerc_national",
      "national_offer_id": "s-3564700201442"
    },
    "cnc_offers_count": 1
  },
  "title": "Jus de citron de Sicile - 2 x 125 ml - RUSTICA",
  "data_layer": {
    "id": "3564700201442",
    "ean": "3564700201442",
    "name": "Jus de citron de Sicile - 2 x 125 ml - RUSTICA",
    "price": "1.08",
    "vendor": "E.Leclerc",
    "in_stock": true
  },
  "rating_count": 38,
  "rating_average": 3.0789,
  "environmental_cost": {
    "label": "120 points d'impact - 473 pts / kg",
    "impact_points": 120,
    "points_per_kg": 473
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `ean` | string | EAN of the product. |
| `brand` | string | Brand of the product. |
| `image` | string | URL of the main image. |
| `offer` | object | cnc_offers_count, elected_offer (stock, offer_type, national_offer_id, slug, shop_name, shop_id) and price (price in euros, offer_availability_status, availabil |
| `offer.price` | object |  |
| `offer.elected_offer` | object |  |
| `offer.cnc_offers_count` | integer |  |
| `title` | string | Product name. |
| `data_layer` | object | Flat summary: id, ean, name, price as text, in_stock and vendor. |
| `data_layer.id` | string |  |
| `data_layer.ean` | string |  |
| `data_layer.name` | string |  |
| `data_layer.price` | string |  |
| `data_layer.vendor` | string |  |
| `data_layer.in_stock` | boolean |  |
| `rating_count` | integer | Number of ratings. |
| `rating_average` | number | Average customer rating out of 5. |
| `environmental_cost` | object | French environmental cost: impact_points, points_per_kg and label. Online catalog only. |
| `environmental_cost.label` | string |  |
| `environmental_cost.impact_points` | integer |  |
| `environmental_cost.points_per_kg` | integer |  |

## E.Leclerc Search API

Search E.Leclerc by keyword and get pages of 32 products as JSON, with variants, offers, sellers, stock and prices in euro cents.

`GET | POST https://api.piloterr.com/v2/eleclerc/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Search keyword or phrase, preferably in French. |
| `store_id` | string | — | E.Leclerc store sign code, added to the search filter. The national sign codes `0100` and `0000` stay in the filter. |
| `page` | number | — | Page of 32 results, from 1. `pagination.next` gives the following page number, or null. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/eleclerc/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "pomme",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ELeclercSearch = {
  total?: number;
  results?: {
    id?: string;
    sku?: string;
    slug?: string;
    label?: string;
    family?: {
      code?: string;
      label?: string;
      logistic_class_code?: string;
    };
    families?: {
      code?: string;
      label?: string;
    }[];
    variants?: {
      id?: string;
      sku?: string;
      slug?: string;
      label?: string;
      offers?: Record<string, unknown>[];
      attributes?: Record<string, unknown>[];
      offers_total?: number;
      merchandising_data?: Record<string, unknown>;
    }[];
    creation_date?: string;
    attribute_groups?: {
      code?: string;
      label?: string;
      attributes?: Record<string, unknown>[];
    }[];
    cnc_offers_count?: number;
    last_update_date?: string;
    publication_date?: string;
    logistic_class_code?: string;
    has_cn_coffers_in_any_store?: {
      "3700187693909"?: boolean;
    };
  }[];
  pagination?: {
    next?: number;
    current?: number;
    has_next_page?: boolean;
  };
};

const params = new URLSearchParams({
  "query": "pomme",
});

const response = await fetch(`https://api.piloterr.com/v2/eleclerc/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ELeclercSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/eleclerc/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "pomme"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "total": 2485,
  "results": [
    {
      "id": "3700187693909",
      "sku": "3700187693909",
      "slug": "la-forteresse",
      "label": "La Forteresse",
      "family": {
        "code": "musique",
        "label": "Musique",
        "logistic_class_code": "TARIF2"
      },
      "families": [
        {}
      ],
      "variants": [
        {}
      ],
      "creation_date": "2026-09-22T00:53:07.212399Z",
      "attribute_groups": [
        {}
      ],
      "cnc_offers_count": 252,
      "last_update_date": "2026-12-21T04:56:15.398787Z",
      "publication_date": "2026-12-21T04:56:15.398787Z",
      "logistic_class_code": "TARIF2",
      "has_cn_coffers_in_any_store": {
        "3700187693909": true
      }
    },
    {
      "id": "0602458518856",
      "sku": "0602458518856",
      "slug": "saisons-edition-integrale",
      "label": "Saisons - édition intégrale",
      "family": {
        "code": "musique",
        "label": "Musique",
        "logistic_class_code": "TARIF2"
      },
      "families": [
        {}
      ],
      "variants": [
        {}
      ],
      "creation_date": "2024-02-22T07:55:20.710203Z",
      "attribute_groups": [
        {}
      ],
      "cnc_offers_count": 24,
      "last_update_date": "2026-09-07T14:25:42.275713Z",
      "publication_date": "2026-09-07T14:25:42.275713Z",
      "logistic_class_code": "TARIF2",
      "has_cn_coffers_in_any_store": {
        "0602458518856": true
      }
    }
  ],
  "pagination": {
    "next": 2,
    "current": 1,
    "has_next_page": true
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `total` | integer | Number of matching products reported by E.Leclerc. |
| `results[]` | object[] | Products with variants and offers. Offer prices are in euro cents. |
| `results[].id` | string |  |
| `results[].sku` | string |  |
| `results[].slug` | string |  |
| `results[].label` | string |  |
| `results[].family` | object |  |
| `results[].families[]` | object[] |  |
| `results[].variants[]` | object[] |  |
| `results[].creation_date` | string |  |
| `results[].attribute_groups[]` | object[] |  |
| `results[].cnc_offers_count` | integer |  |
| `results[].last_update_date` | string |  |
| `results[].publication_date` | string |  |
| `results[].logistic_class_code` | string |  |
| `results[].has_cn_coffers_in_any_store` | object |  |
| `pagination` | object | next, current and has_next_page. |
| `pagination.next` | integer |  |
| `pagination.current` | integer |  |
| `pagination.has_next_page` | boolean |  |

## E.Leclerc Suggest API

Get E.Leclerc product autocomplete suggestions for a keyword or an EAN: URL, title, author or brand and image, to build a typeahead or find products.

`GET | POST https://api.piloterr.com/v2/eleclerc/suggest` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Word, beginning of a word, or product EAN to get suggestions for. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/eleclerc/suggest",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "nutella",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ELeclercSuggest = {
  results?: {
    url?: string;
    slug?: string;
    title?: string;
    subtitle?: string;
    image_url?: string;
  }[];
};

const params = new URLSearchParams({
  "query": "nutella",
});

const response = await fetch(`https://api.piloterr.com/v2/eleclerc/suggest?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ELeclercSuggest;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/eleclerc/suggest
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "nutella"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.e.leclerc/fp/nutella-les-30-meilleures-recettes-cartonne-9782035869500",
      "slug": "/fp/nutella-les-30-meilleures-recettes-cartonne-9782035869500",
      "title": "Nutella : les 30 meilleures recettes (Cartonné)",
      "subtitle": "Collectif",
      "image_url": "https://fgellaobb.filerobot.com/LEN/fp/9782035869500_1?vh=e93dae"
    },
    {
      "url": "https://www.e.leclerc/fp/nutella-le-petit-livre-les-30-recettes-culte-relie-9782501073202",
      "slug": "/fp/nutella-le-petit-livre-les-30-recettes-culte-relie-9782501073202",
      "title": "Nutella - le petit livre : les 30 recettes culte (Relié)",
      "subtitle": "Sandra Mahut",
      "image_url": "https://media.e.leclerc/LEN/fp/9782501073202_1?vh=b660b2"
    }
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Suggested products, each with url, slug, title, subtitle (author or brand) and image_url. |
| `results[].url` | string |  |
| `results[].slug` | string |  |
| `results[].title` | string |  |
| `results[].subtitle` | string |  |
| `results[].image_url` | string |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search | Suggest |
|---|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) | [`suggest`](examples/curl/suggest.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) | [`suggest`](examples/php/suggest.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) | [`suggest`](examples/csharp/Suggest.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) | [`suggest`](examples/go/suggest.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) | [`suggest`](examples/java/SuggestExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) | [`suggest`](examples/ruby/suggest.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) | [`suggest`](examples/nodejs/suggest.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — E.Leclerc plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=eleclerc-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape E.Leclerc?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/eleclerc/product` **100**, `/v2/eleclerc/search` **100**, `/v2/eleclerc/suggest` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=eleclerc-scraper) for plans.

### What data does the E.Leclerc API return?

Each endpoint returns structured JSON: **E.Leclerc Product** — `ean`, `brand`, `image`, `offer`, `offer.price`, `offer.elected_offer`; **E.Leclerc Search** — `total`, `results[]`, `results[].id`, `results[].sku`, `results[].slug`, `results[].label`; **E.Leclerc Suggest** — `results[]`, `results[].url`, `results[].slug`, `results[].title`, `results[].subtitle`, `results[].image_url`.

### How do I paginate E.Leclerc results?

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

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=eleclerc-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=eleclerc-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=eleclerc-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=eleclerc-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>E.Leclerc is a trademark of its respective owner. This repository is not affiliated with or endorsed by E.Leclerc. Examples are released under the MIT license.</sub>
