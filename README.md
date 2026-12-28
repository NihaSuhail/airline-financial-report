# Airline Financial Impact Analysis (2019–2026)

How did the pandemic, geopolitical conflicts and fuel price changes affect airline finances? This project explores quarterly data for 25 airlines.

## Dataset

File: `airline_financial_impact__version_1_.csv`

- 725 rows and 20 columns, with one row per airline per quarter
- 29 quarters, 2019-Q1 to 2026-Q1
- Regions: Middle East, Asia, Europe, North America and Africa
- Airline types: flag carriers and low-cost carriers
- No missing values or fully duplicated rows

| Group | Columns |
|---|---|
| Time and event | `quarter`, `month` (first month of the quarter), `conflict_phase` |
| Airline | `airline`, `country`, `region`, `airline_type`, `fleet_size` |
| Financials (USD millions) | `revenue_usd_m`, `fuel_cost_usd_m`, `net_profit_usd_m`, `hedge_savings_usd_m` |
| Ratios (%) | `fuel_cost_pct_revenue`, `profit_margin_pct`, `fuel_hedging_pct` |
| Operations | `passengers_carried_m` (millions), `daily_fuel_consumption_bbl`, `quarterly_fuel_bbl` |
| Oil prices (USD per barrel) | `brent_crude_usd_barrel`, `jet_fuel_usd_barrel` |

## Power BI Dashboard

File: `airline.pbix`

The dashboard focuses on recent performance, **2025-Q1 to 2026-Q1** (125 rows). A Power Query step filters out earlier quarters.

| Page | Focus |
|---|---|
| 1 | KPI cards |
| 2 | Overview: revenue and profit trend, airlines, regions and airline types |
| 3 | Fuel: fuel costs, oil prices and cost burden by airline |
| 4 | Conflict phases: revenue, profit, fuel cost and passengers |
| 5 | Conflict phase summary table |
| 6 | Fuel hedging performance by airline |
| 7 | Airline metrics table |

**Features:** DAX measures (profit margin, fuel cost %, per-passenger metrics), calculated columns (fuel cost and hedging categories), slicers, buttons and bookmarks.

**To open:** use Power BI Desktop. To refresh the data, update the CSV file path under *Transform data > Data source settings*.

## Key Findings (Full Dataset, 2019–2026)

These figures come from the CSV, which covers more years than the dashboard.

Figures are totals across all airlines in each phase (total profit or fuel cost divided by total revenue).

| Phase | Period | Profit margin | Fuel cost / revenue |
|---|---|---|---|
| Pre-Pandemic Baseline | 2019-Q1 to 2020-Q1 | 8.5% | 8.0% |
| COVID-19 Collapse | 2020-Q2 to 2021-Q2 | -32.7% | 25.8% |
| Recovery & Surge | 2021-Q3 to 2022-Q1 | 1.7% | 13.5% |
| Ukraine War Shock | 2022-Q2 to 2022-Q4 | 6.2% | 12.0% |
| Stabilisation | 2023-Q1 to 2023-Q3 | 8.8% | 10.6% |
| Gaza-Israel Conflict | 2023-Q4 to 2024-Q4 | 8.2% | 10.8% |
| Pre-Iran Escalation | 2025-Q1 to 2025-Q4 | 8.5% | 11.8% |
| US-Iran War Conflict | 2026-Q1 | -16.3% | 22.3% |

- The COVID-19 collapse produced the deepest losses.
- 2026-Q1 shows a second sharp downturn, based on a single quarter.
- Low-cost carriers spent more of their revenue on fuel than flag carriers (19.4% vs 11.5%), yet had a slightly higher margin (5.0% vs 4.7%).

These comparisons show what happened during each phase. They do not prove that the named event caused the change.

## Questions to Explore

- Which airlines were hit hardest, and which recovered fastest?
- How closely do jet fuel prices move with profit margins?
- Did fuel hedging protect margins during price spikes?
- How do regions differ in their exposure to fuel costs?

## Data Notes

- Five rows have fuel costs higher than revenue. Check these before modelling.
- Data source: _add the source and licence here._
- 
