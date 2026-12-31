# Zscaler Private Access
Applies to: CLOUD-RT
Other versions: CLOUD-RT `../../../vendor-specific-data-sources/zscaler/zscaler-private-access.md`; XDR `../../../../configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-private-access.md`; XDR `../../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/zscaler/zscaler-private-access.md`; XSIAM `../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-private-access.md`; XSIAM `../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/zscaler/zscaler-private-access.md`
src: cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-private-access

You can configure collecting Zscaler Private Access logs using a Broker VM Syslog Collector applet or with a content pack integration:

| Zscaler Private Access vendor | Description |
|---|---|
| Syslog Collector applet overview | If you use Zscaler Private Access (ZPA) in your network as an alternative to VPNs, you can forward your network logs to Cortex Cloud from Zscaler Private Access using the Broker VM Syslog Collector applet in a LEEF format. |
| Link to Syslog Collector applet instructions | [Ingest logs from Zscaler Private Access](https://docs-cortex.paloaltonetworks.com/r/bKDBlplrokDJKA~h8O9o6A/6AsmTyBZXKvI7VSHdJU4gw) |
| Link to content pack/integration instructions | The [ZscalerZPA](https://cortex.marketplace.pan.dev/marketplace/details/ZscalerZPA) content pack provides data modeling capabilities for event logs ingested from the Zscaler Private Access (ZPA) service, which enables secure access to internal applications and services. It includes the **`Zscaler Private Access Modeling Rule`**. Event collection relies on configuring the generic Syslog Collector on the Broker VM. |
