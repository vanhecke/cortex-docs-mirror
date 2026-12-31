# Azure Event Hub
> Use Azure Event Hub data with Cortex.
Applies to: XSIAM XDR
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/azure-event-hub, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/microsoft/azure-event-hub

You can configure collecting Azure Event Hub logs using a standard data source or content pack (onboarded prior to July 26, 2026):

[only XSIAM]

| Collection Method | Description |
|---|---|
| Standard data source overview | Forward different types of logs to Cortex XSIAM from Azure Event Hub using the Microsoft Azure Event Hub data source. |
| Link to standard data source instructions | The following types of logs can be ingested from Azure Event Hub:

[/only]

[only XDR]

| Azure Event Hub vendor | Description |
|---|---|
| Standard data source overview | Forward different types of logs to Cortex XDR from Azure Event Hub using the Microsoft Azure Event Hub data source. |
| Link to standard data source instructions | The following types of logs can be ingested from Azure Event Hub:

[/only]

- Activity logs

- Microsoft Entra ID Audit logs and Microsoft Entra ID Sign-in logs

- Resource logs, including AKS audit logs

For more information, see [Ingest logs from Microsoft Azure Event Hub](azure-event-hub/ingest-logs-from-microsoft-azure-event-hub.md).
|
| Link to content pack details (onboarded prior to July 26, 2026) | [Azure Logs](https://cortex.marketplace.pan.dev/marketplace/details/MicrosoftEntraID): Use this content pack to ingest and normalize various Azure logs to the Cortex Data Model (XDM) schema, including Azure Entra ID events ingested via the Office 365 data source, and Azure Logs ingested via the Microsoft Azure Event Hub data source. It includes modeling and parsing rules for log normalization. |
