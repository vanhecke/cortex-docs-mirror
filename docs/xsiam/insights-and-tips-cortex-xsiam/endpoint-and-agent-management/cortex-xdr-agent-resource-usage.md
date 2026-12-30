# Cortex XDR Agent resource usage

Path: Cortex XSIAM Documentation > Insights & Tips - Cortex XSIAM > Endpoint and agent management > Cortex XDR Agent resource usage
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/insights-and-tips-cortex-xsiam/endpoint-and-agent-management/cortex-xdr-agent-resource-usage
Products: cortex-xsiam
Summary: Understand Cortex XDR agent resource usage, minimum system requirements, performance factors, and troubleshooting steps for Windows, macOS, and Linux in Cortex XSIAM.
The Cortex XDR agent prevents threats in real time, when files and processes run. It doesn't continuously sweep the disk, so I/O stays low during normal operation. Heavy analysis, such as WildFire sandboxing and analytics, runs in the cloud rather than on the endpoint.

### Minimum system requirements

| Platform | RAM | Disk |
| --- | --- | --- |
| Windows | 2 GB minimum | 5 GB minimum; 20 GB recommended |
| macOS | 512 MB minimum | 5 GB minimum |
| Linux | 4 GB minimum (8 GB recommended) | 10 GB available for `/opt/traps` |

These are prerequisites, not consumption figures. Requirements can change between releases, so check the requirements page for your release in [Install Cortex XDR agents](../../onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents.md).

### What affects resource usage

* **Scans:** Periodic and on-demand malware scans use more CPU and I/O while they run. Schedule periodic scans outside working hours, and disable scheduled scans on VDI instances that are built from a scanned golden image.
* **Content and upgrade downloads:** Control network use with content bandwidth management and the number of parallel upgrades in [global agent settings](../../onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents/configure-global-agent-settings.md).
* **Running alongside another security product:** During a migration, resource usage is additive. Keep the coexistence period short. See [Cortex XDR Agent migration](cortex-xdr-agent-migration.md).
* **Exceptions:** Broad, preemptive exclusions for common server roles (such as Exchange, Hyper-V, or database engines) are not required. Add exceptions only when you see a specific issue.

### Troubleshoot performance

If you see high resource usage on an endpoint, collect agent logs and use the troubleshooting resources for your platform in [Install Cortex XDR agents](../../onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents.md) before contacting support.
