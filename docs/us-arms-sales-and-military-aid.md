# US arms sales and military aid by country

What the United States sells and gives to other armed forces, country by country. The file joins three things: Foreign Military Sales agreements since 1950, the sales that the US government proposed to Congress in 2025 and 2026, and military aid since 2015. Poland signed the most agreements in fiscal years 2020 to 2024, worth $29bn. Ukraine received the most military aid in fiscal 2024, with $18bn.

- **Version:** 2026.12, released 2026-12-14
- **Rows:** 189 countries
- **Files:** [`data/us-arms-sales-and-military-aid.csv`](../data/us-arms-sales-and-military-aid.csv), [`data/us-arms-sales-and-military-aid.json`](../data/us-arms-sales-and-military-aid.json), [`data/us-arms-sales-and-military-aid-notifications.csv`](../data/us-arms-sales-and-military-aid-notifications.csv) (323 notifications)
- **Page with a preview:** https://learnorbis.com/data/us-arms-sales-and-military-aid
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Where the numbers come from

The sales columns come from the Historical Sales Book of the Defense Security Cooperation Agency, fiscal 2024 edition. They count agreements signed through the government's Foreign Military Sales program. The aid columns come from the data files of ForeignAssistance.gov. They count obligations, which are binding commitments to spend.

The two columns of proposed sales are Orbis's own compilation. Orbis listed every possible sale notified to Congress from January 1, 2025 to December 8, 2026. The rows come from the releases of the Defense Security Cooperation Agency, from the State Department, which has published the releases since February 2026, and from the Federal Register and the Congressional Record. The list has 213 new notifications, worth $104bn in 2025 and $136bn in 2026. A second file holds the list with the date, the buyer, the value and the source of each notification.

The list also holds 110 amendments, which change earlier cases and raise them by $88bn in total. They are flagged and stay out of the country totals, because the government does not announce them and the list of them is not complete.

A second run opened the source of each notification again and added up the country totals a second time. It confirmed the buyer, the value and the date of 311 rows and found 12 amendments that the first list lacked. The column second_check of the notifications file shows the result for each row.

All figures are in US dollars of the year and are not adjusted for inflation. Both source files are works of the US government and are in the public domain.

## What to keep in mind

- **A proposed sale is not a contract.** A notification tells Congress what the government is ready to sell and the highest likely price. Many notified sales are signed years later, for less money, or never.
- **Amendments are incomplete.** An amendment that raises an earlier sale is reported to Congress but not announced. It appears in the Federal Register weeks or months later. Some amendments of 2025 and 2026 are therefore still missing from the list.
- **Sales include purchases paid with aid.** Agreements paid with US grants count as sales. Israel and Egypt therefore appear as large buyers, although the United States pays for most of their purchases.
- **Company sales are missing.** Direct commercial sales, which US companies make under State Department licenses, are in none of the columns.
- **Aid is undercounted for some.** The aid files leave out missile-defense money from the Pentagon's own budget. This matters most for Israel.

## Columns

| Column | What it holds | In |
|---|---|---|
| `country` | Country name. | CSV, JSON |
| `iso2` | ISO 3166-1 two-letter country code. | CSV, JSON |
| `fms_agreements_fy2020_2024_usd` | Foreign Military Sales agreements signed in US fiscal years 2020 to 2024, in US dollars of each year. | CSV, JSON |
| `fms_agreements_fy2024_usd` | Foreign Military Sales agreements signed in fiscal year 2024 (October 2023 to September 2024). | CSV, JSON |
| `fms_agreements_since_1950_usd` | Foreign Military Sales agreements signed from fiscal year 1950 to 2024, in US dollars of each year. | CSV, JSON |
| `proposed_sales_2025_usd` | Possible sales notified to Congress in calendar 2025: offers, not contracts. The sum of the new notifications in the notifications file; amendments to earlier cases are left out. | CSV, JSON |
| `proposed_sales_2025_count` | Number of those notifications. | CSV, JSON |
| `proposed_sales_2026_usd` | Possible sales notified to Congress in 2026, up to the date in notifications_through. | CSV, JSON |
| `proposed_sales_2026_count` | Number of those notifications. | CSV, JSON |
| `military_aid_fy2024_usd` | US military assistance obligated in fiscal year 2024. | CSV, JSON |
| `military_aid_fy2015_2024_usd` | US military assistance obligated in fiscal years 2015 to 2024, in US dollars of each year. | CSV, JSON |

## Every proposed sale, one row per notification

Orbis listed every possible sale notified to Congress from January 1, 2025 to December 8, 2026: 213 new notifications and 110 amendments to earlier cases, each with the document it was read from. The two "offered" columns above are the sums of the new notifications. The table shows the ten largest.

| Column | What it holds | In |
|---|---|---|
| `date` | Date of the release, or the date the notification was delivered to Congress where no release was published. | CSV, JSON |
| `buyer` | The buyer as the release names it. | CSV, JSON |
| `iso2` | ISO 3166-1 two-letter code of the buyer. Empty for NATO agencies and groups of countries. | CSV, JSON |
| `transmittal` | Transmittal number of the notification, where known. | CSV, JSON |
| `item` | What is offered. | CSV, JSON |
| `value_usd` | Estimated total cost in US dollars, as notified. | CSV, JSON |
| `amendment` | true where the notification changes an earlier case (section 36(b)(5) of the Arms Export Control Act). The value is then the increase, and the row stays out of the country totals. The list of amendments is not complete. | CSV, JSON |
| `emergency` | true where the sale was approved under an emergency determination, without the review period. | CSV, JSON |
| `second_check` | Result of an independent second reading of the row: confirmed, corrected, not_verified or none. | CSV, JSON |
| `source` | The release or document the row was read from. | CSV, JSON |
| `source_url` | Where it is published. | CSV, JSON |
| `quote` | The sentence that carries the estimated cost. | JSON |

## How to cite

> Orbis (2026). US arms sales and military aid by country, version 2026.12 [Data set]. https://learnorbis.com/data/us-arms-sales-and-military-aid. Licensed under CC BY 4.0.

## Versions

- **2026.12** (2026-12-14): First release: 189 countries and 323 notifications to Congress, up to December 8, 2026.
