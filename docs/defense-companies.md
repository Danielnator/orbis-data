# Largest defense companies, fiscal 2025

Revenue from military customers of the 33 largest defense companies that report it, read from their own annual reports and filings. Lockheed Martin is the largest with $75bn. Together the 33 companies earned $486bn from military customers.

- **Version:** 2026.12, released 2026-12-14
- **Rows:** 33 companies
- **Files:** [`data/defense-companies.csv`](../data/defense-companies.csv), [`data/defense-companies.json`](../data/defense-companies.json)
- **Page with a preview:** https://learnorbis.com/data/defense-companies
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## How the numbers were made

The figure is a company's revenue from military and national-security customers in fiscal 2025. Commercial aerospace, civil government work and the company's share of joint ventures are left out.

Orbis read both figures from each company's own annual report, regulatory filing or results release. Some companies state their defense revenue directly. For others Orbis added up the segments that sell to armed forces, or multiplied revenue by the defense share that the company gives. The column defense_basis says which method was used.

Figures in other currencies were converted to US dollars at the average exchange rate of the company's fiscal year. A second run opened each report again and compared it with the table.

## What to keep in mind

- **No Chinese or Russian companies.** China's state groups and Russia's Rostec publish no defense revenue, so they are not on the list. Several of them would rank near the top.
- **The split is partly judgment.** Few companies report defense revenue as one clean number. Where Orbis built it from segments or a share, the method field explains how.
- **Fiscal years differ.** Most companies report the calendar year. Others, mostly in Japan and India, close their books in March.

## Columns

| Column | What it holds | In |
|---|---|---|
| `company` | Company name. | CSV, JSON |
| `country` | Country of the headquarters. | CSV, JSON |
| `iso2` | ISO 3166-1 two-letter code of that country. | CSV, JSON |
| `fiscal_year` | The fiscal year the figures cover. | CSV, JSON |
| `defense_revenue_usd` | Revenue from military and national-security customers, in US dollars. | CSV, JSON |
| `total_revenue_usd` | Total company revenue, in US dollars. | CSV, JSON |
| `defense_share_pct` | Defense revenue as a share of total revenue, in percent. | CSV, JSON |
| `defense_basis` | How the defense figure is known: reported, segments, share, all_revenue or upper_bound. | CSV, JSON |
| `range_low_usd` | Low end of the range, where the figure is an upper bound or rests on unaudited accounts. | CSV, JSON |
| `range_high_usd` | High end of the range. | CSV, JSON |
| `currency` | The company's reporting currency. | CSV, JSON |
| `defense_revenue_local` | Defense revenue in the reporting currency. | CSV, JSON |
| `total_revenue_local` | Total revenue in the reporting currency. | CSV, JSON |
| `exchange_rate` | Units of the reporting currency per US dollar (fiscal-year average). | CSV, JSON |
| `source` | The report the figures were read from. | CSV, JSON |
| `source_url` | Where that report is published. | CSV, JSON |
| `quote` | The sentence or table cell that carries the figure. | JSON |
| `method` | How the defense figure was derived. | JSON |

## How to cite

> Orbis (2026). Largest defense companies, fiscal 2025, version 2026.12 [Data set]. https://learnorbis.com/data/defense-companies. Licensed under CC BY 4.0.

## Versions

- **2026.12** (2026-12-14): First release: 33 companies in 12 countries.
