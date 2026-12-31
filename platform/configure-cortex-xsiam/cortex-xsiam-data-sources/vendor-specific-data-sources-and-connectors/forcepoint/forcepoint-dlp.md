# Forcepoint DLP
> Use Forcepoint DLP data with Cortex XSIAM.
Applies to: XSIAM
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/forcepoint/forcepoint-dlp

You can configure collecting Corelight Zeek logs using a Broker VM Syslog Collector applet, content pack integration (onboarded prior to July 26, 2026), or connector (onboarded after July 26, 2026):

| Collection Method | Description |
|---|---|
| Syslog Collector applet overview | If you use Forcepoint DLP to prevent data loss over endpoint channels, you can forward logs to Cortex XSIAM using the Broker VM Syslog Collector applet in a CEF or LEEF format. |
| Link to Syslog Collector applet instructions | [Ingest logs from Forcepoint DLP](../../generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/forcepoint-dlp/ingest-logs-from-forcepoint-dlp.md) |
| Link to content pack/integration details (onboarded prior to July 26, 2026) | The [Forcepoint DLP](https://cortex.marketplace.pan.dev/marketplace/details/ForcepointDLP) content pack fetches security incidents from Forcepoint DLP and ingests them as events into Cortex XSIAM for processing and analysis. contains the **`Forcepoint DLP Modeling Rule`**, and the **`Forcepoint DLP Parsing Rule`**. It also includes the following integration:

- [Forcepoint DLP Event Collector (Beta)](https://xsoar.pan.dev/docs/reference/integrations/forcepoint-dlp-event-collector): Use this integration to fetch security incidents from Forcepoint DLP as Cortex XSIAM events. This integration is an event collector and utilizes parsing and modeling rules within the content pack for data normalization.

|
| Link to connector (onboarded after July 26, 2026) | [Forcepoint](forcepoint.md) |
