# Countries without an army, 2026

The 21 sovereign states that have no army, navy or air force. For each state the file says since when, on what legal basis, who defends it and which armed police or coast guard units it keeps. Costa Rica is the largest of them, with 5.2 million people. 11 of the 21 states have a treaty that binds another state to defend them.

- **Version:** 2026.12, released 2026-12-14
- **Rows:** 21 states
- **Files:** [`data/countries-without-an-army.csv`](../data/countries-without-an-army.csv), [`data/countries-without-an-army.json`](../data/countries-without-an-army.json)
- **Page with a preview:** https://learnorbis.com/data/countries-without-an-army
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## How the list was made

A state is on the list when it has no standing army, navy or air force. Armed police units, coast guards and paramilitary forces that are legally police do not count as armed forces. 2 states are marked borderline, because a small guard unit there has military status.

Orbis read the legal basis in the constitution or the law where one exists. 6 states have such a rule. The other states never created armed forces, or dissolved them without writing a ban into law. Each row also names a current official or US government document which says that the state has no military.

The defense columns say who would defend the state. A row is marked defense_treaty only when a treaty that counts in the [defense pacts dataset](https://learnorbis.com/data/defense-pacts) binds another state to defend it. 8 states have a partner but no duty in force: the partner only has to consult, or the treaty is dormant. 2 states have no arrangement at all. The population figures are the UN's estimates for 2025.

## What to keep in mind

- **No army does not mean no weapons.** Several states keep armed units that work like a small military. Panama's border and naval services are the largest. The field armed_units lists them.
- **Two borderline cases.** Monaco and Vatican City keep small guard units with military status. Both are marked borderline. San Marino is left out, because its own law gives its Military Corps the task of defending the republic. The Cook Islands and Niue have no armed forces but are not member states of the UN. The JSON file lists the 19 states that were checked and left out.
- **"Never" rests on the absence of an army.** For some states no official sentence says that they never had armed forces. Saint Vincent and the Grenadines and Andorra are marked never because no trace of an army was found.
- **Most are very small.** 14 of the 21 states have fewer than 200,000 people.

## Columns

| Column | What it holds | In |
|---|---|---|
| `country` | Country name. | CSV, JSON |
| `iso2` | ISO 3166-1 two-letter country code. | CSV, JSON |
| `population` | Population in 2025 (UN World Population Prospects 2024, medium variant). | CSV, JSON |
| `status` | no_armed_forces, or borderline where a small guard unit has military status. | CSV, JSON |
| `without_armed_forces_since` | The year the armed forces were abolished or dissolved, or never where the state has had none since independence. Empty for Monaco, which keeps a small military corps. | CSV, JSON |
| `legal_basis` | The article of the constitution or the law that bans or abolished the army. Empty where no rule exists. | CSV, JSON |
| `defense` | Who defends the state: defense_treaty, arrangement or none. | CSV, JSON |
| `defended_by` | The partner, the partners or the treaty body, named. Empty where there is none. | CSV, JSON |
| `defense_arrangement` | The treaty or arrangement, named. | CSV, JSON |
| `second_check` | Result of an independent second reading: confirmed, corrected, not_verified or none. | CSV, JSON |
| `source` | The document that carries the legal basis or the statement that the state has no military. | CSV, JSON |
| `source_url` | Where that document is published. | CSV, JSON |
| `defense_source` | The document that carries the defense arrangement. | CSV, JSON |
| `defense_source_url` | Where that document is published. | CSV, JSON |
| `how` | How the state came to have no armed forces. | JSON |
| `quote` | The wording of the legal basis or of the statement, in the original language. | JSON |
| `quote_english` | English translation of the quote. | JSON |
| `defense_quote` | The wording of the defense clause. | JSON |
| `armed_units` | The armed units the state keeps: police special units, coast guards, paramilitary forces. | JSON |
| `armed_units_source_url` | Where the armed units are documented. | JSON |
| `note` | What a reader should know about the row. | JSON |
| `second_source` | A second document for the same statement, where the second reading found one. | JSON |
| `second_source_url` | Where that document is published. | JSON |

## How to cite

> Orbis (2026). Countries without an army, 2026, version 2026.12 [Data set]. https://learnorbis.com/data/countries-without-an-army. Licensed under CC BY 4.0.

## Versions

- **2026.12** (2026-12-14): First release: 21 states.
