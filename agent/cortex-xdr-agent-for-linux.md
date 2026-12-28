---
description: >-
  To install, use, and uninstall the Cortex XDR agent on Linux endpoints, see
  the references in this topic.
tags:
  - cortex-xdr-agent
  - cortex-xdr-agent-9.4
---

# Cortex XDR Agent for Linux

The Cortex XDR agent protects Linux servers by preventing known and unknown malware from running by halting any attempts to leverage software exploits and vulnerabilities to compromise the server. The agent also extends exploit and malware protection to processes that run in Linux containers. When you install the agent on a Linux server that uses containers, it automatically protects any new and existing containerized processes regardless of the container solution (for example, docker). Because Cortex XDR issues the license per Linux server, each container does not consume any additional licenses.

Starting with agent 9.4, you can install the Cortex XDR agent for Linux with the Standard, Cloud Optimized, or Targeted agent type. For more information, see [Agent types](../readme#agent-types).

The protection capabilities and features that the Cortex XDR agent for Linux provide depend on the operation modes you choose to deploy the Cortex XDR agent on your Linux server:

*   **Kernel Mode**

    Cortex XDR agent installs a Kernel module which must be compatible with the endpoint's kernel. See the list of [supported Linux Kernel versions](https://app.gitbook.com/s/y29o8lwSBpbfPbvztsyt/).
*   **User Mode (eBPF based)**

    This mode allows you to leverage the protection provided by Cortex XDR agent on Linux distributions running Kernel 5.0 and above without loading a kernel module. The Palo Alto Networks [Compatibility Matrix](https://app.gitbook.com/s/fZ8QSMnkjnXpuOeuRcam/) provides more information about supported Linux distribution versions.

    To operate in user mode, make sure of the following:

    * In the Agent Profile, configure the **Agent Operation Mode** as **User Space**.
    * Linux agents support fallback from Kernel mode to user mode via the Agent Settings, if Kernel is not supported or cannot be loaded for other reasons.
    * If fallback from Kernel mode to user mode is not set up, then you must create and deploy the new YAML installer for Kubernetes based installations.

The following table details protection capabilities provided according to each operation mode.

<table><thead><tr><th>Protection Capabilities</th><th width="140.28125" align="center">Kernel</th><th width="207.84765625" align="center">User Mode (eBPF based)</th></tr></thead><tbody><tr><td>Exploit Protection</td><td align="center">✓</td><td align="center">✓</td></tr><tr><td>Malware Protection</td><td align="center">✓</td><td align="center">✓</td></tr><tr><td>Endpoint EDR Data Collection</td><td align="center">✓</td><td align="center">✓</td></tr><tr><td>Event Monitoring</td><td align="center">✓</td><td align="center">✓</td></tr><tr><td>Kernel Integrity Monitoring and Kernel Module Examination</td><td align="center">✓</td><td align="center">—</td></tr><tr><td>Local Privilege Escalation Protection</td><td align="center">✓</td><td align="center">—</td></tr><tr><td>Behavioral Threat Protection / Threat Detection</td><td align="center">✓</td><td align="center">✓</td></tr></tbody></table>

{% hint style="info" %}
#### Note

Cloud Optimized agents always run in User Space mode, so only the capabilities in the **User Mode (eBPF based)** column apply to them. For more information, see [Cloud Optimized agent for Linux](cortex-xdr-agent-for-linux/cloud-optimized-agent-for-linux).
{% endhint %}

The following topics describe how to install and use the Cortex XDR agent for Linux:

* [Cortex XDR agent for Linux Requirements](cortex-xdr-agent-for-linux/cortex-xdr-agent-for-linux-requirements)
* [Use the Cortex XDR agent for Linux](cortex-xdr-agent-for-linux/use-the-cortex-xdr-agent-for-linux)
* [Cloud Optimized agent for Linux](cortex-xdr-agent-for-linux/cloud-optimized-agent-for-linux)
* [Uninstall the Cortex XDR agent](cortex-xdr-agent-for-linux/uninstall-the-cortex-xdr-agent-for-linux)
