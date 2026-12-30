# Cortex XDR supported Kernel Module versions by distribution

Path: Cortex XDR Agent Administrator Guide > Cortex XDR Agent for Linux > Cortex XDR supported Kernel Module versions by distribution
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-linux/cortex-xdr-supported-kernel-module-versions-by-distribution
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
Summary: To enable full endpoint protection features on Linux endpoints, you must use a supported Linux Kernel version.
On Linux endpoints, to perform malware analysis of Executable and Linkable Format (ELF) files and collect data for endpoint detection and response (EDR) and behavioral threat analysis, the Cortex XDR agent requires a Linux Kernel module.

> **Warning:** ### Caution
>
> **Warning:** To deploy on a supported Kernel version, you must ensure it is possible to load third party Kernel modules. To do so, you can either:
>
> **Warning:** * Disable UEFI SecureBoot.
> * If UEFI SecureBoot is enabled, you must load the Cortex XDR certificate.
>
> **Warning:** To load the certificate, follow the instructions detailed in Cortex XDR Agent Administrator Guide → Cortex XDR Agent for Linux → Install the Cortex XDR Agent for Linux → **Load SecureBoot Certificates**.

Changes to the Kernel module versions are distributed with content updates. For earlier Cortex XDR agent releases, changes to the kernel module versions are distributed with the agent releases.

#### Latest supported kernel module versions

See the latest Kernel Module versions that are supported.
