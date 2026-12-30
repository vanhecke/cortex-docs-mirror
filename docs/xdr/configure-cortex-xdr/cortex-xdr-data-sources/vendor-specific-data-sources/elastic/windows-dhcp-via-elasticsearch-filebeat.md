# Windows DHCP via Elasticsearch Filebeat

Path: Cortex XDR Documentation > Configure Cortex XDR > Cortex XDR Data Sources and Connectors > Vendor-specific data sources and connectors > Elastic > Windows DHCP via Elasticsearch Filebeat
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/elastic/windows-dhcp-via-elasticsearch-filebeat
Products: cortex-xdr
Summary: Configure Windows DHCP ingestion through Elasticsearch Filebeat for Cortex XDR.
You can configure collecting Windows DHCP logs using a Standard Collector or content pack integration (onboarded prior to July 26, 2026):

| Windows DHCP vendor | Description |
| --- | --- |
| Standard Collector (basic) overview | Forward logs to Cortex XDR from Windows DHCP logs using Elasticsearch Filebeat with the Windows DHCP data source. |
| Link to Standard Collector instructions | [Ingest logs from Windows DHCP using Elasticsearch Filebeat](../../generic-on-premise-data-collectors/xdr-collectors/xdr-collector-profiles/ingest-logs-from-windows-dhcp-using-elasticsearch-filebeat.md) |
| Link to content pack details (onboarded prior to July 26, 2026) | The [Microsoft DHCP](https://cortex.marketplace.pan.dev/marketplace/details/MicrosoftDHCP) content pack processes and normalizes audit logs from the Dynamic Host Configuration Protocol (DHCP) service for security analysis in Cortex XSIAM. It includes modeling Rules and parsing rules for events collected using the XDR Collector via the **`microsoft_dhcp_raw dataset`**. |
