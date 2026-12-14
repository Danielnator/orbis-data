# Military spending by country, 2025

What 196 governments spent on their armed forces in 2025, in US dollars. Orbis read the figures from each country's own budget documents where they exist. The world total is $2.72tn.

- **Version:** 2026.12, released 2026-12-14
- **Rows:** 196 countries
- **Files:** [`data/military-spending.csv`](../data/military-spending.csv), [`data/military-spending.json`](../data/military-spending.json)
- **Page with a preview:** https://learnorbis.com/data/military-spending
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## How the numbers were made

The figure is what a national government spent on its armed forces in calendar 2025. It starts from the defense ministry's budget for the army, the navy and the air force. It also includes defense money that the government itself reports outside that budget: special funds, war supplements, nuclear weapons programs and military aid given to other countries. Police forces, gendarmeries and border guards are left out, also where the defense ministry pays for them, as with Italy's Carabinieri and Colombia's National Police. Military pensions follow the national budget, so some figures include them and others do not. The JSON file says for every row what its figure covers and what it leaves out.

For 79 countries, which account for 95% of world spending, Orbis read the figure from the government's own budget law or spending report. For EU members that were not researched individually, the figure is the one their defense ministry reported to the European Defence Agency. Some figures were read in a press report that quotes the document, and the source column says so. Where a government publishes nothing usable, Orbis made an estimate with a range. The other 65 countries, with 1.0% of world spending, use the share of GDP from the last CIA World Factbook.

Amounts in local currency were converted at the World Bank's average exchange rate for 2025. Fiscal years that do not match the calendar year were split in proportion. A second, independent run then opened each budget source again and read the figure a second time. That run confirmed or corrected the figures of 105 countries, which cover 98% of world spending. The column second_check shows the result for every row.

## How it compares with SIPRI

The best-known figures on military spending come from the Stockholm International Peace Research Institute (SIPRI). Orbis did not use them to build this dataset. The World Bank republishes SIPRI's series under an open license, so the two can be compared. For 2025, 147 countries have a figure in both.

- **0.994** rank correlation between the two series. A value of 1 would mean the same order of countries.
- **9.7%** median gap between the two figures for a country.
- **119 of 147** countries whose two figures differ by 25% or less.
- **93%** Orbis's total as a share of SIPRI's, for the same countries. SIPRI also counts paramilitary forces and military pensions, which many defense budgets leave out.

Compared on December 14, 2026 with the World Bank's World Development Indicators, series MS.MIL.XPND.CD (CC BY 4.0), which the World Bank takes from SIPRI. No Orbis figure was changed because of the comparison.

## What to keep in mind

- **Budgets draw the line differently.** Some budgets include pensions or paramilitary forces that cannot be separated. The JSON file says what each figure covers and what it leaves out.
- **Some budgets hide spending.** The official budgets of China, Iran, Pakistan and a few other countries leave out part of what they spend. Orbis adds an estimate of the missing part and gives a range.
- **Dollars are not buying power.** The figures use market exchange rates. A dollar pays for more soldiers and equipment in China or India than in the United States.
- **Small countries are less certain.** 65 mostly small countries rest on a share of GDP from the CIA World Factbook, in some cases several years old. The CIA stopped publishing the Factbook in February 2026.

## Columns

| Column | What it holds | In |
|---|---|---|
| `country` | Country name. | CSV, JSON |
| `iso2` | ISO 3166-1 two-letter country code. | CSV, JSON |
| `year` | The calendar year the figure describes. | CSV, JSON |
| `spending_usd` | Military spending in US dollars, converted at the year's average exchange rate. Empty where nothing is reported. | CSV, JSON |
| `range_low_usd` | Low end of the range, for estimates and for budgets known to leave spending out. | CSV, JSON |
| `range_high_usd` | High end of the range. | CSV, JSON |
| `share_of_gdp_pct` | Spending as a share of the World Bank's 2025 GDP, in percent. | CSV, JSON |
| `basis` | Where the figure comes from: national_budget, eda, orbis_estimate, factbook_share_of_gdp, no_armed_forces or not_reported. | CSV, JSON |
| `confidence` | Orbis's confidence in the figure: high, medium or low. | CSV, JSON |
| `second_check` | Result of an independent second reading of the source: confirmed, corrected (the corrected figure is the one shown), not_verified or none. | CSV, JSON |
| `currency` | Currency of the source figure. | CSV, JSON |
| `local_amount` | The figure in that currency, for calendar 2025. | CSV, JSON |
| `exchange_rate` | Units of local currency per US dollar used for the conversion. | CSV, JSON |
| `fiscal_year` | The fiscal year or years the source figure covers. | CSV, JSON |
| `figure_kind` | Actual outlays, revised budget, enacted budget or estimate. | CSV, JSON |
| `source` | The document the figure was read from. | CSV, JSON |
| `source_url` | Where that document is published. | CSV, JSON |
| `covers` | What the figure includes. | JSON |
| `excludes` | What the figure leaves out. | JSON |
| `quote` | The sentence or table cell that carries the figure, in the source's language. | JSON |
| `method` | How a calendar-year figure, an estimate or an exchange rate was derived. | JSON |
| `off_budget_estimate` | Orbis's estimate of military spending outside the official budget, where one was added. | JSON |

## How to cite

> Orbis (2026). Military spending by country, 2025, version 2026.12 [Data set]. https://learnorbis.com/data/military-spending. Licensed under CC BY 4.0.

## Versions

- **2026.12** (2026-12-14): First release: 196 countries, 179 with a figure.
