# Ingest logs from a Syslog receiver
> To extend visibility, Cortex can receive Syslog from additional vendors that use CEF or LEEF formatted over Syslog (TLS not supported).
Applies to: XSIAM CLOUD-RT
Other versions: XDR `../../../../../configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/ingest-logs-from-a-syslog-receiver.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/ingest-logs-from-a-syslog-receiver, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/ingest-logs-from-a-syslog-receiver

[only XSIAM]

Cortex XSIAM can receive Syslog from a variety of supported vendors (see Syslog Collector applet). In addition, Cortex XSIAM can receive Syslog from additional vendors that use CEF, LEEF, CISCO, CORELIGHT, or RAW formatted over Syslog.External data ingestion vendor support

[/only]

[only CLOUD-RT]

Cortex Cloud can receive Syslog from a variety of supported vendors (see External data ingestion vendor support). In addition, Cortex Cloud can receive Syslog from additional vendors that use CEF, LEEF, CISCO, CORELIGHT, or RAW formatted over Syslog.

[/only]

After Cortex begins receiving logs from the third-party source, Cortex automatically parses the logs in CEF, LEEF, CISCO, CORELIGHT, or RAW format and creates a dataset with the name `<vendor>_<product>_raw`. You can then use XQL Search queries to view logs and create new IOC, BIOC, and Correlation Rules.

To receive Syslog from an external source:

1. Set up your Syslog receiver to forward logs.
2. Activate the Syslog collector applet on a Broker VM within your network. For more information, see [Activate the Syslog Collector](activate-syslog-collector.md).
3. Use the XQL Search to search your logs.
