# Data ingestion health
> Learn how Cortex monitors data ingestion health, detects gaps and delays, measures data freshness, and creates custom alerts.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
src: cortex-xsiam/insights-and-tips-cortex-xsiam/data-and-platform-administration/data-ingestion-health, cortex-xdr/insights-and-tips-cortex-xdr/data-and-platform-administration/data-ingestion-health, cortex-cloud-posture-management/insights-and-tips-cortex-cloud/data-and-platform-administration/data-ingestion-health, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/data-and-platform-administration/data-ingestion-health

Cortex tracks ingestion for each data source, so you can find gaps and delays before they affect detection.

### Built-in ingestion monitoring

[only XSIAM CLOUD-PM CLOUD-RT]

When ingestion monitoring is enabled, Cortex builds a baseline of normal ingestion for each data source. It raises an **Ingestion** health issue when a source stops sending data, or when volume drops significantly below the baseline. Review health issues in **Settings** → **Health Issues**, or in the issues view filtered to the **Health** domain. See [Monitor data ingestion health (BETA)](../../configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/about-health-issues/monitor-data-ingestion-health.md).

[/only]

[only XDR]

When ingestion monitoring is enabled, Cortex XDR builds a baseline of normal ingestion for each data source. It raises an **Ingestion** health issue when a source stops sending data, or when volume drops significantly below the baseline. Review health issues in **Settings** → **Health Issues**, or in the issues view filtered to the **Health** domain. See Monitor data ingestion health (BETA).

[/only]

**Note:**
Built-in ingestion monitoring is in beta. Automatically generated health issues aren't grouped into cases. To trigger automation, use a correlation rule (see below).

### Ingestion metrics

Metrics are calculated in five-minute intervals for each source. They include event and byte counts and rates, and `last_seen`. Query them with XQL:

* `metrics_source`: the raw metrics dataset.
* `metrics_view`: a preset that also includes intervals with zero events. Use it to detect silence.

[only XSIAM CLOUD-PM CLOUD-RT]

See [Overview of data ingestion metrics](../../configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/overview-of-data-ingestion-metrics.md).

[/only]

[only XDR]

See Overview of data ingestion metrics.

[/only]

### Ingestion latency (data freshness)

[only XSIAM XDR CLOUD-RT]

Data freshness is the delay between when a log is created at the source (`_time`) and when it's ingested (`_insert_time`). Freshness metrics include the maximum, median, and 90th-percentile delay, so you can spot slow sources. See Measuring data freshness.

[/only]

[only CLOUD-PM]

Data freshness is the delay between when a log is created at the source (`_time`) and when it's ingested (`_insert_time`). Freshness metrics include the maximum, median, and 90th-percentile delay, so you can spot slow sources. See [Measuring data freshness](../../configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/about-health-issues/monitor-data-ingestion-health.md).

[/only]

### Create custom ingestion alerts

[only XSIAM CLOUD-PM CLOUD-RT]

To set your own thresholds, such as "no logs from the firewall for 20 minutes", create a correlation rule on `metrics_view`. See [Creating correlation rules to monitor data ingestion health](../../configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/overview-of-data-ingestion-metrics/creating-correlation-rules-to-monitor-data-ingestion-health.md).

[/only]

[only XDR]

To set your own thresholds, such as "no logs from the firewall for 20 minutes", create a correlation rule on `metrics_view`. See Creating correlation rules to monitor data ingestion health.

[/only]

### Other health signals

Parsing errors and collection or connectivity errors (for example, from collectors and Marketplace integrations) also raise health issues. You can configure notifications when a Broker VM goes offline.
