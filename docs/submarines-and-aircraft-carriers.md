# Submarines and aircraft carriers by country, 2026

How many submarines and aircraft carriers each navy has in commission. 38 navies operate 476 submarines, and 137 of those boats are nuclear-powered. 7 navies have 21 aircraft carriers between them, and 11 of the carriers belong to the United States. The JSON file lists every submarine class and names every carrier.

- **Version:** 2026.12, released 2026-12-14
- **Rows:** 39 navies
- **Files:** [`data/submarines-and-aircraft-carriers.csv`](../data/submarines-and-aircraft-carriers.csv), [`data/submarines-and-aircraft-carriers.json`](../data/submarines-and-aircraft-carriers.json)
- **Page with a preview:** https://learnorbis.com/data/submarines-and-aircraft-carriers
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## How the ships were counted

A submarine counts when it is a commissioned military boat of about 150 tonnes or more. A boat in refit counts as long as it is still commissioned. An aircraft carrier counts when the navy itself classes the ship as an aircraft carrier and the ship flies fixed-wing jets. The flat-top count adds helicopter carriers and amphibious assault ships with a full-length flight deck. Transport docks with a landing deck at the stern are not counted.

Orbis took each count from the navy's own fleet list where one exists. The other counts come from defense ministry statements, US government reports and press reports. The columns submarines_basis and carriers_source show which. Orbis then applied every ship that entered or left service up to December 14, 2026. The JSON file gives the submarine fleets class by class and names every carrier, so each total can be added up again.

4 submarine counts are estimates, because the navies publish no list: North Korea, China, Russia and Egypt. A second run opened each source again and looked for ships that entered or left service since. The columns named second_check show the result for each navy.

## What to keep in mind

- **North Korea's count includes midget boats.** No official source separates North Korea's midget and coastal submarines from its larger boats. Its count is therefore not comparable with the others.
- **Iran has no row.** The White House said on April 8, 2026 that Iran has "zero submarine vessels". Iran's navy chief said in May 2026 that its light submarines were at sea. Those boats are below the size limit of this table, and no official source names a larger boat that survived the war. Iran is therefore left out.
- **Boats that no longer sail are left out.** Venezuela lists two submarines, Argentina one and Romania one. None of them has sailed for years, so none is counted. The JSON file lists the navies that were checked and left out, with the reason and a source.
- **In commission does not mean ready for sea.** Russia's only carrier has not sailed since 2017 and repair work has stopped. It still counts, because no order removing it from the navy is published. Canada has four submarines, and its government said in July 2026 that one was seaworthy. Boats and ships in long refits count.
- **Navies class ships differently.** Japan calls its flat-tops helicopter destroyers. The flat-top column counts them. The carrier column will count them once they fly jets.

## Columns

| Column | What it holds | In |
|---|---|---|
| `country` | Country name. | CSV, JSON |
| `iso2` | ISO 3166-1 two-letter country code. | CSV, JSON |
| `submarines` | Military submarines in commission, nuclear and conventional. Midget submarines under about 150 tonnes are left out (North Korea is the exception). Boats in refit count; boats that have not sailed for years do not. | CSV, JSON |
| `nuclear_submarines` | Of those, nuclear-powered boats. | CSV, JSON |
| `ballistic_missile_submarines` | Of those, boats that carry nuclear ballistic missiles. | CSV, JSON |
| `submarines_range_low` | Low end of the range, where the count is an estimate. | CSV, JSON |
| `submarines_range_high` | High end of the range. | CSV, JSON |
| `submarines_basis` | The kind of document behind the submarine count: navy_list, official_statement, us_government_report, press_quoting_official, press_report or orbis_estimate. | CSV, JSON |
| `submarines_as_of` | The date the submarine count describes. | CSV, JSON |
| `submarines_second_check` | Result of an independent second reading: confirmed, corrected (the corrected value is the one shown), not_verified or none. | CSV, JSON |
| `submarines_source` | The document the submarine count was read from. | CSV, JSON |
| `submarines_source_url` | Where that document is published. | CSV, JSON |
| `aircraft_carriers` | Commissioned ships that the navy itself classes as aircraft carriers and that fly fixed-wing jets. | CSV, JSON |
| `flat_tops` | Aircraft carriers plus helicopter carriers and amphibious assault ships with a full-length flight deck. Transport docks with a landing deck aft are left out. | CSV, JSON |
| `carriers_under_construction` | Aircraft carriers with a hull under construction, not yet commissioned. | CSV, JSON |
| `carriers_as_of` | The date the carrier counts describe. | CSV, JSON |
| `carriers_second_check` | Result of an independent second reading of the carrier counts. | CSV, JSON |
| `carriers_source` | The document the carrier counts were read from. | CSV, JSON |
| `carriers_source_url` | Where that document is published. | CSV, JSON |
| `submarine_classes` | The submarine fleet class by class: boats, propulsion and role. | JSON |
| `submarines_quote` | The sentence or list that carries the submarine count. | JSON |
| `submarines_method` | How an estimate was built, or what a reader should know about the count. | JSON |
| `ships` | Every carrier and flat-top by name: type, year of commissioning, propulsion and status. | JSON |
| `carriers_quote` | The sentence or list that carries the carrier counts. | JSON |
| `carriers_note` | What a reader should know about the carrier counts. | JSON |
| `submarine_changes` | Boats that entered or left service in 2025 and 2026, with the source. | JSON |
| `submarines_second_source` | A second document for the submarine count, where the second reading found one. | JSON |
| `submarines_second_source_url` | Where that document is published. | JSON |
| `carriers_second_source` | A second document for the carrier counts. | JSON |
| `carriers_second_source_url` | Where that document is published. | JSON |

## How to cite

> Orbis (2026). Submarines and aircraft carriers by country, 2026, version 2026.12 [Data set]. https://learnorbis.com/data/submarines-and-aircraft-carriers. Licensed under CC BY 4.0.

## Versions

- **2026.12** (2026-12-14): First release: 39 navies, 476 submarines and 21 aircraft carriers.
