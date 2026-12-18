# Issues Found (Bronze Profiling)

| # | Table | Issue | Rows affected | Severity | Silver rule |
|---|---|---|---|---|---|
| 1 | orders | Duplicate order rows (exact copies) | 643 | High | Keep one row per order_id |
| 2 | orders | Status in 2 casings (delivered/Delivered etc.), changed after 1 Jul 2025 | 17,476 new-format rows | Medium | LOWER(TRIM(order_status)) (P2) |
| 3 | orders | Two timestamp formats; new format shifted +5h30m | 17,476 | High | Parse both; subtract 5h30m from new format |
| 4 | orders | Placeholder timestamp 18:00:00 on old-format rows after 1 Jul 2025 | 43 | Low | Use date only, flag is_ts_placeholder |
| 5 | orders | payment_method empty | 17,519 | High | Rebuild from payments |
| 6 | orders | Delivered/returned with no delivered_date | 1,027 (raw) | Medium | Keep NULL, flag is_delivery_date_missing |
| 7 | orders | delivered_date before order date | 125 | Medium | Set NULL, flag is_delivery_date_invalid |
| 8 | orders | Order status stale vs returns table | 266 single-item orders | Medium | Measure returns from returns table, flag has_completed_return |
| 9 | order_items | Empty unit_price | 213 | High | Impute list_price x (1 - discount), flag is_price_imputed |
| 10 | order_items | Placeholder unit_price = 1 | 158 | High | Same imputation and flag |
| 11 | payments | Exact duplicate legs | 201 | High | Keep one row per order_id + payment_seq |
| 12 | payments | card with installments = 0 | 945 | Low | Treat as 1; EMI = installments > 1 |
| 13 | payments | COD paid_ts is collection date at round time | 9,063 | Low | Use date only |
| 14 | customers | 48 city spellings for 32 cities | about 400 | High | TRIM + city_mapping lookup |
| 15 | customers | customer_state null | 165 | Medium | Fill from city, flag is_state_imputed |
| 16 | customers | QA accounts C_TEST_01..12 | 12 customers, 158 orders | High | Quarantine customers, orders and child rows |
| 17 | products | category null | 10 (about 463 items sold) | Medium | 'Unknown', flag is_category_missing |
| 18 | marketing_spend | Affiliates spend booked monthly on day 1 | 24 rows | High | Spread across days, flag is_spend_allocated |

## Checked and found clean
sellers, seller_tiers (no overlaps or gaps), reviews, returns (no duplicates, orphans or refund above price), orphan keys across all tables, orders without items.
