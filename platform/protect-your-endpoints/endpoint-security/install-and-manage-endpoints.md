# Install and manage endpoints
> Learn how Cortex installs, configures, hardens, and manages Cortex XDR agents and endpoint protection.
Applies to: XSIAM CLOUD-RT
Other versions: XDR `../install-and-manage-endpoints.md`
src: cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints, cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints

Endpoint protection starts with the Cortex XDR agent that is installed on each endpoint in your environment. The agent package that you install on endpoints contains many settings that are configured by default, out-of-the-box, to enable you to get protection up and running quickly. However, these settings can also be modified and used in different combinations, by using profiles, which are then mapped to policies, and by configuring global settings.

Several endpoint management tasks can be performed remotely by administrators, from Cortex. These include tasks such as applying tags and aliases to endpoints, upgrading the Cortex XDR agent, uninstalling and deleting the Cortex XDR agent, and more.

To stay up to date with the latest policy and endpoint status, Cortex communicates regularly with your Cortex XDR agents. For example, when you upgrade your endpoints to the latest release, Cortex creates an installation package and distributes it to the agent on their next communication. Similarly, the agent can send back data from the endpoint to Cortex, such as data gathered on the endpoint or tech support files. In Cortex, there are two types of communication.

## Agent types

[only XSIAM]

Cortex XSIAM offers two agent types, so you can match the agent to the needs of each endpoint:

* **Standard:** Complete security coverage with all Cortex XDR agent capabilities.
* **Cloud Optimized:** Low footprint for essential runtime security on Linux cloud workloads.

You choose the agent type when you create an installation package, so different endpoints in the same tenant can run different agent types. The agent type determines which capabilities the agent runs and which profile settings apply. To see each endpoint's agent type, use the **Agent Type** column on the **All Endpoints** page.The Cloud Optimized agent type is available for Linux endpoints and Kubernetes clusters with Cortex XDR agent version 9.4 or later. For the capabilities each agent type supports, see [Endpoint protection capabilities](endpoint-protection/endpoint-protection-capabilities.md).

[/only]

[only CLOUD-RT]

Cortex Cloud offers two agent types, so you can match the agent to the needs of each workload:

* **Standard:** Complete security coverage with all Cortex XDR agent capabilities.
* **Cloud Optimized:** Low footprint for essential runtime security on Linux cloud workloads, such as virtual machines and Kubernetes nodes.

You choose the agent type when you create an installation package, so different endpoints in the same tenant can run different agent types. The agent type determines which capabilities the agent runs and which profile settings apply. To see each endpoint's agent type, use the **Agent Type** column on the **All Endpoints** page.

For supported platforms, requirements, and how each agent type works on the endpoint, see Cortex XDR agent types in the [Cortex XDR Agent Administrator's Guide](../../../reference/agent/readme.md).

[/only]
