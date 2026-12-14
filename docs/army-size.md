# Active troops by country, 2026

How many people serve full time in the armed forces of 196 countries. The figures come from defense ministries, laws, parliaments and US government reports. Where no total is published, Orbis estimated one. Together the countries have 22.6 million active troops.

- **Version:** 2026.12, released 2026-12-14
- **Rows:** 196 countries
- **Files:** [`data/army-size.csv`](../data/army-size.csv), [`data/army-size.json`](../data/army-size.json)
- **Page with a preview:** https://learnorbis.com/data/army-size
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## How the numbers were made

The figure counts uniformed people who serve full time in the regular armed forces, including conscripts in service. Reserves, militias, police, border guards and gendarmeries outside the armed forces are left out where the source separates them.

38 countries have a published figure from the defense ministry, a white paper, a law that sets the strength of the forces, a parliament or a US government report. Some of these figures were read in a press report that quotes the official. 24 countries publish no total. For those countries Orbis made an estimate from pay bills, unit counts or official statements. The file gives the range and the method. 112 countries, with 13% of the world's troops, use the estimate from the last CIA World Factbook.

The published figures are not all from the same year. The column as_of gives the date of each one. Some governments publish the strength that the law allows, not the number of people who actually serve. Russia is the largest example. The method field in the JSON file says so where this applies.

## What to keep in mind

- **Allowed strength is not real strength.** Russia sets the size of its forces by decree and does not publish how many people serve. Figures of this kind are marked in the method field.
- **Estimates have wide ranges.** 66 rows carry a low and a high figure. Quote the range, not only the middle.
- **Paramilitary forces are left out.** Several countries keep large armed forces outside the military, such as national guards and border troops. They are not counted here.
- **Dates differ.** Some governments update their figure every year, others once in a decade. The column as_of shows how old each figure is.

## Columns

| Column | What it holds | In |
|---|---|---|
| `country` | Country name. | CSV, JSON |
| `iso2` | ISO 3166-1 two-letter country code. | CSV, JSON |
| `active_troops` | Uniformed people serving full time in the regular armed forces, conscripts in service included. No reserves, militias, police, border guards or gendarmeries outside the armed forces. | CSV, JSON |
| `range_low` | Low end of the range, where sources disagree or the figure is an estimate. | CSV, JSON |
| `range_high` | High end of the range. | CSV, JSON |
| `basis` | Where the figure comes from: published_figure, orbis_estimate, cia_factbook or no_armed_forces. | CSV, JSON |
| `as_of` | The date or year the figure describes. | CSV, JSON |
| `source` | The document the figure was read from. | CSV, JSON |
| `source_url` | Where that document is published. | CSV, JSON |
| `quote` | The sentence that carries the figure, where one was recorded. | JSON |
| `method` | How an estimate was made, or what the published figure means. | JSON |

## How to cite

> Orbis (2026). Active troops by country, 2026, version 2026.12 [Data set]. https://learnorbis.com/data/army-size. Licensed under CC BY 4.0.

## Versions

- **2026.12** (2026-12-14): First release: 196 countries, 174 with armed forces.
