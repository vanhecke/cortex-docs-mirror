# Known Limitations

Path: Cortex XDR Agent Release Information > Cortex XDR Agent 9.4 Release Information > Known Limitations
Source: https://cortex-docs.paloaltonetworks.com/xdr-agent-release-notes/release-information/known-issues
Products: cortex-xdr-agent
The following table describes the known limitations in the Cortex XDR agent 9.4.

- Cortex XDR Agent for CaaS: Cortex XDR agent currently focuses on the Docker runtime only.
- Windows on ARM: Behavioral Threat Protection: Not fully supported
- Windows on ARM: Exploit Protection: Not supported
- Windows on ARM: File Examination: JScript, VBScript, and PowerShell file examination not fully supported
- GKE Autopilot: When using GKE Autopilot, if there is a timing issue encountered during Cortex XDR agent installation (GKE Warden constraints violations), the YAML installation command should be repeated.
- Custer-level scoping: Cluster name is currently not supported in Oracle Cloud, GCP, Azure and Openshift (any cloud). For these operating systems, use the node name instead.
- Live Terminal support: Live Terminal is currently not supported for pure IPv6 endpoints, on all platforms.
Live Terminal will not be supported with GKE Autopilot.
- Device control: Disconnect and reconnect the device
- Device control: A computer restart
- Linux Kubernetes Platform, TalOS: Collect insights and compliance collection are disabled.
- Linux Kubernetes Platform, TalOS: Live Terminal startup location is inside the agent pod and not on the host.
- Linux Kubernetes Platform, TalOS: All the server and user script execution initial working directories are inside the agent pod.
- VA scanning engine: In some cases, the reported application version may be missing or incomplete.
- VA scanning engine: Applications installed for specific users will not be scanned.
- VA scanning engine: During a scan, memory spikes may occur.
- SELinux: When installing Cortex XDR agent on a system with SELinux enabled, injection is supported only to SELinux unconfined processes.
- SLES 15: Installing Cortex XDR agent on SLES (SUSE Linux Enterprise) 15 with SELinux enabled is unsupported.
- CPATR-18568: \[Linux] On some occasions, when a container is a short-lived container (exits within a short period of time) retrieval of the container information is not guaranteed.
- SELinux: When installing Cortex XDR agent on a system with SELinux enabled, injection is supported only to SELinux unconfined processes.
- SLES 15: Installing Cortex XDR agent on SLES (SUSE Linux Enterprise) 15 with SELinux enabled is unsupported.
- CPATR-18568: \[Linux] On some occasions, when a container is a short-lived container (exits within a short period of time) retrieval of the container information is not guaranteed.
- Upgrade from agent 9.3 in AES only run-mode: \[Windows, macOS] Upgrading to Cortex XDR agent 9.4 is not supported for Cortex XDR agent 9.3 with AES run-mode set to **AES only**. On agent 9.4, **AES only** falls back to **Disabled**, and the agent applies all protection capabilities in its profiles, such as Malware and Exploit protection. Before you upgrade, uninstall agent 9.3, and then install agent 9.4 with the **Targeted** agent type, which replaces **AES only**. If you already upgraded an endpoint, downgrade it to agent 9.3 with **AES only**, or uninstall agent 9.4 and reinstall it with the **Targeted** agent type.
