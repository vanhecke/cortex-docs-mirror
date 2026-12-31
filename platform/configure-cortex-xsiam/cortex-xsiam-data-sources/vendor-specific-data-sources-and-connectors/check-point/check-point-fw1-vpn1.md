# Check Point FW1/VPN1
> Use Check Point FW1/VPN1 data with Cortex.
Applies to: XSIAM AGENTIX
Other versions: CLOUD-RT `../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/check-point/check-point-fw1-vpn1.md`; XDR `../../../../configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/check-point/check-point-fw1-vpn1.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/check-point/check-point-fw1-vpn1, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/check-point/check-point-fw1-vpn1

[only XSIAM]

You can configure collecting Check Point FW1/VPN1 logs using a Broker VM Syslog Collector applet, content pack integration (onboarded prior to July 26, 2026), or connector (onboarded after July 26, 2026):

| Collection Method | Description |
|---|---|
| Syslog Collector applet overview | If you use Check Point FW1/VPN1 firewalls, you can forward Check Point firewall logs to Cortex XSIAM using the Broker VM Syslog Collector applet in a CEF format. |
| Link to Syslog Collector applet instructions | [Ingest logs from Check Point firewalls](../../generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/check-point-fw1-vpn1/ingest-logs-from-check-point-firewalls.md) |
| Link to content pack/integration details (onboarded prior to July 26, 2026) | The [Check Point Firewall](https://cortex.marketplace.pan.dev/marketplace/details/CheckpointFirewall/) content pack manages Check Point firewall devices via API, allowing the reading information, sending commands, and orchestrating configuration and blocking actions. It contains a modeling rule (**`CheckPoint Firewall Collection`**) and several playbooks (for example Checkpoint - Block IP - Append Group, Checkpoint - Publish&#x26;Install configuration, Checkpoint - Block IP - Custom Block Rule, and Checkpoint - Block URL). It also includes the following integration:

[/only]

[only AGENTIX]

You can configure collecting Check Point FW1/VPN1 logs using a content pack integration (onboarded prior to July 26, 2026) or connector (onboarded after July 26, 2026):

| Check Point FW1/VPN1 vendor | Description |
|---|---|
| Link to content pack/integration details (onboarded prior to July 26, 2026) | The [Check Point Firewall](https://cortex.marketplace.pan.dev/marketplace/details/CheckpointFirewall/) content pack manages Check Point firewall devices via API, allowing the reading information, sending commands, and orchestrating configuration and blocking actions. It contains a modeling rule (**`CheckPoint Firewall Collection`**) and several playbooks (for example Checkpoint - Block IP - Append Group, Checkpoint - Publish&#x26;Install configuration, Checkpoint - Block IP - Custom Block Rule, and Checkpoint - Block URL). It also includes the following integration:

[/only]

- [CheckPoint Firewall v2](https://xsoar.pan.dev/docs/reference/integrations/check-point-firewall-v2): Use this integration to read information and send commands to the Check Point Firewall server. It includes commands for handling threat protection and profiles, such as **`checkpoint-set-threat-protection`** and **`checkpoint-add-threat-profile`**.

|
| Link to connector (onboarded after July 26, 2026) | [Checkpoint Firewall](checkpoint-firewall.md) |
