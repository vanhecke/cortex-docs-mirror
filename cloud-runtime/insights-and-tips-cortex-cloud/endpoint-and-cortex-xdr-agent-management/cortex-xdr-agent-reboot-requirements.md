---
description: >-
  Learn when Cortex XDR agent installation, upgrades, or uninstallation require
  an endpoint reboot, including Device Control and Secure Boot requirements in
  Cortex Cloud.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Cortex XDR agent reboot requirements

Installing, upgrading, and uninstalling the Cortex XDR agent is designed to run without interrupting users. In most cases you do not need to reboot the endpoint, and protection starts as soon as the agent registers with Cortex Cloud.

### Upgrade

* The endpoint operating system might ask for a reboot during an agent upgrade. **You don't need to reboot for the Cortex XDR agent upgrade to complete successfully.**
* **Exception:** if you use **Device Control** rules, reboot the endpoint after the upgrade so that the rules take effect.

For upgrade methods and limitations, see [Upgrade Cortex XDR agents](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/upgrade-cortex-xdr-agents).

### Installation

The agent starts protecting the endpoint after installation and registration, without a reboot. The following platform-specific steps can involve a restart:

| Platform            | When a restart may be needed                                                                                                                                                                           |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Linux (Kernel Mode) | If UEFI Secure Boot is enabled, enroll the Cortex XDR kernel module certificate (MOK). The machine must reboot once to complete MOK enrollment. User Space (eBPF) mode does not load a kernel module.  |
| Linux               | If you change the SELinux operation mode (permissive or enforcing) after installation, restart the **agent** (not the endpoint).                                                                       |
| Windows, macOS      | No reboot is required to start protection. On macOS, approve the system extensions and network extension, or deploy them with an MDM profile, so that the agent reaches the **Fully Protected** state. |

### Uninstallation

You can uninstall agents from the console without a reboot. See [Uninstall the Cortex XDR agent](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/uninstall-the-cortex-xdr-agent).

{% hint style="info" %}
Reboot behavior can differ between agent releases. For the guidance that matches your release, see the [Cortex XDR agent documentation](https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent-docs/readme) and select your agent version.
{% endhint %}
