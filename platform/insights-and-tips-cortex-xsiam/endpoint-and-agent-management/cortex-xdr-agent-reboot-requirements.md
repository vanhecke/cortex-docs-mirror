# Cortex XDR Agent reboot requirements
> Learn when Cortex XDR agent installation, upgrades, or uninstallation require an endpoint reboot, including Device Control and Secure Boot requirements in Cortex.
Applies to: XSIAM CLOUD-RT
Other versions: XDR `../../insights-and-tips-cortex-xdr/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-reboot-requirements.md`
src: cortex-xsiam/insights-and-tips-cortex-xsiam/endpoint-and-agent-management/cortex-xdr-agent-reboot-requirements, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-reboot-requirements

[only XSIAM]

Installing, upgrading, and uninstalling the Cortex XDR agent is designed to run without interrupting users. In most cases, you do not need to reboot the endpoint, and protection starts as soon as the agent registers with Cortex XSIAM.

[/only]

[only CLOUD-RT]

Installing, upgrading, and uninstalling the Cortex XDR agent is designed to run without interrupting users. In most cases you do not need to reboot the endpoint, and protection starts as soon as the agent registers with Cortex Cloud.

[/only]

### Upgrade

[only XSIAM]

* The endpoint operating system may ask for a reboot during an agent upgrade. **You don't need to reboot for the Cortex XDR agent upgrade to complete successfully.**
* **Exception:** if you use **Device Control** rules, reboot the endpoint after the upgrade so that the rules take effect.

[/only]

[only CLOUD-RT]

* The endpoint operating system might ask for a reboot during an agent upgrade. **You don't need to reboot for the Cortex XDR agent upgrade to complete successfully.**
* **Exception:** if you use **Device Control** rules, reboot the endpoint after the upgrade so that the rules take effect.

[/only]

For upgrade methods and limitations, see [Upgrade Cortex XDR agents](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/upgrade-cortex-xdr-agents.md).

### Installation

The agent starts protecting the endpoint after installation and registration, without a reboot. The following platform-specific steps can involve a restart:

| Platform | When a restart may be needed |
|---|---|
| Linux (Kernel Mode) | If UEFI Secure Boot is enabled, enroll the Cortex kernel module certificate (MOK). The machine must reboot once to complete MOK enrollment. User Space (eBPF) mode does not load a kernel module. |
| Linux | If you change the SELinux operation mode (permissive or enforcing) after installation, restart the **agent** (not the endpoint). |
| Windows, macOS | No reboot is required to start protection. On macOS, approve the system extensions and network extension, or deploy them with an MDM profile, so that the agent reaches the **Fully Protected** state. |

### Uninstallation

You can uninstall agents from the console without a reboot. See [Uninstall the Cortex XDR agent](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/uninstall-the-cortex-xdr-agent.md).

[only XSIAM]

**Note:**
Reboot behavior can differ between agent releases. For the guidance that matches your release, see the [Cortex XDR agent documentation](../../readme~k8s.md) and select your agent version.

[/only]

[only CLOUD-RT]

**Note:**
Reboot behavior can differ between agent releases. For the guidance that matches your release, see the Cortex XDR agent documentation and select your agent version.

[/only]
