---
description: >-
  Learn what the Agentic Endpoint Security (AES) module is, why you would use
  it, how it works, and how to use it with Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Agentic Endpoint Security module

{% hint style="info" %}
### Notice

Requires the standalone Agentic Endpoint Security (AES) license.
{% endhint %}

The Agentic Endpoint Security (AES) module secures the non-binary attack surface on your endpoints, including AI agents, AI coding tools, MCP servers, IDE extensions, browser plugins, and code packages such as npm and pip. Users install these tools without traditional endpoint protection inspecting them, and the tools often run with the user's privileges and can access source code, credentials, and data.

## How the AES module works

The AES module runs as part of the Cortex XDR agent, so you don't need to install a separate sensor. With the AES module, you can:

* **Discover agentic software**: See the AI agents, AI coding tools, MCP servers, IDE extensions, browser plugins, and code packages running on each endpoint.
* **Assess risk**: Evaluate the risk of each item that the AES module discovers.
* **Remediate risks**: Remove or block risky software automatically, based on the policies that you define in the AES module.

To turn on the AES module for an endpoint, set **AES run-mode** to **Enabled** in the Agent Settings profile that applies to the endpoint. For more information, see [Set up agent settings profiles](endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles).

In the AES module, you define policies and review discovered software and findings. To open the AES module in your Cortex XSIAM tenant or Cortex AES tenant, select **Modules** → **Agentic Endpoint Security**. For information about using the AES module, see [Agentic Endpoint Security with Koi](https://docs.koi.ai/).

## License requirements

To use the AES module, you need the standalone AES license. [Activate the Cortex AES tenant](cortex-aes/activate-a-cortex-aes-tenant) in Cortex Gateway. Then either [set up and manage the AES module in the Cortex AES tenant](cortex-aes/set-up-a-cortex-aes-tenant), or [pair the Cortex AES tenant with your Cortex XSIAM tenant](cortex-aes/pair-cortex-aes-for-existing-cortex-xsiam-customers) and manage the AES module from there. Pairing requires Cortex XSIAM Enterprise, Cortex XSIAM Premium, or the Enterprise Runtime Security (XDR) add-on.

For more information about Cortex XSIAM licenses, see [Cortex XSIAM product licenses](../learn-about-cortex-xsiam/cortex-xsiam-product-licenses).

## Supported agent types

In your Cortex XSIAM tenant, the AES module runs on Standard [agents](../endpoint-security/install-and-manage-endpoints#agent-types) on Windows, macOS, and Linux, alongside all other Cortex XDR agent capabilities. A Cortex AES tenant supports only Targeted agents, which run the AES module without the other capabilities and require Cortex XDR agent 9.4 or later.
