# Orbis Power Index, 2026

Each country's share of world power, for 196 countries. The index combines 61 inputs in six pillars: economy, military, technology, resources, people and reach. The United States holds 20.6% of world power and China holds 15.6%.

- **Version:** 2026.12.1, released 2026-12-20
- **Rows:** 196 countries
- **Files:** [`data/power-index.csv`](../data/power-index.csv), [`data/power-index.json`](../data/power-index.json)
- **Page with a preview:** https://learnorbis.com/data/power-index
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## How the index is calculated

Every input is turned into the country's share of the world total. A pillar is a weighted average of those shares. The index is a weighted average of the six pillars. The result is multiplied by a resilience factor between 0.75 and 1, which lowers the score of countries that are exposed to shocks. All scores are then rescaled so that they add up to 100%.

Because the scores are shares, they can be added. The share of an alliance is the sum of its members' shares. The [method page](https://learnorbis.com/world/power-index/method) lists every input, its weight and its source.

The weights are a judgment, so the file also shows how far a country's rank moves when the weights change. Orbis ran the index with 10,000 random sets of weights. The two rank-range columns give the best and worst rank a country reached in the middle 90% of those runs.

## What to keep in mind

- **The weights are a choice.** Another set of weights gives another order. The rank range shows how firm each position is, and the [build page](https://learnorbis.com/world/power-index/build) lets you set your own weights.
- **Scores, not raw inputs.** The file holds the index and the pillar scores. The JSON file lists all 61 inputs with their source and license, so you can fetch them yourself.
- **Power is not performance.** The index measures what a country has. How well a government uses it is a separate question, which the [Orbis ratings](https://learnorbis.com/world/ratings) address.

## Columns

| Column | What it holds | In |
|---|---|---|
| `rank` | Rank by share of world power. | CSV, JSON |
| `country` | Country name. | CSV, JSON |
| `iso2` | ISO 3166-1 two-letter country code. | CSV, JSON |
| `share_of_world_power_pct` | The country's share of world power in percent. The shares of all countries add up to 100. | CSV, JSON |
| `economy_share_pct` | The country's share of the world total in the economy pillar (weight 25%), in percent. | CSV, JSON |
| `military_share_pct` | The country's share of the world total in the military pillar (weight 25%), in percent. | CSV, JSON |
| `technology_share_pct` | The country's share of the world total in the technology pillar (weight 15%), in percent. | CSV, JSON |
| `resources_share_pct` | The country's share of the world total in the resources pillar (weight 10%), in percent. | CSV, JSON |
| `people_share_pct` | The country's share of the world total in the people pillar (weight 10%), in percent. | CSV, JSON |
| `reach_share_pct` | The country's share of the world total in the reach pillar (weight 15%), in percent. | CSV, JSON |
| `resilience_factor` | The factor the weighted score is multiplied by, between 0.75 and 1. Lower means more exposed to shocks. | CSV, JSON |
| `rank_range_low` | Best rank the country reaches across 10,000 random sets of weights (middle 90%). | CSV, JSON |
| `rank_range_high` | Worst rank across the same weightings. | CSV, JSON |

## How to cite

> Orbis (2026). Orbis Power Index, 2026, version 2026.12.1 [Data set]. https://learnorbis.com/data/power-index. Licensed under CC BY 4.0.

## Versions

- **2026.12.1** (2026-12-20): Universities measure moved to the 2026 Leiden Ranking (papers of 2021 to 2024). Counts changed for 14 countries, among them China (135 to 156), the United States (93 to 90) and the United Kingdom (30 to 26). Poland and Israel swap ranks 25 and 26, Portugal and Venezuela ranks 50 and 51. The United States' share falls from 20.7% to 20.6%.
- **2026.12** (2026-12-14): First release as a dataset: 196 countries. The JSON file adds the weights and the list of 61 inputs.
