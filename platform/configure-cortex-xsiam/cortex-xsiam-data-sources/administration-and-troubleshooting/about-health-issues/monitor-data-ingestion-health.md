# Monitor data ingestion health (BETA)
> Monitor data ingestion health using metrics, custom rules, and built-in issue detection in Cortex
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: automations-and-soar
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/about-health-issues/monitor-data-ingestion-health, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/administration-and-troubleshooting/about-health-issues/monitor-data-ingestion-health, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/about-health-issues/monitor-data-ingestion-health, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/about-health-issues/monitor-data-ingestion-health, data-security-documentation/cortex-data-security-data-sources-and-connectors/administration-and-troubleshooting/about-health-issues/monitor-data-ingestion-health, cortex-agentix/reference-and-developer-docs/troubleshoot/about-health-issues/monitor-data-ingestion-health

Cortex collects granular data ingestion metrics that provide an insight into the data ingestion pipeline, and identify disruptions in data collection. With these metrics you can trace data collection from a specific source, and see a breakdown by data source attributes such as Collector Name and Final Reporting Device.

You can use these metrics in Cortex Query Language (XQL) queries to investigate disruption and degradation in log collection. You can also create correlation rules that use your own data ingestion logic to trigger issues when disruption occurs for a specific data source within a specific timeframe.

In addition, Cortex has a built-in data ingestion monitoring and issues mechanism that monitors the availability and overall health of data ingestion in your environment, and triggers ingestion health issues if disruptions occur.

[only XSIAM]

#### BETA feature limitations in Cortex XSIAM

[/only]

[only XDR CLOUD-RT]

#### BETA feature limitations

[/only]

[only XSIAM XDR CLOUD-RT]

The data ingestion monitoring and issue mechanism is currently a **BETA** feature. Note the following known issues and limitations:

* **Lag vs. data loss**: The mechanism currently does not differentiate between data ingestion lag (delays) and actual data loss.
* **Alert dispatching and case grouping**: Auto-generated health issues (including but not limited to ingestion) are not currently dispatched. This means they are not automatically grouped into cases. For example, if a Broker VM disconnects, separate alerts may be triggered for each affected data source rather than being consolidated into a single case.
* **Playbook automation**: Because auto-generated health issues are not grouped into cases (orphan issues), they cannot automatically trigger playbook automation. In Cortex, playbooks require a case context to run.

[/only]

Related topics

[only XSIAM XDR CLOUD-RT]

* [Overview of data ingestion metrics](../overview-of-data-ingestion-metrics.md)
* [Creating correlation rules to monitor data ingestion health](../overview-of-data-ingestion-metrics/creating-correlation-rules-to-monitor-data-ingestion-health.md)
* [Understanding data freshness metrics vs. ingestion latency](../overview-of-data-ingestion-metrics/understanding-data-freshness-metrics-vs.-ingestion-latency.md)
* About health issues

[/only]

[only CLOUD-PM DSPM]

* About health issues

[/only]

[only AGENTIX]

* Overview of data ingestion metrics
* Creating correlation rules to monitor data ingestion health
* Measuring data freshness
* About health issues

[/only]
