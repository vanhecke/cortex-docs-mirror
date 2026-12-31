# Ingest logs from Fortinet Fortigate firewalls
> Ingest Fortinet FortiGate logs into Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/fortinet-fortigate/ingest-logs-from-fortinet-fortigate-firewalls, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/fortinet-fortigate/ingest-logs-from-fortinet-fortigate-firewalls, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/fortinet-fortigate/ingest-logs-from-fortinet-fortigate-firewalls

[only XDR]

**Note:**
**License**

Requires the Data Collection add-on.

[/only]

[only XSIAM XDR]

If you use Fortinet Fortigate firewalls, you can still take advantage of Cortex investigation and detection capabilities by forwarding your firewall logs to Cortex . This enables Cortex to examine your network traffic to detect anomalous behavior. Cortex can use Fortinet Fortigate firewall logs as the sole data source, but can also use Fortinet Fortigate firewall logs in conjunction with Palo Alto Networks firewall logs. For additional endpoint context, you can also use Cortex to collect and alert on endpoint data.

[/only]

[only CLOUD-RT]

If you use Fortinet Fortigate firewalls, you can still take advantage of Cortex Cloud investigation and detection capabilities by forwarding your firewall logs to Cortex Cloud. This enables Cortex Cloud to examine your network traffic to detect anomalous behavior. Cortex Cloud can use Fortinet Fortigate firewall logs as the sole data source, but can also use Fortinet Fortigate firewall logs in conjunction with Palo Alto Networks firewall logs. For additional endpoint context, you can also use Cortex Cloud to collect and alert on endpoint data.

[/only]

When Cortex starts to receive logs, the app can begin stitching network connection logs with other logs to form network stories. Cortex can also analyze your logs to generate Analytics issues, and can apply IOC, BIOC, and Correlation Rule matching. You can also use queries to search your network connection logs.

To integrate your logs, you first need to set up an applet in a Broker VM within your network to act as a Syslog collector. You then configure forwarding on your log devices to send logs to the Syslog collector in a CEF format.

1. Verify that your Fortinet Fortigate firewalls meet the following requirements.
   * Must use FortiOS 6.2.1 or a later release
   * `timestamp` must be in nanoseconds
2. [Activate the Syslog Collector](../activate-syslog-collector.md).
3.  Increase log storage for Fortinet Fortigate firewall logs.

    As an estimate for initial sizing, note that the average Fortinet Fortigate log size is roughly 1,070 bytes. For proper sizing calculations, test the log sizes and log rates produced by your Fortinet Fortigate firewalls. For more information, see Manage Your Log Storage within Cortex.
4.  Configure the log device that receives Fortinet Fortigate firewall logs to forward Syslog events to the Syslog collector in a CEF format.

    Configure your firewall policy to log all traffic and forward the traffic logs to the Syslog collector in a CEF format. By logging all traffic, you enable Cortex to detect anomalous behavior from Fortinet Fortigate firewall logs. For more information on setting up Log Forwarding on Fortinet Fortigate firewalls, see the Fortinet FortiOS documentation.
