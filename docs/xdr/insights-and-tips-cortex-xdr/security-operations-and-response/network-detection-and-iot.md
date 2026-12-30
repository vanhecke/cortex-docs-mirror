# Network detection and IoT

Path: Cortex XDR Documentation > Insights & tips - Cortex XDR > Security operations and response > Network detection and IoT
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/insights-and-tips-cortex-xdr/security-operations-and-response/network-detection-and-iot
Products: cortex-xdr
Summary: Learn how Cortex XDR detects network threats and provides visibility into IoT and unmanaged devices.
### Network detection and response

Cortex XDR analyzes network telemetry with the same analytics engine it uses for endpoint and identity data.

* **Palo Alto Networks firewalls and Prisma Access:** Traffic, threat, and URL logs, plus enhanced application logs (DNS, HTTP, and DHCP), provide deep network visibility.
* **Third-party firewalls:** Logs from vendors such as Check Point, Fortinet, and Cisco ASA can feed analytics. For supported sources, connections are stitched into network stories.
* **Detections:** For example, port scans and sweeps, beaconing to rare domains, suspicious RDP, SMB, and SSH sessions, and large uploads. See [Analytics alerts by data source](https://cortex-docs.paloaltonetworks.com/analytics-alerts/alerts-by-data-source).

See [Analytics sensors](https://cortex-docs.paloaltonetworks.com/cortex-xdr-5.x/detect-investigate-and-respond-to-threats/threat-management/analytics/analytics-sensors) and How to map network events for analytics.

### Distributed sites

For branch and store networks, forward firewall and SD-WAN logs to Cortex XDR through a Broker VM or a cloud integration. Use agents on supported endpoints, including Windows and Linux point-of-sale systems.

### IoT and unmanaged devices

To see devices that can't run an agent, integrate Palo Alto Networks IoT Security. It ingests device inventory and IoT alerts. Firewall logs add traffic visibility for those devices. See [IoT Security](https://cortex-docs.paloaltonetworks.com/cortex-xdr-5.x/configure-cortex-xdr/cortex-xdr-data-sources/palo-alto-networks-integrations/iot-security).
