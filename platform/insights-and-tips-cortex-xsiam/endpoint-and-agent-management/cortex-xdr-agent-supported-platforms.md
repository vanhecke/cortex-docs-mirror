# Cortex XDR Agent-supported platforms
> Review Windows, macOS, Linux, mobile, and ChromeOS platforms supported by the Cortex XDR agent in Cortex XSIAM.
Applies to: XSIAM
src: cortex-xsiam/insights-and-tips-cortex-xsiam/endpoint-and-agent-management/cortex-xdr-agent-supported-platforms

The Cortex XDR agent protects desktops, laptops, servers, cloud workloads, and mobile devices from a single console.

| Platform | Support |
|---|---|
| Windows | Workstations and servers, including supported VDI and Terminal Server environments |
| macOS | Supported macOS releases |
| Linux | Supported distributions, in Kernel Mode or User Space (eBPF) mode, and Kubernetes hosts |
| Android | Android 8 and later. Support for the newest Android releases requires a recent agent release. |
| iOS and iPadOS | Supported iOS and iPadOS releases. Some features, such as network isolation, require supervised devices. |
| ChromeOS | Chromebooks from 2019 or later, managed by Google Workspace, run the **Cortex XDR agent app for Android**. There is no native ChromeOS agent. |

Exact supported versions depend on the agent release. Always check the compatibility matrix before deployment:

* [Endpoint operating systems supported](../../../reference/compatibility/readme/endpoint-operating-systems-supported.md)
* [Mobile operating systems supported with Cortex XDR Agent](../../../reference/compatibility/readme/mobile-operating-systems-supported-with-cortex-xdr.md)
* [Kubernetes platforms supported](../../../reference/compatibility/readme/kubernetes-platforms-supported.md)

### Point-of-sale and specialized devices

Point-of-sale (POS) terminals and kiosks that run a supported Windows or Linux operating system can run the Cortex XDR agent like any other endpoint. Use security profiles and [host firewall rules](../../reference-and-developer-docs/role-based-access-control/inventory-agent-permissions/host-firewall.md) to lock down these devices. For network segments where you can't install an agent, ingest firewall logs to monitor traffic.

To deploy the Android app on Chromebooks, see [Deploy Cortex XDR Agent App for Android using an MDM](../../onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents/deploy-installation-packages.md).
