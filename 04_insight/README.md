# 04 Insights

Four queries on the gold layer, each answering a business question from the BRD. Charts are in `04_insights.ipynb`.

**Filters:** cancelled orders are excluded from revenue questions (`order_status <> 'cancelled'`). Refunds count only when `refund_status = 'completed'`.

## Q1. How is monthly GMV trending?
- **Chart:** line chart, `year_month` against `gmv`
- **Table:** `gold.fact_orders` joined to `gold.dim_date`
- **Result:** GMV grew from Rs 50.0M (2024) to Rs 65.3M (2025), up 30%. October is the peak: Rs 6.6M in 2024 and Rs 8.5M in 2025 (4,148 orders, 51% above September).
- **Action:** plan stock, seller capacity and delivery partners for October, and test whether a festive campaign causes the spike.

## Q2. Why are items returned?
- **Chart:** bar chart, `reason` against `returns`
- **Table:** `silver.returns`, completed refunds only
- **Result:** 2,176 completed returns worth Rs 3,696,495. "Quality not as expected" (617 returns) and "Damaged in transit" (477) make up 54% of refund value. "Late delivery" is the smallest reason (225).
- **Action:** add quality checks for the worst sellers and products, and work with logistics on packaging.

## Q3. Does late delivery hurt ratings?
- **Chart:** bar chart, `is_on_time` against `avg_rating`
- **Table:** `gold.fact_orders` (orders with a delivery date and a rating)
- **Result:** 26% of orders arrive late (9,055 of 34,790). Late orders average 3.53 stars against 4.24 for on-time orders, a gap of 0.71.
- **Action:** set more realistic promised dates and track on-time % as a core KPI.

## Q4. How do seller tiers perform?
- **Chart:** bar chart, `tier` against `gmv`
- **Table:** `gold.fact_order_items` with the seller tier at the order date
- **Result:**

| Tier | GMV | Share | Item return rate |
|---|---|---|---|
| Bronze | Rs 53.8M | 47% | 2.96% |
| Silver | Rs 45.3M | 39% | 3.19% |
| Gold | Rs 16.3M | 14% | 2.96% |

- **Action:** add return rate and ratings to the tier rules, because Gold sellers do not return less than Bronze.

## Notes
- Q4 return rates are at item level, so they are not comparable with an order-level return rate.
- Delivery-based results exclude orders with missing or invalid delivery dates (left NULL in silver).
- The link between October and a festive campaign is a hypothesis to test, not a proven cause.
