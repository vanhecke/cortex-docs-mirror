# Data ingestion health

Path: Cortex Cloud Runtime Security > Insights & tips - Cortex Cloud > Data and platform administration > Data ingestion health
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/data-and-platform-administration/data-ingestion-health
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn how Cortex Cloud monitors data ingestion health, detects gaps and delays, measures data freshness, and creates custom alerts.
Cortex Cloud tracks ingestion for each data source, so you can find gaps and delays before they affect detection.

### Built-in ingestion monitoring

When ingestion monitoring is enabled, Cortex Cloud builds a baseline of normal ingestion for each data source. It raises an **Ingestion** health issue when a source stops sending data, or when volume drops significantly below the baseline. Review health issues in **Settings** → **Health Issues**, or in the issues view filtered to the **Health** domain. See [Monitor data ingestion health (BETA)](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/about-health-issues/monitor-data-ingestion-health).

> **Note:** Built-in ingestion monitoring is in beta. Automatically generated health issues aren't grouped into cases. To trigger automation, use a correlation rule (see below).

### Ingestion metrics

Metrics are calculated in five-minute intervals for each source. They include event and byte counts and rates, and `last_seen`. Query them with XQL:

* `metrics_source`: the raw metrics dataset.
* `metrics_view`: a preset that also includes intervals with zero events. Use it to detect silence.

See [Overview of data ingestion metrics](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/overview-of-data-ingestion-metrics).

### Ingestion latency (data freshness)

Data freshness is the delay between when a log is created at the source (`_time`) and when it's ingested (`_insert_time`). Freshness metrics include the maximum, median, and 90th-percentile delay, so you can spot slow sources. See [Measuring data freshness](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/overview-of-data-ingestion-metrics/measuring-data-freshness).

### Create custom ingestion alerts

To set your own thresholds, such as "no logs from the firewall for 20 minutes", create a correlation rule on `metrics_view`. See [Creating correlation rules to monitor data ingestion health](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/overview-of-data-ingestion-metrics/creating-correlation-rules-to-monitor-data-ingestion-health).

### Other health signals

Parsing errors and collection or connectivity errors (for example, from collectors and Marketplace integrations) also raise health issues. You can configure notifications when a Broker VM goes offline.
