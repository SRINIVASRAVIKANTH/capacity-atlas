# Data quality report: solar already built (NYSERDA)

Source: [Statewide Distributed Solar Projects: Beginning 2000](https://data.ny.gov/d/wgsj-jt5f)  
Data through: 2026-10-31  
Rows checked: 284,242 (284,272 systems, 6,447.5 MW)

| Severity | Check | Flagged rows | % of rows | kW on flagged rows | Example project IDs |
|---|---|---:|---:|---:|---|
| ERROR | No system size | 1 | 0.0 | 0.0 | 3/2/3644 |
| ERROR | Connected after the data-through date | 0 | 0.0 | 0.0 | none |
| WARNING | ZIP code is not five digits | 1 | 0.0 | 6.0 | 8/21/2515 |
| WARNING | No connection date | 0 | 0.0 | 0.0 | none |
| WARNING | ZIP code is outside New York | 0 | 0.0 | 0.0 | none |
| WARNING | County is not a New York county | 0 | 0.0 | 0.0 | none |
| INFO | No metering method | 516 | 0.18 | 174,966.4 | SDG-88655, SDG-82968, SDG-71897, SDG-71575, SDG-65576 |
| INFO | No circuit ID | 332 | 0.12 | 117,049.1 | PAM-2026-401093, PAM-2026-400542, PAM-2026-400490, PAM-2026-400142, PAM-2026-399112 |
| INFO | No Census ZIP area for this ZIP code | 276 | 0.1 | 27,208.0 | SDG-93635, SDG-92323, SDG-85367, SDG-78786, SDG-64662 |
| INFO | Project ID used more than once | 74 | 0.03 | 21,697.7 | LDG-00304, LDG-00304, LDG-00294, LDG-00294, LDG-00292 |

## Matching to feeders on the capacity map

| Utility | Feeders with a published capacity | With solar on record | Solar on those feeders | All of the utility's solar |
|---|---:|---:|---:|---:|
| Central Hudson | 230 | 225 | 377.5 MW | 399.4 MW |
| National Grid | 1,913 | 1,607 | 2,151.2 MW | 2,496.2 MW |

Not placed on the map (no usable ZIP code): 278 systems, 27.2 MW. They are still in the state totals.

Flags mean 'worth checking', not proof of an error. Rows are counted as published.
