# RT-007 frozen synthetic inputs · edition 1

We fixed 40 fictional reports and their known item identities before any ranking run. Each group contains ten bag and ten phone reports. Every report competes against the 100 found items in its own category. Colour, item type, dates, route and descriptive details overlap across distractors. The incomplete group omits both route and vehicle. The descriptions and matches are constructed test data; an independent review of match plausibility is outside the available evidence.

| Input | SHA-256 |
|---|---|
| [rt007-answer-key.csv](rt007-answer-key.csv) | 001fc071917412962477dda40ca157bd7ace38df8f55474c480f3411e82ade18 |
| [rt007-items.csv](rt007-items.csv) | 134a5f12a7391fc48e110ed0215360731aa2b2bc04d6927139e2a232e69ffe95 |
| [rt007-reports.csv](rt007-reports.csv) | 61fda2be0c7f88300bf9d874250709b5d2252acf87a4b87d72fc2364a629c27e |

The item and report files supply the ranker inputs. The group label is for reporting only. The separate answer key belongs to the evaluator and is excluded from ranking and tuning. For each report, score the known item's position in the ordered same-category results. Rank five counts; rank six or absence is a miss. A pass requires at least 18/20 in each group. The fixture check confirmed 40 unique report IDs, 200 unique item tags, 100 eligible candidates per report, the 20/20 split, missing fields by group and one same-category known tag per report. No ranker output was supplied or generated. The stored fixture establishes input availability only.
