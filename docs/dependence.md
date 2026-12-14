# Who depends on whom: trade and resource dependence

Ten tables that measure how much a country relies on one supplier, one buyer or one sea route: China, Taiwan, Russia, the United States, the Strait of Hormuz, and imports of food, energy and water. The file has 3,256 rows for 187 countries.

- **Version:** 2026.12, released 2026-12-14
- **Rows:** 3,256 rows
- **Files:** [`data/dependence.csv`](../data/dependence.csv), [`data/dependence.json`](../data/dependence.json)
- **Page with a preview:** https://learnorbis.com/data/dependence
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## How the shares were calculated

A dependence share answers one question: of everything a country imports of a product, how much comes from one supplier? For exports it is the share of a country's sales that goes to one buyer. Orbis calculated each share from the trade that the importing country itself reported.

Five tables use UN Comtrade: imports from China, chips from Taiwan, fertilizer from Russia and Belarus, Russian oil and gas, and oil and gas that pass through the Strait of Hormuz. The other five use the FAO for food and water, the US Energy Information Administration and Ember for energy and coal, and the US Census Bureau and the World Bank for exports to the United States.

The file is in long format: one row per country and indicator. The column table names the ranking a row belongs to. Each ranking's page on Orbis explains its method in detail. For the tables built on UN Comtrade, the file holds only the shares that Orbis calculated. UN Comtrade's terms allow calculated figures to be passed on, not its raw trade records.

## What to keep in mind

- **Reported trade has gaps.** A few countries had not reported 2025 trade when the tables were built. Their rows use 2024, and the column year says so.
- **Origin is not always the maker.** Customs data records where a shipment came from. Goods that pass through a trading hub can be counted under the hub.
- **A share is not a risk score.** A high share shows reliance on one source. It does not say how fast a country could switch to another one.

## Columns

| Column | What it holds | In |
|---|---|---|
| `table` | Which of the ten tables the row belongs to (the ranking's address on learnorbis.com/world/rankings). | CSV, JSON |
| `indicator` | Short id of the indicator inside that table. | CSV, JSON |
| `indicator_label` | What the indicator measures, in plain words. | CSV, JSON |
| `country` | Country name. | CSV, JSON |
| `iso2` | ISO 3166-1 two-letter country code. | CSV, JSON |
| `value` | The figure. | CSV, JSON |
| `unit` | Unit of the figure: percent, US dollars, million tonnes and so on. | CSV, JSON |
| `year` | The year the figure describes. | CSV, JSON |
| `estimate` | true where Orbis estimated the figure because the source has a gap. | CSV, JSON |
| `source` | The body whose data the figure was calculated from. | CSV, JSON |

## The tables

| Table | Countries | Source | Ranking on Orbis |
|---|---|---|---|
| `china-import-dependence` | 99 | UN Comtrade Database | https://learnorbis.com/world/rankings/china-import-dependence |
| `chip-dependence` | 53 | UN Comtrade Database | https://learnorbis.com/world/rankings/chip-dependence |
| `fertilizer-dependence` | 110 | UN Comtrade Database | https://learnorbis.com/world/rankings/fertilizer-dependence |
| `russian-oil-and-gas-dependence` | 72 | UN Comtrade Database | https://learnorbis.com/world/rankings/russian-oil-and-gas-dependence |
| `hormuz-dependence` | 61 | UN Comtrade Database | https://learnorbis.com/world/rankings/hormuz-dependence |
| `us-export-dependence` | 125 | US Census Bureau, U.S. Trade in Goods by Country; World Bank World Development Indicators | https://learnorbis.com/world/rankings/us-export-dependence |
| `food-import-dependence` | 133 | FAOSTAT, production and trade data | https://learnorbis.com/world/rankings/food-import-dependence |
| `energy-independence` | 174 | US Energy Information Administration (EIA), International Energy Statistics; Ember, Yearly Electricity Data | https://learnorbis.com/world/rankings/energy-independence |
| `coal-dependence` | 105 | Ember Yearly Electricity Data; US Energy Information Administration International Energy Data | https://learnorbis.com/world/rankings/coal-dependence |
| `water-dependence` | 182 | FAO AQUASTAT, FAO's Global Information System on Water and Agriculture | https://learnorbis.com/world/rankings/water-dependence |

## How to cite

> Orbis (2026). Who depends on whom: trade and resource dependence, version 2026.12 [Data set]. https://learnorbis.com/data/dependence. Licensed under CC BY 4.0.

## Versions

- **2026.12** (2026-12-14): First release: 10 tables, 36 indicators, 3,256 rows.
