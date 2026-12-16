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
- order_ts: 2 formats. 36,531 rows "YYYY-MM-DD HH:MM:SS" (old), 17,476 rows ISO 8601 with +05:30 (new, post 1 Jul 2025).
- Check E/F: new-format order_ts is shifted by +5h30m. Hour-of-day profile: old format 07:00-23:59, new format 12:30-05:30 (same window + 5.5h). Old format holds the true time.
  Rule: for new-format rows, order_ts = parsed timestamp minus 5h30m. Old-format rows unchanged. Orders stamped 1 Jan 2026 move back to 31 Dec 2025, so dim_date covers 2024-2025 only.
- Check G: 43 old-format rows dated 4 Jul to 31 Dec 2025, all at exactly 18:00:00 (placeholder time). They are also the 43 rows with empty payment_method.
  Rule: use date only, flag is_ts_placeholder, no time shift, exclude from hour-of-day analysis.
- payment_method empty in 17,519 rows: 17,476 post-migration (as documented) plus 43 pre-migration. Rule: fill any empty payment_method from payments.
- delivered_date empty in 3,684 rows (raw counts incl. duplicates): 2,657 cancelled (expected), 982 delivered and 45 returned (data issue).
  Rule: keep order and status, leave delivered_date NULL, add flag is_delivery_date_missing, exclude from on-time % only.
- Check D: missing delivered_date on delivered/returned orders is spread across all months (about 20-90 per month), so it is random missing data, not a cut-off effect.
- delivered_date before order date: 125 rows, confirmed with the timezone-corrected order date (same count, so not a shift artefact).
  Rule: keep order, set delivered_date NULL, flag is_delivery_date_invalid, exclude from on-time % and delivery days.
- Orphan customers in orders: 0. promised_date before order date: 0.
