# Decisions Log

## Bronze layer
- Loaded all 10 CSVs as string with no type conversion. Added _source_file and _load_ts.
- Row counts checked against the brief (see bronze.dq_row_counts).
- payments: 54,265 rows in bronze (matches brief). 201 exact duplicate rows on order_id + payment_seq (54,064 distinct).
- Rule for silver: keep one row per order_id + payment_seq. Expected silver count: 54,064.
- payments has no payment_id column. A payment leg is identified by order_id + payment_seq.
- Bronze left unchanged. Duplicates will be removed in silver.

## Profiling: orders
- 54,007 rows, 53,364 distinct order_id, so 643 duplicate rows. All 643 are exact copies (check A = 0 conflicts). Silver rule: keep one row per order_id (silver = 53,364).
- order_status: 3 values in 2 casings (delivered/Delivered, cancelled/Cancelled, returned/Returned). Rule: LOWER(TRIM()). This answers P2 (Vikram).
- order_ts: 2 formats. 36,531 rows "YYYY-MM-DD HH:MM:SS" (old), 17,476 rows ISO 8601 with +05:30 (new, post 1 Jul 2025). Rule: parse both to one timestamp (timezone rule pending, see check E/F).
- payment_method empty in 17,519 rows: 17,476 post-migration (as documented) plus 43 pre-migration. Rule: fill any empty payment_method from payments.
- delivered_date empty in 3,684 rows (raw counts incl. duplicates): 2,657 cancelled (expected), 982 delivered and 45 returned (data issue).
  Rule: keep order and status, leave delivered_date NULL, add flag is_delivery_date_missing, exclude from on-time % only.
- Check D: missing delivered_date on delivered/returned orders is spread across all months (about 20-90 per month), so it is random missing data, not a cut-off effect.
- Check E: new-format timestamps run into 2026-01-01 (+05:30). Orders look real (promised and delivered dates are also Jan 2026). Possible clock shift between formats (old = UTC?, new = IST). Checks F and G pending. dim_date must cover through early Jan 2026.
