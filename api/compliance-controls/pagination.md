# Pagination
Applies to: CLOUD
src: cortex-cloud-api/compliance-controls/pagination

* **PAPI** list endpoints return paginated results using `offset` / `limit` query parameters wrapped in a standard envelope containing `total_count`, `results`, and `next_offset`.
