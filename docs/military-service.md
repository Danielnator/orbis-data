# Mandatory military service by country, 2026

How long conscripts serve in the 54 countries that enforce military service. North Korea has the longest term, an estimated 10 years. 6 countries draft women too. Each row links to the law or the official statement that the length was read from.

- **Version:** 2026.12, released 2026-12-14
- **Rows:** 54 countries
- **Files:** [`data/military-service.csv`](../data/military-service.csv), [`data/military-service.json`](../data/military-service.json)
- **Page with a preview:** https://learnorbis.com/data/military-service
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## How the terms were read

The figure is the legal length of standard conscript service for men. It describes an ordinary army conscript with a secondary-school education. Other branches, graduates and civilian service often have other lengths, and the field other_terms lists them. A country is in the table only if the draft is in force and conscripts were called up in 2025 or 2026. Countries that have a law but call nobody up, such as China, are left out. So are national-service schemes that train young people outside army units, as in Bhutan and Tanzania. The JSON file lists the 55 countries that were checked and left out, each with the reason.

For 36 countries Orbis read the length in the law or decree itself. For the other countries the source is an official statement, a US government or UN report, or a press report that quotes officials. The column basis says which. Each row also records one call-up in 2025 or 2026 as proof that the draft is enforced.

A second run opened every source again and looked for later amendments. 54 rows were confirmed or corrected in that run. Where it found a second document for the same figure, the JSON file names it.

## What to keep in mind

- **The law is not the practice.** Eritrea's law says 18 months, but conscripts there serve for years. In Mexico the law says one year and conscripts train for three months of Saturdays. In Cambodia the first conscripts under the law of 2026 had all applied. Where practice differs from the law, the note field says so.
- **One figure per country.** Many countries set other lengths for the navy, the air force, officers or graduates. The table shows the standard army term. For Chile, Paraguay, Myanmar and Singapore the figure is the legal maximum.
- **North Korea is an estimate.** North Korea publishes no law on military service. Its figure rests on reports from defectors and on South Korean intelligence, and the file gives a range.
- **Terms change often.** Several countries changed their terms in 2025 and 2026. The column as_of gives the date of the text that was read.

## Columns

| Column | What it holds | In |
|---|---|---|
| `country` | Country name. | CSV, JSON |
| `iso2` | ISO 3166-1 two-letter country code. | CSV, JSON |
| `months_men` | Legal length of standard conscript service for men, in months: an ordinary army conscript with a secondary-school education. Days are converted at 30.44 days a month. | CSV, JSON |
| `months_women` | Length for women, in months, where women are drafted. Empty where they are not. | CSV, JSON |
| `women` | drafted, liable_not_called (the law covers women but none are called up), volunteers_only or not_drafted. | CSV, JSON |
| `range_low_months` | Low end of the range, for an estimate. | CSV, JSON |
| `range_high_months` | High end of the range. | CSV, JSON |
| `basis` | The kind of document: law, official_statement, us_government_report, un_report, press_quoting_official or orbis_estimate. | CSV, JSON |
| `law` | The law, decree or article that sets the length. | CSV, JSON |
| `as_of` | The date of the version of the text that was read. | CSV, JSON |
| `second_check` | Result of an independent second reading: confirmed, corrected (the corrected value is the one shown), not_verified or none. | CSV, JSON |
| `source` | The document the length was read from. | CSV, JSON |
| `source_url` | Where that document is published. | CSV, JSON |
| `quote` | The sentence that sets the length, in the original language. | JSON |
| `quote_english` | English translation of the quote. | JSON |
| `enforced` | Evidence that conscripts were called up in 2025 or 2026. | JSON |
| `enforced_url` | Where that evidence is published. | JSON |
| `other_terms` | Other lengths in the same rules: other branches, graduates, civilian service. | JSON |
| `note` | What a reader should know about the figure. | JSON |
| `second_source` | A second document for the same figure, where the second reading found one. | JSON |
| `second_source_url` | Where that document is published. | JSON |

## How to cite

> Orbis (2026). Mandatory military service by country, 2026, version 2026.12 [Data set]. https://learnorbis.com/data/military-service. Licensed under CC BY 4.0.

## Versions

- **2026.12** (2026-12-14): First release: 54 countries.
