# Zscaler Internet Access
> Configure on-premises data collection for Cortex XDR.
Applies to: XDR
Other versions: CLOUD-RT `../../../../../cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-internet-access.md`; CLOUD-RT `../../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/zscaler/zscaler-internet-access.md`; XDR `../../../vendor-specific-data-sources/zscaler/zscaler-internet-access.md`; XSIAM `../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-internet-access.md`; XSIAM `../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/zscaler/zscaler-internet-access.md`
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-internet-access

You can configure collecting Zscaler Internet Access logs using a Broker VM Syslog Collector applet, content pack integration (onboarded prior to July 26, 2026), or connector (onboarded after July 26, 2026):

| Zscaler Internet Access vendor | Description |
|---|---|
| Syslog Collector applet overview | Forward firewall and network logs to Cortex XDR from Zscaler Internet Access using the Broker VM Syslog Collector applet in a CEF format. |
| Link to Syslog Collector applet instructions | [Ingest logs from Zscaler Internet Access](../../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/zscaler-internet-access/ingest-logs-from-zscaler-internet-access.md) |
| Links to content pack/integration details (onboarded prior to July 26, 2026) | The [Zscaler Internet Access](https://cortex.marketplace.pan.dev/marketplace/details/Zscaler) content pack provides Cloud security features, including managing URL and IP address policies, managing categories, sandbox reporting, and ingestion and normalization of Zscaler Internet Access (ZIA) logs into Cortex XDR via both VM-based NSS Feed and Cloud NSS Feed methods. It contains the **`Zscaler Internet Access Modeling Rule`**, the **`Zscaler ZIA Parsing Rule`**, and the Block Domain - Zscaler playbook. It also includes the following integration:

- [Zscaler Internet Access](https://xsoar.pan.dev/docs/reference/integrations/zscaler): Use this integration to manage URL and IP address allow lists and block lists, manage and update categories, retrieve Sandbox reports, and manage IP destination groups within a Zscaler session. It includes commands for blacklisting and unblacklisting URLs and IPs, managing categories (adding/removing URLs and IPs), retrieving categories, listing, creating, editing, and deleting IP destination groups, manually logging in and logging out, and activating configuration changes in Zscaler.

|
| Link to connector (onboarded after July 26, 2026) | [Zscaler](../../../vendor-specific-data-sources/zscaler/zscaler.md) |
