# Bazaarly Data Lakehouse: Bronze-Silver-Gold Pipeline

## Business problem
Bazaarly is an online marketplace (32 cities, 600 sellers). Its nightly exports of orders, payments, customers, sellers, returns, reviews and marketing spend were not trusted: they contained duplicates, test accounts, changed formats after a July 2025 system migration, and missing values. I built a layered data model so every later dashboard and AI question runs on clean data.

## Architecture
| Layer | What it holds | Rule |
|---|---|---|
| Bronze | 10 raw CSVs loaded as text, plus `_source_file` and `_load_ts` | Never modified |
| Silver | Typed, deduplicated, standardised tables; QA data in `quarantine_*` tables | Nothing deleted silently |
| Gold | Star schema: `fact_orders`, `fact_order_items`, `dim_customer`, `dim_product`, `dim_seller`, `dim_date` | Reconciled to silver |

Built in Databricks Free Edition with SQL and Python. Data model diagram: `00_docs/data_model.png`.

## Data issues fixed (18 in total, full list in `00_docs/issues_found.md`)
- 643 duplicate orders and 201 duplicate payment legs removed
- 12 QA test accounts and their 158 orders, items and payments quarantined
- July 2025 migration: status casing standardised, new-format timestamps shifted back 5h30m, `payment_method` rebuilt from payments
- 48 city spellings mapped to 32 cities; 165 missing states filled
- 213 missing item prices imputed from list price and discount
- Affiliate spend (booked monthly) spread across the days of each month
- Missing or invalid delivery dates left NULL and flagged, not invented

## Validation
- Bronze - duplicates - quarantined = silver for all 10 tables (0 unexplained rows)
- GMV of Rs 121,069,125 is identical in silver, `fact_orders` and `fact_order_items`
- Completed refunds of Rs 3,696,495 tie between silver and gold
- Payments equal item value plus shipping for 50,578 of 50,578 paid orders
- 0 null foreign keys and 0 items without a seller tier

## Row counts per layer
| Table | Bronze | Silver | Gold |
|---|---|---|---|
| customers | 18,012 | 18,000 | dim_customer 18,000 |
| orders | 54,007 | 53,206 | fact_orders 53,206 |
| order_items | 75,200 | 75,042 | fact_order_items 75,042 |
| payments | 54,265 | 53,906 | in fact_orders |
| returns | 2,861 | 2,861 | in facts |
| reviews | 34,882 | 34,882 | in fact_orders |
| sellers | 600 | 600 | dim_seller 600 |
| seller_tiers | 1,119 | 1,119 | tier at order date |
| products | 2,400 | 2,400 | dim_product 2,400 |
| marketing_spend | 4,386 | 4,386 | not modelled |
| dim_date | - | - | 762 |

## Key findings
1. **Sales grew 30%.** GMV (excluding cancelled orders) rose from Rs 50.0M in 2024 to Rs 65.3M in 2025, with a strong October peak both years.
2. **Quality and transit damage drive returns.** "Quality not as expected" and "Damaged in transit" account for 54% of the Rs 3.70M completed refunds.
3. **Late delivery costs ratings.** Late orders average 3.53 stars against 4.24 for on-time orders (26% of orders are late).
4. **Seller tier does not predict returns.** Bronze, Silver and Gold sellers have similar return rates (2.96% to 3.19%).

Details, queries and charts are in `04_insights/`.

## Recommendations for the client
- Fix the source issues so cleaning is not needed downstream: the July timestamp shift, placeholder prices, duplicate exports and QA accounts in production.
- Plan stock, sellers and delivery capacity for the October peak.
- Add quality checks and packaging improvements to reduce returns.
- Improve delivery promises and track on-time % as a core KPI.
- Include return rate and ratings in the seller tier rules.

## Assumptions and limitations
- The +5h30m shift on new-format timestamps was inferred from hour-of-day patterns, not from system documentation.
- New Delhi was merged into Delhi; alternate city names (Bombay, Madras and so on) were mapped to current names.
- Imputed prices use list price x (1 - discount), which matched 99.8% of valid rows.
- GMV is counted before returns; net revenue deducts completed refunds only.
- Cancelled orders stay in the fact tables and are filtered in analysis.
- No Power BI dashboard was built; the brief lists notebooks, a data-quality report and a model diagram as deliverables. Insight charts are in Databricks.

## Repo structure
```
README.md
00_docs/         BRD.md, decisions_log.md, issues_found.md, data_quality_report.pdf, data_model.png
01_bronze/       01_bronze_load.ipynb
02_profiling/    02_profiling.ipynb
03_silver_gold/  03_silver_and_gold.ipynb, city_mapping.csv
04_insights/     04_insights.ipynb, README.md
```

## How to run
1. Upload the 10 CSVs to a Databricks volume (`workspace.bronze.raw_files`).
2. Run the notebooks in order: `01_bronze`, `02_profiling`, `03_silver_and_gold`, `04_insights`.
3. Gold reads from silver, so rerun gold whenever silver changes.
