# Forcepoint DLP
Applies to: CLOUD-RT
src: cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/forcepoint-dlp

You can configure collecting Corelight Zeek logs using a Broker VM Syslog Collector applet or with a content pack integration:

| Forcepoint DLP vendor | Description |
|---|---|
| Syslog Collector applet overview | If you use Forcepoint DLP to prevent data loss over endpoint channels, you can forward logs to Cortex Cloud using the Broker VM Syslog Collector applet in a CEF or LEEF format. |
| Link to Syslog Collector applet instructions | [Ingest logs from Forcepoint DLP](https://docs-cortex.paloaltonetworks.com/r/bKDBlplrokDJKA~h8O9o6A/JeVsK~ONVAKt0ZHnkLzvUg) |
| Link to content pack/integration details | The [Forcepoint DLP](https://cortex.marketplace.pan.dev/marketplace/details/ForcepointDLP) content pack fetches security incidents from Forcepoint DLP and ingests them as events into Cortex Cloud for processing and analysis. contains the **`Forcepoint DLP Modeling Rule`**, and the **`Forcepoint DLP Parsing Rule`**. It also includes the following integration:

- [Forcepoint DLP Event Collector (Beta)](https://xsoar.pan.dev/docs/reference/integrations/forcepoint-dlp-event-collector): Use this integration to fetch security incidents from Forcepoint DLP as Cortex Cloud events. This integration is an event collector and utilizes parsing and modeling rules within the content pack for data normalization

|
