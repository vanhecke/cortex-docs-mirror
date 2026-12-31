# Understanding data freshness metrics vs. ingestion latency
> Understand the difference between data freshness and ingestion latency in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/overview-of-data-ingestion-metrics/understanding-data-freshness-metrics-vs.-ingestion-latency, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/administration-and-troubleshooting/overview-of-data-ingestion-metrics/understanding-data-freshness-metrics-vs.-ingestion-latency, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/overview-of-data-ingestion-metrics/understanding-data-freshness-metrics-vs.-ingestion-latency

[only XSIAM]

The `data_freshness_*` fields in the `metrics_view` preset and `metrics_source` dataset are aggregated health signals, calculated in 5-minute windows, for detecting delayed or silent data sources. They don't isolate Cortex XSIAM processing latency. To measure exact latency, query the raw dataset of the data source.

[/only]

[only XDR CLOUD-RT]

The `data_freshness_*` fields in the `metrics_source` dataset are aggregated health signals, calculated in 5-minute windows, for detecting delayed or silent data sources. They don't isolate Cortex processing latency. To measure exact latency, query the raw dataset of the data source.

[/only]

### Key differences

* **End-to-end measurement** (`_insert_time − _time`): Freshness metrics calculate the total elapsed time from when the originating device stamps an event (`_time`) to when the event becomes searchable in Cortex (`_insert_time`). This includes device clock drift (NTP skew), local buffering, network transit, and upstream services (such as Strata Logging Service), not only Cortex processing.
* **Aggregated buckets and maximums**: Delays are grouped into coarse duration buckets. A query that takes the `max()` over a time range returns the ceiling of the worst bucket reached in any 5-minute window, even if over 99% of logs arrived on time.
* **Precision and rounding**: The `data_freshness_max_delay` metric shows whole numbers based on bucket ceilings. The `data_freshness_median` and `data_freshness_ninetieth_percentile` metrics are statistical approximations shown as decimal numbers. If clock drift or a timezone misconfiguration on the source device makes `_time` later than `_insert_time`, the negative difference is rounded to zero.

### How freshness buckets work

The recorded freshness delay value is the top value in the range of the bucket. If even a single log falls into a higher bucket, `data_freshness_max_delay` reflects that bucket's ceiling:

* 0 to 30 seconds → 30 seconds
* 30 to 60 seconds → 60 seconds
* 60 seconds to 5 minutes → 300 seconds
* 5 minutes to 1 hour → 3,600 seconds
* 1 hour to 24 hours → 86,400 seconds
* 24 hours to 1 week → 604,800 seconds

### Measure exact ingestion latency on raw datasets

Use these queries when you need exact per-event delay, for example to verify a service level or investigate a delayed data source. Query the raw dataset of the data source (for example, `panw_ngfw_traffic_raw`, `panw_ngfw_threat_raw`, or another `<vendor>_<product>_raw` dataset) using `_insert_time − _time`. Because these queries scan raw logs, start with a 24-hour range in the time picker.

**Note:**
Queries B, C, and D group results by `_device_id`, which is populated for firewall data. For other data sources, replace `_device_id` with a field that identifies the sending device in that dataset.

#### A. What share of logs arrived within a given time?

This query calculates the latency of each event (`_insert_time − _time`) and groups logs into duration brackets. Adjust the brackets to match your service levels. Events with a negative delay, caused by clock drift on the source device, are counted separately.

```sql
| dataset = <dataset>_raw
| alter lag_sec = timestamp_diff(_insert_time, _time, "SECOND")
| alter lag_bucket = if(lag_sec < 0, "0) negative (clock drift)",
    if(lag_sec <= 60, "1) under 1 min",
    if(lag_sec <= 300, "2) 1-5 min",
    if(lag_sec <= 1800, "3) 5-30 min",
    if(lag_sec <= 3600, "4) 30-60 min", "5) over 1 hour")))))
| comp count() as events by lag_bucket
| sort asc lag_bucket
```

To calculate percentages, divide each row's count by the total event count (for example, "99.6% under 30 minutes").

#### B. Median and p90 delay per hour, per device

This query tracks delay trends per device in 1-hour intervals:

```sql
| dataset = <dataset>_raw
| alter lag_sec = timestamp_diff(_insert_time, _time, "SECOND")
| filter lag_sec >= 0
| bin _time span = 1h
| comp median(lag_sec) as p50_sec, approx_quantiles(lag_sec, 100) as q, count() as events by _time, _device_id
| alter p90_sec = arrayindex(q, 90)
| fields _time, _device_id, events, p50_sec, p90_sec
```

Display the results as a line chart with `_time` on the X-axis and `p50_sec` and `p90_sec` on the Y-axis. Look at the overall trend rather than isolated spikes.

#### C. Is the delay on one device or on all of them?

This query identifies which devices are sending logs delayed by more than 30 minutes:

```sql
| dataset = <dataset>_raw
| alter lag_min = timestamp_diff(_insert_time, _time, "MINUTE")
| filter lag_min > 30
| comp count() as late_events, min(_time) as first_late, max(_time) as last_late by _device_id
| sort desc late_events
```

* **One or a few devices**: The delay is typically caused by source-side factors, such as device clock drift, local buffering, or network connectivity.
* **Many devices at the same time**: This indicates a shared upstream bottleneck, a collector issue, or a platform delay.

#### D. Before-collector vs. after-collector split (only if `_collection_timestamp` is populated)

For ingestion paths where the collector records `_collection_timestamp` (such as supported Broker VM paths), this query separates the delay that occurs before the collector from the processing time after collection:

```sql
| dataset = <dataset>_raw
| filter _collection_timestamp != null
| alter coll_ts = to_timestamp(to_integer(_collection_timestamp), "MILLIS")
| alter before_collector_sec = timestamp_diff(coll_ts, _time, "SECOND"),
        after_collector_sec = timestamp_diff(_insert_time, coll_ts, "SECOND")
| comp median(before_collector_sec) as p50_before, median(after_collector_sec) as p50_after by _device_id
```

**Note:**
`_collection_timestamp` is populated in raw datasets only for supported collection mechanisms. It isn't populated for XDR Collector. The format of the field can vary by collection path, so check it first by running `| dataset = <dataset>_raw | fields _collection_timestamp | limit 5`. If the field is empty, use queries A–C instead.

[only XSIAM]

### Track typical freshness trends with metrics\_view

Use `metrics_view` for ongoing monitoring across many data sources, such as in dashboards or correlation rules. Because the data is already aggregated into 5-minute windows, these queries are faster and less expensive than raw dataset queries, but the values are approximations.

* To show typical delay over time, calculate the `median()` of `data_freshness_median` or `data_freshness_ninetieth_percentile`. Don't use `max()`, because it returns the worst bucket ceiling in the time range.
* Don't report `data_freshness_max_delay` as an actual delay. It shows only that at least one log in that 5-minute window fell into that bucket.

The following query excludes intervals with no ingested events, which have no delay to measure:

```sql
| preset = metrics_view
| filter _product = "<PRODUCT_NAME>" and total_event_count > 0
| comp median(data_freshness_median) as typical_p50_sec, median(data_freshness_ninetieth_percentile) as typical_p90_sec by _device_id, _vendor, _product
```

[/only]
