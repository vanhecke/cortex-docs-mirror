# Network detection and IoT
> Learn how Cortex detects network threats and provides visibility into IoT and unmanaged devices.
Applies to: XSIAM XDR
src: cortex-xsiam/insights-and-tips-cortex-xsiam/security-operations-and-response/network-detection-and-iot, cortex-xdr/insights-and-tips-cortex-xdr/security-operations-and-response/network-detection-and-iot

### Network detection and response

Cortex analyzes network telemetry with the same analytics engine it uses for endpoint and identity data.

* **Palo Alto Networks firewalls and Prisma Access:** Traffic, threat, and URL logs, plus enhanced application logs (DNS, HTTP, and DHCP), provide deep network visibility.
* **Third-party firewalls:** Logs from vendors such as Check Point, Fortinet, and Cisco ASA can feed analytics. For supported sources, connections are stitched into network stories.
* **Detections:** For example, port scans and sweeps, beaconing to rare domains, suspicious RDP, SMB, and SSH sessions, and large uploads. See Analytics alerts by data source.

[only XSIAM]

See [Analytics sensors](../../detect-investigate-and-respond-to-threats/threat-management/analytics/analytics-sensors~xsiam.md) and [How to map network events for analytics](../../configure-cortex-xsiam/data-management/data-model-rules/how-to-map-network-events-for-analytics.md).

[/only]

[only XDR]

See Analytics sensors and How to map network events for analytics.

[/only]

### Distributed sites

For branch and store networks, forward firewall and SD-WAN logs to Cortex through a Broker VM or a cloud integration. Use agents on supported endpoints, including Windows and Linux point-of-sale systems.

### IoT and unmanaged devices

[only XSIAM]

To see devices that can't run an agent, integrate Palo Alto Networks IoT Security. It ingests device inventory and IoT alerts. Firewall logs add traffic visibility for those devices. See [IoT Security](../../configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/iot-security.md).

[/only]

[only XDR]

To see devices that can't run an agent, integrate Palo Alto Networks IoT Security. It ingests device inventory and IoT alerts. Firewall logs add traffic visibility for those devices. See IoT Security.

[/only]
