# Decisions Log

## Bronze layer
- Loaded all 10 CSVs as string with no type conversion. Added _source_file and _load_ts.
- Row counts checked against the brief (see bronze.dq_row_counts). All 10 match.
- payments: 54,265 rows (matches brief). 201 exact duplicate rows on order_id + payment_seq (54,064 distinct). Replied to P1: not a full double load, 201 duplicates exist in the source file.
- payments has no payment_id column. A payment leg = order_id + payment_seq.
- Bronze left unchanged. Duplicates removed in silver.

## Profiling: orders
- 54,007 rows, 53,364 distinct order_id, so 643 duplicate rows, all exact copies. Rule: keep one row per order_id.
- order_status: 3 values in 2 casings. Rule: LOWER(TRIM()). Answers P2 (Vikram).
- order_ts: 2 formats. 36,531 old ("YYYY-MM-DD HH:MM:SS"), 17,476 new (ISO 8601 with +05:30, post 1 Jul 2025).
- Check E/F: new-format order_ts is shifted +5h30m (old hours 07:00-23:59, new 12:30-05:30). Old format holds true time.
  Rule: new-format rows, order_ts = parsed timestamp minus 5h30m. Old-format rows unchanged. Orders stamped 1 Jan 2026 move back to 31 Dec 2025.
- Check G: 43 old-format rows dated 4 Jul to 31 Dec 2025, all at 18:00:00 (placeholder). Same 43 rows have empty payment_method.
  Rule: use date only, flag is_ts_placeholder, no time shift, exclude from hour-of-day analysis.
- payment_method empty in 17,519 rows (17,476 post-migration + 43 pre-migration). Rule: rebuild from payments.
- delivered_date empty in 3,684 rows (raw): 2,657 cancelled (expected), 982 delivered and 45 returned (issue), spread evenly across months (not a cut-off effect).
  Rule: keep NULL, flag is_delivery_date_missing, exclude from on-time % only.
- delivered_date before order date: 125 rows (confirmed with corrected order date). Rule: set NULL, flag is_delivery_date_invalid, exclude from on-time % and delivery days.
- Orphan customers: 0. promised_date before order date: 0. Orders without items: 0.

## Profiling: order_items
- Key = order_id + item_seq. 75,200 rows, no duplicates. Orphan orders/products/sellers: 0. No quantity column (1 unit per line). 1-4 items per order.
- unit_price is already after discount (avg unit/list 0.868 vs avg 1-discount 0.87). GMV line value = unit_price. Shipping kept separate.
- 213 rows with empty unit_price (197 on delivered, 9 cancelled, 7 returned orders).
- 158 rows with unit_price = 1 (placeholder; list price over 10, discount 0).
  Rule for both (371 rows): unit_price = ROUND(list_price x (1 - discount_pct/100)), flag is_price_imputed. Formula matches 99.8% of valid rows within Rs 1.
- No zero/negative prices, discounts out of range, or negative shipping.

## Profiling: payments
- Key = order_id + payment_seq. 54,265 rows, 201 exact duplicates. Orphan payments: 0. No null/non-positive amounts, no null paid_ts.
- payment_type: upi, card, cod, wallet, voucher, netbanking (clean). Orders table says Credit/Debit Card, payments says card only. Rule: derive payment_method from payments vocabulary.
- 2,628 orders have no payment rows, all cancelled (expected).
- card with installments = 0 in 945 rows. Rule: treat as 1. EMI = installments > 1 (69 rows: 3, 6, 9, 12).
- Payment total = sum(unit_price + shipping) for 50,375 of 50,375 orders with valid prices (0 mismatches).
- 3,328 orders have 2 legs = voucher row count. Rule: payment_method = non-voucher leg, flags is_split_payment and has_voucher, paid_amount = sum of legs.
- COD paid_ts is the collection date at a round time. Rule: use date only.

## Profiling: customers
- 18,012 rows, no duplicate IDs. Column is customer_city.
- 48 spellings of 32 cities (case, spaces, Bangalore, Bombay, Calcutta, Madras, Mysore, Allahabad, Banaras, Vizag, New Delhi).
  Rule: TRIM + city_mapping lookup. New Delhi merged into Delhi.
- customer_state null in 165 rows, city valid. Rule: fill from city-to-state lookup, flag is_state_imputed.
- City, state, tier consistent. Tiers 1-3. signup_date clean (2022-11-27 to 2025-11-30). Orders before signup: 0.
- 12 QA accounts (C_TEST_01..12, Bengaluru, signup 2024-01-02) placed 158 distinct orders (all delivered, 1 item and 1 payment each, no returns or reviews).
  Rule: quarantine customers, orders, items, payments into silver.quarantine_* tables.

## Profiling: returns
- 2,861 rows, no duplicates, orphans 0. Grain = order + product. Statuses: completed 2,176, rejected 560, pending 125. 6 clean reasons.
- No null/negative refunds, refund above price 0, return before delivery 0. requested_date up to 2026-01-15.
- Returns vs order_status: returned+completed 1,790, returned+pending 125, returned+rejected 176, delivered+completed 386, delivered+rejected 384.
  386 completed refunds sit on orders still marked delivered (120 multi-item, 266 single-item), so order_status is stale.
  Rule: measure returns from the returns table (completed refunds only), add has_completed_return flag on orders.

## Profiling: reviews
- 34,882 rows, one review per order, no duplicates, orphans 0. Ratings only 1-5. No reviews on cancelled orders, none before delivery.
- review_date up to 2026-01-18. Cleaning = type casting only.

## Profiling: sellers, seller_tiers, products, marketing_spend
- sellers: 600 rows, no issues. 32 clean cities.
- seller_tiers: 1,119 rows, 0 overlaps, 0 gaps, 0 to<from. All 75,200 items match exactly one tier window (point-in-time join is safe). Cast dates only.
- products: 2,400 rows. 10 products have null category (about 463 items sold). Rule: 'Unknown', flag is_category_missing. No item sold before launch.
- marketing_spend: 4,386 rows = 731 days x 6 channels. Affiliates spend is booked on day 1 of each month only (24 nonzero days, total 8,865,840).
  Rule: spend_inr_daily = monthly affiliate spend / days in month, flag is_spend_allocated. No funnel anomalies.

## Date coverage
- Order dates (after the timezone fix) fall in 2024-2025. Return and review dates run to mid/late Jan 2026, so dim_date covers 2024-01-01 to 2026-01-31.

## Expected silver row counts
- customers 18,000 | orders 53,206 | order_items 75,042 | payments 53,906 | returns 2,861 | reviews 34,882
- sellers 600 | seller_tiers 1,119 | products 2,400 | marketing_spend 4,386
