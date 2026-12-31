# Zscaler Private Access
> Ingest Zscaler Private Access data into Cortex XSIAM.
Applies to: XSIAM
Other versions: CLOUD-RT `../../../../../cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-private-access.md`; CLOUD-RT `../../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/zscaler/zscaler-private-access.md`; XDR `../../../../../configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-private-access.md`; XDR `../../../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/zscaler/zscaler-private-access.md`; XSIAM `../../../vendor-specific-data-sources-and-connectors/zscaler/zscaler-private-access.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-private-access

You can configure collecting Zscaler Private Access logs using a Broker VM Syslog Collector applet or with a content pack integration:

| Zscaler Private Access vendor | Description |
|---|---|
| Syslog Collector applet overview | If you use Zscaler Private Access (ZPA) in your network as an alternative to VPNs, you can forward your network logs to Cortex XSIAM from Zscaler Private Access using the Broker VM Syslog Collector applet in a LEEF format. |
| Link to Syslog Collector applet instructions | [Ingest logs from Zscaler Private Access](zscaler-private-access/ingest-logs-from-zscaler-private-access.md) |
| Link to content pack/integration instructions | The [ZscalerZPA](https://cortex.marketplace.pan.dev/marketplace/details/ZscalerZPA) content pack provides data modeling capabilities for event logs ingested from the Zscaler Private Access (ZPA) service, which enables secure access to internal applications and services. It includes the **`Zscaler Private Access Modeling Rule`**. Event collection relies on configuring the generic Syslog Collector on the Broker VM. |
