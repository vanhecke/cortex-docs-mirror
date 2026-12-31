# Syslog Collector applet
> Configure the Syslog Collector applet for Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet

The Syslog Collector applet on a Broker VM enables you to collect Syslog data from an external source:

| Syslog Collector applet | Description |
|---|---|
| How to activate Syslog Collector? | [Activate Syslog Collector](syslog-collector-applet/activate-syslog-collector.md) |
| How to ingest logs from a Syslog receiver? | [Ingest logs from a Syslog receiver](syslog-collector-applet/ingest-logs-from-a-syslog-receiver.md) |
| Different types of vendor logs to ingest with a Syslog Collector applet: |

- [Check Point FW1/VPN1](syslog-collector-applet/check-point-fw1-vpn1.md)

- [Cisco ASA firewalls and AnyConnect](syslog-collector-applet/cisco-asa-firewalls-and-anyconnect.md)

- [Corelight Zeek](syslog-collector-applet/corelight-zeek.md)

- [Forcepoint DLP](syslog-collector-applet/forcepoint-dlp.md)

- [Fortinet Fortigate](syslog-collector-applet/fortinet-fortigate.md)

- [Next-Generation Firewall](syslog-collector-applet/next-generation-firewall.md)

- [PingFederate](syslog-collector-applet/pingfederate.md)

- [Zscaler Internet Access](syslog-collector-applet/zscaler-internet-access.md)

- [Zscaler Private Access](syslog-collector-applet/zscaler-private-access.md)

[only XSIAM]

|
| Links to content pack/integration details (onboarded prior to July 26, 2026) | The [Syslog](https://xsoar.pan.dev/docs/reference/integrations/syslog-v2) content pack enables automated issue creation by acting as a Syslog server for incoming logs, while also allowing the platform to act as a Syslog client to send messages and mirror investigation activities to external Syslog destinations. It contains the following integrations:

[/only]

[only XDR CLOUD-RT]

|
| Links to content pack/integration details | The [Syslog](https://xsoar.pan.dev/docs/reference/integrations/syslog-v2) content pack enables automated issue creation by acting as a Syslog server for incoming logs, while also allowing the platform to act as a Syslog client to send messages and mirror investigation activities to external Syslog destinations. It contains the following integrations:

[/only]

- [Syslog Sender](https://xsoar.pan.dev/docs/reference/integrations/syslog-sender): Use this integration to send messages in RFC 5424 message format and mirror incident War Room entries to Syslog. It includes the `mirror-investigation`, `send-notification`, and `syslog-send` commands.

- [Syslog v2](https://xsoar.pan.dev/docs/reference/integrations/syslog-v2): Use this integration to act as a long-running Syslog server, supporting RFC3164, RFC5424, and RFC6587 formats, which enables automatically opening issues from Syslog clients. This integration is configured using parameters such as Port mapping, Certificate, Private Key, and a Message Regex Filter for issue creation.

|
