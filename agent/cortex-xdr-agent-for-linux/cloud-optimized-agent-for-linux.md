---
tags:
  - cortex-xdr-agent
  - cortex-xdr-agent-9.4
---

# Cloud Optimized agent for Linux

The Cloud Optimized agent type is a low-footprint Linux agent for cloud workloads, such as virtual machines and Kubernetes nodes. It provides essential runtime protection and detection while using fewer of the endpoint's resources than the Standard agent. For a comparison of agent types, see [Agent types](../../readme#agent-types).

The agent type is set when you install the agent and is kept when you upgrade it. To change the agent type, reinstall the agent with an installation package of the other type.

### How the Cloud Optimized agent runs

Cloud Optimized agents always run in [User Space mode](). They don't load a kernel module, and they collect events using eBPF. They also have restrictions that prevent the agent from over consuming the following resources:

* **Memory cap:** 350MB
* **CPU limit:** 1 core
* **CPU request**: 0.1 core x (number of cores)

### Install a Cloud Optimized agent

Before you install, check the [Cloud Optimized requirements](../cortex-xdr-agent-for-linux-requirements#cortex-xdr-agent-for-linux-requirements-cloud-optimized).

1. [Create an agent installation package](https://app.gitbook.com/s/cyIgISZgANJYkmLlnwdK/protect-your-endpoints/install-and-manage-endpoints) and select **Cloud Optimized** under **Agent Type**. You can create a Standalone, Kubernetes, or Helm package. Only agent versions 9.4 and later are listed.
2. Install the package the same way you install a Standard agent:
   * For virtual machines, see [Install the Cortex XDR agent for Linux](install-the-cortex-xdr-agent-for-linux).
   * For Kubernetes nodes, see [Install the Cortex XDR Agent for Kubernetes Hosts](install-the-cortex-xdr-agent-for-kubernetes-hosts).

### Verify the agent type

In the Cortex XDR tenant, go to **Inventory** → **Endpoints** → **All Endpoints**. The **Agent Type** field shows **Cloud Optimized**.

### Protection on Cloud Optimized agents

Cloud Optimized agents enforce the settings on the **Cloud Optimized** tab of Agent Settings, Malware, and Exploit profiles. You configure each tab separately.

* **Malware profiles:** The Cloud Optimized tab includes a subset of the Linux malware protection modules. For the list of modules, see [Modules by agent type](https://app.gitbook.com/s/cyIgISZgANJYkmLlnwdK/protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-malware-prevention-profiles#modules-by-agent-type).
* **Exploit profiles:** The Cloud Optimized tab includes all Linux exploit protection modules.
* **Agent Settings profiles:** For the settings that apply, see [Set up agent settings profiles](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles).

Exceptions apply to Cloud Optimized agents in the same way as to Standard agents.
