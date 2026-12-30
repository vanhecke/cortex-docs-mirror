# Cortex XDR agent resource usage

Path: Cortex Cloud Runtime Security > Insights & tips - Cortex Cloud > Endpoint and Cortex XDR agent management > Cortex XDR agent resource usage
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-resource-usage
Products: cortex-cloud-runtime, cortex-cloud
Summary: Understand Cortex XDR agent resource usage, minimum system requirements, performance factors, and troubleshooting steps for Windows, macOS, and Linux in Cortex Cloud.
The Cortex XDR agent prevents threats in real time, when files and processes run. It doesn't continuously sweep the disk, so I/O stays low during normal operation. Heavy analysis, such as WildFire sandboxing and analytics, runs in the cloud rather than on the endpoint.

### Minimum system requirements

| Platform | RAM | Disk |
| --- | --- | --- |
| Windows | 2 GB minimum | 5 GB minimum; 20 GB recommended |
| macOS | 512 MB minimum | 5 GB minimum |
| Linux | 4 GB minimum (8 GB recommended) | 10 GB available for `/opt/traps` |

These are prerequisites, not consumption figures. Requirements can change between releases, so check the requirements page for your release in the [Cortex XDR agent documentation](https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent-docs/readme).

### What affects resource usage

* **Scans:** Periodic and on-demand malware scans use more CPU and I/O while they run. Schedule periodic scans outside working hours, and disable scheduled scans on VDI instances that are built from a scanned golden image.
* **Content and upgrade downloads:** Control network use with content bandwidth management and the number of parallel upgrades in [global agent settings](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/configure-global-agent-settings).
* **Running alongside another security product:** During a migration, resource usage is additive. Keep the coexistence period short.
* **Exceptions:** Broad, preemptive exclusions for common server roles (such as Exchange, Hyper-V, or database engines) are not required. Add exceptions only when you see a specific issue.

### Troubleshoot performance

If you see high resource usage on an endpoint, collect agent logs and use the troubleshooting resources for your platform in the [Cortex XDR agent documentation](https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent-docs/readme) before contacting support.
