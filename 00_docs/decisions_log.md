# Decisions Log

## Bronze layer
- Loaded all 10 CSVs as string with no type conversion. Added _source_file and _load_ts.
- Row counts checked against the brief (see bronze.dq_row_counts).
- payments: 54,265 rows in bronze (matches brief). 201 exact duplicate rows on order_id + payment_seq (54,064 distinct).
- Rule for silver: keep one row per order_id + payment_seq. Expected silver count: 54,064.
- payments has no payment_id column. A payment leg is identified by order_id + payment_seq.
- Bronze left unchanged. Duplicates will be removed in silver.
