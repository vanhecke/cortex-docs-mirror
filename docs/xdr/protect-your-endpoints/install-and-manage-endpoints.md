# Install and manage endpoints

Path: Cortex XDR Documentation > Protect your endpoints > Install and manage endpoints
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/install-and-manage-endpoints
Products: cortex-xdr
Summary: Learn how to set up profiles, policies and other settings for endpoint protection, how to install Cortex XDR agent on endpoints, and how to manage them after installation.
Endpoint protection starts with the Cortex XDR agent that is installed on each endpoint in your environment. The agent package that you install on endpoints contains many settings that are configured by default, out-of-the-box, to enable you to get protection up and running quickly. However, these settings can also be modified and used in different combinations, by using profiles, which are then mapped to policies, and by configuring global settings.

Several endpoint management tasks can be performed remotely by administrators, from Cortex XDR. These include tasks such as applying tags and aliases to endpoints, upgrading the Cortex XDR agent, uninstalling and deleting the Cortex XDR agent, and more.

To stay up to date with the latest policy and endpoint status, Cortex XDR communicates regularly with your Cortex XDR agents. For example, when you upgrade your endpoints to the latest release, Cortex XDR creates an installation package and distributes it to the agent on their next communication. Similarly, the agent sends back data from the endpoint to Cortex XDR, such as data gathered on the endpoint or tech support files.

## Agent types

Cortex XDR offers three agent types, so you can match the agent to the needs of each endpoint. The agent types you can install depend on your license:

* **Standard:** Complete security coverage with all Cortex XDR capabilities. Available with every Cortex XDR license.
* **Cloud Optimized:** Low footprint for essential runtime security on Linux cloud workloads. Requires the Cortex XDR Pro, Cortex XDR ONE, or Cloud Runtime Security license.
* **Targeted:** Modular sensor for specific capabilities, such as the Agentic Endpoint Security (AES) module and Active Directory Security Posture Management (AD-SPM). Requires the Cortex XDR Pro, Cortex XDR ONE, or Cloud Runtime Security license, or the standalone AES license. On a [Cortex AES tenant](cortex-aes/activate-a-cortex-aes-tenant.md), Targeted is the only available agent type. To run AD-SPM on Windows Targeted agents, you also need the Identity Threat Detection and Response (ITDR) add-on.

You choose the agent type when you create an installation package, so different endpoints in the same tenant can run different agent types. The agent type determines which capabilities the agent runs, which profile settings apply, and which endpoint actions are available. To see each endpoint's agent type, use the **Agent Type** column on the **All Endpoints** page.

For supported platforms, requirements, and how each agent type works on the endpoint, see Cortex XDR agent types.
