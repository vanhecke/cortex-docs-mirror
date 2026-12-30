# Monitor data ingestion health (BETA)

Path: Cortex Cloud Runtime Security > Cortex Cloud Data Sources and Connectors > Administration and troubleshooting > About health issues > Monitor data ingestion health (BETA)
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/about-health-issues/monitor-data-ingestion-health
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/administration-and-troubleshooting/about-health-issues/monitor-data-ingestion-health
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime

Cortex Cloud collects granular data ingestion metrics that provide an insight into the data ingestion pipeline, and identify disruptions in data collection. With these metrics you can trace data collection from a specific source, and see a breakdown by data source attributes such as Collector Name and Final Reporting Device.

You can use these metrics in Cortex Query Language (XQL) queries to investigate disruption and degradation in log collection. You can also create correlation rules that use your own data ingestion logic to trigger issues when disruption occurs for a specific data source within a specific timeframe.

In addition, Cortex Cloud has a built-in data ingestion monitoring and issues mechanism that monitors the availability and overall health of data ingestion in your environment, and triggers ingestion health issues if disruptions occur.

#### BETA feature limitations

The data ingestion monitoring and issue mechanism is currently a **BETA** feature. Note the following known issues and limitations:

* **Lag vs. data loss**: The mechanism currently does not differentiate between data ingestion lag (delays) and actual data loss.
* **Alert dispatching and case grouping**: Auto-generated health issues (including but not limited to ingestion) are not currently dispatched. This means they are not automatically grouped into cases. For example, if a Broker VM disconnects, separate alerts may be triggered for each affected data source rather than being consolidated into a single case.
* **Playbook automation**: Because auto-generated health issues are not grouped into cases (orphan issues), they cannot automatically trigger playbook automation. In Cortex Cloud, playbooks require a case context to run.

Related topics

* [Overview of data ingestion metrics](../overview-of-data-ingestion-metrics.md)
* [Creating correlation rules to monitor data ingestion health](../overview-of-data-ingestion-metrics/creating-correlation-rules-to-monitor-data-ingestion-health.md)
* [Understanding data freshness metrics vs. ingestion latency](../overview-of-data-ingestion-metrics/understanding-data-freshness-metrics-vs.-ingestion-latency.md)
* [About health issues]()
