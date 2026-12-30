# Monitor data ingestion health (BETA)

Path: Cortex Data Security Documentation > Cortex Data Security Data Sources and Connectors > Administration and troubleshooting > About health issues > Monitor data ingestion health (BETA)
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/cortex-data-security-data-sources-and-connectors/administration-and-troubleshooting/about-health-issues/monitor-data-ingestion-health
Products: cortex-data-security
Summary: Monitor data ingestion health using metrics, custom rules, and built-in issue detection in Cortex Data Security.
Cortex Cloud collects granular data ingestion metrics that provide an insight into the data ingestion pipeline, and identify disruptions in data collection. With these metrics you can trace data collection from a specific source, and see a breakdown by data source attributes such as Collector Name and Final Reporting Device.

You can use these metrics in Cortex Query Language (XQL) queries to investigate disruption and degradation in log collection. You can also create correlation rules that use your own data ingestion logic to trigger issues when disruption occurs for a specific data source within a specific timeframe.

In addition, Cortex Cloud has a built-in data ingestion monitoring and issues mechanism that monitors the availability and overall health of data ingestion in your environment, and triggers ingestion health issues if disruptions occur.

Related topics

* [About health issues]()
