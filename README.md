<p align="center">
  <a href="https://scrapfly.io/scrapers/leboncoin"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Leboncoin Scraper for Python. Classified ads and search." width="100%">
  </picture></a>
</p>

# Leboncoin Scraper for Python

Use `scrape_search` with a results URL that includes your filters. Pass one ad URL to `scrape_ad` for its details.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-leboncoin-marketplace-real-estate) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/leboncoin-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [leboncoin.py](leboncoin.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_ad` | `url` | `_retries` |
| `scrape_search` | `url`, `scrape_all_pages` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "scrape_all_pages": false, "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "list_id": {"type": "integer"},
      "first_publication_date": {"type": "string"},
      "index_date": {"type": "string"},
      "status": {"type": "string"},
      "category_id": {"type": "string"},
      "category_name": {"type": "string"},
      "subject": {"type": "string"},
      "url": {"type": "string"},
      "price": {"type": "array", "items": {"type": "integer"}},
      "price_cents": {"type": "integer"},
      "images": {
        "type": "object",
        "properties": {
          "thumb_url": {"type": "string"},
          "small_url": {"type": "string"},
          "nb_images": {"type": "integer"},
          "urls": {"type": "array", "items": {"type": "string"}}
        }
      },
      "attributes": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {"key": {"type": "string"}, "value": {"type": "string"}}
        }
      },
      "location": {
        "type": "object",
        "properties": {
          "country_id": {"type": "string"},
          "region_id": {"type": "string"},
          "region_name": {"type": "string"},
          "department_id": {"type": "string"},
          "department_name": {"type": "string"},
          "city": {"type": "string"}
        }
      },
      "owner": {
        "type": "object",
        "properties": {
          "store_id": {"type": "string"},
          "user_id": {"type": "string"},
          "type": {"type": "string"},
          "name": {"type": "string"},
          "no_salesmen": {"type": "boolean"}
        }
      },
      "options": {
        "type": "object",
        "properties": {
          "has_option": {"type": "boolean"},
          "booster": {"type": "boolean"},
          "photosup": {"type": "boolean"},
          "urgent": {"type": "boolean"},
          "gallery": {"type": "boolean"},
          "sub_toplist": {"type": "boolean"}
        }
      },
      "has_phone": {"type": "boolean"}
    }
  }
}
```

<details>
<summary><code>scrape_ad</code> · list_id, first_publication_date, index_date, status</summary>

```json
{
  "type": ["object", "null"],
  "properties": {
    "list_id": {"type": "integer"},
    "first_publication_date": {"type": "string"},
    "index_date": {"type": "string"},
    "status": {"type": "string"},
    "category_id": {"type": "string"},
    "category_name": {"type": "string"},
    "subject": {"type": "string"},
    "url": {"type": "string"},
    "price": {"type": "array", "items": {"type": "integer"}},
    "price_cents": {"type": "integer"},
    "images": {
      "type": "object",
      "properties": {
        "thumb_url": {"type": "string"},
        "small_url": {"type": "string"},
        "nb_images": {"type": "integer"},
        "urls": {"type": "array", "items": {"type": "string"}}
      }
    },
    "attributes": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {"key": {"type": "string"}, "value": {"type": "string"}}
      }
    },
    "location": {
      "type": "object",
      "properties": {
        "country_id": {"type": "string"},
        "region_id": {"type": "string"},
        "region_name": {"type": "string"},
        "department_id": {"type": "string"},
        "department_name": {"type": "string"},
        "city": {"type": "string"}
      }
    },
    "owner": {
      "type": "object",
      "properties": {
        "store_id": {"type": "string"},
        "user_id": {"type": "string"},
        "type": {"type": "string"},
        "name": {"type": "string"},
        "no_salesmen": {"type": "boolean"}
      }
    },
    "options": {
      "type": "object",
      "properties": {
        "has_option": {"type": "boolean"},
        "booster": {"type": "boolean"},
        "photosup": {"type": "boolean"},
        "urgent": {"type": "boolean"},
        "gallery": {"type": "boolean"},
        "sub_toplist": {"type": "boolean"}
      }
    },
    "has_phone": {"type": "boolean"}
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/leboncoin-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
