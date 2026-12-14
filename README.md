---
license: cc-by-4.0
pretty_name: Coffee Grinder Specs and Sources
language:
- en
tags:
- coffee grinder
- grinder specs
- burr grinder
- espresso
- coffee
- open data
- specifications
size_categories:
- 1K<n<10K
configs:
- config_name: grinders
  data_files:
  - split: train
    path: grinders.csv
  default: true
- config_name: grinders-sources
  data_files:
  - split: train
    path: grinders-sources.csv
---

# Coffee Grinder Specs and Sources

Specifications of coffee grinders from many brands (burr size, adjustment, speed, dimensions, weight, power, list price), with a second file that records the manufacturer page, source type and check date behind every value. Values come from the manufacturers' public pages. An empty cell means the manufacturer does not state the value or the sources disagree; the not_published and disputed columns say which.

Source: [Grinder Wiki](https://grinderwiki.com/) · [Data page](https://grinderwiki.com/data/)

## Files

| File | Format | Rows | Size (KB) |
|---|---|---|---|
| `grinders.csv` | csv | 137 | 70 |
| `grinders-sources.csv` | csv | 2213 | 371 |
| `grinders.json` | json | 137 | 802 |

## Schema

### `grinders.csv`

| Column | Type | Empty | Examples |
|---|---|---|---|
| `slug` | string | 0% | `1zpresso-diamond-a`, `1zpresso-j`, `1zpresso-j-ultra` |
| `name` | string | 0% | `1Zpresso Diamond A`, `1Zpresso J`, `1Zpresso J-Ultra` |
| `brand` | string | 0% | `1Zpresso`, `Baratza`, `Breville` |
| `brand_country` | string | 4% | `TW`, `US`, `AU` |
| `url` | string | 0% | `https://grinderwiki.com/specs/1zpresso-…`, `https://grinderwiki.com/specs/1zpresso-…`, `https://grinderwiki.com/specs/1zpresso-…` |
| `availability` | string | 0% | `available`, `unknown` |
| `official_url` | string | 0% | `https://1zpresso.coffee/product/diamond…`, `https://1zpresso.coffee/product/j/`, `https://1zpresso.coffee/j-ultra/` |
| `checked_at` | date | 0% | `2026-09-29`, `2026-10-01`, `2026-09-26` |
| `image` | string | 0% | `https://grinderwiki.com/products/1zpres…`, `https://grinderwiki.com/products/1zpres…`, `https://grinderwiki.com/products/1zpres…` |
| `grinder_type` | string | 0% | `manual`, `electric` |
| `brew_methods` | string | 24% | `filter; espresso`, `filter`, `espresso; filter` |
| `colors` | string | 17% | `silver`, `gray`, `gray; silver` |
| `release_year` | integer | 99% | `2025`, `2026` |
| `made_in` | string | 68% | `IT`, `DE`, `LI` |
| `body_material` | string | 31% | `metal`, `Plastic`, `Aluminum` |
| `handle` | string | 72% | `Retractable Handle`, `Foldable Handle`, `Foldable handle` |
| `msrp_usd` | string | 46% | `699`, `199`, `289` |
| `burr_shape` | string | 14% | `conical`, `flat` |
| `burr_diameter_mm` | integer | 19% | `50`, `48`, `40` |
| `burr_material` | string | 20% | `low-carbon/high-nitrogen alloy`, `Stainless steel`, `stainless steel` |
| `burr_model` | string | 58% | `New Heptagonal Burr`, `Heptagonal Burr`, `M3` |
| `adjustment` | string | 13% | `stepped`, `stepless` |
| `settings` | string | 65% | `Over 100 clicks`, `30-click system per rotation`, `30 clicks / 10 numbers Per Round` |
| `adjustment_resolution` | string | 74% | `15-micron precision per click`, `8 microns per click`, `20 microns per click` |
| `grind_speed_g_per_s` | string | 72% | `1.3-2.2`, `2-2.8`, `3.5-5.5` |
| `scale_dosing` | boolean | 85% | `true`, `false` |
| `timed_dosing` | boolean | 64% | `true` |
| `antistatic` | boolean | 63% | `true` |
| `capacity_g` | string | 20% | `35-40`, `30-35`, `15-20` |
| `weight_g` | number | 31% | `3000`, `705`, `670` |
| `height_mm` | number | 36% | `200`, `340`, `440` |
| `width_mm` | number | 42% | `70`, `130`, `160` |
| `length_mm` | number | 53% | `140`, `160`, `200.7` |
| `voltage_v` | string | 61% | `100-120`, `110-120`, `120` |
| `power_w` | integer | 46% | `70`, `170`, `200` |
| `rpm` | string | 58% | `450`, `710`, `330-500` |
| `not_published` | string | 0% | `release_year; made_in; burr_model; capa…`, `release_year; made_in; body_material; m…`, `brew_methods; release_year; made_in; bo…` |
| `disputed` | string | 60% | `weight`, `capacity; weight; power`, `capacity` |

### `grinders-sources.csv`

| Column | Type | Empty | Examples |
|---|---|---|---|
| `slug` | string | 0% | `1zpresso-diamond-a`, `1zpresso-j`, `1zpresso-j-ultra` |
| `parameter` | string | 0% | `grinder_type`, `brew_methods`, `colors` |
| `source` | integer | 0% | `1`, `2`, `3` |
| `source_url` | string | 0% | `https://1zpresso.coffee/product/diamond…`, `https://1zpresso.coffee/diamond-a/`, `https://1zpresso.coffee/product/diamond…` |
| `source_title` | string | 0% | `Diamond A Manual Coffee Grinder - 1Zpre…`, `Diamond A - 1Zpresso`, `Diamond A Manual Coffee Grinder - 1Zpre…` |
| `source_kind` | string | 0% | `official`, `retailer`, `press` |
| `retrieved_at` | date | 0% | `2026-09-29`, `2026-09-26`, `2026-10-01` |

### `grinders.json`

Top-level keys: formatVersion (integer), site (string), url (string), updated (string), count (integer), parameters (27 items), products (137 items). The columns below describe `products`.

| Column | Type | Empty | Examples |
|---|---|---|---|
| `formatVersion` | integer | 0% | `1` |
| `site` | string | 0% | `Grinder Wiki` |
| `url` | string | 0% | `https://grinderwiki.com/specs/1zpresso-…`, `https://grinderwiki.com/specs/1zpresso-…`, `https://grinderwiki.com/specs/1zpresso-…` |
| `name` | string | 0% | `1Zpresso Diamond A`, `1Zpresso J`, `1Zpresso J-Ultra` |
| `brand` | string | 0% | `1Zpresso`, `Baratza`, `Breville` |
| `model` | string | 0% | `Diamond A`, `J`, `J-Ultra` |
| `aliases` | array | 0% | `[]`, `["J-Ultra Grinder"]`, `["K-Ultra Manual Coffee Grinder"]` |
| `availability` | string | 0% | `available`, `unknown` |
| `officialUrl` | string | 0% | `https://1zpresso.coffee/product/diamond…`, `https://1zpresso.coffee/product/j/`, `https://1zpresso.coffee/j-ultra/` |
| `image` | string | 0% | `https://grinderwiki.com/products/1zpres…`, `https://grinderwiki.com/products/1zpres…`, `https://grinderwiki.com/products/1zpres…` |
| `images` | array | 0% | `["https://grinderwiki.com/products/1zpr…`, `["https://grinderwiki.com/products/1zpr…`, `["https://grinderwiki.com/products/1zpr…` |
| `checkedAt` | string | 0% | `2026-09-29`, `2026-10-01`, `2026-09-26` |
| `specs` | array | 0% | `[{"key": "grinder_type", "name": "Type"…`, `[{"key": "grinder_type", "name": "Type"…`, `[{"key": "grinder_type", "name": "Type"…` |
| `notPublished` | array | 0% | `[{"key": "release_year", "name": "Relea…`, `[{"key": "release_year", "name": "Relea…`, `[{"key": "brew_methods", "name": "Brew …` |
| `disputed` | array | 0% | `[]`, `[{"key": "weight", "name": "Weight"}]`, `[{"key": "capacity", "name": "Hopper"},…` |
| `sources` | array | 0% | `[{"id": 1, "url": "https://1zpresso.cof…`, `[{"id": 1, "url": "https://1zpresso.cof…`, `[{"id": 1, "url": "https://1zpresso.cof…` |

## How it is collected and updated

Grinder Wiki collects and verifies these values and publishes them as open data at https://grinderwiki.com/data/. This dataset is a copy of those files, downloaded from the live site. A script checks the site on a schedule (weekly) and publishes a new version only when the file contents change.

## License

[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Please attribute the data to the source site:

> Data from Grinder Wiki (https://grinderwiki.com)

## Citation

```bibtex
@misc{coffee_grinder_specs_2026,
  title        = {Coffee Grinder Specs and Sources},
  author       = {{Grinder Wiki}},
  year         = {2026},
  howpublished = {\url{https://grinderwiki.com/}},
  note         = {Dataset, data published at https://grinderwiki.com/data/}
}
```

## Last updated

Data last changed on 2026-12-14.

Row counts: `grinders.csv` 137, `grinders-sources.csv` 2213, `grinders.json` 137.

## Also available on

- [GitHub](https://github.com/evepupil/coffee-grinder-specs)
- [Hugging Face](https://huggingface.co/datasets/evepupil/coffee-grinder-specs)
- [Kaggle](https://www.kaggle.com/datasets/yeton92479/coffee-grinder-specs)
