# Defense pacts in force, 2026

Which states are bound by treaty to defend each other. Orbis read the defense clause of 103 treaties and arrangements. 34 of them are ratified, in force and binding. The other 69 are in the file too, each with the reason it does not count. 88 countries have at least one state that is bound to defend them.

- **Version:** 2026.12, released 2026-12-14
- **Rows:** 103 pacts
- **Files:** [`data/defense-pacts.csv`](../data/defense-pacts.csv), [`data/defense-pacts.json`](../data/defense-pacts.json)
- **Page with a preview:** https://learnorbis.com/data/defense-pacts
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## How the pacts were read

A row counts as a defense pact when three things are true. It is a ratified treaty. It is in force. Its text binds a party to help defend another party that is attacked. A clause that only promises consultation does not count. Declarations, executive orders, basing agreements and training agreements do not count either.

Orbis read the clause of each treaty in the published text and recorded its wording, its limits and the address of the text. A second run opened the texts again, and 64 rows had their clause read twice. The column second_check shows which ones. The rows that do not count stay in the file, because many of them are often described as alliances. 52 of them have no binding defense clause. 7 are treaties that their own members no longer treat as alive.

The JSON file also lists, for each of 88 countries, the states that are bound to defend it. The same list feeds the alliances measure of the [Orbis Power Index](https://learnorbis.com/world/power-index).

## What to keep in mind

- **A reading, not a ruling.** Whether a clause binds is a judgment. The reason field gives Orbis's reasoning for each row. The quote field gives the wording, so you can judge it yourself.
- **A duty on paper.** A binding clause does not tell you what a state would do in a war. Most clauses leave the kind of help to each party.
- **Some texts are not public.** A few recent agreements were signed without a published text, and others are signed but not yet in force. 9 rows are marked borderline or not in force for these reasons. One counted treaty, the Mecca agreement between Saudi Arabia, Turkey and Pakistan, has been approved by all three states, but the day it took effect is not published. The field in_force_note says so.
- **Known gaps.** Russia's friendship treaties with Kyrgyzstan (1992) and Tajikistan (1993) each contain a defense clause and have no row of their own yet. Both pairs are already bound through the CSTO. The defense agreement between Egypt and Sudan of 1976, which Egypt invoked in November 2026, has no row either.
- **Only states on Orbis's list.** The party lists hold only the 196 countries of the Power Index. Abkhazia, South Ossetia and Northern Cyprus are left out.

## Columns

| Column | What it holds | In |
|---|---|---|
| `id` | Short id of the row. | CSV, JSON |
| `pact` | Name of the treaty or arrangement. | CSV, JSON |
| `kind` | mutual (every party is bound to help every other) or one_way (a protector is bound to defend the protected state). | CSV, JSON |
| `parties` | The states that are parties, as ISO 3166-1 two-letter codes separated by spaces. Only states in Orbis's list of 196 countries. | CSV, JSON |
| `protector` | For one_way pacts: the state bound to defend. | CSV, JSON |
| `protected` | For one_way pacts: the state that is defended. | CSV, JSON |
| `signed` | Date of signature (a year where the day is not known). | CSV, JSON |
| `in_force` | Date of entry into force. Empty if the instrument is not in force or the date is unknown. | CSV, JSON |
| `clause` | The article that carries the defense commitment. | CSV, JSON |
| `verdict` | Orbis's reading of the text: binding_in_force, not_binding, dormant, borderline or not_in_force. | CSV, JSON |
| `counted` | true where Orbis counts the row as a defense pact in force between states. This is the list behind the Power Index. | CSV, JSON |
| `confidence` | Orbis's confidence in the reading: high, medium or low. | CSV, JSON |
| `second_check` | text_read_twice (a second run read the clause in the text), checked_without_text (a second run checked status and dates from official summaries) or none. | CSV, JSON |
| `source` | Where the text was read. | CSV, JSON |
| `source_url` | Address of the text. | CSV, JSON |
| `status_url` | Address of the document that shows the current status. | CSV, JSON |
| `quote` | The wording of the clause, in the original language with an English translation where needed. | JSON |
| `scope` | Where and when the clause applies, and its limits. | JSON |
| `status` | The status of the treaty when the table was last checked. | JSON |
| `in_force_note` | A note on the date of entry into force, where it needs one. | JSON |
| `reason` | Why Orbis reads the row this way. | JSON |
| `left_out` | Parties left out of the row, and why. | JSON |

## How to cite

> Orbis (2026). Defense pacts in force, 2026, version 2026.12 [Data set]. https://learnorbis.com/data/defense-pacts. Licensed under CC BY 4.0.

## Versions

- **2026.12** (2026-12-14): First release: 103 treaties and arrangements, 34 of them counted as defense pacts in force.
