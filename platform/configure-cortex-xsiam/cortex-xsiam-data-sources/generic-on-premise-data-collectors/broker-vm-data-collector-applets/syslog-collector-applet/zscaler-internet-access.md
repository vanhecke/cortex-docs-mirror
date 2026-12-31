# Zscaler Internet Access
> Ingest Zscaler Internet Access data into Cortex XSIAM.
Applies to: XSIAM
Other versions: CLOUD-RT `../../../../../cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-internet-access.md`; CLOUD-RT `../../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/zscaler/zscaler-internet-access.md`; XDR `../../../../../configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-internet-access.md`; XDR `../../../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/zscaler/zscaler-internet-access.md`; XSIAM `../../../vendor-specific-data-sources-and-connectors/zscaler/zscaler-internet-access.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-internet-access

You can configure collecting Zscaler Internet Access logs using a Broker VM Syslog Collector applet or with a content pack integration:

| Zscaler Internet Access vendor | Description |
|---|---|
| Syslog Collector applet overview | Forward firewall and network logs to Cortex XSIAM from Zscaler Internet Access using the Broker VM Syslog Collector applet in a CEF format. |
| Link to Syslog Collector applet instructions | [Ingest logs from Zscaler Internet Access](zscaler-internet-access/ingest-logs-from-zscaler-internet-access.md) |
| Links to content pack/integration details | The [Zscaler Internet Access](https://cortex.marketplace.pan.dev/marketplace/details/Zscaler) content pack provides Cloud security features, including managing URL and IP address policies, managing categories, sandbox reporting, and ingestion and normalization of Zscaler Internet Access (ZIA) logs into Cortex XSIAM via both VM-based NSS Feed and Cloud NSS Feed methods. It contains the **`Zscaler Internet Access Modeling Rule`**, the **`Zscaler ZIA Parsing Rule`**, and the Block Domain - Zscaler playbook. It also includes the following integration:

- [Zscaler Internet Access](https://xsoar.pan.dev/docs/reference/integrations/zscaler): Use this integration to manage URL and IP address allow lists and block lists, manage and update categories, retrieve Sandbox reports, and manage IP destination groups within a Zscaler session. It includes commands for blacklisting and unblacklisting URLs and IPs, managing categories (adding/removing URLs and IPs), retrieving categories, listing, creating, editing, and deleting IP destination groups, manually logging in and logging out, and activating configuration changes in Zscaler.

|
