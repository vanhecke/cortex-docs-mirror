# Cortex XDR Agent resource usage
> Understand Cortex XDR agent resource usage, minimum system requirements, performance factors, and troubleshooting steps for Windows, macOS, and Linux in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/insights-and-tips-cortex-xsiam/endpoint-and-agent-management/cortex-xdr-agent-resource-usage, cortex-xdr/insights-and-tips-cortex-xdr/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-resource-usage, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-resource-usage

The Cortex XDR agent prevents threats in real time, when files and processes run. It doesn't continuously sweep the disk, so I/O stays low during normal operation. Heavy analysis, such as WildFire sandboxing and analytics, runs in the cloud rather than on the endpoint.

### Minimum system requirements

| Platform | RAM | Disk |
|---|---|---|
| Windows | 2 GB minimum | 5 GB minimum; 20 GB recommended |
| macOS | 512 MB minimum | 5 GB minimum |
| Linux | 4 GB minimum (8 GB recommended) | 10 GB available for `/opt/traps` |

[only XSIAM]

These are prerequisites, not consumption figures. Requirements can change between releases, so check the requirements page for your release in [Install Cortex XDR agents](../../onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents.md).

[/only]

[only XDR CLOUD-RT]

These are prerequisites, not consumption figures. Requirements can change between releases, so check the requirements page for your release in the Cortex XDR agent documentation.

[/only]

### What affects resource usage

[only XSIAM]

* **Scans:** Periodic and on-demand malware scans use more CPU and I/O while they run. Schedule periodic scans outside working hours, and disable scheduled scans on VDI instances that are built from a scanned golden image.
* **Content and upgrade downloads:** Control network use with content bandwidth management and the number of parallel upgrades in [global agent settings](../../onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents/configure-global-agent-settings.md).
* **Running alongside another security product:** During a migration, resource usage is additive. Keep the coexistence period short. See [Cortex XDR Agent migration](cortex-xdr-agent-migration.md).
* **Exceptions:** Broad, preemptive exclusions for common server roles (such as Exchange, Hyper-V, or database engines) are not required. Add exceptions only when you see a specific issue.

[/only]

[only XDR]

* **Scans:** Periodic and on-demand malware scans use more CPU and I/O while they run. Schedule periodic scans outside working hours, and disable scheduled scans on VDI instances that are built from a scanned golden image.
* **Content and upgrade downloads:** Control network use with content bandwidth management and the number of parallel upgrades in global agent settings.
* **Running alongside another security product:** During a migration, resource usage is additive. Keep the coexistence period short.
* **Exceptions:** Broad, preemptive exclusions for common server roles (such as Exchange, Hyper-V, or database engines) are not required. Add exceptions only when you see a specific issue.

[/only]

[only CLOUD-RT]

* **Scans:** Periodic and on-demand malware scans use more CPU and I/O while they run. Schedule periodic scans outside working hours, and disable scheduled scans on VDI instances that are built from a scanned golden image.
* **Content and upgrade downloads:** Control network use with content bandwidth management and the number of parallel upgrades in [global agent settings](../../endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/configure-global-agent-settings.md).
* **Running alongside another security product:** During a migration, resource usage is additive. Keep the coexistence period short.
* **Exceptions:** Broad, preemptive exclusions for common server roles (such as Exchange, Hyper-V, or database engines) are not required. Add exceptions only when you see a specific issue.

[/only]

### Troubleshoot performance

[only XSIAM]

If you see high resource usage on an endpoint, collect agent logs and use the troubleshooting resources for your platform in [Install Cortex XDR agents](../../onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents.md) before contacting support.

[/only]

[only XDR CLOUD-RT]

If you see high resource usage on an endpoint, collect Cortex XDR agent logs and use the troubleshooting resources for your platform in the Cortex XDR agent documentation before contacting support.

[/only]
