# Box
> Configure Box data sources and connectors for Cortex XDR.
Applies to: XDR
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/box

Here are the articles in this section:

* [ingest-logs-and-data-from-box](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/box/ingest-logs-and-data-from-box.md)

You can configure collecting Box logs and data using a standard data source or content pack integration (onboarded prior to July 26, 2026):

| Box vendor | Description |
|---|---|
| Standard data source overview | Forward different types of data from Box enterprise accounts to Cortex XDR using the Box data source. |
| Link to standard data source instructions | The following types of data can be ingested from Dropbox:

- Events and security alerts

- Events (admin_logs)

- Box Shield Alerts

- Directory and metadata

- Users

- Groups

For more information, see [Ingest logs and data from Box](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/box/ingest-logs-and-data-from-box.md).
|
| Links to content pack integration details (onboarded prior to July 26, 2026) | The [Box](https://cortex.marketplace.pan.dev/marketplace/details/Box)content pack contains classifiers, issue fields and types, and parsing and modeling rules to normalize Box data in Cortex XSIAM. It also includes the following integrations:

- [Box Event Collector](https://xsoar.pan.dev/docs/reference/integrations/box-events-collector): Use this integration to collect events from Box's logs. It includes a command to get Box events.

- [Box V2](https://xsoar.pan.dev/docs/reference/integrations/box-v2): Use this integration to manage Box users. It includes commands to search Box content and manage file folders and share links.

|
