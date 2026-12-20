# Orbis Open Data

Orbis compiled these datasets from public documents: budget laws, treaty texts, defense ministry and navy reports, company filings and trade statistics. Every figure names the document it comes from. The data is free to use, including for commercial purposes, as long as you credit Orbis.

| Dataset | Rows | Version | Files | Method |
|---|---|---|---|---|
| [Military spending by country, 2025](https://learnorbis.com/data/military-spending) | 196 | 2026.12 | [CSV](data/military-spending.csv), [JSON](data/military-spending.json) | [docs/military-spending.md](docs/military-spending.md) |
| [Active troops by country, 2026](https://learnorbis.com/data/army-size) | 196 | 2026.12 | [CSV](data/army-size.csv), [JSON](data/army-size.json) | [docs/army-size.md](docs/army-size.md) |
| [Orbis Power Index, 2026](https://learnorbis.com/data/power-index) | 196 | 2026.12.1 | [CSV](data/power-index.csv), [JSON](data/power-index.json) | [docs/power-index.md](docs/power-index.md) |
| [Defense pacts in force, 2026](https://learnorbis.com/data/defense-pacts) | 103 | 2026.12 | [CSV](data/defense-pacts.csv), [JSON](data/defense-pacts.json) | [docs/defense-pacts.md](docs/defense-pacts.md) |
| [Submarines and aircraft carriers by country, 2026](https://learnorbis.com/data/submarines-and-aircraft-carriers) | 39 | 2026.12 | [CSV](data/submarines-and-aircraft-carriers.csv), [JSON](data/submarines-and-aircraft-carriers.json) | [docs/submarines-and-aircraft-carriers.md](docs/submarines-and-aircraft-carriers.md) |
| [Mandatory military service by country, 2026](https://learnorbis.com/data/military-service) | 54 | 2026.12 | [CSV](data/military-service.csv), [JSON](data/military-service.json) | [docs/military-service.md](docs/military-service.md) |
| [Countries without an army, 2026](https://learnorbis.com/data/countries-without-an-army) | 21 | 2026.12 | [CSV](data/countries-without-an-army.csv), [JSON](data/countries-without-an-army.json) | [docs/countries-without-an-army.md](docs/countries-without-an-army.md) |
| [US arms sales and military aid by country](https://learnorbis.com/data/us-arms-sales-and-military-aid) | 189 | 2026.12 | [CSV](data/us-arms-sales-and-military-aid.csv), [JSON](data/us-arms-sales-and-military-aid.json), [notifications](data/us-arms-sales-and-military-aid-notifications.csv) | [docs/us-arms-sales-and-military-aid.md](docs/us-arms-sales-and-military-aid.md) |
| [Largest defense companies, fiscal 2025](https://learnorbis.com/data/defense-companies) | 33 | 2026.12 | [CSV](data/defense-companies.csv), [JSON](data/defense-companies.json) | [docs/defense-companies.md](docs/defense-companies.md) |
| [Who depends on whom: trade and resource dependence](https://learnorbis.com/data/dependence) | 3,256 | 2026.12 | [CSV](data/dependence.csv), [JSON](data/dependence.json) | [docs/dependence.md](docs/dependence.md) |

The same files, with a preview of each table, are on https://learnorbis.com/data.

## Free to use, with credit

- **Use it anywhere.** Articles, research, teaching, apps and commercial products. You do not need to ask.
- **Credit Orbis.** Name Orbis and link to the dataset's page. Every page has a citation and a short credit line you can copy.
- **Say when it is an estimate.** Some figures are estimates with a range. When you quote one of them, please say so.

The datasets are published under the [Creative Commons Attribution 4.0 license](LICENSE). Orbis's compilation, estimates and calculations are licensed under CC BY 4.0. Each row names the public document or open dataset its figure comes from. Credit that original source as well when you rely on a single figure.

Cite a dataset like this:

> Orbis (2026). Military spending by country, 2025, version 2026.12 [Data set]. https://learnorbis.com/data/military-spending. Licensed under CC BY 4.0.

A short credit for a chart or a caption: `Data: Orbis, learnorbis.com/data (CC BY 4.0)`.

## How Orbis builds a dataset

Most data on military power is sold under licenses that forbid reuse. Other sources do not say where their numbers come from. Orbis builds its own tables from documents that anyone can read: budget laws, spending reports, treaty texts, conscription laws, navy fleet lists, company filings and public trade statistics.

AI research tools read each figure from its source and record the document, the address and the sentence that carries the number. A second model then opens the source again in a separate run and reads the figure independently. Where a government publishes nothing usable, Orbis makes an estimate, gives a range and explains the method.

Orbis does not copy figures from SIPRI, the IISS, NATO's spending tables or Global Firepower. The [methodology page](https://learnorbis.com/about/methodology) explains how all Orbis pages are researched and checked.

## Found a wrong number?

[Open an issue](../../issues/new) or write to support@learnorbis.com. Corrections go into the next version, and [CHANGELOG.md](CHANGELOG.md) names them.

## About Orbis

[Orbis](https://learnorbis.com) is an app for learning geopolitics and history. The datasets feed its [rankings](https://learnorbis.com/world/rankings), its [Power Index](https://learnorbis.com/world/power-index) and its country profiles. This repository is generated from the site's build; the data is edited there, not here.
