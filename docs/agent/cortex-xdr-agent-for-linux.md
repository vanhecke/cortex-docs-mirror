# Cortex XDR Agent for Linux

Path: Cortex XDR Agent Administrator Guide > Cortex XDR Agent for Linux
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-linux
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
Summary: To install, use, and uninstall the Cortex XDR agent on Linux endpoints, see the references in this topic.
The Cortex XDR agent protects Linux servers by preventing known and unknown malware from running by halting any attempts to leverage software exploits and vulnerabilities to compromise the server. The agent also extends exploit and malware protection to processes that run in Linux containers. When you install the agent on a Linux server that uses containers, it automatically protects any new and existing containerized processes regardless of the container solution (for example, docker). Because Cortex XDR issues the license per Linux server, each container does not consume any additional licenses.

Starting with agent 9.4, you can install the Cortex XDR agent for Linux with the Standard, Cloud Optimized, or Targeted agent type. For more information, see [Agent types](readme.md).

The protection capabilities and features that the Cortex XDR agent for Linux provide depend on the operation modes you choose to deploy the Cortex XDR agent on your Linux server:

*   **Kernel Mode**

    Cortex XDR agent installs a Kernel module which must be compatible with the endpoint's kernel. See the list of supported Linux Kernel versions.
*   **User Mode (eBPF based)**

    This mode allows you to leverage the protection provided by Cortex XDR agent on Linux distributions running Kernel 5.0 and above without loading a kernel module. The Palo Alto Networks Compatibility Matrix provides more information about supported Linux distribution versions.

    To operate in user mode, make sure of the following:

    * In the Agent Profile, configure the **Agent Operation Mode** as **User Space**.
    * Linux agents support fallback from Kernel mode to user mode via the Agent Settings, if Kernel is not supported or cannot be loaded for other reasons.
    * If fallback from Kernel mode to user mode is not set up, then you must create and deploy the new YAML installer for Kubernetes based installations.

The following table details protection capabilities provided according to each operation mode.

| Protection Capabilities | Kernel | User Mode (eBPF based) |
| --- | --- | --- |
| Exploit Protection | ✓ | ✓ |
| Malware Protection | ✓ | ✓ |
| Endpoint EDR Data Collection | ✓ | ✓ |
| Event Monitoring | ✓ | ✓ |
| Kernel Integrity Monitoring and Kernel Module Examination | ✓ | — |
| Local Privilege Escalation Protection | ✓ | — |
| Behavioral Threat Protection / Threat Detection | ✓ | ✓ |

> **Note:** #### Note
>
> **Note:** Cloud Optimized agents always run in User Space mode, so only the capabilities in the **User Mode (eBPF based)** column apply to them. For more information, see [Cloud Optimized agent for Linux](cortex-xdr-agent-for-linux/cloud-optimized-agent-for-linux.md).

The following topics describe how to install and use the Cortex XDR agent for Linux:

* [Cortex XDR agent for Linux Requirements](cortex-xdr-agent-for-linux/cortex-xdr-agent-for-linux-requirements.md)
* [Use the Cortex XDR agent for Linux](cortex-xdr-agent-for-linux/use-the-cortex-xdr-agent-for-linux.md)
* [Cloud Optimized agent for Linux](cortex-xdr-agent-for-linux/cloud-optimized-agent-for-linux.md)
* [Uninstall the Cortex XDR agent](cortex-xdr-agent-for-linux/uninstall-the-cortex-xdr-agent-for-linux.md)
